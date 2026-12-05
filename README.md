# octo-feather-realcase

Standing test repo for [octo-feather](https://github.com/0xTomDaniel/octo-feather).

This repo is public. It holds only throwaway test content (lane issues, PRs and files written by real-case runs), nothing secret.

What it is for:

- Real-case runs: kit lanes run real `gh` merges, issue reads and closes, and post-merge routines here, against real GitHub, to prove a fix with no stand-ins.
- Recording capture: the real `gh` answers from those runs are saved unmodified as the kit's testkit recordings (`tests/gate/kit/testkit/recordings/`), so the kit's tests replay real tapes.

No gate depends on this repo: the kit's tests replay the recordings, never this repo.

Each lane prefixes its branches with its lane key (for example `gh1249-`) and names its issues and PRs after the lane, so concurrent lanes stay out of each other's way.

## CI

`.github/workflows/check.yml` (workflow `check`, as the kit's templates name theirs) exists so the repo looks like a real target: lanes' merge-ask checks and post-merge step 2 (main CI) read real green checks here. It is one cheap job, `check`, on pull requests and on push to main, with no checkout and no installs, so each run takes under a minute. Keep it that way.

Advanced after spec PR #62 (#1461 demo): main moves in a file the gh1459-demo prototype does not touch.

Advanced after spec PR #67 (#1462 demo): main moves in the files the gh1459-conflict prototype changed.

Main moved after the gh275-demo Accept (#1487 re-record).
