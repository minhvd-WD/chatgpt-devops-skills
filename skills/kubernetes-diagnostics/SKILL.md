---
name: kubernetes-diagnostics
description: Diagnose Kubernetes workloads, networking, RBAC and control-plane symptoms with explicit context and evidence.
---

# kubernetes-diagnostics

## Dependency
Load ../shell-evidence-collection/SKILL.md.
## Workflow
1. Verify kubeconfig context, cluster identity, namespace, resource names, authorization and client/server versions. Use explicit kubectl --context and -n for namespaced resources.
2. Start read-only: workload status, desired/ready/available counts, conditions, events, relevant pod descriptions and bounded logs. Avoid Secret contents and redact sensitive logs.
3. Trace dependencies only as warranted: Service selectors, EndpointSlices, DNS, network policy, ingress, storage, scheduling and resource pressure. Check RBAC with kubectl auth can-i; impersonation only when authorized.
4. Separate observed facts from hypotheses. Request the next discriminating check rather than generating a large unrelated audit.
5. Before mutations identify GitOps ownership, blast radius, exact resources, rollback and required approval. Prefer declarative changes; avoid ad hoc restarts or deletes as diagnosis.
6. Verify rollout, readiness and actual request/data path from a representative client. For RBAC validate allow and deny cases. Do not equate Running or rollout success with service health.
## Example checks
Use kubectl --context "$CTX" -n "$NS" get deploy,sts,pods -o wide; get events with bounded scope; logs with --since and --tail. Inspect only the affected workload and choose dependency checks based on results.
## Output
Context, symptoms, verified evidence, probable cause with confidence, next action, functional validation and evidence references.

## Reconciliation evidence
Check desired image digest, deployment template, actual pod image IDs, observed generation and controller revision when relevant. Capture original replica counts and reconciliation settings before maintenance, restore them explicitly and verify. Separate controller health, rollout success and application-level validation; report untested layers.

For desired replicas of zero, report SKIPPED_SCALED_ZERO and keep functional status unknown. If the image lacks a shell, inspect status, logs and endpoint responses. A failed diagnostic command alone says nothing about application health.

## Maintenance
Version: 0.4.0 (Approved). Scope: Read-only workload, image and rollout diagnosis. Other procedures remain Draft. Review by 2027-03-15.
