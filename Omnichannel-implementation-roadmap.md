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
