# Bug Tracker — OSS Tooling / Build-vs-Buy Analysis

**Status:** Draft for review (companion to
[`bug-reporting-and-tracking-feasibility.md`](./bug-reporting-and-tracking-feasibility.md))
**Question addressed:** Should the bug-tracker module adopt an existing,
battle-tested OSS error-tracking/instrumentation stack, or build OpenEMR-native?
What are the supply-chain, PHI-fitness, and "we'd only use a fraction of it"
trade-offs?

> Licensing, maintenance, and corporate ownership of these projects change
> often. Every license/status claim below was checked against sources in
> **December 2026** (see Sources) but should be re-verified against each
> project's `LICENSE` file and release history before any adoption decision.

---

## 1. The key framing: two separable layers

Every candidate is really two things, and you can adopt one without the other:

- **Capture layer** — the client-side JS SDK (`window.onerror`, breadcrumbs,
  fetch/XHR instrumentation, stack normalization, source-map handling) and the
  server-side SDK (PHP exception capture).
- **Backend platform** — the ingest service, storage, grouping/fingerprinting
  engine, and triage UI.

This split is the whole game. The hard, genuinely-worth-buying engineering is
concentrated in the **capture layer** (cross-browser stack normalization and
source-map symbolication are tedious to get right). The **backend platform** is
where the heavyweight operational and licensing problems live — and where
OpenEMR's bespoke requirements mean we build most of it ourselves anyway
(Section 5). So the analysis is less "tool A vs. tool B" and more "which layer,
if any, do we borrow?"

---

## 2. PHI is the dominant filter, and it eliminates most options immediately

Three consequences fall straight out of operating in a HIPAA/PHI context:

1. **No SaaS ingestion.** Any hosted tier (sentry.io, Highlight cloud, Bugsink
   cloud, Datadog, etc.) means PHI leaves the trust boundary. That requires a
   BAA the vendor generally won't sign for an error-tracking product, and even
   with one it's a standing exfiltration risk. **The field narrows to
   self-hosted / in-boundary only** before we compare anything else.

2. **PHI-by-default is backwards from what we need.** These SDKs are tuned to
   capture *as much as possible* — full request bodies, rich breadcrumbs, and
   (worst) DOM session replay. Our design's governing principle is the
   opposite: *metadata-only by default* (`key=<type:length>`), raw values only
   under targeted, time-boxed profiles. Adopting an off-the-shelf SDK means
   **configuring it down and fighting its defaults** — `sendDefaultPii: false`,
   `beforeSend`/`before_send` scrubbing, `maxBreadcrumbs`, disabling replay —
   and every SDK upgrade is a chance for a default to regress and start
   capturing PHI silently. That's an ongoing audit burden, not a one-time
   setting.

3. **Session replay is effectively disqualified.** rrweb-based replay
   (OpenReplay, Highlight, Sentry Replay) records the DOM — in a clinical app
   that is continuous PHI capture. Masking APIs exist but are opt-in and
   documented as leaky (attribute values not masked; interactions with blocked
   elements still recorded). The feasibility design already lists DOM
   snapshots as a **non-goal**; this analysis reinforces that. Exclude the
   entire session-replay category.

---

## 3. Candidate survey (self-hostable only)

| Project | Layer | License | Footprint | PHI fit | Governance / maintenance |
|---|---|---|---|---|---|
| **Sentry SDKs** (`@sentry/browser`, `sentry/sentry` PHP) | Capture | **MIT** (both) | A library, not a service | Captures a lot by default; scrubbable via `beforeSend`/`before_send`, `send-default-pii` off by default in PHP SDK; transport is pluggable | Healthy, widely used |
| **Sentry self-hosted server** | Backend | **FSL-1.1-Apache-2.0** (source-available, → Apache-2.0 after 2 yrs; *not* OSI open source) | **Very heavy**: Kafka, ClickHouse, Snuba, Relay, Redis, Postgres, workers; **16 GB RAM min** | Self-hosted keeps PHI in-boundary, but we'd use a tiny fraction | Active, but "no competing commercial service" clause |
| **GlitchTip** | Backend | **MIT** | **Light**: Django + Postgres + Redis | In-boundary; error-tracking only | Community project, born 2020 as a permissive Sentry alternative; releasing through 2025/26 |
| **Bugsink** | Backend | **PolyForm Shield 1.0** (source-available, non-OSI; `ee/` proprietary) | **Lightest**: single container, SQLite or Postgres/MySQL, no queue | In-boundary; error-only, no replay | Vendor-led; source-available, future terms controlled by Bugsink B.V. |
| **OpenReplay** | Both (replay-centric) | **AGPLv3** core (moved from Elastic License in 2024; `ee/` separate) | Heavy (ClickHouse, object storage) | **Session replay = PHI capture** | Active, but AGPL network copyleft + replay focus |
| **Highlight.io** | Both (replay + errors) | Apache-2.0 (verify) | Heavy (ClickHouse, OTel) | Replay-centric; same PHI concern | **Acquired by LaunchDarkly, Apr 2025**; repo "remains open" but OSS cadence reportedly slowed — governance risk |
| **Errbit** (Airbrake-compatible server) | Backend | **MIT** | Medium, but **Ruby + MongoDB** | In-boundary; error-only | Last notable activity ~Apr 2025; **runtime mismatch** for a PHP/MySQL shop |
| **OpenTelemetry + Grafana Faro** | Capture + obs. backend | Apache-2.0 | Heavy (collector + TSDB/Loki/Tempo) | Metrics/traces oriented | Healthy, but built for perf observability, not clinical bug triage |
| **rrweb** (replay lib) | Capture (replay) | MIT | Library | **DOM = PHI** | Healthy, but excluded per Section 2.3 |
| **Monolog** (already in OpenEMR) | Capture (PHP) | MIT | Already present | We control handlers/scrubbing | First-party dependency already |

---

## 4. The three risks, scored against the candidates

### 4.1 Supply-chain / license risk

Three tiers, and they matter differently because OpenEMR is **GPL-3.0** and OPIT
**hosts OpenEMR for clients**:

- **Permissive (MIT/Apache/BSD) — safe to depend on and to redistribute
  in-tree.** Sentry SDKs, GlitchTip, Errbit, rrweb, Monolog, OTel/Faro. These
  can be vendored via Composer/npm or shipped with the module without license
  friction.
- **Copyleft network (AGPLv3) — OpenReplay core.** GPL-compatible one-way, but
  AGPL's network clause means anyone offering it as a service must publish
  modifications. Most teams keep AGPL software at **arm's length as a separate
  service**, never linked into their own distributable code. Workable only if
  run standalone, never bundled.
- **Source-available / non-OSI — Sentry server (FSL), Bugsink (PolyForm
  Shield).** Self-hosting is permitted, but these are **not open source**:
  (a) they **cannot be bundled into OpenEMR's distribution**; (b) their terms
  can change in future versions with the project owner's discretion; and (c)
  their "no competing commercial service" clauses are exactly the kind of
  ambiguity a healthcare vendor's legal team won't want to interpret — OPIT
  hosts OpenEMR commercially, and "is an embedded error tracker part of a
  competing hosted offering?" is a question we should never have to answer.

**Also considered — the reduced-attack-surface argument cuts both ways.** A
mature SDK has had far more security eyes on it than anything we'd write (a
point *for* adoption). But a full platform drags in *code we don't need* running
next to PHI (a point *against*). The reconciliation: borrow the mature SDK **as
a library we configure down**, don't deploy a whole platform we use 5% of.

### 4.2 "We'd only use a fraction" / operational + attack surface

This is where the heavyweight backends fail hardest for our use case. The need
is modest — "which page/endpoint broke, for whom, with what stack, after the
upgrade." Against that:

- **Sentry self-hosted** is a multi-service distributed system (Kafka,
  ClickHouse, Snuba, Relay, Redis, Postgres, several worker tiers, 16 GB RAM
  floor). For our need that's **well under 10% utilized** — and every one of
  those services is additional attack surface, patching load, and a new thing
  that can page an on-call at a clinic that has no on-call. **Disqualifying for
  production.**
- **OpenReplay / Highlight** carry similar weight (ClickHouse + object storage),
  plus the replay PHI problem.
- **Errbit** is lighter but brings **Ruby + MongoDB** into a PHP/MySQL
  deployment — a whole second runtime and datastore to secure and maintain.
  Operationally foreign.
- **GlitchTip** (Django + Postgres + Redis) and **Bugsink** (single container)
  are the only backends whose footprint is proportionate to the need — and
  Bugsink is the lightest by far, at the cost of a non-OSI license.

### 4.3 Fit-for-purpose with PHI

Covered in Section 2: all self-hosted options keep PHI in-boundary (good), but
none of them default to the metadata-minimizing posture we want, and the
replay-oriented ones (OpenReplay/Highlight/rrweb) are actively wrong for a
clinical app.

---

## 5. The decisive point: we build most of it regardless

Even if we adopted a backend, the bulk of *this* tool is OpenEMR-domain work
that **no external tracker provides**, and that we'd build either way:

- The **`key=<type:length>` sanitizing export** and URL-identifier stripping —
  bespoke; no tool does this.
- Integration with OpenEMR's **audit log / SQL trail**, **`session_tracker`
  UUID**, **super-user ACL**, **multisite**, and **per-role/per-user config
  profiles** — all first-party concepts an external tool knows nothing about.
- The **clinical "this is behaving wrong" manual report** carrying OpenEMR
  context (pid, encounter, role, site).

An external backend would, at best, save us the *generic* error-grouping, stack
symbolication, and triage UI — while forcing us to build and maintain a bridge
into it for everything above. For a light need, that bridge plus the platform's
operational weight costs more than the native store the feasibility design
already scopes (which is a handful of tables plus a super-user UI).

---

## 6. Recommendation: a hybrid, library-not-platform approach

**Borrow the hard capture engineering; build the backend native; keep external
triage tools at arm's length and on-demand.**

1. **Client capture — borrow, configured down.** The one place off-the-shelf
   code earns its keep is cross-browser stack normalization and source-map
   symbolication. Two viable routes:
   - **Option A (lean):** a small focused library behind OpenEMR's own thin
     tracker — e.g. `stacktrace.js`/`TraceKit`-style stack parsing (MIT) — and
     we own everything else. Minimal surface, no framework to tame.
   - **Option B (fuller):** `@sentry/browser` (MIT) used **purely as a library**
     with a locked-down config (`sendDefaultPii: false`, `autoSessionTracking:
     false`, **no Replay integration**, `beforeSend` scrubbing, small
     `maxBreadcrumbs`), posting to *our* endpoint via a **custom transport** —
     not to any Sentry server. More capability, but a standing "keep it quiet"
     maintenance commitment on every upgrade.
   - **Recommendation: start with Option A.** Our capture needs (onerror,
     unhandledrejection, fetch/XHR status, nav breadcrumbs) are small, and
     Option A avoids both the PHI-default treadmill and a large dependency. Keep
     Option B in reserve if stack-quality across browsers proves painful.

2. **Server capture — reuse what's already here.** **Monolog is already an
   OpenEMR dependency** (MIT); use it for PHP exception/fatal capture with our
   own scrubbing handler. Optionally **Whoops** for the dev environment only. Do
   **not** add `sentry/sentry` unless we commit to a Sentry-protocol backend.

3. **Backend / store / UI — build native** (the module in the feasibility doc).
   It's a small, proportionate footprint, stays entirely within the PHI trust
   boundary and the PHP/MySQL runtime, carries no third-party license
   entanglement in OpenEMR's distribution, and is the only way to integrate the
   audit log, ACL, multisite, and sanitizing export cleanly.

4. **External triage tools — interop on export, never a runtime dependency.**
   This is how we still get battle-tested triage UX without owning its attack
   surface: have the **direct export speak the Sentry event "envelope"
   protocol** (already proposed in the feasibility doc's export section). A
   developer chasing a hard bug can then spin up **GlitchTip or Bugsink
   *locally*, off the production box**, import the sanitized/direct export, and
   use its grouping + stack UI for deep investigation — then throw the instance
   away. Production OpenEMR takes **zero** added dependency; the heavyweight tool
   only ever touches a developer laptop, and only ever sees data that already
   passed through our sanitizer.

This hybrid directly answers the three worries: **supply chain** (only
permissive, library-scoped deps enter the distribution; the non-OSI tools stay
off-box and optional), **PHI fitness** (native store with metadata-by-default;
nothing ships PHI anywhere, and the on-demand external tool only sees exported,
sanitized data), and **fraction-of-a-system** (we run none of the heavy
platforms in production; the native store is sized to the actual need).

---

## 7. What this changes in the feasibility design

- Confirms the **native backend** decision in the feasibility doc — now with an
  explicit rationale for *not* adopting Sentry/GlitchTip/OpenReplay as the store.
- Elevates the **Sentry-envelope export adapter** from "nice-to-have" to the
  *strategic* interop point — it's what lets us decline the platform while still
  borrowing its UI on demand.
- Adds a capture-layer decision (Option A vs. B above) to Phase 1 scope.
- Reaffirms **session replay as a non-goal.**

## 8. Suggested validation before committing

- Spike Option A client capture across the browsers OpenEMR supports; judge
  stack quality. Only if it's poor, evaluate Option B `@sentry/browser` locked
  down.
- Confirm current `LICENSE` files and release activity for GlitchTip and Bugsink
  (the two realistic on-demand triage targets) at decision time.
- Prototype the Sentry-envelope export against a throwaway local GlitchTip to
  prove the round-trip works.

---

## Sources

- Sentry FSL relicensing & self-hosted requirements: [Sentry blog — Functional Source License](https://blog.sentry.io/introducing-the-functional-source-license-freedom-without-free-riding), [open.sentry.io/licensing](https://open.sentry.io/licensing), [Self-Hosted Sentry docs](https://docs.sentry.io/server/)
- Sentry SDK licenses & scrubbing: [getsentry/sentry-php (MIT)](https://github.com/getsentry/sentry-php), [sentry/sentry on Packagist](https://packagist.org/packages/sentry/sentry), [Sentry PHP sensitive-data docs](https://docs.sentry.io/platforms/php/guides/laravel//data-management/sensitive-data/), [Sentry JS filtering/beforeSend docs](https://docs.sentry.io/platforms/javascript/guides/bun/configuration/filtering/)
- GlitchTip: [GlitchTip vs Sentry vs Bugsink comparison](https://www.bugsink.com/blog/glitchtip-vs-sentry-vs-bugsink/), [GlitchTip on Railway](https://railway.com/deploy/glitchtip-sentry-alternative.md)
- Bugsink (PolyForm Shield, single-container): [bugsink.com](https://bugsink.com/), [Sentry vs Bugsink](https://www.bugsink.com/sentry-vs-bugsink/)
- OpenReplay license: [PostHog — best open source session replay tools](https://posthog.com/compare/best-open-source-session-replay-tools), [OpenReplay open-source docs](https://openreplay.com/solutions/size/open-source)
- Highlight.io / LaunchDarkly: [LaunchDarkly acquires Highlight](https://launchdarkly.com/blog/launchdarkly-acquires-highlight/), [Highlight — joining LaunchDarkly](https://www.highlight.io/blog/joining-launchdarkly), [Bugsink — a self-hosted alternative to Highlight.io](https://www.bugsink.com/a-self-hosted-alternative-to-highlight-io/)
- Errbit: [errbit/errbit (MIT, Airbrake-compatible)](https://github.com/errbit/errbit)
- Session-replay privacy/masking behavior (illustrative): [Sentry Replay privacy docs](https://docs.sentry.io/platforms/javascript/session-replay/privacy/), [Datadog Session Replay privacy options](https://docs.datadoghq.com/session_replay/browser/privacy_options/)

*Analysis commissioned and funded by Open Plan IT; companion to the
`oe-module-bugtracker` feasibility design.*
