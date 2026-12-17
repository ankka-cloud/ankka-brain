# ankka-videos

## One-liner
The working files for ankka's video tutorials: the plan, a script for every episode, the sources of
every picture, and the tools that turn a recording into a video.

## Why it exists
The videos have their own pace and their own tools, and are about the platform rather than part of it.
Nothing builds against this repository and no tag publishes it.

## Status
- Stage: building
- As of: 2026-12-17
- Current release: none, by design; a finished episode is a video on a channel
- Visibility: public, so nothing goes in it that should not be read by anyone

## Where it lives
- Repo: github.com/ankka-cloud/ankka-videos
- Local: ~/Documents/projects/thinkmorestupidless/ankka-cloud/ankka-videos
- Recordings and renders are not in git; its README says where they are kept

## Depends on / depended on by
- **ankka**: episodes are recorded against a release, 0.20.0 unless one says otherwise, and say which.
  Its `docs/reference/limitations.md` is the limit of what a video may claim.
- **ankka-papercast**: the application built in the first build-it episode.
- **This brain**: `voice.md` governs every spoken and on-screen word.

## Read first
1. `README.md`: the layout, the ids, the rules.
2. `plan/strategy.md`, then `plan/episodes.md` and `plan/schedule.md`.
3. `plan/production.md`: how an episode is made, and what never appears on screen.
4. `.claude/skills/spoken-script`: before writing words that are said aloud.

## Conventions specific to this repo
- An episode's id never changes once its script exists.

## Open questions
- 2026-12-17: the scripts and the first upload sheet still install ankka from
  `thinkmorestupidless/tap` and link to the old repositories; 0.21.0 is at `ankka-cloud`.

## Recent moves
- 2026-12-15: repository created in `ankka-cloud`.
