---
name: gitops-change
description: Make scoped declarative infrastructure changes through Git with diff review, reconciliation and functional validation.
---

# gitops-change

## Dependency
Load ../shell-evidence-collection/SKILL.md.
## Workflow
1. Verify repository, remote, current branch, clean/dirty worktree, target environment, overlay and controller ownership. Preserve unrelated user changes.
2. Read existing manifests, values, conventions and controller source/target revision. Identify exact desired state and dependencies.
3. Propose minimal diff; distinguish configuration, secret references and runtime state. Never commit plaintext credentials or decoded Secrets.
4. Render target manifests using installed matching tools (e.g. kustomize build or helm template); inspect generated changes and validate schema/policy where available. Redact secret material from logs.
5. Check git diff and git diff --check; stage exact paths, not git add . by default. Commit/push only within user-authorized scope. Use PR review where required.
6. Verify controller observed revision, sync/reconciliation and resource health. If runtime hotfix is authorized, reconcile it back into Git and document drift.
7. Independently validate representative application behavior and regression risks; record rollback commit or revert plan.
## Output
Repository/branch/overlay, changed paths, rendered validation, commit/PR, reconciled revision, functional result, rollback and blockers. Do not claim deployed based only on a successful push.

## Drift and automation checks
For image changes inspect branch/path mappings and CI trigger filters, rendered digest and controller target revision before forcing sync. Compare other mappings only within requested scope. For maintenance record original auto-sync state and restore it; do not hide runtime-only patches or secret changes. For Ansible or other automation, verify inventory target, installed dependencies, syntax and dry-run capability before authorized execution; distinguish syntax/list-hosts from connectivity and functional success.

## Maintenance
Version: 0.2.0 (draft). Review quarterly; next target 2027-03-15. Promote only after owner approval and representative validation.
