# Toufik

**Cybersecurity Engineering · Security Tooling · AI & Network Security**

I work on practical security software and security assurance, with a focus on reliable systems, defensive engineering, automated testing, and auditable security workflows.

[GitHub](https://github.com/Toufiqtoufiqbo) · [العربية](README_AR.md)

---

## Current technical focus

- **Security engineering:** application hardening, authentication boundaries, safe data handling, and dependable event-processing pipelines.
- **Automated security testing:** reproducible evaluation, evidence-backed findings, benchmark integrity, and regression testing.
- **Host and network security:** process-aware network policies, eBPF-based enforcement, and safe policy lifecycle design.
- **AI security tooling:** observability, audit trails, and safeguards around AI-assisted and autonomous workflows.
- **Threat intelligence:** STIX 2.1, OpenCTI integrations, and resilient feed processing.

## Selected engineering work

### [ARTEX v5 — independent security-testing fork](https://github.com/Toufiqtoufiqbo/artex-v5-observability)

An independent derivative of ARTEX focused on making autonomous security testing more observable, testable, and reproducible.

Work in this repository includes:
- Execution telemetry, diagnostics, and task-level evidence.
- Security-boundary hardening and safer authentication/session handling.
- Benchmark provenance checks and clearer evaluation semantics.
- Regression tests, validation reports, and release engineering.

This is an independent derivative, not the upstream ARTEX project.

### [NexWarden — host and network security](https://github.com/NexKernelSecurity/NexWarden)

Upstream contributions currently under review:
- [PR #44](https://github.com/NexKernelSecurity/NexWarden/pull/44) — correct protocol-overlap analysis in policy linting.
- [PR #43](https://github.com/NexKernelSecurity/NexWarden/pull/43) — harden log-filter parsing against panic and resource-exhaustion inputs.
- [PR #42](https://github.com/NexKernelSecurity/NexWarden/pull/42) — fix policy generation when `--since-days 0` is used.
- [PR #41](https://github.com/NexKernelSecurity/NexWarden/pull/41) — Arabic translation of the Concepts documentation.

These pull requests are open; they are not presented as merged contributions.

## Selected open-source contributions

### [SafeDep / Gryph — deterministic live-log polling](https://github.com/safedep/gryph/pull/94)
**Merged**

Fixed event-skipping and ordering issues caused by inconsistent timestamp offsets in SQLite. The change normalizes timestamps to UTC, uses a compound `(timestamp, event_id)` cursor, and adds regression and integration tests.

### [AiSOC — Fusion event durability](https://github.com/beenuar/AiSOC/pull/1482) · [carried into main via #1491](https://github.com/beenuar/AiSOC/pull/1491)
**Landed in main**

Improved event-pipeline reliability through safer Kafka offset commits, tenant-scoped alert deduplication, bounded retries, and dead-letter-queue safeguards. The original contribution's focused validation reported 126 passing tests.

### [KasperskyLab / threat-intelligence — OpenCTI feed hardening](https://github.com/KasperskyLab/threat-intelligence/pull/4)
**Open pull request**

Makes malformed `threat_score=` records non-fatal to feed synchronization, sanitizes warning fields, and adds 9 regression tests. The pull request remains open.

---

## Toolbox

`Python` · `Go` · `Rust` · `STIX 2.1` · `OpenCTI` · `Kafka` · `PostgreSQL` · `SQLite` · `eBPF` · `pytest` · `GitHub Actions` · `TypeScript` · `Linux` · `RTL/i18n`

## Engineering principles

**Root cause first. Evidence over claims. Safe defaults. Regression tests.**

I aim to make changes that are reviewable and reproducible, and to distinguish clearly between what has been tested, what CI has verified, and what remains unverified.

## Collaboration

Interested in security research, CTFs, threat intelligence, and open-source security engineering.

---

*Building dependable security software across applications, systems, and networks.*
