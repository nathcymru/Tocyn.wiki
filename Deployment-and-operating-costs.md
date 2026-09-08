> **Approved roadmap update — 8 September 2026:** The [architectural roadmap](Approved-architectural-roadmap) and [migration record](Backlog-migration-2026-09-08) supersede earlier version-based scheduling and overlapping issue ownership below. Historical text/evidence is preserved. #49 has no architectural milestone; releases/deployments remain separate.

# Deployment and operating costs

The application aims to make practical use of Cloudflare's free allowances and avoid server administration. Charges depend on workload, enabled services and current provider terms.

Follow the versioned [deployment guide](https://github.com/nathcymru/Tocyn/blob/main/docs/deployment.md). It still uses inherited Luminatick resource names and Resend for outbound email. Cloudflare-native replacement is targeted for v0.3.0.

Before a real deployment, establish:
- Separate development and production resources and credentials.
- The service limits and usage controls for enabled integrations.
- Tested authentication email, replies and failure handling.
- Backup, restore, migration and rollback procedures.
- The security and tenant-isolation status of the exact version deployed.

These operational checks are work to complete, not guarantees supplied by an early-development repository. The public project's Web3Forms contact form is outside the application deployment.


## Accepted omnichannel and cost-governance decisions

The 8 September 2026 [omnichannel roadmap](Omnichannel-implementation-roadmap) adds cost-policy contracts in v0.1.0 and six dependent channel specifications in v0.3.0. See the [accepted ADRs](Architecture-decision-records), [#49](https://github.com/nathcymru/Tocyn/issues/49) and [#50](https://github.com/nathcymru/Tocyn/issues/50). These are planned features, not production readiness claims; existing privacy/email objectives and deployment gates remain in force.
