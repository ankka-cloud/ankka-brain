# The ankka family

*As of 2026-10-10.*

## Thesis
ankka is a serverless application platform for agentic AI on the actor model, in Scala 3 on Apache
Pekko, so that nothing on the path carries a BSL licence.
You write components; the platform supplies sharding, persistence, projections, durable
orchestration, timers, HTTP and the agent loop, and a control plane, operator and CLI run it on
Kubernetes. Services can be written in Scala, Java, Kotlin, Python, TypeScript, Go or Rust.

The rest of the family exists to prove and sell that platform by being its own customers. Each
sibling is either an ankka application, the infrastructure ankka runs on, or a layer that runs
beside it.

## Public and private
This brain maps the public repositories only. The family also has private members: the hosted
product, the infrastructure installations run on, and products built on ankka for customers. They
are mapped in `ankka-brain-private`, a sibling checkout for those with access, which extends
every file here rather than repeating it. A public repo may name a private one; it never carries
its content, its values or its status.

## Where the repositories are
Since 2026-12-17 the platform and what is built beside it live in the GitHub organisation
`ankka-cloud`, under Maven group `cloud.ankka`, packages `ankka.*` and Kubernetes group `ankka.cloud`
(decision 0014): ankka, ankka-flow, ankka-contrib, ankka-reasoning, ankka-surface,
ankka-satisfaction, ankka-videos, ankka-gcp (created there 2026-12-19), ankka-forge (public there
since 2026-12-20) and this brain. The
others are still under `thinkmorestupidless` and still build against ankka's old coordinates, the last of
which is 0.20.0 on Maven Central; moving one to ankka 0.21.0 is a change of group and package names.

## Roles

| Repo | Is | Relationship to ankka |
|---|---|---|
| ankka | the platform | root of the family |
| ankka-satisfaction | an ankka application, separate product `satisfactory` | constraint solving as a service; first real downstream user of the docs tool, marketplace and deploy story |
| ankka-flow | a layer beside ankka | streaming pipelines of engine streamlets, Pekko Streams and Apache Flink, over the Kafka topics ankka services publish; reads a project's declared topics as a machine; not a dependency in either direction |
| cloudflow | ancestor of ankka-flow | maintained fork on the same Pekko line; frozen for its existing consumers |
| ankka-reasoning | an ankka application, first feature built | a reasoning graph whose records are ankka entities, published as graph deltas for the merge sink |
| ankka-contrib | integrations on ankka's SDK | reusable pieces that are not the platform's, one module per integration; first the Neo4j graph store and sink image |
| ankka-papercast | an ankka application, a demonstration | a podcast of the scientific literature, built on camera in the first long-form video; `main` is the recording's starting point |
| ankka-predictions | two libraries on ankka-core | a prediction market's exchange and markets domains and their components, composed by a private module owned by another company; the first family library whose consumer is outside the family |
| ankka-bus | an ankka application, a demonstration | a bus service whose routes follow the trips people ask for, planned by satisfactory; the reason for ankka-satisfaction's `dial-a-ride` model |
| ankka-surface | a layer on ankka's SDK, a library | the representation of what a person last asked for, as an event sourced entity every device renders and steers; a Scala library and a TypeScript device package, composed by products |
| ankka-gcp | the cloud provider for Google Cloud | a process beside the operator that fulfils the `CloudResource` requests ankka defines, in an installation's Google Cloud project; holds the owner-equivalent power the operator must not; not an ankka application |
| ankka-forge | an ankka application | an instance that builds its own application: a person says what a system is for, and the instance's agent writes an ankka service, proves it on a copy and deploys it beside itself; the core is a Scala ankka service, the application a TypeScript one (a Rust process in ankka-forge#3) |
| ankka-videos | the video tutorials' working files | scripts, plans, picture sources and tools for the videos about ankka; nothing builds against it and no tag publishes it |

The control plane inside `ankka` is itself an ankka application. The operator deliberately is not.

Private members, by role only: a hosted product that turns a stranger into a customer with an
organization on an installation; an infrastructure repo that owns installations, the registry and
the release identity ankka publishes with; and downstream products and their consumers, including
one owned by another company. Their names, pins and status are in the private brain.

## Dependency and pinning chain

| Consumer | Consumes from | What | Pinned at | Mechanism |
|---|---|---|---|---|
| ankka-satisfaction | ankka | `ankka-{sdk,runtime,http,agent,testkit}` | 0.21.0 on `main` (2026-12-17); v0.2.0 is on 0.18.0 | `V.ankka` in project/Dependencies.scala, `maven.ankka.cloud` |
| ankka-satisfaction | ankka | docs tool `ankka-docs` | tag `v0.21.0` | git dependency in tools/docs/pyproject.toml |
| ankka-flow | ankka | docs tool `ankka-docs` | tag `v0.20.1` | git dependency in tools/docs/pyproject.toml |
| ankka-reasoning | ankka | docs tool `ankka-docs` | tag `v0.21.0` | git dependency in tools/docs/pyproject.toml |
| ankka-flow, ankka-reasoning, ankka-surface, ankka-satisfaction | ankka-marketplace | one plugin directory each | n/a | release job pushes `plugins/<project>/`; ankka-satisfaction's is `plugins/satisfactory/`, from its next release |
| ankka-reasoning | ankka, ankka-contrib | SDK and runtime; the Neo4j graph sink image | ankka 0.21.0; sink image 0.2.0 | `V.ankka` and `sinkImage` in `project/Dependencies.scala`; moved from ankka-flow's merge sink 2026-10-18, pins nothing of ankka-flow |
| ankka-contrib | ankka | `ankka-sdk` and the graph sink module | 0.21.0 (v0.2.0, 2026-12-17) | `maven.ankka.cloud`; released on its own cadence against a published ankka |
| ankka-gcp | ankka | the cloud provider contract: `CloudResource`, the six request kinds, the `cloud-provider` component, `features/cloud-provider/` | 0.21.0, named only; nothing consumed yet | `V.ankka` in `project/Dependencies.scala`; ankka's `crd` module is not published, so how the types are consumed is spec 001's to decide |
| ankka-forge | ankka | `ankka-{sdk,runtime,http,agent,controlplane-api,testkit}` for the core; npm `ankka` for the application template; the Builder's guidance from ankka-marketplace's tag `ankka-v<version>`; docs tool `ankka-docs` | 0.9.1 on `main`; 0.21.0 in ankka-forge#1, 0.22.0 in ankka-forge#3 (2026-12-20) | `ankkaVersion` in `core/build.sbt`, `maven.ankka.cloud`; `application-template/package.json`; tag `v0.21.0` in tools/docs/pyproject.toml |
| ankka-papercast | ankka | `ankka-{sdk,runtime,http,agent,testkit}` from the template; the spec-kit extensions | 0.14.2 | `ankkaVersion` in build.sbt and `runtime` in service.json; Maven Central |
| ankka-predictions | ankka | `ankka-core` for the domains; the SDK and testkit for the components | 0.18.0 (v0.3.0, 2026-11-19) | `V.ankka` in `project/Dependencies.scala`, Maven Central |
| ankka-bus | ankka | `ankka-{sdk,runtime,http,testkit}` from the template; the spec-kit extensions | 0.18.0 | `ankkaVersion` in build.sbt and `runtime` in service.json; Maven Central |
| ankka-bus | ankka-satisfaction | `satisfactory-client`; a `dial-a-ride` model in its catalog | not yet | the model is on ankka-satisfaction's `main` (2026-12-17); waits on its next release |
| ankka-surface | ankka | `ankka-{sdk,runtime,http}` | 0.21.0 (v0.2.0, 2026-12-17) | `V.ankka` in `project/Dependencies.scala`, `maven.ankka.cloud` |
| ankka-surface | ankka | docs tool `ankka-docs` | tag `v0.21.0` | git dependency in tools/docs/pyproject.toml |

No public pin is out of policy today. The
private members' pins, including the installation tag and the hosted product's version, are in the
private brain's chain table.

## One Pekko line
Every JVM repo pins the same family: pekko 1.7.0, pekko-http 1.4.0, pekko-connectors-kafka 1.2.0,
pekko-management 1.2.1, kafka-clients 3.9.2, Scala 3.9.0 (cloudflow 3.3.5), JDK 21, sbt 1.12.15 (ankka moved to 1.13.1 on 2026-11-06; the others mirror it).
Bump in ankka first, then mirror. ankka-flow deliberately excludes pekko-http and pekko-grpc, and
leaves the line in part (decision 0013): its Pekko Streams SDK is on it, at Pekko 1.7.1 and sbt
1.13.1; its Flink modules are on Flink's own line.

## Where each kind of thing lives
- Public documentation: each repo's `docs/`, built by ankka's docs tool, published to `docs.ankka.cloud`, `flow.ankka.cloud`, `satisfaction.ankka.cloud`, `reasoning.ankka.cloud`, `surface.ankka.cloud`.
- Internal design treatments: in the private infrastructure repo, never in a public repo. The private brain says where.
- Feature specs: `specs/NNN-name/` in the repo the feature lands in (spec-kit).
- Installation-specific values: never in a public repo; the private brain maps them.
- Claude Code skills: rendered from each repo's `tools/docs/skill/` into `ankka-marketplace`.
- The family map, cross-repo decisions and conventions: here, with the private extension beside it.

## Release channels
Only a git tag publishes anything, in every repo. Versions come from sbt-dynver; placeholders
`0.0.0` in the tree are rewritten by release jobs. See `infrastructure.md` for where each artifact
lands.
