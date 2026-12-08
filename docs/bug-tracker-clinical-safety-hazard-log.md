# Bug Tracker — Clinical Safety Hazard Log (Adversarial Review)

**Status:** Draft hazard assessment for review
**Reviewer role:** Technical Clinical Safety Officer (adversarial stance)
**Subject:** The proposed `oe-module-bugtracker` design
([feasibility](./bug-reporting-and-tracking-feasibility.md) +
[OSS tooling](./bug-tracker-oss-tooling-analysis.md))
**Framework:** Modelled on DCB0129 (*Clinical Risk Management: its Application
in the Manufacture of Health IT Systems*). This is a manufacturer-side hazard
assessment; a deploying organisation must still run its own DCB0160 assessment.

> **Framing.** The bug tracker is not itself a medical device and makes no
> clinical decisions. But it is **app-wide instrumentation injected into a live
> EHR** — it wraps global error handling, intercepts network calls, runs on
> every page, writes to shared storage, and concentrates PHI. That means it can
> degrade or corrupt the clinical system it observes. The governing adversarial
> question throughout: *"A tool built to find bugs — how could it cause one, or
> hide one, in a way that reaches a patient?"*

---

## 1. Risk rating method

**Severity** (clinical harm): 1 Minor · 2 Significant · 3 Considerable · 4 Major
· 5 Catastrophic.
**Likelihood**: 1 Very low · 2 Low · 3 Medium · 4 High · 5 Very high.
**Risk** = combined into a 1–5 acceptability band: **1–2 Acceptable · 3
Undesirable (control required) · 4–5 Unacceptable (must be eliminated/reduced
before release).**

Initial risk assumes the design *as written* with no additional controls;
residual risk assumes the controls in Section 4 are implemented.

---

## 2. Hazard log

| ID | Hazard | Cause | Clinical / operational effect | Sev | Lik | Initial | Residual |
|----|--------|-------|-------------------------------|:---:|:---:|:-------:|:--------:|
| **H-01** | Intercepted AJAX response is corrupted, dropped, delayed, or reordered | `fetch`/`XHR` monkey-patch mis-handles the response stream (e.g. consumes a single-read body via naive clone), throws, or changes timing | A clinical read (lab result, allergy, med list) renders wrong/empty, or a **save silently fails** while appearing to succeed → decisions on missing/incorrect data; lost documentation | 5 | 3 | **5 Unacceptable** | 2 |
| **H-02** | Global error handler swallows or alters errors the app relies on | `window.onerror`/`unhandledrejection` returns truthy, re-throws, or mutates error state; interferes with another module's handlers | App enters an inconsistent state without surfacing failure; downstream JS logic misfires in a clinical workflow | 4 | 3 | **4 Unacceptable** | 2 |
| **H-03** | EHR becomes slow/janky or hangs | Per-page tracker overhead; synchronous work on the hot path; a stalled exit flush on `pagehide`; GC pressure from a large in-memory buffer | Clinician delay in time-critical tasks (ordering, med admin, emergency); workarounds; task abandonment | 4 | 3 | **4 Unacceptable** | 2 |
| **H-04** | Storage exhaustion → EHR outage or feature breakage | Runaway auto-reports fill the DB/disk; SQL-trail bloats the `log` table; periodic sync fills client `localStorage` quota | **Total or partial loss of access to records** (server side); other app features that depend on `localStorage` break (client side) | 5 | 2 | **4 Unacceptable** | 2 |
| **H-05** | A genuine *clinical* safety incident is funnelled into a dev bug tracker and never reaches clinical incident reporting | The "Report a bug" widget becomes the path of least resistance; clinicians assume "reported = handled" | A patient-safety event is not triaged by clinical governance; no duty-of-candour / incident process triggered | 4 | 3 | **4 Unacceptable** | 2 |
| **H-06** | A recurring, safety-relevant error is masked | Debounce suppresses "duplicates"; fingerprint collision groups unrelated faults; auto-report success hides frequency from the user | A real, repeating clinical bug is invisible or looks like one benign issue → not prioritised | 3 | 3 | **3 Undesirable** | 2 |
| **H-07** | Stored XSS / injection against the super-admin review UI | Client-submitted stack traces, breadcrumbs, URLs, or user descriptions rendered unescaped in the admin UI | Code executes in the **highest-privileged** session → full EHR compromise → mass confidentiality/integrity harm | 5 | 2 | **4 Unacceptable** | 1 |
| **H-08** | PHI breach via the report store, export, client shadow, or email | Super-user UI/export is the honeypot; "safe-mode" still re-identifiable in small cohorts; emailed download leaves via unencrypted mail; "track EVERY user" + SQL trail concentrate PHI | Patient confidentiality harm; regulatory/duty-of-candour consequences; loss of trust | 4 | 3 | **4 Unacceptable** | 2 |
| **H-09** | Disruptive error notification mid-critical-task | Offline-fallback "an error occurred, download this file" prompt interrupts a prescribing/ordering flow | Clinician distraction, task abandonment, **loss of unsaved clinical data**, or a reflexively-wrong action | 3 | 3 | **3 Undesirable** | 2 |
| **H-10** | Investigation misled by incomplete/incorrect captured data | Client clock skew; safe-mode recovery is lower-fidelity; delta mode drops prior context; message-stripping removes the discriminating detail | A patient-safety investigation reaches a **wrong conclusion** about what happened, or exonerates a real defect | 4 | 2 | **3 Undesirable** | 2 |
| **H-11** | Server-side capture breaks request handling | Breadcrumb collector / shutdown handler reads `php://input` before the app, or errors inside `TerminateEvent`/shutdown, or a sink slows every audited write | POST save fails or is truncated; a request 500s that would have succeeded | 4 | 2 | **3 Undesirable** | 1 |
| **H-12** | False assurance of safety coverage | Tool catches technical faults (exceptions, non-2xx) but **not clinical-logic faults** (wrong dose calculated, no exception thrown) | Complacency: absence of bug reports read as "system is clinically safe" | 3 | 3 | **3 Undesirable** | 2 |
| **H-13** | Cross-tenant PHI bleed (multisite) | `site_id` scoping omitted on a query, buffer, or export | One site's clinicians/patients exposed in another's reports | 4 | 2 | **3 Undesirable** | 1 |
| **H-14** | Debug/diagnostics data persists on a shared workstation | Local crash-report store / `localStorage` shadow readable by the next user of a shared clinical PC | Confidentiality exposure of quasi-identifiers between staff/shifts | 2 | 3 | **2 Acceptable** | 1 |

---

## 3. The hazards that must block build until designed out

Four hazards sit at **Unacceptable (4–5)** on initial rating and are, in my
view as reviewer, the ones to escalate. They share a theme: *the instrumentation
endangering the clinical system itself.* Following review (see the per-hazard
dispositions below), **H-01, H-04 and H-07 are accepted subject to the Section 4
controls** (out-of-band observer / configurable fail-safe store cap / standard
OpenEMR output escaping); **H-02/H-03 (global handler & performance)** remain the
hazards to verify before release, dischargeable once the fail-open and
performance controls in Section 4 are implemented and tested under load. In every
case the controls become **safety requirements with test or operational
evidence**, not optional hardening. H-05 is a separate, non-technical governance
condition (below).

- **H-01 (network interception) — reviewed and ACCEPTED with mandatory
  controls (no longer a build-blocker).** The initial recommendation was to
  drop client network wrapping. On review, the greater clinical hazard is the
  opposite: a **clinical save failing silently** client-side with no one aware
  of it. Detecting failed saves — and network/proxy failures the server never
  sees — is therefore a safety *requirement* that justifies the
  instrumentation, **provided the observer can never sit in or alter the
  clinical data path.** The accepted design is a **passive, out-of-band
  observer**: it reads only response metadata (`status`/`ok`/`url`/headers),
  **never** the body (no `.json()`/`.text()`/`.clone()`/body-stream access —
  which removes the single-read-body corruption mechanism *entirely*, rather
  than merely reducing its likelihood), returns the original response/promise
  untouched, and does only a synchronous in-memory enqueue; all
  persistence/transmission happens out of band on the periodic sync. For `XHR`
  it attaches an additive `loadend` listener, not a handler replacement. With
  the four test-verified controls in Section 4, H-01's residual risk is
  **Acceptable (2)**. Residual boundary: this catches HTTP/network save
  failures, **not** "HTTP 200 but the save logically failed" (needs an
  app-level signal). Extended, opt-in **failed-request capture** (on a non-2xx/3xx
  or network failure) keeps the **request payload for all endpoints** — read
  from the *outgoing* send arguments, not the response path, so the client is
  the only record when a request never reaches the server/`api_log` — and the
  **response body** on a non-2xx (safe `xhr.responseText` re-read, or a `fetch`
  `clone()` on failure). These stay within the same controls: the app's response
  is never touched, capture is metadata-only unless `capture_payload_raw` is on,
  and nothing raw is persisted client-side (§6.6).

- **H-04 (storage exhaustion → outage).** Loss of access to records is itself a
  catastrophic clinical event. Auto-reporting + SQL-trail + periodic sync are
  three independent ways to fill a store, so hard caps and a global kill switch
  must be **fail-safe and tested under load**. **Disposition:** for OPIT-hosted
  sites, active disk monitoring and operational controls already keep the
  likelihood low; for all sites, the module adds a **configurable hard size
  threshold on its own report store that refuses to write further reports once
  reached** — fail-safe toward the EHR, dropping diagnostics rather than risking
  the clinical system. A **blank threshold means unlimited writes**, deferring
  availability entirely to operational disk controls (OPIT's configuration);
  because that disables the module's own fail-safe, the shipped **default should
  be a conservative non-blank cap** so a site without such controls is protected
  out of the box, with blank as a deliberate opt-out. With the cap implemented
  and verified, H-04 is no longer a build-blocker. (Optional future enhancement:
  notify an administrator at or near the threshold — not required for safety.)

- **H-07 (stored XSS on the super-admin UI).** The review UI consumes
  attacker-influenceable input (anything a client can POST) and is viewed by
  the one account that can do anything — a classic high-value target.
  **Disposition:** all captured client-submitted fields are treated as
  untrusted and **contextually output-escaped when displayed**, following
  standard OpenEMR practice (the `text()` / `attr()` / `js_escape()` helpers for
  the correct context and Twig autoescaping). Applied consistently across every
  render context (HTML body, attribute, inline JS, URL) — on output, not as
  input sanitisation — H-07's residual risk is **Acceptable (1)** and it is no
  longer a build-blocker.

- **H-02 / H-03 (global handler & performance).** Any code on every page in a
  live EHR must be provably incapable of degrading or destabilising it.

**H-05 (incident-channel diversion)** is Unacceptable for a different,
non-technical reason and deserves equal weight: it is a **clinical governance**
hazard, not a software defect, and no amount of code quality mitigates it.

---

## 4. Required controls (to reach the residual ratings above)

**Isolation & fail-open (H-01, H-02, H-03, H-11)**
- The tracker must **never sit in or alter the clinical data path.** The
  `fetch`/`XHR` network observer is **passive and out-of-band** (H-01): it reads
  only response metadata, never the body; returns the original response/promise
  untouched; does only a synchronous in-memory enqueue, deferring all I/O to the
  out-of-band periodic sync; and for `XHR` attaches an additive `loadend`
  listener rather than replacing the app's handlers. These are **safety
  requirements verified by automated test on every build**:
  (1) the observer never consumes/locks a response body — the app's
  `.json()`/`responseText` still succeeds after observation;
  (2) it never alters status, body, ordering, or timing seen by the caller;
  (3) an induced throw in observer code never propagates to the caller or
  breaks the request;
  (4) install/runtime failure falls back to native `fetch`/`XHR` (fail-open).
  Global error handlers must likewise be **pass-through** — observe and return
  control, never suppress or re-throw.
- **Fail-open everywhere:** if the tracker throws at init or runtime, the EHR
  must continue unaffected; wrap all tracker code in guards; a tracker fault
  must never block page load, navigation, or save.
- Server-side capture must **never consume `php://input`** or alter the
  request/response; run strictly after the app has handled the request and
  swallow its own errors.
- **Performance budget** with a hard ceiling, measured on the hot path; the
  exit flush is delta-only, synchronous, and time-boxed.

**Containment & limits (H-04)**
- Hard, fail-safe caps: per-session/per-interval auto-report ceiling (circuit
  breaker); a **configurable maximum size for the report store that refuses
  further writes once reached** (the deployer sets the threshold; blank =
  unlimited, deferring to operational disk controls; the shipped default should
  be a conservative non-blank cap; fail-safe toward the EHR — diagnostics are
  dropped before the clinical system is put at risk); `localStorage` byte
  ceiling; and SQL-trail time-boxing. A global kill
  switch that **hard-offs all capture**, verified to do so. For OPIT-hosted
  sites these module controls sit behind existing active disk monitoring and
  operational controls; independent disk/row-count alarms remain advisable.
  (Threshold-approaching notification is a possible future enhancement, not a
  safety requirement.)

**Hostile-input handling (H-07, H-13)**
- Treat every client-submitted field as untrusted: **contextual output-escaping
  in the admin UI following standard OpenEMR practice** (`text()` / `attr()` /
  `js_escape()` helpers, Twig autoescaping), CSP, strict schema validation on
  the endpoint, and CSRF on the endpoint. `site_id` scoping asserted on every
  read, write, and export path (ideally a scoped repository, not ad-hoc
  checks).

**Clinical governance (H-05, H-12)** — *these are conditions of use, not code*
- The "Report a bug" widget must carry **explicit text steering genuine
  clinical safety concerns to the organisation's clinical incident reporting
  process**, and must not present itself as an incident channel. Consider a
  triage question ("is this a risk to a patient?") that redirects.
- Documentation must state plainly that this tool detects **technical** faults
  only and is **not** a clinical safety monitoring system — absence of reports
  is not evidence of clinical safety.

**Confidentiality (H-08, H-14)**
- Metadata-by-default; encryption at rest; retention/auto-purge; export as a
  logged disclosure; safe-mode as the only client-persisted / emailed form.
- Add a **re-identification caution**: safe-mode is not anonymisation —
  timestamp + role + normalised URL + small cohort can re-identify. Treat
  safe-mode exports as still-sensitive, not public.
- Clear client-side stores on logout; never persist on shared workstations
  beyond the session.

**Investigative integrity (H-10)**
- Order events by **server receipt time**, not client clock; record both and
  flag skew. State the fidelity limits of safe-mode recovery in the UI so an
  investigator does not over-trust a recovered trail.

**Interruption safety (H-09)**
- Error notifications must be **non-modal, non-blocking, dismissible**, and must
  never steal focus or interrupt an in-progress clinical form. Defer any prompt
  until the user is idle or the task is complete; never during data entry.

**Consent / lawful basis (operational)**
- "Track EVERY user" and raw-payload/SQL-trail profiles process staff activity
  and patient data at scale. Confirm lawful basis, staff notice, and DPIA before
  enabling; default to the minimal profile.

---

## 5. Reviewer verdict

**Conditionally acceptable as a design direction, subject to the Section 4
controls — with four changes I would require before any build starts:**

1. **Permit the client `fetch`/`XHR` observer only as a passive, out-of-band,
   read-only design (H-01), under the four test-verified controls in Section
   4.** Detecting failed clinical saves is itself a safety requirement; the
   controls — chiefly *never touch the response body* — remove the
   data-corruption mechanism rather than merely reducing its likelihood.
2. **Make fail-open, a tested fail-safe kill switch, and a configurable
   fail-safe report-store size cap explicit, non-negotiable requirements**
   (H-02, H-03, H-04).
3. **Contextually output-escape all captured client input in the admin UI
   (standard OpenEMR practice) and validate/CSRF-protect the endpoint** (H-07).
4. **Add the clinical-incident-channel steering and the "technical faults only"
   statement** (H-05, H-12) — a governance control the code cannot provide.

With those, the residual risks fall to Acceptable/low-Undesirable. H-01 is
**accepted conditional on its Section 4 controls being implemented and
test-verified**; absent those controls (an unconstrained wrapper) it reverts to
a direct path to acting on wrong clinical data and I would not sign it off. H-05
remains a hard condition: without the clinical-incident-channel steering I would
**not** sign this off, as it is a direct path to a patient-safety incident going
unreported.

**Residual hazards accepted by design** (to be recorded in the deploying
organisation's safety case): reduced-fidelity post-reload recovery (H-10), and
the tool's blindness to clinical-logic faults (H-12).

---

## 6. Feedback into the design docs

Proposed changes to the feasibility design arising from this review:
- **Section 3.1 / 3.5:** implement client HTTP-error capture as a **passive,
  out-of-band, read-only observer** with the H-01 controls above (not an
  unconstrained wrapper); add "fail-open" as a stated requirement; add a
  correlation subsection (Section 3.6) tying client and server captures by
  session UUID + timestamp (per-request trace id ruled out — no single
  response/header choke point in OpenEMR without "headers already sent" risk).
- **Section 6:** add the re-identification caution to the sanitised-export
  discussion.
- **Section 9:** make error notifications explicitly non-blocking and
  deferred-until-idle; add the clinical-incident-channel steering to the
  "Report a bug" widget.
- **Section 10 risk table:** fold in H-01, H-05, H-07 as first-class risks
  (currently under-weighted relative to their clinical severity).
- **New section:** a short "Clinical safety & intended use" statement
  (technical faults only; not an incident-reporting system).

*Hazard assessment commissioned and funded by Open Plan IT; companion to the
`oe-module-bugtracker` design.*
