# ADR-0001: Critical: cost efficiency without weakened correctness

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Serverless shared infrastructure makes uncontrolled work a reliability and operating-cost risk.

## Decision

Conservative is the default; Aggressive explicitly reduces optional features and may refuse intake. Preserve security, durable acknowledgement, accepted-message recovery and retention obligations. Disable gratitude AI first. Use task-appropriate models, bounded context, indexed metadata and R2-backed canonical content. Keep Queues; never acknowledge data held only in DO memory.

## Alternatives

Rejected: unlimited work, mandatory expensive AI, global memory-only buffering and unannounced history deletion. Efficient bounded operation is preferred over optimisations that weaken correctness.

## Consequences

Aggressive can reduce availability and provider retries may expire. Tocyn controls are not a zero-bill guarantee; other account workloads, estimates and infrastructure overhead matter. Paid plans also have finite included allowances. D1 storage reduction does not eliminate row-operation cost.

## Implementation and validation

Acceptance tests and implementation tracking: [#50](https://github.com/nathcymru/Tocyn/issues/50), [#51](https://github.com/nathcymru/Tocyn/issues/51). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [queues](https://developers.cloudflare.com/queues/platform/pricing/)
- [d1](https://developers.cloudflare.com/d1/platform/pricing/)
- [doprice](https://developers.cloudflare.com/durable-objects/platform/pricing/)
- [dolife](https://developers.cloudflare.com/durable-objects/concepts/durable-object-lifecycle/)
- [r2](https://developers.cloudflare.com/r2/pricing/)
- [ai](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- [models](https://developers.cloudflare.com/workers-ai/models/)
- [cpu](https://developers.cloudflare.com/workers/platform/limits/)

[ADR index](Architecture-decision-records)
