# Architecture and isolation

This is a proposed MVP boundary, not a deployed architecture or security assessment result. Confirm it after the selected-stack evaluation.

## Logical flow

```text
Enrolled user -> authenticated portal or verified chat adapter
             -> customer/task access checks and task record
             -> bounded agent worker + selected skills/tools
             -> private workspace and permitted external services
             -> reviewed output/artefact, progress and cancellation
```

The control plane provisions and revokes access. An agent worker must not administer its own isolation or obtain platform-wide credentials. A chat adapter is an interface to the same task system, not another authority root or an independent backlog.

## Customer, team and person

Start with one customer organisation per deployment. Within it, distinguish private personal spaces from explicitly shared team spaces. Define administrator, facilitator, participant and support capabilities rather than assuming every signed-in user is an administrator. Facilitator access to private conversations is not automatic.

Identity, authentication, application authorisation, tool permissions, infrastructure access and model-provider billing are separate controls. A trusted webhook does not prove the message author may execute an action. A user name, quoted message, remote document, skill or model output cannot broaden the task's permissions.

## Isolation requirements

- Separate customer storage, memory, queues, credentials, logs/access policy and backup selection.
- No host home-directory or unrestricted filesystem mounts into workers.
- No Docker/Proxmox control socket, platform administration key or unrestricted secret-store access in an agent workspace.
- Separate provisioner credentials from task execution credentials. Use scoped tool access and revocation checked by code outside model text.
- Restrict egress according to the selected task; preserve provider/data-policy constraints during fallback.
- Establish cancellation, finite task execution, resource controls and incident stopping behaviour appropriate to the workload.

Docker/LXC share kernel-related risks with their host. The existing design reserves unprivileged LXC for controlled workloads and calls for a VM for hostile or kernel-sensitive customer code. General agentic work therefore needs an explicit outer-isolation decision. Do not relax nesting, capabilities, AppArmor/seccomp or privilege controls to make a demo work.

OpenCode's own security policy states its permission prompts are not security isolation. Rootless Docker may mitigate some runtime risks, but is not proof of end-to-end containment.

## First evaluation boundary — 18 November 2026

Alex selected the upstream-first experiment: released Baskule v0.5.3 in one
disposable VM, synthetic data and one active learner. Start with 4 vCPUs and
16 GiB RAM; measure the actual workload before sizing a customer installation.
Do not describe supported single-machine Compose as a VM-per-learner fleet.
Upstream's documented multi-machine deployment is Kubernetes, which is outside
this first experiment.

The VM encloses the whole stack. Its trusted computer-management daemon needs
the VM's Docker socket; learner workers must not receive that socket or platform
administration credentials. The upstream guard requires Docker's compatible
DOCKER-USER path and must fail closed. Platform/plugin traffic is a separate
egress path: computer restrictions alone do not constrain it. Compromising this
single evaluation VM could expose its own application state, so it is not an
accepted multi-learner or customer boundary.

Keep the existing static portal and read-only chat trial unchanged. The reviewed
legacy chat source provides scoped-turn, duplicate-request and credential-broker
patterns, but deliberately requires an empty, read-only workspace. It does not
demonstrate the writable project and artefact workflow required here. Preserve
the existing private identity foundation; synthetic evaluation accounts are
disposable fixtures, not a second canonical customer directory.

A local Linux namespace test passed eleven positive canary baselines, then
observed the intended HTTPS/DNS allows and host/private-network/other-DNS/IPv6/
spoofing/incoming denials. This was author testing against a fake WAN, not a
deployed-host isolation or product acceptance result. Independent review, real
guest tests, useful live-model work, cancellation/reset and an isolated restore
are still required. The experiment is not yet deployed.

See [the experiment decision](Decisions-and-experiments#upstream-first-evaluation--18-november-2026).

## Proposed acceptance tests

In a separately authorised disposable environment, test legitimate work and denial of peer-user, peer-team, peer-customer and administrative access. Include malicious instructions in synthetic documents, attempted credential/host-socket access, disallowed network destinations, stale/revoked sessions, cancellation, bounded resource exhaustion, update failure and isolated restore. Record the supplied starting privileges and what each test actually proves. Kernel/escape or disruptive tests need their own explicit scope.

No claimed boundary is accepted merely because a configuration file or upstream feature exists. Independent review, relevant CI, deployment evidence and customer-trial acceptance remain distinct gates.

## Sources

- [OpenCode security policy](https://github.com/anomalyco/opencode/security)
- [Docker security](https://docs.docker.com/engine/security/)
- [Docker rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Proxmox container documentation](https://github.com/proxmox/pve-docs/blob/master/pct.adoc)

Assisted-by: Briar
