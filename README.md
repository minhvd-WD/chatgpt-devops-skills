# ChatGPT DevOps Skills

Reusable, version-controlled DevOps workflows for ChatGPT and other agents. This repository contains generic procedures, not infrastructure inventory, credentials or execution state.

Start with [Skill Registry](REGISTRY.md). Each skill has a SKILL.md with triggers, workflow, validation and maintenance metadata. Release v0.6.0 includes four Approved workflows and five Draft workflows, including infrastructure discovery with a TLS reference. Use Approved guidance by default within its listed scope after loading the skill and all dependencies. Draft guidance requires explicit opt-in. Approval grants no infrastructure access or change authority. See the [weekly review](reviews/2026-12-18.md).

## Using with ChatGPT Projects

Add this rule to Project Instructions (or use explicitly in a chat):

> Before proposing a technical workflow, retrieve REGISTRY.md from minhvd-WD/chatgpt-devops-skills and load the matching approved skill and dependencies. Use drafts only with explicit opt-in. Report unavailable sources; do not invent contents. Adapt to verified context and preserve safety, logging and validation requirements. Propose improvements separately; never silently modify approved skills.

This is retrieval-based reuse, not automatic native skill installation. For trials obtain explicit opt-in; reuse that authorization only within its stated scope.

## Maintenance

See [review process](reviews/README.md) and [changelog](CHANGELOG.md). Never publish real endpoints, credentials, customer data or unsanitized logs in this public repository.

## Application and evaluation
[Protocol](PROTOCOL.md) · [Evaluation](tests/EVALUATION.md) · [Feedback](feedback/BACKLOG.md). The registry remains the stable entrypoint; no new instruction is needed where the existing instruction already loads it correctly. Draft opt-in still applies.

## Compact execution
Use the same registry entrypoint. Full evidence stays local; chat receives bounded summaries and anomalies. Task checkpoints preserve verified state across context or reasoning-mode changes. Preserve the user's selected model and thinking level. Never initiate, suggest, require or delegate a switch on your own, including escalation from Instant or automatic reset after a task. Only an explicit request to change a specific setting authorizes that change. Questions, complexity, errors and checkpoints grant no permission. Do not claim control over platform routing or infer hidden changes.
