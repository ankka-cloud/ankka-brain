# 0014 — The platform moves to its own organisation, under its own names

## Status
Accepted 2026-12-15

## Repos affected
- ankka, ankka-flow, ankka-contrib, ankka-reasoning, ankka-surface, ankka-satisfaction and this brain: in the GitHub
  organisation `ankka-cloud` since 2026-12-17. Work on them belongs there; the repositories they came
  from take no more changes.
- ankka-predictions, ankka-papercast, ankka-bus: where they were. Each takes the new
  coordinates when it next moves to a newer ankka.
- cloudflow: stays where it is, for its existing consumers.

## Context
ankka was published under one person's account and company name: in its package names, its Maven group,
its Kubernetes API group and its image names. Every release made the names harder to change, and no
installation held data that a change of name would lose.

## Decision
The repositories are new ones, each a single import of the current tree, without history. Names are
ankka's own: Maven group `cloud.ankka`, packages `ankka.*`, Kubernetes group `ankka.cloud`, images
`ghcr.io/ankka-cloud/*`. The first releases under them carry on from the last version numbers. Libraries
are published to `https://maven.ankka.cloud`; Maven Central is a second destination, switched off.
`speckit-bdd` stays at `thinkmorestupidless/speckit-bdd`, because it is not ankka's alone.

## Alternatives considered
1. **Transfer the repositories.** Keeps history, issues and redirects. Lost: the old names would stay in
   every commit, and a clean start was wanted.
2. **GitHub Packages for the libraries.** Lost: it asks for a token even to read a public package.

## Consequences
- ankka 0.21.0 is breaking for every consumer: the group, the packages and the API group all change.
- Earlier history, pull requests and issues are in the old repositories. A `#N` in a page written before
  2026-12-17 is a number there.
- A documentation site is published by a release tag, not by a merge.
- A new release tag must never share a commit with an older one: `git describe` answers with the older,
  and the build takes its version from it.

## Related
- `0003`, the rename from nakka. `0008`, versions from tags.
