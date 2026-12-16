---
name: messaging-cache-validation
description: Validate Kafka, Kafka Connect and Redis connectivity, authentication, authorization and recovery without false positives or secret exposure.
---
# messaging-cache-validation
## Dependencies
Load ../shell-evidence-collection/SKILL.md and ../network-diagnostics/SKILL.md.
## Workflow
1. Verify environment, client versions and supported flags, broker/listener or Redis endpoint, TLS/auth mode, expected identity and permitted test scope. Use protected client config or approved secret delivery; never place passwords in argv, logs or shell history. Avoid logging SCRAM configuration or decoded credentials.
2. Read-only inspect broker metadata, consumer groups, connector/task state or Redis ACL and persistence as authorized. Bound scans and output; check Redis CLI support before using SCAN TYPE. Do not use KEYS on a busy instance.
3. For authorized functional tests use isolated disposable topic/key and unique correlation ID; avoid production business data. Kafka: verify a fresh produced record is consumed with exact payload/correlation ID and expected partition/offset; recovery tests must prove fresh post-recovery delivery and intended group progress, not old buffered output. Bound wait and assert timeout/failure explicitly.
4. Kafka Connect: verify each expected worker and connector/task, REST access from intended allowed and denied sources, and end-to-end data/offset progress where applicable. A RUNNING status alone is not delivery.
5. Redis: test authorized operations using a unique expiring key, verify exact read value and delete only that key; test intended denied commands/unauthenticated connection where safe. Check ACL changes against existing client dependencies. Do not flush or restart shared instances without explicit approval.
6. Before auth or listener changes inventory clients and rollback, stage changes in approved order; validate intended access and negative cases from actual source. Restore temporary test artifacts and report untested paths.
## Output
Target, version, identity, expected/actual assertions, evidence, rollback and pending gaps. No PASS without exact matching evidence.
## Maintenance
Version: 0.2.0 (draft). Quarterly review; next target 2027-03-15.
