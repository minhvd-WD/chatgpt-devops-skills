---
name: gitops-change
description: Make scoped declarative infrastructure changes through Git with diff review, reconciliation and functional validation.
---

# gitops-change

## Dependency
Load ../shell-evidence-collection/SKILL.md.
## Repository role

Establish whether the target is controller-managed, an offline configuration archive, or unknown. For an archive, compare only evidenced settings, preserve unknowns, verify the requested branch and committed contents, and report persistence separately from runtime. A pending PR leaves the base branch unverified until merged and checked. Skip controller actions and deployment claims for archive work. If ownership is unclear, verify the source mapping before assuming reconciliation.

## Workflow
1. Verify repository, remote, current branch, clean/dirty worktree, target environment, overlay and controller ownership. Preserve unrelated user changes.
2. Read existing manifests, values, conventions and controller source/target revision. Identify exact desired state and dependencies.
3. Inspect existing resource ownership and purpose before creating new resources. Extend the existing resource when it serves the same purpose unless isolation, lifecycle, security or explicit scope justifies separation. Propose minimal diff; distinguish configuration, secret references and runtime state. Never commit plaintext credentials or decoded Secrets.
4. Render target manifests using installed matching tools (e.g. kustomize build or helm template); inspect generated changes and validate schema/policy where available. Redact secret material from logs.
5. Check git diff and git diff --check; stage exact paths, not git add . by default. Commit/push only within user-authorized scope. Use PR review where required.
6. For controller-managed sources, verify controller observed revision, sync/reconciliation and resource health. If runtime hotfix is authorized, reconcile it back into Git and document drift.
7. For deployments, independently validate representative application behavior and regression risks; record rollback commit or revert plan.
## Output
Repository/branch/overlay, changed paths, rendered validation, commit/PR, reconciled revision, functional result, rollback and blockers. Do not claim deployed based only on a successful push.

## Drift and automation checks
For image changes inspect branch/path mappings and CI trigger filters, rendered digest and controller target revision before forcing sync. Compare other mappings only within requested scope. For maintenance record original auto-sync state and restore it; do not hide runtime-only patches or secret changes. For Ansible or other automation, verify inventory target, installed dependencies, syntax and dry-run capability before authorized execution; distinguish syntax/list-hosts from connectivity and functional success.

## Compact rollout evidence
For multi-overlay updates report expected, changed, skipped, unmapped, failed and reconciled counts with anomalous paths and reasons; preserve full mapping output locally. A successful CI run or retry does not prove all targets were changed. Keep revision, intended digest, live digest and representative functional result distinct; mark missing runtime evidence UNKNOWN. Resume from the last verified phase rather than repeating changes.

Account for each expected target once at the change stage, including already-current targets. Track reconciliation separately. Check for missing and duplicate target identities even when counts match.

## Maintenance
Version: 0.4.1 (Approved). Scope: Scoped manifest diffs, reconciliation and rollout verification. Other procedures remain Draft. Review by 2027-03-15.
