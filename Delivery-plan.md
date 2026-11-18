# Delivery plan

The initial delivery is the [GM evaluation MVP](MVP-brief), not a complete general-purpose agent platform. Issue state, owners, acceptance criteria and evidence live in GitHub issues. This page explains sequence; it is not another live task checklist.

## Numbered workstreams

1. **Confirm the pilot brief.** Select real tasks, audience, data classes, first chat channel, human review points and completion criteria with the facilitator.
2. **Set source ownership and skill promotion.** Separate reusable product source, live/private operations and experimental personal skills. Select the MVP skill set and define pinned releases and explicit promotion.
3. **Evaluate and choose the stack.** Compare the reuse candidates against the same tasks. Inspect licences, dependency/runtime requirements, security boundaries and maintenance burden. Record a decision before substantial integration.
4. **Create the reproducible deployment.** Supply a reviewed container profile, immutable release identities, clean synthetic configuration, persistent data, health checks and operator instructions.
5. **Prove identity and workspace access.** Enrol users; implement explicit personal/team membership and facilitator/support roles using upstream capabilities where adequate. Verify legitimate and denied access.
6. **Prove bounded agentic work.** Connect the chosen model route and narrowly scoped tools. Produce, retrieve and revise useful artefacts; observe cancellation, failures and credential separation.
7. **Join web and one chat workflow.** Bind channel identities to enrolled users and tasks. Preserve task/project/customer context and consistent review/cancellation behaviour across interfaces.
8. **Validate isolation and recovery.** Use an approved disposable representative environment, synthetic tenants/users and explicit test cards. Independently review the release's actual risk; prove backup/restore, updates and offboarding.
9. **Prepare the facilitator experience.** Provide resettable examples, plain-language instructions, help/recovery steps and shared-session access only when invited.
10. **Run the GM evaluation and decide release readiness.** Complete the selected tasks, record support burden and failures, resolve blocking findings and decide whether a supervised customer trial is appropriate.

## Gates and parallel work

Brief, source ownership and stack selection precede implementation commitments. Deployment precedes representative access/tool integration tests. The web/task workflow, isolated tool use and chosen chat route must be complete before claiming end-to-end MVP acceptance. Isolation/recovery evidence and facilitator readiness precede a customer trial. Documentation and fixture preparation can proceed in parallel where they do not depend on an unresolved decision.

Actual hard blockers are native GitHub dependency relationships. Parent/sub-issue relationships express decomposition, not permission or completion. Do not introduce speculative dependency edges merely because tasks are related.

## Sizing and scheduling

These are outcome-level workstreams, not estimates. Before marking an implementation item ready, scope it against the selected stack, identify a responsible owner, estimate the whole delivery including review/CI/verification and split it if too large for maintainable delivery. Do not assign dates, people or priority on a partner's behalf. No finish-date promise is made here.

## Related, but separate

- The existing core PR and the locally identified malformed-JSON CLI failure need their normal issue/review/CI disposition; do not call a local review independent approval.
- Private/public migration and retirement of the old repository require an explicit handover. Archiving is not an MVP implementation shortcut.
- SLEEP and other speculative technologies stay in [Decisions and experiments](Decisions-and-experiments), outside the MVP milestone unless deliberately admitted.

Assisted-by: Briar
