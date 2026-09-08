> **Approved roadmap update — 8 September 2026:** The [architectural roadmap](Approved-architectural-roadmap) and [migration record](Backlog-migration-2026-09-08) supersede earlier version-based scheduling and overlapping issue ownership below. Historical text/evidence is preserved. #49 has no architectural milestone; releases/deployments remain separate.

# Architecture and tenant isolation

The inherited code has an agent dashboard, customer portal, widget and Worker backend. Its configuration includes D1, R2, Durable Objects, Workers AI, Vectorize and Workflows.

Tocyn's direction is a Cloudflare-only application architecture with multi-tenant operation. A public project contact page using Web3Forms is separate from that application.

## Isolation work

Tenant boundaries must be reviewed across authentication, membership, database reads and writes, storage keys, real-time events, background tasks, email, API keys and AI retrieval. A trusted tenant context must be enforced through each operation.

[Issue #19](https://github.com/nathcymru/Tocyn/issues/19) tracks the design and cross-tenant regression tests. This page does not claim those controls are already complete.

## Privacy metadata

FidesLang work starts with an inventory of applicable data and processing boundaries. v0.1.0 targets majority coverage; v0.2.0 targets all applicable areas and optional end-user capabilities. Disabling those capabilities must not disable access control or tenant isolation.


## Accepted omnichannel and cost-governance decisions

The 8 September 2026 [omnichannel roadmap](Omnichannel-implementation-roadmap) adds cost-policy contracts in v0.1.0 and six dependent channel specifications in v0.3.0. See the [accepted ADRs](Architecture-decision-records), [#49](https://github.com/nathcymru/Tocyn/issues/49) and [#50](https://github.com/nathcymru/Tocyn/issues/50). These are planned features, not production readiness claims; existing privacy/email objectives and deployment gates remain in force.
