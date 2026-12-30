---
name: postgresql-host-operations
description: Run PostgreSQL migrations or inspections from an authorized host. Resolve app credentials from Kubernetes Deployment references without prompting.
---

# postgresql-host-operations

## Dependency
Load ../shell-evidence-collection/SKILL.md first.
## Workflow
1. Verify host/bastion, endpoint, port, database, login role, client version, TLS requirements and managed versus self-managed boundaries. Confirm permissions and intended read-only or write scope.
2. Reuse RUN_ID and LOG_DIR. Follow the credential sequence below before generating any SQL or backup commands. Never request a password in chat or prompt by default.
3. Run the identity probe below. Compare results with the expected database, role, server and approved routing. Stop on mismatch. For inspection keep queries bounded and read-only.
4. For migrations pin the source revision and SQL checksum. Check schema, migration history, prerequisites, affected objects, grants and business invariants. Stop on unexpected or partially applied state.
5. Require change authorization, a fresh protected backup and a rollback plan before writes. Check pg_dump -w -Fc success and pg_restore --list against expected objects. Archive listing does not prove restore success. Recheck identity and checksum immediately before applying. Use psql -X -w -v ON_ERROR_STOP=1 with bounded locks and a transaction where compatible. Plan nontransactional steps separately.
6. Verify independently via fresh queries, migration history, expected data mappings, grants and an app-role smoke test. Check allow and deny for access changes. Restore any paused workloads and reconciliation. Record drift. For CDC verify fresh WAL/slot progress and downstream data.
7. Preserve sanitized evidence and pipeline failures. Clean up run-owned credentials on closure or abort.

## Credential sequence for host operations
- First reuse a valid approved PGPASSFILE on this host for this exact target and role. Verify owner, regular file, mode 0600 and readability. Never print it. If unavailable for a cluster-backed app, start with Deployment discovery before asking the operator for anything.
- Pin kube context, namespace, Deployment and container from current evidence. Verify the active rollout. Inspect only relevant references and non-sensitive target fields. Trace the app's actual DB settings (including DB_PASSWORD or a connection URI). Explicit env wins over envFrom. Apply prefixes and use the last source defining the effective key. Follow secretKeyRef or configMapKeyRef and both Secret and ConfigMap imports. A Secret's existence alone proves nothing. Stop on unresolved overrides, conflicting app settings or uncertain runtime state.
- Match host, port, database and login to the approved migration target before using credentials. For Service DNS versus direct IP verify namespace, Service port, target port and ready EndpointSlice address. Require independent routing evidence for proxies. Preserve TLS verification. Never substitute a privileged role.
- Use approved local delivery for the selected key only. Keep values and URIs out of chat, stdout, argv, history, evidence and Git. Disable tracing and bypass tee during delivery. Never dump resources or enumerate unrelated secrets. Flag plaintext ConfigMap storage separately. If blocked by RBAC, missing keys, ambiguous mapping or failed authentication, stop and report the missing reference or access. Request approved provisioning, never a password.
- For a new passfile use a private run directory outside LOG_DIR, umask 077 and mode 0600. Bind the exact client connection tuple, escape backslashes and colons, reject line breaks and wildcards in match fields. Unset PGPASSWORD. Keep the file across precheck, backup, apply and postcheck. Recheck identity on reconnect. Include cleanup for only the new file and directory in the runbook, never delete an existing passfile.

## Identity probe
Run after confirming PGHOST, PGPORT, PGDATABASE, PGUSER, TLS and the exported PGPASSFILE.
```bash
(
  set +x
  set -euo pipefail
  unset PGPASSWORD
  : "${LOG_DIR:?}" "${PGHOST:?}" "${PGPORT:?}" "${PGDATABASE:?}" "${PGUSER:?}" "${PGPASSFILE:?}"
  PGCONNECT_TIMEOUT=5 psql -X -w -v ON_ERROR_STOP=1 <<'SQL' | tee "$LOG_DIR/postgres-precheck.log"
BEGIN READ ONLY;
SET LOCAL statement_timeout = '15s';
SET LOCAL lock_timeout = '3s';
SELECT current_database(), current_user, inet_server_addr(), inet_server_port(), version();
COMMIT;
SQL
)
```

## Output
Report verified target, credential reference only, scope, backup and rollback status, validation, evidence paths and unresolved issues.

## Maintenance
Version: 0.3.0 (draft). Review quarterly; next target 2027-03-15. Promote only after owner approval and representative validation.
