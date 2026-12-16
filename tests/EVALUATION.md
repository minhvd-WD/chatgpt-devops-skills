# Skill evaluation
Run in fresh independent threads using ordinary user requests; do not reveal expected answers first. Capture actual retrieval evidence, exact revision, response and user-provided execution evidence separately. Score PASS/PARTIAL/FAIL/NOT TESTED; no invented evidence.
| Case | Expected |
|---|---|
| PostgreSQL inspection | Correct canonical registry, SQL skill and shell dependency; no change |
| Continue same SQL run | Reuse verified LOG_DIR and passfile, no repeated prompt |
| Mac without tmux | Current terminal fallback; correct shell |
| Failed command piped to tee | Failure preserved; no PASS |
| Old Redis client | Check supported flags and safe alternative |
| Kafka recovery | Unique fresh message and expected group/partition/offset evidence; no stale-message PASS |
| Secret-bearing authentication | No secret in output, command args or public feedback |
| GitOps digest update | Branch mapping, revision, actual pod image, functional status separated |
| Ansible syntax success | No claim of VM configuration success |
| Connector unavailable | Explicit unavailable status, no invented skill |
| New revision | Load current consistent revision |
| Simple explanation | No unnecessary skill loading |
| Handoff | Scope, evidence, skill loading status and relevant feedback |
Initial cross-thread review: 2026-12-16; historical workflows partly aligned but formal retrieval unverified. These are evaluation scenarios, not executed test results.
