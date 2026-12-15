---
name: shell-evidence-collection
description: Prepare reproducible shell execution with secure logs, run identifiers and reliable exit status.
---

# shell-evidence-collection

## Workflow
1. Verify execution host, shell, privileges, target and available tools. Label local versus remote commands.
2. Reuse the current day tmux session and existing RUN_ID/LOG_DIR for the same operation; create a distinct run for a new operation. Do not invent session names: inspect tmux ls first.
3. On Bash, initialize a private directory using umask 077, RUN_ID based on operation and timestamp, and mktemp or mkdir with collision checks. Record timezone, hostname and sanitized target.
4. Separate precheck, change and validation logs. Use Bash with set -Eeuo pipefail where appropriate; use explicit conditionals for expected failures. Capture stderr with stdout via tee and preserve pipeline failure. Do not assume a Bash snippet works in zsh or sh.
5. Never log secrets, tokens, private keys, full environment dumps or sensitive query results. Disable xtrace; handle credentials outside logged pipelines. Limit log access and retention.
6. Stop on unexpected failure; report completed steps and remaining state. Verify resulting state independently.
## Example (Bash, read-only)
```bash
set -Eeuo pipefail
umask 077
RUN_ID="diagnostics-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$HOME/devops-evidence"
LOG_DIR=$(mktemp -d "$HOME/devops-evidence/$RUN_ID.XXXXXX")
export RUN_ID LOG_DIR
printf 'RUN_ID=%s\nLOG_DIR=%s\n' "$RUN_ID" "$LOG_DIR"
{
  date -Iseconds
  hostname
  uptime
} 2>&1 | tee "$LOG_DIR/precheck.log"
```
Adapt to the verified OS and shell. A successful pipeline is not functional validation.
## Output
Target, phase, copyable commands, expected evidence, actual result when supplied, RUN_ID and LOG_DIR. Keep commands sequential when later steps depend on earlier output.

## Maintenance
Version: 0.1.0 (draft). Review quarterly; next target 2027-03-15. Promote only after owner approval and representative validation.
