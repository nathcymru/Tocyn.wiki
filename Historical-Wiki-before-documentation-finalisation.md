# Historical Wiki presentation before documentation finalisation

**Historical — superseded presentation, retained as evidence.** The reviewed pages linked in the sidebar and the [approved architectural roadmap](Approved-architectural-roadmap) control current status and sequencing. Old version milestones and access limitations below are historical, not current implementation or permission claims. Original Git history is also preserved.


## Home

> **Approved roadmap update — 8 September 2026:** The [architectural roadmap](Approved-architectural-roadmap) and [migration record](Backlog-migration-2026-09-08) supersede earlier version-based scheduling and overlapping issue ownership below. Historical text/evidence is preserved. #49 has no architectural milestone; releases/deployments remain separate.

![Tocyn Banner](https://raw.githubusercontent.com/nathcymru/Tocyn/main/public/assets/brand/tocyn-github-repo-header.webp)

# Tocyn

[![License: MIT](https://shieldcn.dev/github/license/nathcymru/Tocyn.svg)](https://github.com/nathcymru/Tocyn/blob/main/LICENSE)
[![Cloudflare Workers](https://shieldcn.dev/badge/Cloudflare-Workers-F38020.svg?logo=cloudflare)](https://github.com/nathcymru/Tocyn/wiki/Architecture-and-tenant-isolation)
[![CI](https://shieldcn.dev/github/ci/nathcymru/Tocyn.svg)](https://github.com/nathcymru/Tocyn/actions/workflows/ci.yml)
[![CodeQL enabled](https://shieldcn.dev/badge/CodeQL-enabled-2088FF.svg?logo=github)](https://github.com/nathcymru/Tocyn/security/code-scanning)

Tocyn (Welsh for "ticket") is an open-source helpdesk being developed into a feature-rich, multi-tenant application on the Cloudflare serverless edge.

**Status: early development.** The inherited application provides the starting point. Multi-tenancy and the roadmap below are development targets, not a claim that tenant isolation has been independently verified. There is no stable Tocyn release yet.

Tocyn is a fork of [Luminatick by 05ng](https://github.com/05ng/luminatick), retained under the MIT licence with the original copyright notice.

## Start here

- [Trying Tocyn](https://github.com/nathcymru/Tocyn/wiki/Start-here)
- [Architecture and tenant isolation](https://github.com/nathcymru/Tocyn/wiki/Architecture-and-tenant-isolation)
- [Deployment and operating costs](https://github.com/nathcymru/Tocyn/wiki/Deployment-and-operating-costs)
- [Contributor guide](https://github.com/nathcymru/Tocyn/wiki/Contributor-guide)
- [Roadmap and releases](https://github.com/nathcymru/Tocyn/wiki/Roadmap-and-releases)

## Join the project

Questions and ideas belong in [Discussions](https://github.com/nathcymru/Tocyn/discussions).

Reproducible bugs and agreed development tasks belong in [Issues](https://github.com/nathcymru/Tocyn/issues).

Report vulnerabilities through our [private security reporting process](https://github.com/nathcymru/Tocyn/blob/main/SECURITY.md).

Documentation improvements are welcome through pull requests. The versioned documentation in the repository remains authoritative.

## Accepted omnichannel and cost-governance decisions

The 8 September 2026 [omnichannel roadmap](Omnichannel-implementation-roadmap) adds cost-policy contracts in v0.1.0 and six dependent channel specifications in v0.3.0. See the [accepted ADRs](Architecture-decision-records), [#49](https://github.com/nathcymru/Tocyn/issues/49) and [#50](https://github.com/nathcymru/Tocyn/issues/50). These are planned features, not production readiness claims; existing privacy/email objectives and deployment gates remain in force.


## Start-here

# Start here

## I want to try Tocyn

Begin with the [contributor guide](https://github.com/nathcymru/Tocyn/blob/main/CONTRIBUTING.md). Work in a development environment with synthetic data. Installation, local migrations and interface commands are documented there; a clean-checkout verification is tracked in [issue #20](https://github.com/nathcymru/Tocyn/issues/20).

Some inherited bindings contact remote services. Check configuration and potential charges before running integrations.

## I want to contribute

Choose a bounded issue, read its acceptance criteria and comment before starting substantial work. Documentation, accessibility testing, bug reproduction and code review are useful contributions even if you are new to Cloudflare.

## I am evaluating deployment

The [deployment guide](https://github.com/nathcymru/Tocyn/blob/main/docs/deployment.md) currently describes inherited behaviour, including Resend. It is not evidence that the multi-tenant target is production-ready. Check the roadmap and security status before using the project with real customer data.


## Architecture-and-tenant-isolation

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


## Roadmap-and-releases

> **Approved roadmap update — 8 September 2026:** The [architectural roadmap](Approved-architectural-roadmap) and [migration record](Backlog-migration-2026-09-08) supersede earlier version-based scheduling and overlapping issue ownership below. Historical text/evidence is preserved. #49 has no architectural milestone; releases/deployments remain separate.

# Roadmap and releases

There is no stable Tocyn release yet. The [versioned roadmap](https://github.com/nathcymru/Tocyn/blob/main/docs/roadmap.md) is authoritative.

| Target | Intended outcome |
| --- | --- |
| v0.1.0 | Repository/security foundations, coding standards and majority FidesLang coverage |
| v0.2.0 | Complete applicable FidesLang coverage and optional end-user capabilities |
| v0.3.0 | Cloudflare-native email replacing Resend |

See [open issues](https://github.com/nathcymru/Tocyn/issues) for work and acceptance criteria. These targets are not promised release dates.

Future release notes should state the exact version, delivered changes, known limitations, security fixes and migration steps. Audio/video, Signal and remote-support proposals remain subject to design and implementation work.


## Accepted omnichannel and cost-governance decisions

The 8 September 2026 [omnichannel roadmap](Omnichannel-implementation-roadmap) adds cost-policy contracts in v0.1.0 and six dependent channel specifications in v0.3.0. See the [accepted ADRs](Architecture-decision-records), [#49](https://github.com/nathcymru/Tocyn/issues/49) and [#50](https://github.com/nathcymru/Tocyn/issues/50). These are planned features, not production readiness claims; existing privacy/email objectives and deployment gates remain in force.


## Deployment-and-operating-costs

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


## Omnichannel-implementation-roadmap

> **Approved roadmap update — 8 September 2026:** The [architectural roadmap](Approved-architectural-roadmap) and [migration record](Backlog-migration-2026-09-08) supersede earlier version-based scheduling and overlapping issue ownership below. Historical text/evidence is preserved. #49 has no architectural milestone; releases/deployments remain separate.

# Omnichannel implementation roadmap

Accepted 8 September 2026; implementation pending.

Tracking issue: [#49](https://github.com/nathcymru/Tocyn/issues/49). Start with [#50](https://github.com/nathcymru/Tocyn/issues/50) (v0.1.0 cost-policy contracts), then [#51](https://github.com/nathcymru/Tocyn/issues/51). All six omnichannel specifications target the existing v0.3.0 milestone; dates are not promised.

- [#51](https://github.com/nathcymru/Tocyn/issues/51) — v0.3.0: establish shared omnichannel ingestion and delivery contracts
- [#52](https://github.com/nathcymru/Tocyn/issues/52) — v0.3.0: extend tenant API and implement reliable signed outbound webhooks
- [#53](https://github.com/nathcymru/Tocyn/issues/53) — v0.3.0: implement tenant-owned Slack support channels
- [#54](https://github.com/nathcymru/Tocyn/issues/54) — v0.3.0: implement tenant-owned Microsoft Teams support channels
- [#55](https://github.com/nathcymru/Tocyn/issues/55) — v0.3.0: implement tenant-owned WhatsApp Cloud API messaging
- [#56](https://github.com/nathcymru/Tocyn/issues/56) — v0.3.0: implement tenant-owned Telegram support messaging

The four vendor issues carry `help wanted`; their integration depends on stable shared contracts. Enterprise API extensions and vendor adapters use the shared outbox independently.

[Accepted ADRs](Architecture-decision-records). Preserve #18 Cloudflare email work, #19 tenant acceptance and #42 deployment gates; #48 governs UI primitives. Signal, LinkedIn, audio/video, RMM, centrally managed provider apps and WhatsApp templates are outside these six specifications.

