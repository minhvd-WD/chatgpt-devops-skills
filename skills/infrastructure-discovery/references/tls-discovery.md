# TLS discovery

Apply the infrastructure-discovery workflow to certificate sources, deployments and active TLS consumers. This reference is not a renewal or rotation procedure.

## Scope and source selection
Identify authorized zones, environments, hosts/clusters, service protocols, stores and vantage points. Cover internal and external endpoints, TLS termination, passthrough and re-encryption only where relevant. Start from existing inventory, DNS, service registries, cloud/API metadata and desired configuration. DNS names are candidates, not proof of TLS endpoints; a VIP may conceal multiple termination points.

Use only detected collectors:
- Naming: authoritative/public/private DNS, registries and existing records.
- Certificate sources: managed CA metadata, ACME client inventory, internal PKI, approved secret-store metadata or known certificate files.
- Consumers: LB/proxy listeners, ingress/gateway/controller resources, app TLS configuration, keystore references and managed cloud services.
- Runtime: bounded authorized TLS handshake using the correct protocol, port, SNI and trust context; record source, resolved/connected address and time. Do not assume HTTPS for all TLS.

Inspect resource schemas and exact references before extraction. Certificate fields vary even within a platform; Kubernetes Secret type or controller-specific field names cannot be assumed. Prefer public certificate metadata or already-authorized certificate-only views and live probes. Do not dump or list secret payloads. If the only interface returns an entire secret object, require explicit authorization for that exact resource; process only the certificate field in memory without exposing/persisting other fields, or mark unavailable. Do not retrieve keys for discovery.

## Normalize and correlate
Keep distinct entity IDs and source references:
- Managed certificate definition: stable logical ID, expected names, issuance/renewal method and owner only when verified. Do not use issuer DN alone to infer renewal ownership.
- Certificate version: SHA-256 fingerprint of leaf DER, serial, issuer, subject, SANs, notBefore/notAfter; chain metadata when available. A renewed certificate has a new fingerprint, not necessarily a new managed definition.
- Consumer: scope-qualified ID, resource type, location and config reference.
- Deployment: consumer + configured/store reference + certificate version (or unknown); preserve separate installations of identical fingerprints.
- Endpoint: hostname/port/protocol, routing context and associated consumer when verified.
- Observation: endpoint, source/vantage point, SNI or protocol variant, served leaf fingerprint, validity/hostname/trust/chain assertions, timestamp, evidence.
- Finding: type, affected IDs, observed versus expected, severity or priority where supported, confidence and next verification.

Trace actual termination points. A public edge observation alone cannot establish origin certificates, other replicas or internal routes. Compare desired, stored and served fingerprints for the intended termination point; distinguish stale deployments from intended alternatives or unknown mapping. Do not equate a successful handshake with trust or hostname verification. For wildcard/multi-SAN, check expected names using the relevant client verification rules. For mTLS, do not bypass authentication or use unauthorized client credentials.

## Closure and follow-up
Report known sources, checked scope and unverified gaps, certificate versions, deployment/consumer/endpoint counts separately, and renewal/expiry findings. Identify inaccessible hosts/stores, ambiguous routing, unknown ownership, unprobed endpoints, intended exceptions and fingerprint mismatches. Keep all evidence private and supply only sanitized metadata; no renewal, distribution, reload or remediation.

For incremental discovery, compare stable managed definitions and scoped consumers to prior baseline, then compare certificate versions and runtime observations. Refresh expiring/changed deployments and coverage gaps; retain previously verified records with timestamps, not as fresh proof.

This reference defines a conceptual inventory model, not a CLM product import API or an executable universal collector.
