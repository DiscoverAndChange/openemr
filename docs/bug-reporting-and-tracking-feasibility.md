# Bug Reporting & Session-Tracking Tool — Feasibility and Design Analysis

**Status:** Draft for review (design only — no implementation in this PR)
**Audience:** OpenEMR maintainers, OPIT engineering
**Scope:** Feasibility assessment and reference architecture for an in-app bug
reporting and user-session tracking tool, intended to ship later as a custom
module (`oe-module-bugtracker`). This document is the design artifact that
precedes that module.
**Companions:**
[`bug-tracker-oss-tooling-analysis.md`](./bug-tracker-oss-tooling-analysis.md)
— build-vs-buy analysis of existing OSS error-tracking stacks (Sentry,
GlitchTip, Bugsink, OpenReplay, Highlight, Errbit) and why the backend is
recommended native.
[`bug-tracker-clinical-safety-hazard-log.md`](./bug-tracker-clinical-safety-hazard-log.md)
— adversarial DCB0129-style clinical hazard assessment; raises clinical hazards
and safety requirements that amend Sections 3, 6, 9, and 10 below (notably the
out-of-band, read-only network-observer controls for H-01).

---

## 1. Executive summary

> **Clinical safety & intended use.** This tool detects **technical** faults
> (JavaScript errors, non-2xx/3xx HTTP responses, and failed clinical *saves* at
> the transport level). It is **not a medical device**, makes no clinical
> decisions, and is **not a clinical safety monitoring system.** It does not
> detect clinical-*logic* faults (e.g. a wrong dose that raises no error), so
> **absence of bug reports is not evidence that the system is clinically safe.**
> Any concern that a patient has been, or could be, harmed must go to the
> organization's **clinical incident reporting process**; the "Report a bug"
> widget actively steers such concerns there and must never be treated as a
> substitute for it. See the
> [clinical safety hazard log](./bug-tracker-clinical-safety-hazard-log.md)
> (Hazards H-05, H-12).

**Verdict: feasible, and a good fit for OpenEMR's existing architecture.**

The goal — follow a user from login to the moment something breaks (a
JavaScript error, an access-denied, a 500) so a bug can be reproduced and
triaged, especially after a version upgrade — is achievable largely by
composing infrastructure OpenEMR already has. Roughly two-thirds of the
plumbing exists:

| Capability needed | Already in core | New build required |
|---|---|---|
| App-wide client script injection | `ScriptFilterEvent` (`html.head.script.filter`) dispatched from `Header::setupHeader()` | the tracker JS itself |
| CSRF-protected client→server reporting endpoint | pattern in `library/ajax/track_events.php` + `CsrfUtils` | a bug-report endpoint modeled on it |
| Per-request server logging (page + API) | `EventAuditLogger::logHttpRequest()`, `ApiResponseLoggerListener` on kernel `TerminateEvent`, `api_log` table | a breadcrumb collector + HTTP-error capture |
| Pluggable audit sink | `Audit\SinkInterface` + `MultiSink` | an optional bug-tracker sink |
| Session correlation id | `session_tracker.uuid` (`SessionTracker`) | reuse it as the breadcrumb correlation key |
| URL normalization (strip identifiers) | `TelemetryService::normalizeUrl()` | extend it for the export rules |
| Secret/field redaction | `ApiLogRedactor` | extend its denylist for the sanitizer |
| Super-user gating | `AclMain::aclCheckCore('admin','super')` | gate the admin UI with it |
| Layered config (global/role/user) | globals + `user_settings` + gacl ACO/ARO | a config resolver + role→profile map |
| Encryption at rest | `CryptoGen`, `log_comment_encrypt` precedent | encrypt captured payloads |

The genuinely **greenfield** pieces are: (1) the client-side error/breadcrumb
capture layer (OpenEMR has **no** global `window.onerror` handler today), (2)
the bug-report persistence store with fingerprint-based grouping, (3) the
two-mode sanitizing export engine, and (4) the per-user/per-role config
profiles.

The two real risks are **PHI governance** (this system is, by design, a place
where PHI accumulates — query strings, POST bodies, and URLs in a clinical app
routinely contain `pid`, names, DOBs, etc.) and **data volume / runaway
capture** (a broken page can emit thousands of identical errors per minute).
Both are manageable, and Section 6 and Section 7 are devoted to them. The
single most important design decision that controls both risks is the
**session-buffered, flush-on-trigger** model described next.

---

## 2. Core design decision: buffer breadcrumbs, persist on trigger

Rather than writing every page hit and action to the database as it happens
(expensive, and a standing PHI liability), the tracker keeps a **rolling
breadcrumb buffer per session** and only promotes it to durable storage when a
bug is actually reported — manually by the user, or automatically by an error
trigger.

```
 login ──▶ [ breadcrumb ring buffer, keyed by session_tracker.uuid ]
            page hit · page hit · api call · js error · click · api 500
                                                 │
                        bug trigger (manual click OR auto error) fires
                                                 │
                                                 ▼
                         capture the triggering request's detail
                         + snapshot the buffer (delta or full)
                         + (extended) the SQL/audit trail
                                                 │
                                                 ▼
                    encrypt → persist one bug report → group by fingerprint
```

This single choice delivers several requirements at once:

- **"interval between each user action"** falls out of the breadcrumb
  timestamps for free.
- **"delta vs. full session" modes** become "clear the buffer after each
  report" vs. "keep the buffer until logout" — Section 5.3.
- **Performance**: the hot path (every request) only appends a small record to
  an in-memory/session buffer; the expensive write happens rarely, on a
  trigger.
- **PHI minimization**: raw payloads live in a bounded buffer, not a growing
  table, and only the slice relevant to an actual bug is persisted.

The buffer lives in two places that mirror each other:

- **Client buffer** (JS, held **in memory on the long-lived top frame
  window** — not in `localStorage`/`sessionStorage`) — holds client-observed
  events: navigations, console errors, unhandled rejections, AJAX/fetch
  failures, and later UX clicks. OpenEMR's top frame persists while child
  frames navigate, so the buffer survives the tabbed UI without being written
  to browser storage. This matters because the live buffer holds raw,
  possibly-PHI breadcrumbs; keeping it in memory means **no PHI is ever
  persisted client-side** (Section 6.6). A **safe-mode shadow** of the buffer is
  synced to browser storage periodically so breadcrumbs survive a hard reload or
  an uncaught white-screen, but that shadow is the sanitized representation only
  (Section 9, item 6).
- **Server buffer** (PHP session, keyed by `session_tracker.uuid`) — holds
  server-observed events: page requests (`SCRIPT_NAME` + method + query +
  content-length), API responses with non-2xx/3xx status, and request
  metadata. Written with `sqlStatementNoLog`/session storage to avoid audit
  recursion.

On a trigger, both halves are merged by correlation id and timestamp into one
report.

---

## 3. Capture pipeline

### 3.1 Client-side (greenfield)

Injected app-wide via a `ScriptFilterEvent` listener in the module's
`Bootstrap::subscribeToEvents()` (the same seam `oe-module-ihi` uses). Note two
hard constraints of that event: `setScripts()` runs
`ModulesApplication::filterSafeLocalModuleFiles()`, so **only a local file
under the module's own `public/` path can be injected** (no CDN) — which is
also the right call for CSP. And OpenEMR's UI is a **frameset** (`interface/main/tabs/main.php`
plus child frames), so the tracker must load in the top frame and child pages,
and the buffer must be anchored to the top window so breadcrumbs survive tab
navigation.

The client tracker installs:

- `window.onerror` and `window.addEventListener('unhandledrejection', …)` —
  capture JS errors with **name, stack trace, source file, line, column**. The
  message string is captured but flagged as PHI-bearing (Section 6).
- A **passive, out-of-band network observer** over `fetch` and
  `XMLHttpRequest` — to detect **failed clinical saves** and other non-2xx/3xx
  or network-level failures client-side, which the server cannot always see
  (network drops, proxy/gateway 5xx when PHP is down, aborted/timed-out calls,
  asset-load failures). It is designed so it can **never** sit in or alter the
  clinical data path (Hazard H-01): it reads only response **metadata**
  (`status`/`ok`/`url`/headers), **never** the body (no
  `.json()`/`.text()`/`.clone()`/body-stream access — which removes the
  single-read-body corruption mechanism entirely), returns the original
  response/promise untouched, and does only a synchronous in-memory enqueue onto
  the breadcrumb ring buffer; all persistence/transmission happens later, out of
  band, on the periodic sync. For `XMLHttpRequest` it attaches an **additive**
  `loadend` listener rather than replacing the app's handlers. **Boundary:** this
  catches HTTP/network save failures, not "HTTP 200 but the save logically
  failed" — that needs an app-level signal and is out of scope for the generic
  observer.
- **Failed-request capture (extended, opt-in).** Failures don't always land in
  the server error logs the way we need — and a request that **never makes it
  over the network** reaches neither the server nor `api_log` at all — so on a
  **non-2xx/3xx or network failure** the observer captures:
  - the **request payload** (what the user was trying to save), for **all
    endpoints including `/apis/`** — read from the outgoing `fetch`/`XHR` send
    arguments at call time (so it **never touches the response data path**),
    held transiently and kept only when the request fails (a success discards
    it). It is captured regardless of endpoint precisely because a network
    failure to `/apis/` is invisible to the server-side `api_log`, making the
    client the only record of the attempt; and
  - the **response body** on a non-2xx/3xx (an error response that did come
    back) — safely re-read from `xhr.responseText`, or `clone()`d for `fetch`
    *only on failure* so any memory cost is bounded to error cases. For
    `/apis/` the same response is generally also in `api_log` (when
    `api_log_option = 2`); the client copy is a cross-check for when server
    logging is off or incomplete, and the two are correlated/deduplicated at
    triage.

  All of this is **metadata-only by default** (`key=<type:length>`), raw only
  under the `capture_payload_raw` profile (Section 5), encrypted server-side,
  super-user only. **Limitation:** when the failure is the server/network itself
  being down, the bug endpoint is likely unreachable too, so the raw payload
  cannot be sent; per Section 6.6 it must not be persisted raw on the client, so
  the client crash store keeps only the **safe-mode** shape — you learn that a
  save of these fields failed (and to which endpoint), not the values.
- A bounded **console-error ring buffer** (last N `console.error`/`warn`
  messages) attached to any report for context.
- A page-visibility / navigation hook — record each page/route with a
  timestamp (the "pages a user hit" + "interval between actions" requirement).
- A **"Report a bug" widget** — a small always-available control letting a user
  describe unexpected/clinically-wrong behavior and submit the current buffer.
  It includes a triage prompt — *"could this have harmed, or could it harm, a
  patient?"* — and when the user indicates a clinical risk it **routes them to
  the organization's clinical incident reporting process** rather than silently
  absorbing a safety event. The widget must never present itself as, or be
  mistaken for, an incident-reporting channel (Hazard H-05).
- **Debounce** by fingerprint (Section 4) before sending.
- A **fail-safe guard**: the tracker must never report its own failures
  (infinite-loop protection). If the endpoint is unreachable it retries once;
  on continued failure it follows the offline path (Section 9, item 6) —
  notify the user and offer a sanitized download — rather than silently
  persisting PHI.

**Mandatory safety controls for the network observer (Hazard H-01).** Because
this instruments global `fetch`/`XHR` in a live EHR, the following are **safety
requirements verified by automated test on every build**, not implementation
details:

1. the observer never consumes or locks a response body — the app's
   `.json()`/`responseText` must still succeed after observation;
2. it never alters status, body, ordering, or timing seen by the caller;
3. an induced throw in observer code never propagates to the caller or breaks
   the request;
4. install/runtime failure falls back to native `fetch`/`XHR` (fail-open),
   leaving the EHR unaffected.

See the
[clinical safety hazard log](./bug-tracker-clinical-safety-hazard-log.md)
(H-01) for the full rationale; the clinical justification is that a **silent
clinical-save failure** is a greater hazard than the contained observer risk.

### 3.2 Server-side

- **Page requests**: OpenEMR funnels nearly every page through
  `interface/globals.php`; `EventAuditLogger::logHttpRequest()` already knows
  how to turn a request into method + `SCRIPT_NAME` + query. The module adds a
  lightweight recorder that appends a breadcrumb to the session buffer (not the
  `log` table) on each request, capturing **query vars, POST field names,
  content-length, and MIME type**.
- **API errors**: mirror `ApiResponseLoggerListener` — add a Symfony subscriber
  on the kernel `TerminateEvent` inside `ApiApplication` that records any
  non-2xx/3xx API response (resource, method, `request_url`, status,
  content-length). `HttpRestRequest` exposes `getResource()`, `getClientId()`,
  `isLocalApi()`, `getSession()` for context.
- **PHP fatals / uncaught exceptions**: a `register_shutdown_function` +
  exception handler captures fatal errors that never reach the client, and
  correlates them to the session buffer.
- **Request body handling** (important nuance): PHP only populates `$_POST` for
  form-encoded bodies, and `php://input` is single-read. For **large or
  non-text bodies** the design does exactly what the requirement asks — record
  **content-length + MIME type only**, never the body. For **multipart uploads**,
  record field names and file metadata (name, size, type) but **never file
  contents**.

### 3.3 Optional audit-sink integration

For installs that want the bug tracker to also receive the normal audit stream,
the module can register an `Audit\SinkInterface` via `MultiSink`. This is
optional and off by default; the primary capture path is the breadcrumb buffer.

### 3.4 Extended mode: SQL / audit trail

When a profile enables **extended mode**, a report additionally **links** (by
reference, not copy — Section 7) the user's audit-log activity since their
previous report: query the `log` table (joined to `api_log` on
`api_log.log_id = log.id`) for rows matching the user + session within the
window `[last_report_time, now]`.

**Feasibility caveat worth stating plainly:** the "every SQL query" trail
depends on `audit_events_query` (the global "log every SQL statement" switch)
being enabled. That switch is **globally expensive** — it writes a `log` row
per statement and the `comments` column holds the (base64, PHI-bearing) SQL
including bind values. Enabling it site-wide is not advisable. This is exactly
why extended mode should be bound to the **per-user targeting** in Section 5:
turn SQL auditing on only for the specific user(s) you are actively debugging,
time-boxed, and treat the captured statements as PHI on export.

### 3.5 Client capture & recovery sequence

The following ties together the live in-memory buffer (Section 3.1), the
periodic safe-mode sync, the bug-trigger send path, and the reload/crash
recovery (Section 9, item 6). The invariant to read off it: **raw detail only
ever moves from memory straight to the server; anything that touches
`localStorage` is the safe-mode representation.**

```mermaid
sequenceDiagram
    autonumber
    actor U as User (browser)
    participant T as Tracker (top frame,<br/>in-memory RAW buffer)
    participant L as localStorage<br/>(safe-mode shadow)
    participant S as OpenEMR server<br/>(CSRF AJAX endpoint)

    Note over T: Page load / login — tracker init
    T->>L: read persisted safe-mode shadow
    alt recovered trail present
        T->>S: transmit recovered safe-mode trail
        alt delivered
            S-->>T: 200 OK
            T->>L: clear shadow
        else delivery fails
            T-->>U: notify + offer safe-mode download
        end
    end

    loop normal activity
        U->>T: navigation / click / console error / AJAX non-2xx
        T->>T: append RAW breadcrumb to in-memory buffer
    end

    loop every 30-60s (preventative safety net)
        T->>T: reduce buffer to safe-mode representation
        T->>L: write safe-mode shadow
    end

    alt bug trigger (manual report OR auto error)
        T->>T: debounce by fingerprint
        T->>S: POST full in-memory RAW detail (CSRF)
        alt accepted
            S-->>T: 200 OK (report stored + grouped)
            opt delta session mode
                T->>T: clear in-memory buffer
            end
        else send fails
            T->>S: retry once
            alt still failing
                T-->>U: notify + offer safe-mode download to email admin
            end
        end
    end

    Note over U,T: hard reload / tab close / white-screen
    alt JS still alive (pagehide / visibilitychange:hidden)
        T->>L: fast SYNCHRONOUS flush of delta since last sync
    else true crash / white-screen (JS engine dead)
        Note over T,L: no exit handler runs —<br/>last periodic sync is the recovery point
    end
```

### 3.6 Linking client and server captures (correlation)

A client-side failure (a failed save the network observer caught, a JS error)
and the server's own record of the same request are most useful stitched
together. The join key is the **session correlation id** — OpenEMR's
`session_tracker.uuid` (`SessionTracker`; Sections 7 and 12), already the key the
breadcrumb buffer is organised under. The client tracker is handed the session
UUID at injection time (via the `ScriptFilterEvent` data pass or a page meta tag)
and tags every breadcrumb and report with it; the server already logs each
request against the session. Reports are correlated at assembly/triage time by
**(session UUID + timestamp window)**: a client report for session *U* around
time *T* is matched to the server-side non-2xx captures for *U* in [*T*−Δ, *T*].

**Why not a per-request trace id?** Exact per-request linkage would need a
request/trace id propagated on every call and echoed by the server. In OpenEMR
this is not attainable cleanly: responses and headers are emitted from a great
many places across legacy and modern code, so there is **no single choke point**
to inject or echo such a header without risking *"headers already sent"*
failures in the application — an unacceptable regression risk for a diagnostic
tool. We therefore deliberately accept **session- and time-scoped correlation**
rather than exact per-request matching. It is sufficient for triage ("what was
this user doing, and what failed server-side around then?"), carries no
data-path risk, and leaves the server's response layer entirely unmodified.
Correlation is ordered by **server receipt time**, not the client clock; both are
recorded and skew is flagged (Hazard H-10).

---

## 4. Debouncing and fingerprinting

Two jobs: suppress duplicate noise, and group related reports.

**Fingerprint** = a stable hash of signal that does *not* include free-text
message content (so grouping is robust and the fingerprint itself carries no
PHI):

```
fingerprint = hash(
    normalized_url            # path identifiers stripped (Section 6.2)
  + error_type / http_status  # e.g. "TypeError" or "http:500"
  + top N stack frames        # file + line + function, NOT the message
)
```

**Client debounce**: the tracker holds a `{fingerprint → lastSentAt}` map.
Within the configured interval (default **10–15s**, per-profile configurable) a
repeat of the same fingerprint is suppressed and a local `suppressed_count` is
incremented; the next send past the window reports the accumulated count.

**Server-side de-dup / grouping**: each report rolls up into an **issue** row
keyed by fingerprint, with `first_seen`, `last_seen`, and `occurrence_count`
(the Sentry/GlitchTip model). This turns "a thousand identical 500s" into one
issue with a count, which is the shape triage actually wants.

**Runaway protection** (separate from debounce): a server-side circuit breaker
caps auto-reports per session per interval, so a pathological error loop can
never DoS the database.

---

## 5. Configuration, targeting, and modes

### 5.1 Config storage

- **Global defaults** → admin globals via `GlobalsInitializedEvent` +
  `GlobalsService::createSection()/appendToSection()` with `GlobalSetting`
  objects (the `oe-module-healthlink` `addGlobalSettings()` pattern). Keys
  prefixed `bugtracker_` (e.g. `bugtracker_debounce_ms`,
  `bugtracker_default_profile`, and `bugtracker_store_max_bytes` — a configurable
  hard cap on the report store's size, above which the module **refuses to write
  further reports** so the store can never threaten disk/EHR availability; this
  is fail-safe toward the EHR — it drops new diagnostics rather than risk the
  clinical system. **Left blank, the cap is unlimited** — writes are not capped
  and availability is governed entirely by operational controls
  (disk monitoring / expansion), which is OPIT's configuration. Because blank
  disables the module's own fail-safe, the shipped **default should be a
  conservative non-blank value** so a site *without* disk monitoring is protected
  out of the box, with blank as a deliberate opt-out. See Hazard H-04). Read at
  runtime via `OEGlobalsBag`.
- **Per-user opt-in** → a `GlobalSetting` created with `isUserSetting=true` is
  overridable per user in the `user_settings` table via `UserSettingsService`.
- **Per-role** → a small module table mapping an ACL ARO group (role) to a
  tracking **profile**.

### 5.2 Targeting: who is tracked

The requirement is "track a specific set of users or a specific role, versus
every user, with different verbosity per group." Model this as **profiles**
resolved with precedence **user > role > global**:

A **profile** is a named bundle of switches:

```
profile {
    capture_page_breadcrumbs : bool
    capture_payload_meta     : bool     # key/type/length, always-safe
    capture_payload_raw      : bool     # raw values, PHI — extended only
    capture_sql_trail        : bool     # extended mode (Section 3.4)
    auto_report_js_error     : bool
    auto_report_http_error   : bool
    debounce_ms              : int      # default 10000–15000
    session_mode             : delta | full   # Section 5.3
    local_crash_buffer_size  : int      # offline fallback debug store, safe-mode
                                        # entries only (Section 9, item 6); 0 = off
}
```

Example deployment:

- **"Debugging cohort"** (the 2–3 users hitting a post-upgrade bug) → a verbose
  profile: raw payloads, SQL trail, auto-report on every JS/HTTP error, full
  session mode.
- **"Everyone else"** → a minimal profile: metadata only, no SQL trail,
  auto-report only on critical errors, plus the manual "Report a bug" widget.

"Track EVERY user" is just assigning the global profile to all. Because
assignment is by ACL ARO group, "track all Physicians" or "track one username"
are the same mechanism at different scopes.

### 5.3 Session modes: delta vs. full

- **Delta** — clear the breadcrumb buffer after each report, so each report
  carries only activity since the last one. Smaller reports, less PHI, best for
  chatty sessions.
- **Full** — retain the buffer from login until logout, so each report carries
  the whole session. Richer repro context, bounded by a **max ring-buffer
  size** so a long session can't grow the PHP session unbounded.

### 5.4 Kill switch & consent

- A single global **enable/disable** (plus the module's own enable state in
  Manage Modules) must hard-off all capture — a circuit breaker for when the
  tracker itself misbehaves.
- Tracking real users' inputs has a **consent/notice** dimension. Capturing
  "EVERY user" especially should be accompanied by an admin-visible notice and,
  where policy requires, an end-user banner. Flagged here as a compliance
  decision, not an engineering one.

---

## 6. Privacy: PHI handling and the two export modes

This is the heart of the design. Everything the tool captures — query vars,
POST fields, URLs, JS error messages, SQL bind values — can contain PHI in a
clinical system. The store is therefore treated as a PHI store (Section 7), and
**export is where sanitization is enforced**.

### 6.1 Metadata-only representation (the `key=<type:length>` scheme)

The sanitized export never emits a raw value. Each query/POST key is reduced to
its **type and character length**:

```
pid=15                 →  pid=<numeric:2>
lname=Smith            →  lname=<alpha:5>
dob=1980-03-02         →  dob=<date:10>
note=<very long text>  →  note=<text:4211>
items[]=a&items[]=b    →  items[]=<array:2>
upload (file)          →  upload=<file:image/png:20480>
```

Rule: `key=<valueType:length>`, where `valueType ∈ {numeric, alpha, alnum,
email, date, bool, json, binary, array, file}` inferred by cheap pattern
checks, and `length` is the character count (or byte size / element count for
files/arrays). Nested JSON recurses to leaf keys with types. This is the
default representation even in the raw store unless a profile explicitly
enables `capture_payload_raw`.

### 6.2 URL path normalization

Numeric and opaque identifiers embedded in the **path** are stripped so URLs
group cleanly and leak nothing:

```
/apis/default/api/patient/15/encounter/88   →  /apis/default/api/patient/{id}/encounter/{id}
/interface/.../view.php?pid=15              →  /interface/.../view.php?pid=<numeric:2>
```

`TelemetryService::normalizeUrl()` already does path normalization for the
telemetry feature and is the natural thing to **extend** rather than
reimplement. Normalization covers all-numeric segments, UUIDs, and
hash-like tokens.

### 6.3 JavaScript error messages

Per the requirement: on **sanitized** export, **drop the error `message`**
(it frequently interpolates record data — `"Cannot read property 'name' of
patient 12345"`) but **keep the structured stack trace** (error class, and each
frame's file, line, column, function). Script URLs inside frames are
normalized the same way as Section 6.2 so query strings in asset URLs don't
leak.

### 6.4 The two export modes

| | **Sanitized export** | **Direct export** |
|---|---|---|
| Payload values | `key=<type:length>` only | raw values |
| URL identifiers | stripped → `{id}` | preserved |
| JS error message | removed | preserved |
| Stack traces | kept | kept |
| Credentials/tokens | removed | **still removed** (see below) |
| Intended consumer | safe to attach to a public issue / share with core maintainers | local, trusted debugging; import into an external tracker |
| Access | super-user | super-user **+ logged as a disclosure** |

Two rules apply to **both** modes:

1. **Credentials and secrets are never exported**, even in direct mode. Reuse
   and extend the `ApiLogRedactor` denylist (password, token, `csrf`,
   `authorization`, `client_secret`, cookie, …). A direct export is for PHI
   debugging, not for leaking auth material.
2. **Content-length and MIME type are always safe** and always included.

**Safe-mode is risk-reduced, not anonymized.** The sanitized representation
removes raw values, but `key=<type:length>` metadata combined with a timestamp,
user role, normalized URL, and site can still **re-identify** a patient or
encounter in a small cohort or for a rare presentation. Treat safe-mode exports
as **still-sensitive** — appropriate to share with core maintainers or a trusted
triager, but **not** as public, de-identified data, and not exempt from the
confidentiality controls in Section 7 (Hazard H-08).

### 6.5 Export formats

- **Native JSON** — the canonical, fully-documented schema (one report =
  metadata + breadcrumbs + stack + payload representation + optional SQL
  trail). This is the "import into another bug tracker" vehicle.
- **Sentry-compatible event JSON** — recommended as the pragmatic adapter,
  because a self-hosted Sentry/GlitchTip instance is the most common "another
  bug tracker for local debugging/investigation," and its event envelope maps
  cleanly onto fingerprint + stack + breadcrumbs + tags.
- **GitHub issue markdown** and **CSV of reports** — convenience adapters for
  triage.

The native schema is the contract; adapters are thin transforms over it.

### 6.6 No PHI in client-side storage (hard rule)

PHI must **never** be written to `localStorage`, `sessionStorage`, IndexedDB, or
any other persistent browser store. A shared or unattended clinical workstation
would turn any such copy into a confidentiality breach that outlives the
session. Two rules follow and are enforced throughout the client design:

1. The **live (raw) breadcrumb buffer stays in memory** on the top frame window
   (Section 2) — it is transmitted on a trigger and never persisted to disk. A
   **safe-mode shadow** of it *is* persisted for crash/reload recovery (Section
   9, item 6), but only ever in the sanitized representation — see rule 2.
2. **Anything persisted client-side is the sanitized (safe-mode) representation
   only** — `key=<type:length>`, normalized URLs, and message-stripped stack
   traces. This governs both the offline/retry copy and the optional local
   crash-report store (Section 9, item 6). The browser therefore never holds a
   raw value, even transiently on disk, and the raw/direct export is produced
   only server-side.

---

## 7. Data model (proposed)

New tables, prefixed `mod_bugtracker_`, created via the module's `table.sql`
using OpenEMR's SQL-upgrade migration directives (`#IfNotTable … #EndIf`), the
same mechanism `oe-module-healthlink` uses. **Avoid trailing inline `--`
comments inside the DDL** — OpenEMR's installer only tolerates full-line
comments.

- **`mod_bugtracker_issue`** — the dedup group.
  `id`, `fingerprint` (unique), `title`, `first_seen`, `last_seen`,
  `occurrence_count`, `status` (new/triaged/resolved/ignored), `assignee`,
  `site_id`.
- **`mod_bugtracker_report`** — one filed report (manual or automatic).
  `id`, `uuid`, `issue_id` (fk), `site_id`, `created`, `report_type`
  (`manual` / `js_error` / `http_error` / `php_fatal`), `user_id`, `username`,
  `auth_group` (role), `session_uuid` (**stored correlation value**, not an
  enforced FK — see note), `page_url`,
  `normalized_url`, `http_status`, `request_method`, `content_length`,
  `mime_type`, `oe_version`, `patch_level`, `user_agent`, `user_description`
  (for manual reports), `capture_mode` (`delta`/`full`),
  `delta_since_report_id`, `payload_meta` (JSON: the `key=<type:len>`
  representation), `payload_raw_encrypted` (nullable; encrypted; extended only),
  `stack_trace` (longtext), `error_message_encrypted` (nullable; encrypted; kept
  out of sanitized export), `status`, `severity`. Note: `session_uuid` is stored
  **as a value** for correlation (Section 3.6), **not a hard dependency** —
  `session_tracker` auto-prunes after 7 days, but the report keeps the UUID
  regardless, so correlation and the report stay valid after the session row is
  gone.
- **`mod_bugtracker_breadcrumb`** — optional normalized breadcrumb rows (or
  store inline as JSON on the report).
  `id`, `report_id` (fk), `seq`, `occurred_at`, `kind` (`page`/`api`/
  `js_error`/`console`/`click`), `summary`, `detail_meta` (JSON),
  `interval_ms` (gap to previous — the "interval between actions").
- **`mod_bugtracker_sql_trail`** — extended-mode SQL/audit trail, a **thin link
  table only**: `id`, `report_id` (fk), `log_id` (**nullable soft reference** to
  `log.id`), `seq`. Per review, it **does not duplicate the SQL text** —
  `occurred_at`, `category`, and the statement itself are read from the joined
  `log` row on demand (the statement already lives in `log.comments`). Pointing
  rather than copying gives one source of truth, no second PHI copy to secure,
  and **preserves the `log_comment_encrypt` tamper-evidence chain** (good for
  investigative integrity, H-10).

  **Graceful degradation.** `log_id` is a nullable soft reference (no enforcing
  FK cascade), resolved by **LEFT JOIN** at read time, so the trail degrades
  gracefully no matter how `log` was trimmed (DELETE, batch, or TRUNCATE): when
  the referenced `log` rows have been purged — or `log_id` is null — the report
  simply shows *"expanded SQL detail unavailable"*, while the report itself
  (summary, breadcrumbs, stack, response body, payload metadata) stays fully
  usable. A missing trail is never an error.

  **Operational expectation.** Because the expanded detail lives only in `log`,
  **bug reports should be triaged and resolved or archived within the `log`
  retention window** (shorter when `audit_events_query` is enabled, since `log`
  then rotates faster); the issue-status workflow (`mod_bugtracker_issue`)
  supports this. While the `log` rows still exist, the **export materializes the
  SQL from `log`** so an export stays self-contained even after `log` is later
  trimmed, applying the same `key=<type:length>` / sanitization rules for the
  PHI-safe export (Section 6). (If zero extra storage is preferred, the link
  table can be dropped entirely and the trail computed on demand from the
  report's `[last_report_time, now]` window against `log` by user + session.)
- **`mod_bugtracker_config_profile`** — named verbosity profiles (Section 5.2).
- **`mod_bugtracker_role_profile`** — ARO group → profile assignment.
- **`mod_bugtracker_export_log`** — audit of exports: `who`, `when`, `mode`
  (sanitized/direct), `report_count`, `fingerprint_scope`. A **direct** export
  of PHI should additionally be written through
  `EventAuditLogger::recordDisclosure()` — exporting PHI is a disclosure and
  HIPAA expects it tracked.

Encrypted columns use `CryptoGen` (the same approach as `log_comment_encrypt`).

---

## 8. Access control

Gate all admin surfaces — the report list, report detail, config, and both
exports — behind the site super-user:

```php
AclMain::aclCheckCore('admin', 'super');   // super-user short-circuits to allow
```

Menu items (registered via `MenuEvent::MENU_UPDATE`) carry
`acl_req => ['admin','super']`. If, later, non-super staff should be able to
*file* or *triage* bugs without seeing raw payloads, register a dedicated
`bugtracker` ACO section (`view` / `triage` / `export`) via a permissions
installer (the `oe-module-healthlink` `HealthLinkPermissionsInstaller` /
`GaclPermissionsGatewayInterface` pattern) and gate each surface at the right
granularity — super-users still pass automatically. For the initial release,
super-user-only, as requested.

**Hostile input / output escaping (Hazard H-07).** Everything the review UI
displays — stack traces, breadcrumbs, URLs, and user descriptions — is
client-submitted and therefore untrusted. All such values are **contextually
output-escaped when rendered**, following standard OpenEMR practice: the
`text()` / `attr()` / `js_escape()` escaping helpers for the correct context
(HTML body, attribute, inline JS, URL) and Twig autoescaping in templates.
Escaping is applied on **output**, per context — not as input sanitization —
so a crafted stack trace or description cannot execute in the super-user's
session.

---

## 9. Additional capabilities worth including

Beyond the stated requirements, these materially improve "track down a
post-upgrade bug" and are cheap given the architecture above:

1. **Build/version & environment fingerprint** — OpenEMR version + patch level,
   active theme, locale, browser/user-agent, viewport size, and the versions of
   installed modules. This is the *first* thing you want when a bug appears only
   after an upgrade; capture it on every report.
2. **Issue grouping with occurrence counts** (Section 4) — already folded in;
   calling it out because it's the biggest triage multiplier.
3. **AJAX/fetch failure breadcrumbs** — non-2xx responses to background calls
   are invisible to users but are often the real fault; the fetch/XHR wrapper
   gets these for free.
4. **Recent PHP error-log correlation** — attach the tail of the PHP error log
   entries for the triggering request (via a scoped Monolog handler), so
   server-side fatals land in the report without a separate hunt.
5. **Reproduction context** — the active tab/frame and route at trigger time,
   so a triager can navigate straight to the screen.
6. **Crash/reload survival, offline fallback & downloadable reports** — three
   related needs share one mechanism: a **persisted safe-mode shadow of the
   breadcrumb buffer**. The live buffer is in memory (Section 2), so a hard
   reload, a white-screen the tracker failed to catch, or a tab close would
   otherwise lose the trail. To survive that *without ever persisting PHI*:
   - **Periodic sync (preventative — the real safety net).** Every 30–60s the
     tracker reduces the in-memory buffer to its **safe-mode representation**
     (`key=<type:length>`, normalized URLs, message-stripped stacks — Section 6)
     and writes it to `localStorage`. This is what survives a genuine
     crash/white-screen, because in that case the JS engine is dead and **no
     unload handler is guaranteed to run** — so the interval sync, not the exit
     handler, is the mechanism we actually rely on.
   - **Fast flush on exit.** On `pagehide` / `visibilitychange:hidden` (more
     reliable than `beforeunload`, and bfcache/mobile-safe) the tracker flushes
     **only the delta since the last periodic sync** — a small, synchronous
     `localStorage` write — so a reload captures the latest activity without the
     handler doing enough work to make the browser appear to hang. Keeping the
     safe-mode form continuously pre-serialized is what makes both the periodic
     and the exit write cheap.
   - **Recovery on next load.** On init the tracker rehydrates any persisted
     safe-mode buffer, attempts to transmit it to the server (so a
     reload-after-crash auto-delivers the recovered trail), and clears the copy
     once delivered.
   - **Offline fallback.** If transmission still fails after one retry, the
     tracker **notifies the user** and **offers the safe-mode report as a
     download** to email to a system administrator — safe-mode specifically
     because it leaves the OpenEMR trust boundary via the user's mailbox.
   - **Debug crash-report store.** Where enabled for the user/role profile
     (Section 5, `local_crash_buffer_size`), the last *X* safe-mode reports are
     retained behind a **debug/diagnostics setting** for the user to download
     later.

   Constraints that keep this safe and fast: the persisted store is **safe-mode
   only** (Section 6.6) and **capped** (ring buffer, oldest evicted, with a byte
   ceiling to stay under storage quota); the exit flush is delta-only and
   synchronous. Recovered breadcrumbs are therefore **lower-fidelity by
   design** — metadata, not raw values — which is the accepted trade for never
   holding PHI on the client. The raw/direct export still never touches browser
   storage or email (server-side, super-user, logged as a disclosure — Sections
   6.4 and 7).
7. **Retention & auto-purge** — a scheduled purge (configurable window) so the
   PHI store honors minimum-necessary and doesn't grow forever; model it on the
   `session_tracker` 7-day auto-prune. Paired with a **configurable maximum
   store size** (`bugtracker_store_max_bytes`, Section 5) that **refuses further
   writes once reached** — a fail-safe stop that protects EHR availability by
   dropping new diagnostics rather than risking the clinical system (Hazard
   H-04). For OPIT-hosted sites this sits behind existing active disk monitoring
   and operational controls. **Left blank, the cap is unlimited** and
   availability is deferred entirely to operational controls — the intended OPIT
   setting; the shipped default should nonetheless be a conservative non-blank
   value so unmonitored sites are protected by default. (Notifying an
   administrator at/near the threshold is a possible future enhancement, not
   required for safety.) Extended-mode SQL trails depend on the `log` table, so
   reports should be triaged and **resolved or archived within the `log`
   retention window** (Section 7); past that, expanded SQL detail degrades
   gracefully to "unavailable" and the report remains otherwise intact.
8. **Trend view** — reuse the telemetry/analytics surface to chart issues over
   time and spike-after-release, which is the explicit motivating use case.
9. **Explicit non-goal: screenshots / full DOM snapshots.** Tempting, but a DOM
   snapshot of a clinical screen is maximal PHI. If ever added, it must be
   opt-in per profile, sanitized, and off by default. Recommend **excluding**
   from the initial design.
10. **Build-vs-master comparison** — because the dev workflow can run two
    worktree stacks side by side, a captured report's normalized URL + stack
    fingerprint can be replayed against a clean master stack to answer
    "regression in this release or pre-existing?" quickly.
11. **Non-blocking, deferred user notifications.** Any user-facing notification
    (e.g. the offline-fallback "couldn't send — download this" prompt) must be
    **non-modal, non-blocking, and dismissible**, must **never steal focus or
    interrupt an in-progress clinical form**, and should be **deferred until the
    user is idle or the current task completes** — never surfaced
    mid-data-entry (e.g. during prescribing or ordering). A diagnostic prompt
    must not itself cause task abandonment or lost clinical data (Hazard H-09).

---

## 10. Risks and mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| PHI accumulates in a new store | High | Super-user ACL; encrypt payloads at rest (`CryptoGen`); metadata-only by default; retention/auto-purge; export disclosure logging; sanitized export as the default share path |
| Observer affects a clinical response (H-01) | High | Passive, out-of-band observer: reads only response metadata, never the body, returns the original response untouched, synchronous in-memory enqueue, fail-open; four test-verified controls (§3.1, hazard log H-01) |
| Clinical safety incident diverted from incident reporting (H-05) | High | "Report a bug" widget triage prompt routes patient-harm concerns to the clinical incident process; "technical faults only / not a safety-monitoring system" statement (§1, §3.1) |
| Stored XSS on the super-admin review UI (H-07) | High | Contextual OpenEMR output-escaping (`text()`/`attr()`/`js_escape()` + Twig autoescape) of all captured client input on display (§8) |
| Runaway auto-reporting (error loop) | High | Fingerprint debounce + server-side per-session circuit breaker + global kill switch; tracker never reports its own failures |
| Capturing POST bodies app-wide | High | Buffer-then-flush; metadata-only unless a profile opts into raw; never capture file contents or bodies over threshold (content-length + MIME only) |
| PHI persisted in the browser | High | Live buffer stays in memory on the top frame; only the sanitized safe-mode representation is ever written to browser storage, downloaded, or emailed (Sections 6.6, 9.6); raw/direct export is server-side + super-user only |
| Exit-flush hangs or misses | Low–Medium | The periodic 30–60s safe-mode sync is the real safety net (survives true crashes where no handler runs); the exit flush is delta-only, synchronous `localStorage`, on `pagehide`/`visibilitychange` so it can't stall the unload |
| "Log every SQL" cost | Medium | Bind extended/SQL-trail mode to targeted users only, time-boxed — never site-wide |
| Session/buffer growth | Medium | Bounded ring buffer; delta mode; max report size |
| Frameset/tab UI complexity | Medium | Anchor buffer to top window via `sessionStorage`; inject into top frame + children |
| Client clock skew | Low | Reconcile client timestamps against server receipt time; prefer server time for ordering |
| Credential leakage in direct export | High | Secret denylist enforced in *both* export modes (extend `ApiLogRedactor`) |
| Consent/notice for tracking real users | Medium | Admin notice; optional end-user banner; policy decision documented, not silently defaulted |

---

## 11. Proposed phasing

- **Phase 0 — scaffold.** Module skeleton (`oe-module-bugtracker`) on the
  `oe-module-ihi` template: `moduleConfig.php`, `Bootstrap`, `table.sql`,
  `ModuleManagerListener`, globals section, super-user ACL, config profiles.
- **Phase 1 — MVP.** Manual "Report a bug" widget; auto-capture of JS errors
  and HTTP non-2xx/3xx with debounce + fingerprint grouping; server page-request
  breadcrumbs (buffer + flush-on-trigger); identity/version/UA capture;
  super-user admin list/detail; sanitized + direct export (native JSON);
  encryption at rest. **This delivers the stated core goal.**
- **Phase 2 — depth.** UX element click breadcrumbs; extended SQL/audit trail;
  per-user/per-role config profiles; delta vs. full session modes; AJAX/fetch
  failure breadcrumbs; retention/auto-purge; Sentry/GitHub export adapters.
- **Phase 3 — insight.** Trend dashboards (leverage analytics), release-spike
  alerting, optional forward-to-external tracker.

---

## 12. How this maps onto existing OpenEMR components

Quick reference for the eventual module implementation:

- **Client injection:** `src/Events/Core/ScriptFilterEvent.php`
  (`html.head.script.filter`), dispatched by `src/Core/Header.php`
  `setupHeader()`; CSS via `StyleFilterEvent`. Inject into
  `interface/main/tabs/main.php` (top frame) and child pages.
- **Report endpoint:** model on `library/ajax/track_events.php` (CSRF via
  `OpenEMR\Common\Csrf\CsrfUtils`), JSON POST.
- **API error capture:** new subscriber on kernel `TerminateEvent` in
  `src/RestControllers/ApiApplication.php`, mirroring
  `src/RestControllers/Subscriber/ApiResponseLoggerListener.php`.
- **Audit integration (optional):** implement `Audit\SinkInterface`, register
  via `MultiSink`; or call `EventAuditLogger::getInstance()->newEvent(...)`.
- **Session correlation:** `src/Common/Session/SessionTracker.php` /
  `session_tracker.uuid`.
- **URL normalization:** extend `src/Telemetry/TelemetryService.php`
  `normalizeUrl()`.
- **Redaction:** extend `src/Common/Logging/Audit/ApiLogRedactor.php`.
- **Config:** `GlobalsInitializedEvent` + `GlobalsService` + `GlobalSetting`
  (`isUserSetting=true` for per-user); `UserSettingsService` / `user_settings`;
  gacl ACO/ARO for per-role.
- **Super-user gate:** `AclMain::aclCheckCore('admin','super')`.
- **Encryption:** `CryptoGen` (cf. `log_comment_encrypt`).
- **Disclosure logging on direct export:**
  `EventAuditLogger::getInstance()->recordDisclosure(...)`.
- **Module template:** `interface/modules/custom_modules/oe-module-ihi/`
  (structure, `ScriptFilterEvent` injection, super-user gating) and
  `oe-module-healthlink/` (globals, ACL installer, lifecycle listener).

---

*Design commissioned and funded by Open Plan IT; prepared as the precursor to
the `oe-module-bugtracker` custom module.*
