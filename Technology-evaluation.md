# Technology evaluation

Research baseline: 18 November 2026. Upstream features below are published descriptions, not results of a Briar deployment test. Pin and reassess the actual candidate release when conducting the evaluation.

## Reuse before rebuilding

**Baskule is the first candidate to evaluate, not an adopted dependency.** Its README describes T3-derived clients, OpenCode agents, personal/team spaces, people/groups, Docker-managed computers and OIDC/provider integrations. It is MIT-licensed and warns of breaking changes. This combination is unusually close to the MVP; inspect actual authorisation and container-management boundaries before trusting the description. Do not assume one deployment is safe for multiple independent customer organisations.

**T3 Code** is an interface/control-plane candidate. Its discussion of shared multi-user environments distinguishes remote access from per-user execution and credential isolation. Do not build a second portal merely to list another technology.

**OpenCode** is an agent-engine/API candidate with a web interface. Its permission prompts are explicitly not a sandbox; enforce execution boundaries outside it. Validate the chosen release's API, tool use, data locations, authentication and cancellation rather than relying on version-agnostic configuration snippets.

**OpenRouter** is a model-routing candidate. Published workspaces provide keys, routing defaults, guardrails and usage controls; these do not replace Briar customer isolation. Confirm customer-owned versus managed credentials, provider policies, fallback behaviour and actual permissions. Zero-data-retention is not an unconditional promise: inspect provider policies and safety/legal exceptions for the selected route.

**Existing Briar components** may provide useful transport, queue, memory-boundary and permission-checking work. Reuse demonstrated components by clean extraction where appropriate, not private-history publication or an unreviewed whole-service transplant.

**SLEEP** is a later research experiment, not an MVP dependency. It concerns model-weight consolidation, not just a memory database. No official implementation was verified in the initial investigation; an unofficial implementation is experimental and not a validated reproduction. Recheck release and licence status before any later use.

## Evaluation record

For each serious candidate, record its exact version/digest, licence/provenance, prerequisites, intended role, selected pilot tasks, observed success/failure, access/credential isolation, cancellation, artefact handling, update/recovery path, provider/privacy constraints and maintenance burden. Record gaps as gaps. Decide whether to adopt, integrate narrowly, defer or reject; provide a fallback that does not silently broaden credentials or security exposure.

Prefer a reproducible single-machine evaluation before adding Kubernetes, a bespoke identity platform or a new orchestration service. A provider subscription or live customer-data upload needs its own approved scope.

## Primary sources

- [Baskule](https://github.com/baskule/baskule)
- [T3 Code](https://github.com/pingdotgg/t3code)
- [T3 multi-user discussion](https://github.com/pingdotgg/t3code/discussions/12283)
- [OpenCode security policy](https://github.com/anomalyco/opencode/security)
- [OpenCode web interface](https://opencode.ai/docs/cli/web/)
- [OpenRouter workspaces](https://openrouter.ai/docs/guides/features/workspaces/overview)
- [OpenRouter retention policy](https://openrouter.ai/docs/guides/privacy/zero-data-retention)
- [Google SLEEP explanation](https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning/)
- [SLEEP paper](https://arxiv.org/abs/2606.03979)
- [Unofficial SLEEP implementation](https://github.com/everrete/llm-sleep)

Assisted-by: Briar
