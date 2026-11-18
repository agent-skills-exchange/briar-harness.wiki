# Skills and releases: one maintained source

The live personal skills collection changes rapidly. The public MVP must not depend on continuously copying or reconciling that entire collection.

## Ownership rule

Each reusable skill has one canonical repository or immutable upstream source. The existing lightweight Briar package owns its generic skill-tooling code. Product deployment profiles reference exact releases; they do not fork every upstream dependency. Private operations own deployment state and customer configuration, not another editable copy of generic product source.

Installed copies, working checkouts and verified caches are allowed artefacts. They are not independent maintained sources. Do not promise that deleting an installed skill erases instructions already read into a running model context.

## Proposed promotion flow

1. Select a skill because a named MVP task needs it; leave unrelated personal experiments alone.
2. Establish rights, licence/notices and public-safe content. Remove private records, personal-only dependencies and hidden live configuration.
3. Make dependencies explicit, preserve immutable source/content identities and add representative positive/negative tests.
4. Perform the required exact-byte inspection and risk-appropriate review. A cache hit or inspection pass is not execution authority.
5. Pin the approved skill and its required references/dependencies in the MVP release manifest.
6. Install/deploy from that release into the selected environment under the applicable permission checks.
7. After promotion, make shared fixes in the canonical source. Keep personal/private overlays separate; report installed drift instead of silently overwriting it.

This is a release process proposal, not a live sync, loader or authorisation mechanism. Do not bulk-publish the personal collection or turn convenience skills into mandatory core dependencies.

## Reproducible MVP release

Record application/image identities, upstream versions/licences, selected skill locks, configuration schema, tested runtime/host versions, required tool dependencies and review/validation evidence. Store secrets outside images, repositories and model-readable logs. Use explicit update decisions rather than moving `latest` references.

Version-specific commands and technical contracts stay in repository documentation. The wiki explains the process and links to those contracts rather than maintaining a second installation manual.

## Public/private handover

Generic reusable runtime components may become public only after clean extraction and the applicable rights/confidentiality/security review. Live service identities, credentials, customer records, operational history and local-only configuration stay private. Do not transfer old private Git history into the public core. Give open private work and runbooks an owning successor before archiving the historical repository.

Assisted-by: Briar
