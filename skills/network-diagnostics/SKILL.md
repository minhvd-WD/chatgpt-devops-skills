---
name: network-diagnostics
description: Isolate DNS, routing, TCP, TLS, proxy, VPN and application-path failures from the actual source.
---

# network-diagnostics

## Dependency
Load ../shell-evidence-collection/SKILL.md.
## Workflow
1. Identify actual source host/pod, destination hostname/IP, protocol, port, direction and expected behavior. Verify network namespace and whether NAT/proxy/VPN is involved.
2. Compare direct DNS query with system/application resolver; record answers, resolver, TTL and relevant split-DNS behavior. Do not assume DNS is the cause.
3. Inspect route and source IP, then bounded TCP connectivity tests. ICMP success is not TCP or application success.
4. Validate TLS with expected SNI and certificate verification; use curl --resolve for controlled DNS bypass, not as proof that DNS works. Avoid disabling TLS verification by default.
5. Trace proxy/backend status, timing, connection termination and upstream logs. For VPN verify selectors, routing, firewall and return path; use authorized narrow packet capture with bounded count/time only when necessary.
6. Compare expected and actual source/destination observations; isolate failing layer before changes. Avoid broad firewall rules, scans or route modifications without scope and approval.
7. Re-test from the original source using the real hostname/protocol and representative application request; confirm negative cases where access restrictions are intended.
## Output
Source → destination path, layer-by-layer evidence, verified failure boundary, next discriminating test, change/rollback if needed, functional result and evidence references.

## Capability and negative tests
Check installed client version and supported flags before generating commands; avoid assuming GNU options on macOS. A timeout is evidence only from the named source and path; distinguish expected access denial from unrelated routing or DNS failure. Use bounded positive and negative probes and assert expected response, not merely exit status.

Record source, destination, expected result and observed response per test. If a denial could be a connectivity fault, cross-check a known allowed path and policy evidence before reporting enforcement.

## Maintenance
Version: 0.4.0 (Approved). Scope: Bounded connectivity and application checks on authorized paths. Other procedures remain Draft. Review by 2027-03-15.
