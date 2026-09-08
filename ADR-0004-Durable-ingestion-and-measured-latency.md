# ADR-0004: Durable raw ingestion and measured latency

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Provider callbacks require prompt responses, while database, media and AI work can fail or take longer.

## Decision

Authenticate exact raw bytes, obtain reserved admission capacity, durably record a bounded raw envelope and pending journal, publish a Queue pointer, then return the provider-specific acknowledgement. Normalize downstream. Keep recoverable journal state beyond Queue expiry. Measure the 50ms warm-path SLO separately from cold paths and external latency.

## Alternatives

Rejected: synchronous AI, reserialized signature input, universal HTTP 202, memory-only acknowledgement and an unconditional 50ms internet p99 gate.

## Consequences

Durable R2/journal writes add cost and latency that must be measured. Free Queue retention is 24 hours; successful acknowledgement cannot depend solely on that window. Worker timers advance around I/O and are not CPU profiling. No guarantee of instantaneous consumer pickup.

## Implementation and validation

Acceptance tests and implementation tracking: [#51](https://github.com/nathcymru/Tocyn/issues/51), [#50](https://github.com/nathcymru/Tocyn/issues/50). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [delivery](https://developers.cloudflare.com/queues/reference/how-queues-works/)
- [queues](https://developers.cloudflare.com/queues/platform/pricing/)
- [limits](https://developers.cloudflare.com/queues/platform/limits/)
- [cpu](https://developers.cloudflare.com/workers/platform/limits/)

[ADR index](Architecture-decision-records)
