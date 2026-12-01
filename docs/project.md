# Project materials

## Repo & links
- Origin: `git@github.com:cjsonnnnn/cjsonnnnn.git` (public — this repo's
  README is what GitHub actually renders on the profile page)
- Decision history for this repo lives in a *different* repo:
  `cjsonnnnn/legacy`'s `docs/decisions.md` — this repo has no decisions
  log of its own

## What this is
The public GitHub profile README, deliberately narrower than `legacy`'s
`content/bio/long.md` — real GitHub data + tech skill badges only, no bio
prose, no employer/role/location. Does **not** auto-mirror `legacy`'s bio
content; the two diverged on purpose 2026-09-01 (see `legacy`'s
decisions log).

## Tools & services
- Stats and top-languages cards: drawn daily by the workflow (official
  GitHub Readme Stats action, pinned to a commit) and served from the
  `output` branch; outside card servers were dropped after two were switched off
- Streak card: still an outside server (`github-readme-streak-stats.herokuapp.com`)
- Profile images workflow (`gh workflow run snake.yml`): snake and cards — light theme, matches page palette
- Banner: hand-authored SVG (Dudu character, Gemini 3-drawn) with SMIL animation — never CSS transforms, see `legacy`'s decisions log for why

## Key files
- `README.md` — the entire rendered profile
- (No `docs/decisions.md` here — see `cjsonnnnn/legacy` for this repo's decision history)
