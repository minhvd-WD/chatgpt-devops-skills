---
name: postgresql-host-operations
description: Inspect or change PostgreSQL from an authorized host using temporary pgpass credentials, SQL evidence and independent validation.
---

# postgresql-host-operations

## Dependency
Load ../shell-evidence-collection/SKILL.md first.
## Workflow
1. Verify host/bastion, endpoint, port, database, login role, client version, TLS requirements and managed versus self-managed boundaries. Confirm permissions and intended read-only or write scope.
2. Reuse a valid evidence context. For new authentication, prefer existing approved secret delivery; otherwise create a temporary PGPASSFILE outside LOG_DIR with mode 0600. Prompt interactively without echo; escape colon and backslash. Never put passwords in command arguments, shell history, logs or Git.
3. Verify connection identity with current_database(), current_user, inet_server_addr(), inet_server_port() and version(). Do not dump sensitive data unnecessarily.
4. For inspection use psql -X -v ON_ERROR_STOP=1, bounded statement and lock timeouts, and a read-only transaction where supported.
5. For changes, establish current state, exact objects, impact, backup/rollback and required approval. Use transactions when supported; identify nontransactional operations explicitly. Avoid broad grants, superuser escalation and destructive defaults.
6. Capture sanitized SQL and output in LOG_DIR; preserve psql and tee failures. Verify independently with fresh queries and a representative application-role test. For access control test both intended allow and deny cases.
7. Clean up run-owned temporary credentials at operation closure or abort; retain only sanitized evidence.
## Example (Bash, read-only; set PGHOST, PGPORT, PGDATABASE, PGUSER and required TLS settings first)
```bash
(
  set -Eeuo pipefail
  set +x
  umask 077
  : "${LOG_DIR:?initialize evidence first}" "${PGHOST:?}" "${PGPORT:?}" "${PGDATABASE:?}" "${PGUSER:?}"
  PGPASSFILE=$(mktemp)
  export PGPASSFILE
  trap 'rm -f -- "$PGPASSFILE"' EXIT
  trap 'exit 130' INT
  trap 'exit 143' TERM
  chmod 600 "$PGPASSFILE"
  read -rs -p 'PostgreSQL password: ' password </dev/tty
  printf '\n' >/dev/tty
  escape_pgpass() { local v=$1; v=${v//\\/\\\\}; v=${v//:/\\:}; printf '%s' "$v"; }
  printf '%s:%s:%s:%s:%s\n' "$(escape_pgpass "$PGHOST")" "$(escape_pgpass "$PGPORT")" "$(escape_pgpass "$PGDATABASE")" "$(escape_pgpass "$PGUSER")" "$(escape_pgpass "$password")" >"$PGPASSFILE"
  unset password
  PGCONNECT_TIMEOUT=5 psql -X -w -v ON_ERROR_STOP=1 <<'SQL' 2>&1 | tee "$LOG_DIR/postgres-precheck.log"
BEGIN READ ONLY;
SET LOCAL statement_timeout = '15s';
SET LOCAL lock_timeout = '3s';
SELECT current_database(), current_user, inet_server_addr(), inet_server_port(), version();
COMMIT;
SQL
)
```
Do not enable shell tracing; verify the endpoint and TLS configuration before running. Managed database host-level checks belong to the provider unless explicitly authorized.
## Output
Verified target and identity, scope, SQL, validation, evidence paths, unresolved issues and rollback status.

## Multi-step credential lifecycle
- Reuse a verified existing approved PGPASSFILE for the same host/port/database/role on the same execution host. Check ownership, mode 0600, readability and connection identity without printing file contents. Never reuse for a different identity unless explicitly provisioned.
- For multi-step operations create a run-scoped private credential directory outside shared evidence, prompt once, retain the temporary passfile only for the active authorized run, and remove only files created by this run at closure or abort. Provide an explicit cleanup command; do not rely on a trap in a short-lived subshell for cross-turn persistence. For a one-shot probe use the example below.
- Use psql -w after valid passfile setup, not -W (which prompts again). Recheck target/role for each new connection. Do not delete existing user-managed credentials. Disable xtrace before reading credentials.
- For migrations verify backup archive readability and record restore plan before DDL; distinguish archive listing from tested restore. Check exact schema, objects, grants and representative app behavior after change. Restore original workload and reconciliation settings; record pending GitOps drift. For CDC verify fresh WAL/slot progress and downstream data, not only connector RUNNING.

## Maintenance
Version: 0.2.0 (draft). Review quarterly; next target 2027-03-15. Promote only after owner approval and representative validation.
