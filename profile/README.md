# Coop

Coop builds concierge AI operations for teams that want real outcomes from agents, not demos. Our flagship product, **Drover**, orchestrates work across a network of expert agents on the client's behalf, with passthrough pricing and full visibility into what was done and why.

This organization hosts the code, infrastructure, and design materials behind Coop and Drover.

## Main repositories

A few places worth orienting around:

- **[architecture](https://github.com/coop-drover/architecture)** — system architecture, C4 diagrams, and the source of truth for how the pieces fit together. Start here if you want the map before the territory.
- **[architect-agent](https://github.com/coop-drover/architect-agent)** — the architect agent itself; an early reference implementation of the patterns described in `architecture`.

Everything else in the org is a focused supporting repo (infra deployments, internal tooling, documentation). Browse the list — the names are intended to be self-describing.

## Repo hygiene

A few conventions contributors should know:

- **Many narrow repos over monoliths.** When something has its own deploy lifecycle, its own audience, or its own risk profile, it gets its own repo. We'd rather have twenty small repos than one repo doing twenty things.
- **Naming.** Repos prefixed `coop-` are organization-level infrastructure or operations (`coop-dns`, `coop-mail-deployment`, `coop-identity-deployment`). Product code lives under its product name (`drover-*`, `architect-agent`). Shared materials use bare names (`architecture`, `development-resources`).
- **Open source by default.** Dependencies are chosen open-source-first, even when a commercial-but-free alternative is technically nicer. Fewer surprises, fewer rugs.
- **Infrastructure as code.** Anything deployed lives in a `*-deployment` repo and is managed with OpenTofu. Manual changes to running systems are a bug, not a workflow.
- **Build it right the first time.** No MVPs scaffolded for later migration. We build the layer we want to live with.
