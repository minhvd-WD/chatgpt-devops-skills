---
name: infrastructure-discovery
description: Build or refresh a verified read-only infrastructure inventory, dependency map or change baseline across cloud, bare metal, VMs, Kubernetes, networks and TLS. Use for brownfield discovery, migration assessment, coverage and drift analysis; not for provisioning or remediation.
---

# infrastructure-discovery

## Dependencies
Load [shell evidence collection](../shell-evidence-collection/SKILL.md) once. Load [network diagnostics](../network-diagnostics/SKILL.md) for authorized path probes and [Kubernetes diagnostics](../kubernetes-diagnostics/SKILL.md) for applicable workload/context checks. Respect each dependency's scope. For certificate inventory, load [TLS discovery](references/tls-discovery.md).

## Workflow
1. **Scope:** Bind the objective, resource types, environment, authorized boundaries, source/vantage point and required coverage. Reuse valid inventory, access, session and run context. Define what would make discovery sufficient; ask only for missing material inputs.
2. **Detect:** Prefer existing inventory, CMDB, IaC/GitOps, provider APIs and runtime configuration. Verify available access, installed tools, versions, schemas, pagination and scope before choosing collectors. Do not assume a provider, path, resource name, secret schema or network topology.
3. **Collect:** Select the smallest relevant source set; group independent reads into bounded batches. Collect resource metadata and observed relationships, normalize at the source, preserve errors and provenance. Check API pagination, limits and scopes; distinguish an empty result from failure or missing permission. Do not indiscriminately scan networks, filesystems or secrets.
4. **Correlate:** Use stable, scope-qualified resource identifiers; deduplicate observations, not distinct deployments. Keep configured/desired, stored and live/observed state separate. Link records with explicit evidence; mark inferred, ambiguous or unmatched relationships. Record time and source for each observation.
5. **Validate:** Verify representative or required runtime assertions from appropriate authorized vantage points. Track expected versus checked scope, failures, inaccessible sources and unknowns. A successful collection or configuration lookup does not prove full coverage or live behavior. Stop when scope is sufficiently covered or remaining gaps require access/decisions; do not silently expand it.

## Evidence and output
- Reuse RUN_ID/LOG_DIR per shell skill. Keep permitted raw evidence privately at the source; normalize into JSON/CSV/NDJSON as useful. Avoid new scripts/frameworks when existing tools suffice.
- Minimal record: scoped resource ID, kind, environment, source, observed_at, non-secret attributes, evidence reference; relationship: source ID, target ID, type, certainty/evidence. Record expected/observed assertion and vantage point for runtime checks.
- Return inventory and relationships, coverage by source/resource type, findings, unresolved gaps and next action. Use compact CONTEXT / SUMMARY / ANOMALIES / EVIDENCE; no raw dumps in chat or public repository.
- Label result COMPLETE_WITHIN_SCOPE, COMPLETE_WITH_OPEN_FINDINGS, or PARTIAL; use UNKNOWN for unverified claims. Report denominator unknown when expected population is unknown. Record selected references and dependencies truthfully.

## Incremental discovery
Use a valid prior baseline for the same scope and schema; refresh stale, changed, failed or previously inaccessible sources plus enough unchanged context to validate relationships. Record baseline revision/time, added/modified/missing records and coverage changes. Do not report deletion solely from an incomplete, failed or narrower read. Escalate to a new baseline if scope/schema changes materially.

## Safety
Read-only; no infrastructure changes or broad scans without separate authorization. Prefer metadata and least-privilege access; never capture or share credentials, private keys, full secret objects or unsanitized sensitive logs. Keep the user's selected thinking level; follow PROTOCOL.md. A Draft opt-in is not access or change authority.

## Maintenance
Version: 0.1.0 (Draft). Scope: Bounded inventory and dependency discovery; TLS reference included. Live cross-platform validation pending. Review by 2027-03-29.
