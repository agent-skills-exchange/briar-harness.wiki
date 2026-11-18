# MVP brief: a useful, bounded agentic workspace

## Aim

Enable a GM facilitator to onboard a customer organisation into a private, containerised Briar environment. Participants should complete useful multi-step work, inspect the result and improve it through feedback. A chatbot that cannot use tools or produce usable outputs does not meet this aim.

This brief records the requested direction. The detailed acceptance examples below are proposed until confirmed with the pilot facilitator. They are not delivery dates, customer commitments, live permissions or claims of implementation.

## First release

- One customer organisation per deployed instance; enrolled users and explicit personal/team spaces.
- A web portal for tasks, progress, artefacts, cancellation and review of consequential actions.
- One initial chat adapter, selected from the pilot's actual needs, connected to the same underlying tasks.
- A small pinned skill set, permitted tools and customer-specific model credentials/policies.
- Reproducible container deployment with persistent storage, updates, recovery and offboarding.
- An onboarding exercise that teaches participants to direct and review agentic work.

Container packaging and isolation are separate decisions. Docker is the intended packaging route; LXC versus VM hosting must follow the workload's demonstrated risk. Do not promise safe general code execution solely because it is inside a container.

## Proposed evaluation tasks

Choose representative work with the facilitator before selecting the stack:

1. Research a question using approved sources and produce a source-linked briefing.
2. Transform supplied synthetic documents or spreadsheets into a useful, downloadable output, then revise it.
3. If needed by the pilot, perform a bounded browser or repository task in a disposable workspace.

For each selected task, record input, permitted tools/data/network, expected output, human review point, stop/cancel behaviour and observable completion. Begin with synthetic or explicitly approved data. Establish acceptable task quality, support burden and provider usage from the evaluation rather than inventing numerical targets.

## Release acceptance

- A clean environment can reproduce the pinned release and recover its persistent data.
- An enrolled participant can finish the selected tasks and retrieve/revise outputs through the web portal.
- The selected chat channel can initiate or continue an appropriately scoped task without creating a second permission or memory system.
- Personal/team access and customer isolation pass the agreed positive and negative tests.
- Cancellation, revocation, offboarding and failure recovery have observed evidence.
- Required independent review, relevant CI and operational readiness gates pass for the actual release.
- The facilitator can run the exercise; findings and remaining limitations are recorded before admitting customers.

## Not in the initial MVP

Shared multi-customer hosting, every chat transport, a custom identity provider, a full learning-management system, Kubernetes, autonomous customer onboarding, unrestricted production actions and model-weight/SLEEP training are not prerequisites. Add them only through an explicit scope decision supported by evidence.

## Delivery boundary

Planning, a passing unit suite, a running container and an upstream README each prove different things. None alone proves customer readiness. The lightweight skills core remains a separately testable component; do not silently replace a live communications service with it.

Follow [Delivery plan](Delivery-plan), [Architecture and isolation](Architecture-and-isolation), and the linked [issues](https://github.com/agent-skills-exchange/briar-harness/issues) for implementation status.

Assisted-by: Briar
