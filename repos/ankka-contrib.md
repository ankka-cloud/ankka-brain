# ankka-contrib

## One-liner
Integrations built on ankka's published SDK that are reusable but not the platform's: one module
per integration, released on its own cadence against a published ankka version.

## Why it exists
The Neo4j graph store behind ankka's graph sink needs the Neo4j driver and a database to test
against, which the platform should not carry for every service. It moved out of ankka into its own
repository so the platform's SDK stays free of integration dependencies and each integration can
release when it is ready. A new integration is a new module here, not a new repository.

## Status
- Stage: released
- As of: 2026-12-17
- Current release: `v0.2.0` (2026-12-17)
- Visibility: public

## Where it lives
- Repo: github.com/ankka-cloud/ankka-contrib
- Local: ~/Documents/projects/thinkmorestupidless/ankka-cloud/ankka-contrib
- Publishes, on a `v*` tag: `maven.ankka.cloud` `cloud.ankka:ankka-contrib-neo4j-graph-store_3`;
  image `ghcr.io/ankka-cloud/ankka-graph-sink-neo4j`
- Runs: the image deploys into any ankka project as an ordinary service, with `"database": "none"`

## Depends on / depended on by
- **Consumes `ankka`** at 0.21.0 from `maven.ankka.cloud`: the SDK and the graph sink module
  (`ankka-graph-sink`), whose rules are the platform's and are documented at
  `docs.ankka.cloud/deploy/graph-sink`.
- **Gives** a `GraphStore` over Neo4j 5.26 or later (merge statements, version guard, placeholder
  endpoints, tombstones, password kept out of every message) and a deployable sink image driven by
  `ANKKA_GRAPH_SINK_*` and `NEO4J_*` variables.
- **Took over from `ankka-flow`** the Neo4j sink: ankka-flow's README says its capabilities are
  ankka's and the Neo4j sink is ankka-contrib's.
- **Pinned by `ankka-reasoning`**: the sink image, 0.2.0.

## Read first
1. `README.md`: the module table, the sink in a service of your own and as the image, the variables.
2. `build.sbt`: the ankka version and the two modules.
3. `neo4j-graph-store/` and `graph-sink-neo4j/`: the store and the service.

## Conventions specific to this repo
- One sbt build, one module per integration, each with its own artifact or image.
- Released against a published ankka version only; never against a snapshot.
- No `CLAUDE.md` as of 2026-10-10.

## Open questions
- 2026-10-10: no `CLAUDE.md` and no `docs/`; the README is the whole documentation.
- 2026-12-17: the sink image is `linux/amd64` only, so it is emulated on Apple silicon. One local run of
  ankka-reasoning's suite timed out waiting for it; not seen again in eight runs.

## Recent moves
- 2026-12-17: moved to the `ankka-cloud` organisation as a fresh import, without its history (decision 0014).
- 2026-10-08: `v0.1.0`. Release uploads the signed bundle to the Central Portal as ankka's does.
- 2026-10-08: built against ankka 0.11.0, the release that ships the graph sink module.
- 2026-10-08: the Neo4j graph store and the sink image moved here from ankka.
