# ChatGPT DevOps Skills

Reusable, version-controlled DevOps workflows for ChatGPT and other agents. This repository contains generic procedures, not infrastructure inventory, credentials or execution state.

Start with [Skill Registry](REGISTRY.md). Each skill has a SKILL.md with triggers, workflow, validation and maintenance metadata. Initial six skills are draft v0.1.0; scripts/examples have not been validated in a live environment.

## Using with ChatGPT Projects

Add this rule to Project Instructions (or use explicitly in a chat):

> Before proposing a technical workflow, retrieve REGISTRY.md from minhvd-WD/chatgpt-devops-skills and load the matching approved skill and dependencies. Use drafts only with explicit opt-in. Report unavailable sources; do not invent contents. Adapt to verified context and preserve safety, logging and validation requirements. Propose improvements separately; never silently modify approved skills.

This is retrieval-based reuse, not automatic native skill installation. For initial trials explicitly request the draft skill by name.

## Maintenance

See [review process](reviews/README.md) and [changelog](CHANGELOG.md). Never publish real endpoints, credentials, customer data or unsanitized logs in this public repository.
