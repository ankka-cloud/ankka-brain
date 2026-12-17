# 0012 — Feature flags through OpenFeature, experiment exposures as events, backends outside ankka

## Status
Accepted 2026-11-22

## Repos affected
- ankka: owns the vendor-neutral half and nothing else. A service declares in its descriptor that
  it uses flags, experiments or both. The SDK gives handlers a flag client over the OpenFeature
  evaluation API, offered only where evaluating is safe on replay. The runtime does the evaluating
  for every language, records each experiment exposure as part of the effect the handler returns,
  and publishes exposures to a topic under a contract the platform owns (`ankka.exposure.v1`).
  ankka ships one default provider, flags in a file evaluated in-process, so `ankka local` and the
  testkit need nothing beside them. ankka names no vendor.
- ankka-contrib: owns the vendor halves, one module per integration as today. These are the
  OpenFeature provider bindings (GrowthBook first, others when a consumer needs them) and the sink
  images that read the exposure topic into the store a backend analyses, starting with Postgres and
  ClickHouse. A sink is an ankka service over a topic source, deployed into a project the way
  ankka-reasoning deploys `ankka-graph-sink-neo4j`.
- ankka-flow: none. It is retiring (ankka spec 037), and this needs nothing from it.
- Every ankka application that experiments: picks a provider and a sink, declares the exposure
  topic on its project, and gives its installation the backend. The platform's operator does not
  install backends.
- The infrastructure repo (private): runs a chosen backend on an installation as a component, as
  it runs any other dependency there.

## Context
A product needs feature flags for releases and A/B tests for decisions, and A/B testing is the
harder half. Reviewed on 2026-11-22:

- **Unleash** is a mature flag service. It assigns variants but analyses nothing: its docs say to
  send impression events to an analytics tool. Its analytics, change requests and paid Edge are
  Enterprise-only. From v8 the server's source is AGPLv3, while the official images and SDKs stay
  permissive. The open-source edition allows 1 project and 2 environments, and those two limits
  cannot be raised. Open-source Edge reaches end of life on 2026-12-31.
- **GrowthBook** is the only experimentation platform with serious statistics that can be
  self-hosted. It runs read-only SQL against your own database (Postgres, ClickHouse, BigQuery,
  Snowflake and others) and does flags too. Its core and SDKs are MIT. Self-hosted, CUPED,
  sequential testing, sticky bucketing, bandits, holdouts and approval workflows are Enterprise
  only, priced by quote, and there is no Pro tier. It needs MongoDB; FerretDB is listed as
  compatible.
- **Eppo** (now Datadog Experiments) and **Statsig** (now Amplitude's) have strong statistics and
  analyse data in your own database, but are SaaS only. PostHog's self-hosting is officially
  unsupported, and its paid features are cloud-only. Flipt v2 is source-available under the Fair
  Core License, which is close in spirit to what principle 1 refuses.
- **OpenFeature** (CNCF) is a stable evaluation API in every language ankka supports. Its
  tracking API is not settled (an ADR and an OFREP tracking endpoint were still open at KubeCon EU
  2026). Its mid-2026 update admits that flagd providers in different languages bucket the same
  user differently.

Two things in ankka shape the answer. A decision taken in a command handler must replay the same
way, so a flag's result belongs in the event and never in an event handler; effects are inert
data, and the runtime interprets them (principle 3). And the family already has the pattern for
"publish a contract to a topic, let a separate service write it to a store": graph consumers
publish `ankka.graph-delta.v1`, and ankka's graph sink, in ankka-contrib's image, writes it to
Neo4j.

## Decision
ankka stays agnostic about which flag and experimentation backend a service uses, and splits the
problem by direction. Inbound, flag and experiment definitions reach a service through an
OpenFeature provider, evaluated in-process by the runtime. Doing it in the runtime keeps
assignment identical whether the handler is Scala, Python or Rust. Outbound, every experiment
exposure becomes a record the runtime persists with the command's events: it exists if and only if
the command succeeded. The runtime publishes these records to a topic under a platform-owned
contract. Release-flag evaluations are not recorded as exposures; where a flag changes behaviour,
its result is carried in the domain event. Analysis is the backend's: a sink service from
ankka-contrib writes exposures into the database the backend reads, beside the domain events that
are the experiment's outcomes. For the family's own products, the first backend is self-hosted
GrowthBook, with Enterprise once a product needs CUPED or sequential testing. That is a
recommendation to consumers, not something the platform encodes.

## Alternatives considered
1. **Build on one vendor's SDK in the platform (Unleash or GrowthBook).** Lost: it couples every
   service to one vendor's licence and lifecycle. Unleash changed both in 2026, and Statsig and
   Eppo changed owners within a year. It also puts vendor code on the platform's path.
2. **The SDK's own tracking callback for exposures, sent straight to the vendor.** Lost: a
   fire-and-forget callback is lost on a crash and fires again on retries. It is not tied to
   whether the command persisted, cannot replay, and cannot be erased from with the rest of a
   person's data.
3. **The platform's operator installs the chosen backend when a service declares experiments.**
   Lost: it brings the vendor back into the platform through deployment instead of code. Backends
   belong to installations, like the broker and the database.

## Consequences
- Easier: a backend changes by swapping a provider binding and a sink, with no change to handlers.
  Exposures replay, survive failures, and can be read again from the topic to refill a database
  from scratch. Sticky assignment can become a platform feature on any backend, since ankka holds
  every unit's exposures durably. GrowthBook charges for sticky bucketing when self-hosted.
- Harder: ankka owns a contract it must evolve carefully. `ankka.exposure.v1` needs at least the
  unit id, the experiment key, the variant, the assignment version, the time and the targeting
  context used, and a change to it breaks every sink at once. The provider and the sink are usually
  chosen as a pair, because a backend that analyses an experiment also wants to define it.
- Every repo now has to remember three things:
  - A flag is evaluated in a command handler, a workflow step or an endpoint, never in an event
    handler or a view's update. The Scala SDK enforces it by type; the other SDKs get a rule and a
    testkit check.
  - An exposure carries a unit id, which is personal data. It falls under ankka's erasure (spec
    042), and a sink must honour erasure in the database it writes to.
  - The exposure topic is an append log, keyed by unit id for per-unit order. It is not compacted,
    unlike the graph delta topic.
- Open until the spec settles them: whether endpoints publish exposures directly or through an
  entity; how the Rust WebAssembly modules and the Python, TypeScript and Go sidecars reach the
  runtime's evaluator; and which GrowthBook features its OpenFeature provider covers. A one-day
  trial of self-hosted GrowthBook on FerretDB over Postgres should settle the last.

## Related
- `0002-one-pekko-line-no-bsl.md`; `../principles.md` 1, 3, 4 and 6
- ankka `specs/037-pipelines/` (pipelines are services; ankka-flow retires), `docs/build/topics.md`,
  `docs/deploy/graph-sink.md`, `docs/build/graph.md` (the `ankka.graph-delta.v1` precedent),
  `specs/042-personal-data-erasure/`
- The ankka spec this entry calls for is not yet written.
