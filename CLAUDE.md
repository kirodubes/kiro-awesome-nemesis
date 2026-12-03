# CLAUDE.md — kiro-awesome

**This is kiro-awesome-nemesis, the testing twin of `~/KIRO/kiro-awesome`** (cloned with full history from production `655ad72`,
2026-12-03). Package `kiro-awesome-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-awesome-nemesis`, flow `flow-kiro-awesome-nemesis`,
nemesis_repo) provides/conflicts `kiro-awesome`: an opt-in swap, never on an ISO list. Every change to this edition is
tested here first (Erik, 2026-12-03: a `-nemesis` twin for every tiling WM). **Hold:** nothing goes to production
until Erik promotes all KiroTux ISOs at once, after considerable testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/main` (remote
`production` = `~/KIRO/kiro-awesome`). **Differs from production:** its own session entry "Kiro Awesome" (`usr/share/xsessions/kiro-awesome.desktop` → `usr/bin/kiro-awesome-session`)
  seeds `.config/awesome` with `kiro-seed-config`, exports `DESKTOP_SESSION=awesome` and runs `awesome`; the upstream
  entry is hidden (`kiro-awesome-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides
  on removal). The recipe depends on what the session needs to start, instead of leaving it to ATT's install list. Study: Kiro-HQ
`STUDIES/TWM-CONFIG-FOLDER-STUDY.md`; test plan `Kirotux/TWM-TWINS-TESTPLAN.md`. **Break test** every round:
`~/.bin/kirotux-break-test.sh --host <box-ip> kiro-awesome-nemesis`.

## Project overview

See [README.md](./README.md) for the user-facing description of this repo.

## Current state

Standard EDU scaffold (`setup.sh`, `up.sh`, optional `cleanup.sh`) plus the five required markdown files. Content lives where the repo actually ships files (typically `etc/skel/` or `usr/share/`).

## Patterns & decisions

- Bash scripts follow the canonical template from Kiro-HQ — see [Kiro-HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md) and the canonical [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh) / [cleanup.sh](/home/erik/Insync/Kiro/Kiro-HQ/cleanup.sh).
- README + CHANGELOG + IDEAS + TODO are the four other required scaffold files per the ecosystem MD-scaffold rule.

## Next steps

See [TODO.md](./TODO.md) for active work.
