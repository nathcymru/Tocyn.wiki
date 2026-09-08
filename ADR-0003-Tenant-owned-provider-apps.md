# ADR-0003: Tenant-owned provider applications for v1

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Tocyn must support independent deployments without relying on centrally operated vendor applications.

## Decision

Tenants provision their own apps/bots and supply encrypted credentials through guided setup. Generate Slack manifests and Teams app packages. Central marketplace distribution, Slack install OAuth and Meta Embedded Signup are deferred for v1.

## Alternatives

Considered centrally managed apps and dual-mode onboarding. Both increase credential/routing/distribution scope; choose tenant-owned first.

## Consequences

Tenant administrators bear setup, consent and provider-account obligations. Tenant ownership does not universally remove vendor approvals. Do not cite an unverified three-month review duration or mandatory Teams manifest version as justification. Add central distribution later through a new ADR.

## Implementation and validation

Acceptance tests and implementation tracking: [#53](https://github.com/nathcymru/Tocyn/issues/53), [#54](https://github.com/nathcymru/Tocyn/issues/54), [#55](https://github.com/nathcymru/Tocyn/issues/55), [#56](https://github.com/nathcymru/Tocyn/issues/56). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [slackdist](https://docs.slack.dev/app-management/distribution/)
- [consent](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/channel-messages-for-bots-and-agents)
- [metaapi](https://www.postman.com/meta/whatsapp-business-platform/documentation/wlk6lh4/whatsapp-cloud-api)
- [telegram](https://core.telegram.org/bots/api)

[ADR index](Architecture-decision-records)
