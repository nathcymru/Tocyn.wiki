# ADR-0009: Normalized events and reliable delivery

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Vendors use different payloads, authentication and conversation models; queue retries can duplicate and reorder work.

## Decision

Use typed verification contexts and normalize unknown payloads to zero or more versioned events. Persist IDs as strings. D1 stores scoped relationships and state; R2 stores canonical bodies/media. Transactionally record outbound intent with source writes, dispatch through Queues, and retain recoverable journal/outbox state.

## Alternatives

Rejected one-event-per-request assumptions, fabricated email identities, unguarded check-then-write routing and direct unrecorded vendor sends from ticket mutations.

## Consequences

Adapters handle lifecycle/status events and provider-specific acknowledgements. Quarantine poison messages without blocking batches; retry transient failures within budget, then inspect/replay DLQ state. External exactly-once delivery cannot be promised where provider support is absent.

## Implementation and validation

Acceptance tests and implementation tracking: [#51](https://github.com/nathcymru/Tocyn/issues/51), [#52](https://github.com/nathcymru/Tocyn/issues/52), [#53](https://github.com/nathcymru/Tocyn/issues/53), [#54](https://github.com/nathcymru/Tocyn/issues/54), [#55](https://github.com/nathcymru/Tocyn/issues/55), [#56](https://github.com/nathcymru/Tocyn/issues/56). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [delivery](https://developers.cloudflare.com/queues/reference/how-queues-works/)
- [queues](https://developers.cloudflare.com/queues/platform/pricing/)
- [crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)

[ADR index](Architecture-decision-records)
