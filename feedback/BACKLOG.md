# Sanitized skill feedback
2026-12-16 retrospective (historical conversation excerpts, not complete tool traces). No internal identifiers or raw logs.
| Finding | Mitigation in v0.2.0 | Validation |
|---|---|---|
| Wrong repository alias | Canonical registry entrypoint | Fresh-thread test pending |
| Terminal multiplexer absent | Capability check and fallback | Pending |
| Repeated credential setup | Run-scoped reuse and cleanup | Pending |
| Shell/heredoc mismatch | Explicit shell and portability | Pending |
| Unsupported CLI flags | Version/capability checks | Pending |
| False consumer recovery success | Fresh correlated message assertion | Pending |
| Authentication secret exposure risk | No arguments/logging/xtrace secrets | Pending |
| Automation and reconciliation status overclaim | Separate syntax, rollout and function | Pending |
Keep entries generic; owner approves public publication. Review quarterly.
