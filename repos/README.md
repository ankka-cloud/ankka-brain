# Repos

One file per public repository. This table is the at-a-glance board; each file has the detail.
The private repositories have the same board in `ankka-brain-private/repos/README.md`.

| Repo | Role | Stage | Release | Pins ankka at | Last touched | Visibility |
|---|---|---|---|---|---|---|
| [ankka](ankka.md) | the platform | released, active daily | v0.21.0 (2026-12-17) | n/a | 2026-12-17 | public |
| [ankka-flow](ankka-flow.md) | streaming pipelines of engine streamlets (Pekko Streams, Flink) | released; version two (feature 009) released | v0.7.0 (2026-12-17) | none (runs beside) | 2026-12-17 | public |
| [cloudflow](cloudflow.md) | Cloudflow fork | maintenance, frozen | v0.1.0 (Akka line) | none | 2026-09-20 | public |
| [ankka-satisfaction](ankka-satisfaction.md) | constraint solving on ankka (product `satisfactory`) | released | v0.2.0 (2026-12-02) | 0.21.0 on main (v0.2.0 at 0.18.0) | 2026-12-17 | public |
| [ankka-reasoning](ankka-reasoning.md) | reasoning graph on ankka | released | v0.2.0 (2026-12-17) | ankka 0.21.0; ankka-contrib sink image 0.2.0 | 2026-12-17 | public |
| [ankka-contrib](ankka-contrib.md) | integrations on ankka's SDK | released | v0.2.0 (2026-12-17) | 0.21.0 | 2026-12-17 | public |
| [ankka-papercast](ankka-papercast.md) | a podcast of the scientific literature, built on camera for the videos | designing, spec 001 written | unreleased | 0.14.2 | 2026-10-30 | public by decision; private until made public |
| [ankka-predictions](ankka-predictions.md) | a prediction market's domain as libraries | released; specs 004 to 006 built | v0.3.0 (2026-11-19) | 0.18.0 | 2026-11-19 | public by decision; private until the consumer's pages are out |
| [ankka-bus](ankka-bus.md) | a bus service shaped by the trips people ask for; demonstrates ankka with satisfactory | designing, spec 001 written | unreleased | 0.18.0 | 2026-12-01 | public by decision; private until made public |
| [ankka-surface](ankka-surface.md) | what a person last asked for, held on the server for every device; a library and a device package | released | v0.2.0 (2026-12-17) | 0.21.0 | 2026-12-17 | public |
| [ankka-gcp](ankka-gcp.md) | the cloud provider for Google Cloud: fulfils the operator's cloud requests | designing; scaffold only, spec 001 not written | unreleased | 0.21.0 (the contract, named only) | 2026-12-19 | public |
| [ankka-forge](ankka-forge.md) | an instance that builds its own application from a conversation | building; spec 001 at 82 of 97 tasks; spec 002 (Rust application) merged, not yet run on an installation | v0.1.0 (2026-12-20) | 0.22.0 | 2026-12-20 | public |
| [ankka-videos](ankka-videos.md) | the video tutorials' scripts, plans, picture sources and tools | building | none, by design | recorded against 0.20.0 | 2026-12-15 | public |

The rows are as of the date in their last
column and are known to be behind.

## Related repositories without a file here
Owned by the family but produced from `ankka` by subtree push on release; never edited directly:

| Repo | Produced from |
|---|---|
| `ankka-cloud/ankka.g8` | `ankka/ankka.g8` |
| `ankka-cloud/ankka-action` | `ankka/action` |
| `ankka-cloud/ankka-marketplace` | `ankka/marketplace`, plus `plugins/<project>/` pushed by ankka-flow, ankka-reasoning, ankka-surface and ankka-satisfaction releases |
| `ankka-cloud/maven` | the release files every Scala library publishes, served at `https://maven.ankka.cloud` |
| `ankka-cloud/homebrew-tap` | `ankka/homebrew` |

Edited directly, by pull request: `ankka-cloud/.github` and `thinkmorestupidless/.github`, each for its own account: the security policy, contributing
page and issue forms GitHub shows on every public repository of the account without its own
(`../conventions.md`, Common policies).

## Stage legend
- **designing**: docs and specs only, nothing runs
- **building**: code exists, no release
- **released**: at least one tag published; may still be active daily
- **maintenance**: frozen for consumers, patches only
- **archived**: no further work

## How to add a repo
1. Decide which brain it belongs in: public repos here, private repos in `ankka-brain-private`.
2. Copy `_template.md` to `repos/<name>.md` and fill it from the repo's own docs.
3. Add a row above and to the map in `../family.md`.
4. If it consumes or is consumed by a sibling, add the pin to the chain table in `../family.md`.
5. Add the repo's in-repo decision log to the table in `../decisions/README.md`.
