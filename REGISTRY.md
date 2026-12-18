# Skill Registry

Release: 0.3.0 — 2026-12-18. Canonical repository: `minhvd-WD/chatgpt-devops-skills` (main). All skills are drafts; explicit opt-in for trial use only. Do not treat draft guidance as approved policy.

| Skill | Trigger | Status |
|---|---|---|
| [shell-evidence-collection](skills/shell-evidence-collection/SKILL.md) | Prepare reproducible shell execution with secure logs, run identifiers and reliable exit status. | Draft |
| [postgresql-host-operations](skills/postgresql-host-operations/SKILL.md) | Inspect or change PostgreSQL from an authorized host using temporary pgpass credentials, SQL evidence and independent validation. | Draft |
| [kubernetes-diagnostics](skills/kubernetes-diagnostics/SKILL.md) | Diagnose Kubernetes workloads, networking, RBAC and control-plane symptoms with explicit context and evidence. | Draft |
| [gitops-change](skills/gitops-change/SKILL.md) | Make scoped declarative infrastructure changes through Git with diff review, reconciliation and functional validation. | Draft |
| [network-diagnostics](skills/network-diagnostics/SKILL.md) | Isolate DNS, routing, TCP, TLS, proxy, VPN and application-path failures from the actual source. | Draft |
| [week-day-handoff](skills/week-day-handoff/SKILL.md) | Maintain evidence-driven daily and weekly outcomes and compact cross-thread handoffs without treating housekeeping as delivery. | Draft |
| [messaging-cache-validation](skills/messaging-cache-validation/SKILL.md) | Kafka, Kafka Connect, Redis auth and functional validation. | Draft |

Load the matching skill and its dependencies from the current default branch; report version and status. If unavailable, say so. For reproducibility record commit SHA. Do not silently substitute remembered contents. User authorization and environment-specific safety constraints take precedence.

## Required application contract
Use this exact repository, not ai-skills. For operational tasks read matching skills and dependencies at one current commit; report version/status and unavailable sources. Reuse verified existing host/shell/RUN_ID/LOG_DIR/credential context; check tool availability and flags before commands. Separate read-only and changes, preserve secrets and rollback, assert functional positive/negative outcomes, and report unknowns. Record deviations at handoff; propose sanitized feedback, never auto-publish private data. Skip loading for simple conceptual questions. Drafts still require explicit opt-in. See [protocol](PROTOCOL.md), [evaluation](tests/EVALUATION.md), [feedback](feedback/BACKLOG.md).

## Compact execution (all reasoning modes)
Read the applicable skill and dependencies once per task at a pinned revision; reuse only when the loaded content remains available. Report Loaded / Partial / Unavailable truthfully. Resume from the latest verified task checkpoint, not the entire transcript; recheck stale or conflicting state before changes. Keep full evidence local and send sanitized CONTEXT, SUMMARY, ANOMALIES, EVIDENCE references (normally 30–80 lines or less). Give the next evidence-dependent command only; preserve failure status, negative tests and rollback. Recommend stronger reasoning for risky or ambiguous work; do not claim to change the model or lower safety in Instant. See PROTOCOL.md for checkpoint format. Release version differs from individual skill versions; unchanged skills retain their version.
