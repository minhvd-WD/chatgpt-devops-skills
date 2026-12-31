# Skill Registry

Release: 0.6.0 — 2026-12-31. Canonical repository: `minhvd-WD/chatgpt-devops-skills` (main).

Use Approved guidance by default within its listed scope after loading the skill and all dependencies. Draft guidance requires explicit opt-in. Approval grants no infrastructure access or change authority.

| Skill | Trigger | Status |
|---|---|---|
| [shell-evidence-collection](skills/shell-evidence-collection/SKILL.md) | Private evidence collection and run reuse | Approved |
| [postgresql-host-operations](skills/postgresql-host-operations/SKILL.md) | Run PostgreSQL migrations or inspections from an authorized host. Resolve app credentials from Kubernetes Deployment references without prompting. | Draft |
| [kubernetes-diagnostics](skills/kubernetes-diagnostics/SKILL.md) | Read-only workload, image and rollout diagnosis | Approved |
| [local-git-workflow](skills/local-git-workflow/SKILL.md) | Local checkout discovery, scoped patches, branch isolation and publication checks | Draft |
| [gitops-change](skills/gitops-change/SKILL.md) | Scoped manifest diffs, reconciliation and rollout verification | Approved |
| [network-diagnostics](skills/network-diagnostics/SKILL.md) | Bounded connectivity and application checks on authorized paths | Approved |
| [week-day-handoff](skills/week-day-handoff/SKILL.md) | Maintain evidence-driven daily and weekly outcomes and compact cross-thread handoffs without treating housekeeping as delivery. | Draft |
| [messaging-cache-validation](skills/messaging-cache-validation/SKILL.md) | Kafka, Kafka Connect, Redis auth and functional validation. | Draft |
| [infrastructure-discovery](skills/infrastructure-discovery/SKILL.md) | Read-only infrastructure inventory, dependency mapping, TLS discovery and incremental baseline comparison | Draft |

Load the matching skill and its dependencies from the current default branch; report version and status. If unavailable, say so. For reproducibility record commit SHA. Do not silently substitute remembered contents. User authorization and environment-specific safety constraints take precedence.

## Required application contract
Use this exact repository, not ai-skills. For operational tasks read matching skills and dependencies at one current commit; report version/status and unavailable sources. Reuse verified existing host/shell/RUN_ID/LOG_DIR/credential context; check tool availability and flags before commands. Separate read-only and changes, preserve secrets and rollback, assert functional positive/negative outcomes, and report unknowns. Record deviations at handoff; propose sanitized feedback, never auto-publish private data. Skip loading for simple conceptual questions. Drafts still require explicit opt-in. See [protocol](PROTOCOL.md), [evaluation](tests/EVALUATION.md), [feedback](feedback/BACKLOG.md).

## Compact execution (all reasoning modes)
Read the applicable skill and dependencies once per task at a pinned revision; reuse only when the loaded content remains available. Report Loaded / Partial / Unavailable truthfully. Resume from the latest verified task checkpoint, not the entire transcript; recheck stale or conflicting state before changes. Keep full evidence local and send sanitized CONTEXT, SUMMARY, ANOMALIES, EVIDENCE references (normally 30–80 lines or less). Give the next evidence-dependent command only; preserve failure status, negative tests and rollback. Preserve the user's selected model and thinking level. Never initiate, suggest, require or delegate a switch on your own, including escalation from Instant or automatic reset after a task. Only an explicit request to change a specific setting authorizes that change. Questions, complexity, errors and checkpoints grant no permission. Do not claim control over platform routing or infer hidden changes. For uncertainty, verify the missing fact before changing state. See PROTOCOL.md for checkpoint format. Release version differs from individual skill versions; unchanged skills retain their version.

[Review record](reviews/2026-12-18.md)
