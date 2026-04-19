# Awesome Mobile Observability Agent Skills

[![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue?style=flat&logo=github)](https://agentskills.io)
[![Observability](https://img.shields.io/badge/Observability-Mobile-6f42c1?style=flat)](https://opentelemetry.io)
[![Crashlytics](https://img.shields.io/badge/Crashlytics-Firebase-ffa000?style=flat&logo=firebase)](https://firebase.google.com/products/crashlytics)
[![Sentry](https://img.shields.io/badge/Sentry-Mobile-362d59?style=flat&logo=sentry)](https://sentry.io/for/mobile/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Mobile-425cc7?style=flat&logo=opentelemetry)](https://opentelemetry.io/docs/instrumentation/)
[![License: MIT](https://img.shields.io/badge/Code-MIT-green?style=flat)](LICENSE-CODE)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey?style=flat)](LICENSE-DOCS)

A collection of **20 agent skills** that give AI coding assistants (GitHub Copilot, Claude, Gemini, Cursor, etc.) expert-level knowledge of modern mobile observability -- crash reporting, logs, metrics, traces, analytics, performance, session replay, and on-call.

Drop the `.github/skills/` folder into your project and your agent automatically follows the three-pillar observability model adapted for mobile, respects PII-safe defaults, and wires up symbolication, SLOs, and alerting correctly.

> Learn more about the Agent Skills standard at [agentskills.io](https://agentskills.io).

---

## Why use this

- **Mobile-native three pillars** -- metrics, logs, traces *plus* crash and session tiers, because mobile needs more than backend-style telemetry.
- **PII-safe defaults** -- every skill assumes consent gating, redaction, and sampling before data leaves the device.
- **Vendor-pragmatic** -- Firebase Crashlytics, Sentry, Datadog RUM, OpenTelemetry, Embrace, Instabug -- each skill explains the preferred tool *and* the alternative.
- **SLOs that ship** -- crash-free sessions, ANR rate, cold start p95, frozen frame rate, with concrete thresholds and rollout halts.
- **Actionable checklists** -- every skill ends with a verification checklist the agent can self-audit against.

---

## How it works

The `Agent.md` file is the foundation. Every AI agent reads it first to understand your observability conventions. Individual skills layer on top for specific tasks.

```text
       ┌───────────────────────────────────────────┐
       │                  Agent.md                 │
       │     (read by all AI agents implicitly)    │
       └─────────────────────┬─────────────────────┘
                             │
     ┌───────────┬───────────┼───────────┬───────────┐
     ▼           ▼           ▼           ▼           ▼
 ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐ ┌────────┐
 │ Crash  │ │  Logs  │ │Metrics │ │ Tracing  │ │Analytics│
 ├────────┤ ├────────┤ ├────────┤ ├──────────┤ ├────────┤
 │crashly.│ │struct. │ │mobile  │ │otel-     │ │product │
 │sentry  │ │remote  │ │custom  │ │mobile    │ │schemas │
 │symbols │ │levels  │ │alerts  │ │propagate │ │privacy │
 └────────┘ └────────┘ └────────┘ └──────────┘ └────────┘

 ┌────────────┐ ┌─────────────┐ ┌──────────────┐
 │Performance │ │   Session   │ │    Alerts    │
 ├────────────┤ ├─────────────┤ ├──────────────┤
 │apm-mobile  │ │session-     │ │alerting-sla  │
 │ux-metrics  │ │  replay     │ │on-call       │
 │            │ │funnels      │ │              │
 └────────────┘ └─────────────┘ └──────────────┘
```

---

## Available Skills

All skills live in `.github/skills/<category>/<skill-name>/SKILL.md`.

### Crash

| Skill | What it covers |
|-------|----------------|
| [Crashlytics Setup](.github/skills/crash/crashlytics-setup/SKILL.md) | Firebase Crashlytics across Android, iOS, Flutter, React Native with custom keys and user ids |
| [Sentry Mobile](.github/skills/crash/sentry-mobile/SKILL.md) | Sentry SDK setup, performance, session replay on mobile and its caveats |
| [Symbolication](.github/skills/crash/symbolication/SKILL.md) | dSYMs, Android mapping files, ProGuard/R8, upload automation |

### Logs

| Skill | What it covers |
|-------|----------------|
| [Structured Logging](.github/skills/logs/structured-logging/SKILL.md) | JSON log schema, correlation ids, field redaction |
| [Remote Logging](.github/skills/logs/remote-logging/SKILL.md) | Log shipping, sampling, PII handling, backpressure and offline buffering |
| [Log Levels and Hygiene](.github/skills/logs/log-levels-and-hygiene/SKILL.md) | Signal/noise discipline and on-device log retention |

### Metrics

| Skill | What it covers |
|-------|----------------|
| [Mobile Metrics](.github/skills/metrics/mobile-metrics/SKILL.md) | Client RUM basics and the key mobile SLIs (startup, jank, ANR, crash) |
| [Custom Metrics](.github/skills/metrics/custom-metrics/SKILL.md) | Counters, gauges, histograms and emission patterns on mobile |
| [Metric Alerts](.github/skills/metrics/metric-alerts/SKILL.md) | Actionable alerts, anti-noise rules, deep links into traces |

### Tracing

| Skill | What it covers |
|-------|----------------|
| [Distributed Tracing Mobile](.github/skills/tracing/distributed-tracing-mobile/SKILL.md) | OpenTelemetry mobile SDKs and context propagation to the backend |
| [Trace Propagation](.github/skills/tracing/trace-propagation/SKILL.md) | W3C `traceparent`/`baggage`, network client instrumentation |

### Analytics

| Skill | What it covers |
|-------|----------------|
| [Product Analytics](.github/skills/analytics/product-analytics/SKILL.md) | Event taxonomy, naming, governance |
| [Event Schemas](.github/skills/analytics/event-schemas/SKILL.md) | Versioned schemas, validation, type-safe wrappers |
| [Analytics Privacy](.github/skills/analytics/analytics-privacy/SKILL.md) | Consent gating, data minimization, ATT, DMA |

### Performance

| Skill | What it covers |
|-------|----------------|
| [APM Mobile](.github/skills/performance/apm-mobile/SKILL.md) | Firebase Performance, Sentry Performance, Datadog RUM Mobile compared |
| [UX Metrics](.github/skills/performance/ux-metrics/SKILL.md) | INP-like mobile metrics, frozen frames, ANR rates |

### Session

| Skill | What it covers |
|-------|----------------|
| [Session Replay Mobile](.github/skills/session/session-replay-mobile/SKILL.md) | How it works, privacy masking, cost tradeoffs |
| [User Journeys and Funnels](.github/skills/session/user-journeys-funnels/SKILL.md) | Funnel analytics, journey graphs, drop-off analysis |

### Alerts

| Skill | What it covers |
|-------|----------------|
| [Alerting and SLA](.github/skills/alerts/alerting-sla/SKILL.md) | SLO/SLI for mobile, error budgets, rollout halts |
| [On-Call Mobile](.github/skills/alerts/on-call-mobile/SKILL.md) | Triage runbooks, severity levels, escalation policy |

---

## Quick Start

1. **Copy** the `.github/skills/` folder and `Agent.md` to your project root.
2. **Verify** the structure:
   ```text
   my-mobile-project/
   ├── Agent.md
   ├── .github/
   │   └── skills/
   │       ├── crash/
   │       │   ├── crashlytics-setup/
   │       │   │   └── SKILL.md
   │       │   └── ...
   │       └── ...
   ├── android/ or ios/ or lib/
   └── ...
   ```
3. **Reload** your editor (Copilot and similar extensions may need a window reload to index new skills).

Then just ask your agent naturally:

> "Wire up Crashlytics across our Flutter app with release-only uploads."
> "Set up OpenTelemetry traces that propagate to our backend via W3C headers."
> "Define the SLO and alert for crash-free sessions with a 1% error budget."

The agent picks the right skill automatically.

---

## Other Environments

- **Claude**: copy or symlink `.github/skills` to `.claude/skills/`.
- **OpenCode**: supports `.opencode/skill/` and `.claude/skills/`. Global skills go in `~/.config/opencode/skill/`.

---

## Adding Custom Skills

Create a folder in `.github/skills/` with a `SKILL.md` containing the required frontmatter:

```markdown
---
name: my-custom-skill
description: What this skill does
---
# Instructions
...
```

---

## License

Dual-licensed:

- **Code** (snippets, configs, scripts) -- [MIT](LICENSE-CODE)
- **Documentation** (SKILL.md, README, Agent.md) -- [CC BY 4.0](LICENSE-DOCS)

See [LICENSE](LICENSE) for details.
