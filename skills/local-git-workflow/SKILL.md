---
name: local-git-workflow
description: Inspect, patch and validate local Git checkouts, including multi-repo and multi-branch CI work on macOS.
---

# Local Git workflow

Load ../shell-evidence-collection/SKILL.md and ../../PROTOCOL.md. Preserve the user's model and thinking level.

## Locate and verify
- Use the specified checkout first. On the user's Mac start under "$HOME/Desktop/Github". Prefer existing GitHub Desktop HTTPS access. Do not assume gh, SSH keys or GNU utilities. If the Mac is inaccessible, provide a pasteable local command and wait for sanitized results. A remote API or cloud checkout cannot verify local changes.
- Reuse RUN_ID and LOG_DIR outside the checkout. Set REPO to the exact directory. If unknown, list immediate candidate directories only. Stop on ambiguous matches. Use this read-only probe per repo.

```bash
(
  set -eu
  cd "${REPO:?set checkout path}"
  root=$(git rev-parse --show-toplevel)
  test "$(pwd -P)" = "$(cd "$root" && pwd -P)" || exit 2
  git --no-optional-locks status --short --branch
  git rev-parse --verify HEAD
  git remote
  git worktree list
)
```

- Verify fetch and push owner/repo locally without printing credentials or raw remote URLs. Check applicable AGENTS.md, upstream, intended base and target branch. Treat remote-tracking refs as cached. When network access is in scope verify the exact branch with git ls-remote --exit-code and fetch only the required ref before branching. Stop on drift or missing refs. Detached HEAD requires an explicit base before edits.

## Change and validate
- For each repo record path, base SHA, branch, initial staged/unstaged/untracked state and allowed files. Keep unrelated edits intact. For overlapping edits or multiple target branches prefer separate new worktrees from each verified base. Never automatically stash, clean, reset, force-push or switch a dirty checkout.
- For command-only requests give the next local block only. Do not perform remote writes. Otherwise apply the smallest authorized patch. Verify expected matches before edits and stop on mismatch. Keep shared template changes separate from consumer changes.
- Review changed paths, untracked files and scoped diff. Run git diff --check and relevant project checks (e.g. actionlint and positive/negative service selection cases). Preserve failures. Stage only approved paths or hunks and inspect the entire staged diff including git diff --cached --check before committing. Stop if unrelated staged content would be included.
- Commit and publish only within requested scope. Before push recheck destination and expected remote SHA. Use an explicit refspec and verify the resulting remote SHA. Track local tests, push, PR, CI and deployment independently per branch. For GitOps reconciliation load ../gitops-change/SKILL.md.
- Report verified SHA, changes, checks, outstanding failures, evidence and next step per checkout. For rollback preserve user edits and revert only authorized changes. Retain active worktrees for continuation.

## Maintenance
Version: 0.1.0 (draft). Review by 2027-03-31 after representative local runs.
