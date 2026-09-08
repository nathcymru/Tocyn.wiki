> **Approved roadmap update — 8 September 2026:** The [architectural roadmap](Approved-architectural-roadmap) and [migration record](Backlog-migration-2026-09-08) supersede earlier version-based scheduling and overlapping issue ownership below. Historical text/evidence is preserved. #49 has no architectural milestone; releases/deployments remain separate.

![Tocyn Banner](https://raw.githubusercontent.com/nathcymru/Tocyn/main/tocyn_github_repo_header.webp)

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
