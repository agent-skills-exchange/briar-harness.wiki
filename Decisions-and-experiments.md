# Decisions and experiments

This page records decision context, not work status. The owning issue carries progress, acceptance and evidence.

## Established direction

- Focus first on a containerised MVP for GM-facilitated evaluation and useful agentic tasks.
- Support a web workflow and an initial chat route; expand transports based on need.
- Keep one maintained source for each component and separate private operations from public product material.
- Reuse good existing technologies instead of recreating portals, agent engines or identity systems without evidence of a gap.
- Do not make the public release depend on constantly copying a changing personal skills collection.

## Proposed decisions still to validate

| Decision | Proposal | Evidence needed |
| --- | --- | --- |
| Portal/platform | Evaluate Baskule first; T3/OpenCode are constituent or fallback candidates | Selected-task results, access boundaries, deployment/recovery and maintenance assessment |
| Initial tenancy | One customer organisation per deployment | Personal/team access and cross-customer denial evidence |
| Runtime boundary | Docker packaging; choose LXC or VM by workload risk | Reviewed actual deployment and representative isolation tests |
| Model gateway | Evaluate OpenRouter with customer-specific access/policies | Scoped credentials, task quality, retention/fallback and usage attribution |
| Chat channel | Select one with the pilot facilitator | Actual customer workflow, identity linking and end-to-end task evidence |

These proposals are not live permissions or implemented controls. No dates, commercial promises or partner task assignments are implied.

## Upstream-first evaluation — 18 November 2026

**Problem:** the legacy read-only chat trial is not evidence that learners can
complete useful agentic project work. Building another portal before testing
an existing integrated platform would leave its biggest assumptions unresolved.

**Decision:** Alex selected a supported single-VM Baskule v0.5.3 Compose
evaluation, using synthetic data and one active learner. Keep upstream release
files pinned, with small deployment overrides; do not fork the product. Keep
existing services unchanged. Organisations, teams, invitation access and
personal/shared spaces remain requirements, not accepted capabilities.

**Model for this experiment:** use the separately approved, dedicated
Preloop-hosted DeepSeek route only after model-only credential restriction and
gateway compatibility are proved. OpenRouter remains a product evaluation
candidate; its use is not required to prove this particular experiment, and
provider credentials must not be copied from an existing operator or service.

**Acceptance:** one invitation/admission journey; a useful live-model task that
creates a checked artefact and survives a follow-up; wrong-user/team and
host/credential/socket/network denials; actual cancellation of child work;
reset/restart; consistent encrypted backup and isolated restoration. Distinguish
fixture tests, deployed tests and AlexK's own evaluation. Never infer customer
readiness from a running stack.

**Review trigger:** revisit the deployment boundary after measured task quality,
resource use, guard/plugin behaviour and recovery results, or after a relevant
upstream release changes those contracts. SLEEP remains a later, separate
experiment rather than a prerequisite for the MVP.

Owning work: [stack evaluation #5](https://github.com/agent-skills-exchange/briar-harness/issues/5),
[useful agent work #8](https://github.com/agent-skills-exchange/briar-harness/issues/8),
[safety and recovery #10](https://github.com/agent-skills-exchange/briar-harness/issues/10).
Progress belongs in those issues, not a duplicate status table here. Private
operational evidence and access details stay outside the public wiki.

## Later experiments

**SLEEP/learning:** ask whether an approved lesson is applied in unfamiliar situations without fabricated facts or expanded authority. Distinguish harness-level consolidation from actual weight training. Preserve source evidence and correction/deletion semantics; never use private customer conversations as training data by default. Verify implementation/licence status and exact-candidate regressions before any experiment.

**Shared multi-customer control plane:** consider only after single-customer operation, role separation and support burden are understood. Authentication and groups do not by themselves establish execution isolation.

**Additional chat transports, orchestration and cluster scheduling:** add only for a demonstrated requirement, not to populate the architecture with more services.

## Decision format

Use one dated section or a linked dedicated decision page for a material change: problem; options; evidence/version; decision and deciding authority; consequences; unresolved risks; review trigger; owning issue. Avoid copying the same decision into multiple READMEs or issue bodies. Preserve superseded reasoning, but point clearly to its replacement.

Assisted-by: Briar
