# AGENTS Guidelines for This Repository

This repository contains agent skills for **mobile observability**: crash reporting, logs, metrics, traces, analytics, performance, session replay, and on-call. When working on a mobile app interactively with an AI coding agent, please follow the guidelines below so telemetry stays useful, private, cheap, and actionable.

## 1. Scope and Platforms
- **Platforms:** Android (Kotlin/Java), iOS (Swift/Objective-C), Flutter (Dart), React Native (TypeScript). Skills are framework-agnostic where possible and call out platform specifics explicitly.
- **Minimum targets:** iOS 14+, Android API 24+, Flutter 3.22+, React Native 0.74+.
- **Observability SDKs:** Firebase Crashlytics, Sentry, Datadog RUM Mobile, OpenTelemetry Mobile, Embrace, Instabug, Firebase Performance, Firebase Analytics, Amplitude, Mixpanel, Segment.

## 2. The Three Pillars, Adapted for Mobile
Backend observability is built on **metrics, logs, traces**. Mobile adds two more first-class tiers that the agent must treat as non-optional:
- **Metrics** -- numeric time-series emitted from the device or derived server-side (startup time, jank rate, ANR count, crash count, battery drain, network latency).
- **Logs** -- structured events with levels, correlation ids, and strict redaction. On-device logs are for developers; remote logs are sampled and privacy-scrubbed.
- **Traces** -- OpenTelemetry spans that start on the client (cold start, screen transition, network call) and propagate via W3C `traceparent` into backend services.
- **Crash tier** -- native and managed crashes, ANRs, fatal JS errors, with symbolication and session context. This is separate from logs because of its retention, alerting, and symbolication needs.
- **Session tier** -- session replay, journeys, funnels. Highest privacy risk, highest product value; always behind consent.

## 3. PII-Safe Defaults
- **Default-deny:** assume every field is PII until proven otherwise. Allow-list field names rather than block-list them.
- **Never send raw:** email, phone, full name, street address, precise GPS, device identifiers beyond the vendor-issued install id, auth tokens, payment info, or free-text user input.
- **Hash or bucket:** hash stable user ids with an app-specific salt before attaching to telemetry. Bucket ages into ranges, truncate geo to city or region.
- **Redact in transport:** run a client-side redactor (regex + allow-list) on every payload *before* it hits the SDK transport, not only in the backend pipeline.
- **Respect consent:** no analytics, replay, or non-crash telemetry before the user has granted consent via ATT (iOS), Android consent prompts, and the EU DMA consent banner. Crash reporting may run pre-consent *only* when the legal basis is legitimate interest and the payload is stripped of identifiers.

## 4. Sampling Discipline
- **Head sampling by default** for traces and non-critical logs. Sentry/OTel ratio samplers at 10-20% in production, 100% in debug.
- **Tail sampling** for errors: always keep 100% of traces that contain a caught exception or a span with `error=true`.
- **Budget-based sampling** for custom metrics and product events: set a per-user-per-day cap so a noisy client cannot dominate ingestion.
- **Dynamic sampling** on app version: sample fresh releases at 100% for the first 24 hours, then taper.
- Document the sample rate next to every emit site so reviewers can reason about representativeness.

## 5. Service Level Objectives
These are the default SLOs the agent proposes unless the app overrides them:
- **Crash-free sessions:** >= 99.5% (consumer), >= 99.8% (fintech/health).
- **Crash-free users:** >= 99.8%.
- **ANR rate:** <= 0.47% of daily users (Google Play bad-behavior threshold), target <= 0.1%.
- **Cold start p95:** <= 2.5 s on mid-tier Android, <= 1.8 s on iOS.
- **Frozen frame rate:** <= 0.1% of frames.
- **Network error rate (4xx/5xx on critical endpoints):** <= 1%.
- **Error budget** is explicit: if a rolling 7-day SLO is violated, **new releases are halted** until the budget recovers.

## 6. Symbolication Pipelines
- **iOS:** upload dSYMs on every release build via Fastlane `upload_symbols_to_crashlytics` / Sentry `sentry-cli upload-dif`. Bitcode is deprecated; dSYMs must be generated locally or pulled from App Store Connect within 24 hours of release.
- **Android:** upload ProGuard/R8 mapping files (`app/build/outputs/mapping/<variant>/mapping.txt`) and native debug symbols (`.so` with unstripped symbols) for every release. Firebase, Sentry, and Datadog all consume these.
- **Flutter:** upload Dart obfuscation `symbols/` output *and* the underlying platform symbols. `--split-debug-info` is mandatory for obfuscated release builds.
- **React Native:** upload the JS source map plus the platform symbols. Hermes bytecode requires Hermes source maps.
- **Automation:** symbol upload must run in CI on every release build; a missing symbol is a release-blocker, not a warning.

## 7. Alerting Discipline
- Alerts must be **actionable, attributable, and have a runbook**. No alert without an on-call owner and a linked runbook URL.
- Prefer **SLO burn-rate alerts** over raw-threshold alerts: a short-window fast-burn alert for outages and a long-window slow-burn alert for regressions.
- **Deep link** every alert into the tool that can diagnose it (Crashlytics issue URL, Sentry trace URL, Datadog RUM session URL).
- **Anti-noise:** deduplicate by release + device class, auto-snooze issues that reoccur only on older OS versions, require minimum impact thresholds before paging.

## 8. Release Health
- Attach `release`, `environment`, `dist` (build number), `os_version`, `device_model`, and `app_locale` to every event.
- Mobile vitals should be sliced by release so regressions are caught before full rollout.
- Staged rollouts (Play 1% -> 10% -> 50% -> 100%, App Store phased release) must be gated on crash-free and ANR SLOs from the previous stage.

## 9. Useful Agent Skills Recap

| Skill Folder   | Purpose                                                        |
| -------------- | -------------------------------------------------------------- |
| `crash/`       | Crashlytics, Sentry mobile, symbolication                      |
| `logs/`        | Structured logging, remote shipping, log hygiene               |
| `metrics/`     | Mobile RUM SLIs, custom metrics, metric alerts                 |
| `tracing/`     | OTel mobile, W3C trace propagation                             |
| `analytics/`   | Taxonomy, versioned schemas, privacy and consent               |
| `performance/` | APM vendors, UX metrics (frozen frames, ANR)                   |
| `session/`     | Session replay, funnels, journey graphs                        |
| `alerts/`      | SLO-based alerting, on-call runbooks                           |

---

Following these practices keeps mobile telemetry legally compliant, financially sustainable, and operationally useful. When in doubt, always refer to the specific agent skills provided in `.github/skills/` for deeper task-specific context.

*Note to developers: Update this file whenever the observability stack changes vendors, SLOs, or privacy posture.*
