# Skill Registry

Initial release: 0.1.0 — 2026-12-15. All skills are drafts; explicit opt-in for trial use only. Do not treat draft guidance as approved policy.

| Skill | Trigger | Status |
|---|---|---|
| [shell-evidence-collection](skills/shell-evidence-collection/SKILL.md) | Prepare reproducible shell execution with secure logs, run identifiers and reliable exit status. | Draft |
| [postgresql-host-operations](skills/postgresql-host-operations/SKILL.md) | Inspect or change PostgreSQL from an authorized host using temporary pgpass credentials, SQL evidence and independent validation. | Draft |
| [kubernetes-diagnostics](skills/kubernetes-diagnostics/SKILL.md) | Diagnose Kubernetes workloads, networking, RBAC and control-plane symptoms with explicit context and evidence. | Draft |
| [gitops-change](skills/gitops-change/SKILL.md) | Make scoped declarative infrastructure changes through Git with diff review, reconciliation and functional validation. | Draft |
| [network-diagnostics](skills/network-diagnostics/SKILL.md) | Isolate DNS, routing, TCP, TLS, proxy, VPN and application-path failures from the actual source. | Draft |
| [week-day-handoff](skills/week-day-handoff/SKILL.md) | Maintain evidence-driven daily and weekly outcomes and compact cross-thread handoffs without treating housekeeping as delivery. | Draft |

Load the matching skill and its dependencies from the current default branch; report version and status. If unavailable, say so. For reproducibility record commit SHA. Do not silently substitute remembered contents. User authorization and environment-specific safety constraints take precedence.
