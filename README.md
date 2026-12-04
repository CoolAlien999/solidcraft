# Canvas to Sketch review media

Original screenshots by CoolAlien999, from a synthetic public test image.
These files support [PR #24915](https://github.com/tangency-labs/solidcraft/pull/24915).
They are deliberately hosted on a separate media branch, outside every code PR.

## Provenance and scope

These screenshots show the earlier Windows 0.53 PR1-only test executable.
They do not show a new build on the rebased main revision or the complete six-step candidate.
The recorded session used three, four and five regions, changed the first tolerance to 12%,
kept the other values at 20%, removed a region, and traced the remaining regions into one sketch.
The small-window capture is 800 x 600; the full-size captures are 1280 x 720.

The screenshots illustrate the proposed active-region-only slider behaviour, which still needs a maintainer decision.
The original Canvas to Sketch implementation is by raykholo.
The extension is by CoolAlien999, with assistance from ChatGPT and ChatGPT Work.

## Shared-slider revision

Original synthetic-fixture captures for PR1 commit `e7a621b5a803aff2239e6757e8338001a7052f2b` (same validated source tree as `a6ce3d28b985da72e4cbf14b9328ded73e4120bb`). Windows 0.54 local build: additions inherit 4%; all five regions change to 12%; row selection and removal preserve the shared value. Full-size 1280 by 720 and small-window 800 by 600. Source extension by CoolAlien999 builds on raykholo, with ChatGPT and ChatGPT Work assistance.
