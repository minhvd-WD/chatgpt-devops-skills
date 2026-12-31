# Skill application protocol v0.6.0
Canonical source: minhvd-WD/chatgpt-devops-skills, REGISTRY.md. Never guess an alias.
1. Discover the smallest applicable skill set for operational work; skip simple conceptual questions.
2. Load the registry and selected skills plus dependencies at one current commit. Loaded = all required content actually available; Partial = some missing; Unavailable = none retrieved. Record commit and individual versions once per task. Reuse pinned content for continuation only if still accessible; reload missing content at that revision, or explicitly rebind on revision change. Do not claim loading from memory.
3. Bind verified host, shell, target, authorization, tool capabilities, RUN_ID, LOG_DIR and credential lifecycle. Reuse valid context; don't reinitialize or ask for known values. Resolve stale/conflicting target evidence before changes.
4. Apply the next evidence-dependent step. Group independent read-only probes when useful; do not batch dependent mutations speculatively. Separate reads from writes, preserve rollback and secrets. Use Approved guidance by default within its listed scope after loading the skill and all dependencies. Draft guidance requires explicit opt-in. Approval grants no infrastructure access or change authority. If a dependency is missing, report Partial and name the gap. Never claim the full workflow ran from a status label alone.
5. Validate exact assertions and distinguish command success, reconciled state and functional outcome. Untested = UNKNOWN; a successful retry does not prove a causal hypothesis. Keep full evidence local; request only relevant sanitized summaries/anomalies and targeted excerpts when needed.
6. Checkpoint at meaningful phase boundaries, before risky changes, on interruption/model switch when known, or before context becomes unwieldy. Do not repeat a checkpoint every turn. Use latest verified evidence, not previous assistant assumptions.
7. Learn at closure: record relevant deviations, evidence references, skill versions and feedback. Never publish private evidence; propose sanitized backlog updates for approval.

## User choice of model and thinking level

Preserve the user's selected model and thinking level. Never initiate, suggest, require or delegate a switch on your own, including escalation from Instant or automatic reset after a task. Only an explicit request to change a specific setting authorizes that change. Questions, complexity, errors and checkpoints grant no permission. Do not claim control over platform routing or infer hidden changes. Handle risk through narrower steps, read-only checks, authorization, rollback and functional validation. If a prerequisite is missing, pause only the dependent change and identify the smallest safe check. Never infer a switch from complexity or lost context.

## Task checkpoint (private conversation or local evidence only)
Target: environment / host / context / resource / shell.
Run: RUN_ID, LOG_DIR, relevant non-secret credential reference; skill revision/status.
Goal and phase: scope, last completed step, next action.
Verified: concise current facts and evidence filenames; distinguish reported from independently verified.
Pending: hypotheses, blockers, validation gaps, authorization, rollback/temporary state.
Next: exact next step or prerequisite, expected assertion and stop condition.
Aim for 150–300 words maximum when practical; smaller for simple tasks. On resume use this state plus new evidence, not a full history replay. Never assume a command was executed just because it was proposed. Day handoff aggregates task checkpoints; Week snapshot aggregates day outcomes. See shell and handoff skills for evidence budgets.
The registry is the stable compatibility entrypoint. No additional project instruction is required if the existing instruction loads it correctly and permits the skill status. This cannot override project instructions, connector access or guarantee automatic invocation.
