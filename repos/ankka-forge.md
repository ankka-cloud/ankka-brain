# ankka-forge

## One-liner
An ankka instance that builds its own application: a person says in conversation what a system is
for, and the instance writes, proves and deploys an ankka service beside itself.

## Why it exists
Today a person gets a service onto ankka by writing the code, building an image and deploying it
with the CLI. A forge instance does that for them, and the person need not be a developer. It is
installed empty on an installation; a builder signs in and says what it is for; the instance
answers with a proposal (operations, what is left out and why, acceptance checks); on confirmation
its agent writes the service into a GitHub repository, the repository's workflow tests and builds
every attempt, and the core proves each version on a proving copy before it replaces the one
people use. Asked, it answers questions about itself and can change nothing while it does.

The main decision is the split between a fixed core the operator installs and an application the
agent grows: the agent cannot touch the core, and the core runs no generated code. It is its own
repository because it is a product on the platform, not part of it, and a demonstration that an
agent hosted on ankka can write a working ankka service.

## Status
- Stage: building (spec 001: 82 of 97 tasks; the open ones are the on-installation runs of the
  quickstart's user stories, the journey log and risks 2 to 5. Spec 002, the application in Rust:
  built in #3, 21 of 27 tasks; the open six are its runs on an installation)
- As of: 2026-12-20
- Current release: unreleased; no tag
- Visibility: public since 2026-12-20

## Where it lives
- Repo: github.com/ankka-cloud/ankka-forge
- Local: ~/Documents/projects/thinkmorestupidless/ankka-cloud/ankka-forge
- Publishes: nothing by tag. `docs.yml` builds the site on every push to `main` and keeps it as the
  run's `docs-site` artifact; there is no docs site. `plugin/` carries two skills, `ankka-forge`
  and `ankka-forge-operate`, not yet pushed to ankka-marketplace
- Runs: nowhere public. An instance is three services in one ankka project: `forge` (the core),
  `application` and `application-proving-<epoch>`

## Depends on / depended on by
- **The core is an ankka application** (Scala 3.9.0), `ankkaVersion` in `core/build.sbt`: 0.21.0
  from `maven.ankka.cloud` on `main` (#1, 2026-12-20), 0.22.0 in #3. `ankka-{sdk,runtime,http,agent,controlplane-api}`
  and the testkit; it is a client of the control plane's HTTP API.
- **The application template** (`application-template/`) is ankka's TypeScript project template
  plus the fixed parts in `forge/` on `main` and in #1. In #3 it is ankka's Rust project template
  with the fixed parts as a protected crate, `forge`: `Cargo.toml` pins crate `ankka` 0.22.0 from
  crates.io, `rust-toolchain.toml` one compiler, and `service.json` the sidecar protocol (1.24,
  also `Descriptors.Protocol` in the core). `tools/render-template.sh` redoes it for a platform
  upgrade.
- **The Builder's guidance** is ankka's skills and pages for the application's language, from the
  tag `ankka-v<version>` of ankka-marketplace (`tools/fetch-guidance.sh`): Rust at 0.22.0 in #3.
- **The docs tool** at tag `v0.21.0` (`v0.22.0` in #3); the docs job is the repository's own
  (`extra.docs.kept.job: false`), because the tool's publishes a site.
- Writes one GitHub repository per instance, the application's. Needs from outside the family:
  GitHub, an OIDC identity provider with two roles and a client, an Anthropic API key for the core
  and one for the application.
- Nothing depends on it.

## Read first
1. `README.md` and `docs/index.md`: what it promises and the parts.
2. `docs/concepts/core-and-application.md`: the split, and the three services in one project.
3. `docs/concepts/changes.md`: the stages of a change and why nothing happens twice.
4. `docs/contributing/platform-upgrade.md`: the three places one ankka release is pinned.
5. `specs/001-describe-build-deploy/spec.md` and `research.md`: the four questions, R1 to R19, the
   risks, what the first installation found.
6. `docs/reference/limitations.md`: the honest list, with the numbers.

## Conventions specific to this repo
- Two builds in one repo: `core/` with `sbt test`, `application-template/` with `npm ci && npm test`
  (from #3, `cargo test --workspace`, and `--features slow` for the tests beside the sidecar).
- The agent's tools accept only `src/**` and `test/**` of the application; `forge/`, the workflow
  and the package list are protected, and the agent cannot add packages. From #3: `src/**` but
  `src/main.rs`, and `tests/**`; the application has `ankka`, `serde` and `serde_json` and no other
  crate.
- From #3 a person's token is verified by the platform beside the application, not in its process.
  Each route is served at its own path for people and under `/_forge/call` for the core.
- `main` is protected since 2026-12-20 (pull requests only, squash-merged, `core`,
  `application-template` and `commits` required on a head up to date with it); #4 makes CI build
  pull requests only and adds the `commits` job, the hook and the pull request template.
- No `Justfile`, no `CLAUDE.md`, no scalafmt hook, no Dependabot and no release job yet: it predates
  the family's conventions and has not been brought to them.

## Open questions
- 2026-12-20: the Rust application (#3) has not run on an installation. Untried: the
  application's own workflow on GitHub, the sidecar verifying a token at the address the core's
  descriptor names, and a whole change from an empty instance. Its limits are not measured.
- 2026-12-20: a workflow step's state update replaces state read when the step began, so a command
  handled meanwhile can be lost. #1 fixes the one that failed CI; a narrower one in the limits
  path is left, and is worth a request to ankka.
- 2026-12-20: the guidance at 0.21.0 is larger than at 0.9.1 (skills always in the Builder's
  instructions 71 KB to 125 KB; pages read on demand 304 KB to 1.1 MB), and no real change has
  been run against it. The limits in `limitations.md` need measuring again.
- 2026-10-01: risks 2 to 5 unsettled: a private GHCR image pulled with a `read:packages` token,
  the application's fixed 100m CPU and 128 Mi, `ANKKA_KAFKA_BOOTSTRAP_SERVERS` reaching a
  TypeScript sidecar, and check-run time against the 45-minute limit.
- 2026-10-02: the quickstart's user stories 1 to 6 have not been run and recorded in a journey log.

## Recent moves
- 2026-12-20: made public in `ankka-cloud` as a fresh import without history (decision 0014), with
  an Apache 2.0 licence; #1 moves it to ankka 0.21.0 and deletes its copy of the Anthropic
  provider (merged); #2 rewrites the README and adds the process diagram, merged into the branch
  after it had merged and so not on `main`, landed again as #5; #3 moves it to ankka 0.22.0 and
  makes the application a Rust process (spec 002).
- 2026-10-02: documentation tree checked by ankka's docs tool.
- 2026-10-01: repository created with the core, the template, the docs, the plugin and spec 001.
