# ADR-0007: One active direct-message ticket and conservative gratitude handling

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Linear chats contain message bursts, while reopening a historic issue can distort workflow and metrics.

## Decision

Maintain one active ticket per tenant/connection/conversation context; resolve/close clears the mapping atomically. Unique constraints and conditional creation prevent racing duplicate tickets. Retain last-closed reference. Persist new messages first; narrowly recognised gratitude within 24h may append as an attributed note without reopening or alerting.

## Alternatives

Rejected ticket-per-message and unconditional reopening of the last ticket. Sentiment positivity is not evidence that no support request exists.

## Consequences

Attachments, ambiguity, unsupported language, tight budgets or model failure produce normal new-ticket work. Gratitude is the first optional AI feature shed. Record decisions and allow agent recovery. Separate group/topic/private contexts; no shared active mapping based only on sender ID.

## Implementation and validation

Acceptance tests and implementation tracking: [#51](https://github.com/nathcymru/Tocyn/issues/51), [#50](https://github.com/nathcymru/Tocyn/issues/50), [#55](https://github.com/nathcymru/Tocyn/issues/55), [#56](https://github.com/nathcymru/Tocyn/issues/56). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [models](https://developers.cloudflare.com/workers-ai/models/)
- [ai](https://developers.cloudflare.com/workers-ai/platform/pricing/)

[ADR index](Architecture-decision-records)
