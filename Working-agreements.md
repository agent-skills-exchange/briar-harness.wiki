# Working agreements

## One source for each kind of information

| Information | Owner |
| --- | --- |
| Product aim, MVP boundaries, architectural reasoning | This wiki |
| Work status, acceptance criteria, owner and verification evidence | Owning GitHub issue |
| Planning views, grouping and scheduling | The private [Briar MVP Project](https://github.com/orgs/agent-skills-exchange/projects/1) |
| Version-specific code, installation commands and component contracts | Canonical source repository |
| Customer identities, deployment state, credentials and sensitive evidence | Approved private operational stores; credentials remain in the secret store |

Link rather than copy. Do not maintain a second local backlog, mirror issue status into wiki checkboxes, or store credentials in a private Git repository merely because it is private. The historical DD repository must not remain a competing active source after an approved handover.

## GitHub work model

Use one parent MVP issue, coherent outcome-level sub-issues, a milestone without an invented due date and native issue dependencies for genuine blockers. Public product issues remain public; sensitive operational tasks belong in the private owning repository when provisioned. The coordination Project stays private and can reference both without duplicating their issues.

Keep a small label set distinguishing MVP, research, decisions, defects and follow-on work. Use Project Status for flow, not a second set of status labels. Proposed flow: Backlog -> Ready -> In progress -> Review -> Done. A blocked item retains its actual status and names its blocker. Keep work unassigned until the owner agrees; do not assign tasks to the facilitator or a partner by implication.

Before Ready, an issue needs a bounded outcome, links to the relevant requirement/decision, acceptance criteria, dependencies, verification approach, known data/permission limits and a delivery estimate or an explicit discovery step. Split large implementation outcomes before scheduling. Discovery estimates are not estimates of the whole platform.

Done means the stated outcome and its evidence are complete; a transferred issue or a successful prototype is not automatically an accepted customer feature. Preserve required review, CI, human merge and deployment acceptance boundaries. A planning issue grants no execution permission.

## Evolving the plan

Record material decisions with context, options, evidence, consequence and review trigger. When the MVP scope changes, explain the change in its owning issue and update the affected wiki boundary, retaining the reason; do not silently convert experiments into commitments. Research receives an explicit hypothesis and an adoption decision, not an automatic place on the critical path.

Revisit upstream versions when an evaluation/update decision calls for it, not through autonomous polling. Use actual pilot feedback to refine priorities and estimates. Keep a stable issue identity even when the implementation choice changes.

## Public publication boundary

Public pages and issues contain generic architecture, synthetic examples and sanitised findings. Do not publish customer names/data, operational addresses, credential identifiers, signed authority records, private transcript excerpts or legacy Git history. Public reporting must distinguish upstream claims, local tests, independent review, deployment evidence and customer acceptance.

Assisted-by: Briar
