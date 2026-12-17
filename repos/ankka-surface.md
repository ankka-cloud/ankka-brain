# ankka-surface

## One-liner
A surface is the representation of what a person last asked for, held on the server as an ankka
event sourced entity so that every device a person has renders the same thing and any of them can
steer it: a Scala library on ankka's published SDK with a TypeScript device package beside it.

## Why it exists
Several products in the family want an interface that does not navigate: one surface whose content
takes the shape that answers the last request, steered by voice, typing or a tap, shown on a phone,
a laptop and a television at once. The platform deliberately owns nothing above its entities and
streams, so this is a layer, and it is a repository of its own from the first line because a layer
extracted after its first consumer carries that consumer's assumptions (`DECISIONS.md` 0001).

## Status
- Stage: released
- As of: 2026-12-06
- Current release: `v0.1.0` (2026-11-28)
- Visibility: public

## Where it lives
- Repo: github.com/thinkmorestupidless/ankka-surface
- Local: ~/Documents/projects/thinkmorestupidless/ankka-surface
- Publishes, on a `v*` tag: Maven Central `com.thinkmorestupidless:ankka-surface_3` (`surface/`);
  npm `ankka-surface` (`device/`); the `ankka-surface` plugin to `ankka-marketplace`
- Documentation: `docs/`, built by ankka's docs tool, `surface.ankka.cloud`
- Runs: nowhere of its own; a consumer registers its components in its own service

## Depends on / depended on by
- **Consumes `ankka`** at 0.16.3 from Maven Central: `ankka-{sdk,runtime,http}` (`V.ankka` in
  `project/Dependencies.scala`; `-Dankka.version=<v>` overrides it for a local build).
- **Consumes ankka's docs tool** at tag `v0.18.0` (`tools/docs/pyproject.toml`).
- **Gives** the entity, a view of its rows, the endpoint that serves and streams them, the
  interpreter seam and the vocabulary a consumer declares; and the device model and calls. Both
  halves build against one contract, `specs/001-surface/contracts/surface-http.md`.
- No public sibling pins it. Its consumers are products, mapped in the private brain where they
  are private.

## Read first
1. `README.md`: the two halves, the artifacts, a surface in a service.
2. `CLAUDE.md`: the principles, the commands, the release.
3. `specs/001-surface/contracts/surface-http.md`: the contract; spec 002 extended it with hearing
   and the focus lane.
4. `features/surface/surface.feature` and `GLOSSARY.md`: the living scenarios and their words.
5. `DECISIONS.md`: 0001 (held on the server, a library) and 0002 (focus is a second lane).
6. `docs/contributing/releasing.md`: what a tag publishes.

## Conventions specific to this repo
- Nothing in the repository names a product: shapes, anchor kinds, modifier keys and pending kinds
  are the consumer's vocabulary, and the entity refuses a word the vocabulary lacks.
- Two toolchains in one repository: sbt for `surface/`, npm for `device/`, released by one tag.

## Open questions
- 2026-12-06: pins ankka 0.16.3 while the family's other libraries are on 0.18.0.

## Recent moves
- 2026-11-28: `v0.1.0`, the first release: the library, the device package and the plugin.
- 2026-11-28: documentation takes the library from Maven Central and npm (#5).
- 2026-11-13: decisions 0001 and 0002; specs 001 (surface) and 002 (hear and focus).
