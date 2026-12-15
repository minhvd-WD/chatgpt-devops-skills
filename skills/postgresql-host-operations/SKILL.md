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
7. Clean up temporary credentials even on failure; retain only sanitized evidence.
## Example (Bash, read-only; set PGHOST, PGPORT, PGDATABASE, PGUSER and required TLS settings first)
```bash
(
  set -Eeuo pipefail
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

## Maintenance
Version: 0.1.0 (draft). Review quarterly; next target 2027-03-15. Promote only after owner approval and representative validation.
