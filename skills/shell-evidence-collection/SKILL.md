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
(
set -Eeuo pipefail
umask 077
RUN_ID="diagnostics-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$HOME/devops-evidence"
LOG_DIR=$(mktemp -d "$HOME/devops-evidence/$RUN_ID.XXXXXX")
RUN_ID=${LOG_DIR##*/}
export RUN_ID LOG_DIR
printf 'RUN_ID=%s\nLOG_DIR=%s\n' "$RUN_ID" "$LOG_DIR"
{
  date '+%Y-%m-%dT%H:%M:%S%z'
  hostname
  uptime
} 2>&1 | tee "$LOG_DIR/precheck.log"
)
```
This example is a one-shot isolated run; its exported variables do not persist in the parent shell. For interactive multi-step work initialize context in the verified parent shell without changing its global strict-mode flags. Adapt to the verified OS and shell. A successful pipeline is not functional validation.
## Output
Target, phase, copyable commands, expected evidence, actual result when supplied, RUN_ID and LOG_DIR. Keep commands sequential when later steps depend on earlier output.

## Execution context and portability
- Before initialization, inspect whether RUN_ID and LOG_DIR already exist, are nonempty, writable and correspond to the verified host/target/operation. Reuse only on a match; never overwrite prior logs. Use numbered or timestamped phase files.
- Inspect available shell/tools first (command -v bash tmux and relevant clients). If tmux is missing, use the current terminal; do not require installation. Bash-only blocks must explicitly run under Bash; avoid pasting strict-mode setup into the user's interactive shell.
- Keep context in the current execution shell or a private non-secret context file; distinguish local Mac, remote host and container. Do not source unknown files. On resume check context, never blindly recreate it.
- For multi-command steps use a Bash subshell with pipefail and explicit failure handling; do not print PASS before actual assertions. Test tool flags against installed version/help. Never leak secrets through xtrace, command arguments, history, logs or pasted outputs. Use distinct evidence files and report failure status. Do not assume portable date flags.

## Compact evidence contract
- Keep full stdout/stderr, exact commands where safe, timestamps and exit codes in private LOG_DIR. Do not truncate the only copy. Redact secrets before capture and before sharing; never log credential files.
- Default chat output: CONTEXT (RUN_ID, target, LOG_DIR, phase), SUMMARY (counts/assertions/status), ANOMALIES (failed checks, unexpected rows, or NONE only after actual checks), EVIDENCE (local filenames and relevant bounded excerpts). Normally 30–80 lines or less; this is a soft budget, not a reason to omit failures. If summary generation fails, state UNKNOWN and retain raw evidence.
- Prefer one compact output-producing command block for a bounded phase; avoid repeated host discovery and setup when verified. Preserve original command and tee failure status even when emitting summaries. Do not ask user to paste full logs by default; request a specific file/range or diagnostic query if necessary.
- At phase boundaries carry forward the last verified result, unresolved hypotheses, temporary state, rollback and next step via the protocol checkpoint. Local evidence remains authoritative; chat summary is a navigation aid, not a replacement.
- Example response contract (illustrative, not execution evidence):
  CONTEXT: run=<id> target=<verified target> log=<path> phase=precheck
  SUMMARY: expected=3 checked=3 pass=2 fail=1
  ANOMALIES: check-3 timed out; cause unknown
  EVIDENCE: precheck.log; relevant error excerpt
  RESULT: FAIL; no mutation performed

## Maintenance
Version: 0.4.0 (Approved). Scope: Private evidence collection and run reuse. Other procedures remain Draft. Review by 2027-03-15.
