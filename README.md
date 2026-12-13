# prism-landing-media

The loops of the Prism landing page (prismboard.de): short, silent videos of the real app with their stills. They
live here and not in the Prism repository so that it does not grow with every retake.

Nothing here is made by hand. `./prism capture` in the Prism repository films the loops on a disposable instance
with an invented demo world and writes them into a checkout of this repository (`--media <dir>` or
`PRISM_LANDING_MEDIA`). The Prism repository's playbook `docs/playbooks/retake-pictures.md` ("Loops") says when and
how.

## Layout

```
loops/
  media.json                          every file: bytes, pixels, SHA-256, frames, and the commit of the app it shows
  <loop>/<lang>-light.mp4             H.264, 1920 × 1200, 30 frames a second, 5 to 9 seconds, no sound
  <loop>/<lang>-light-960.mp4         the same at 960 × 600, for screens up to 760 px
  <loop>/<lang>-light.webp            the first frame, 1920 × 1200: the still before the loop plays
  <loop>/<lang>-light-960.webp        the same at 960 × 600
```

`<loop>` is a name of `capture/loops.json` in the Prism repository, `<lang>` is `de` or `en`. Loops are light only
for now (concept E3); a dark loop would be `<lang>-dark.mp4` beside them. The limits of each file are in the Prism
repository (`landing/src/assets/shots/budgets.json`, `loops`), and its test `landing/tests/loops.test.mjs` holds this
folder to them and to `media.json`.

## How the landing page uses it

The Prism flake has this repository as the input `landing-media` (`flake = false`), pinned in its `flake.lock`. The
landing package reads the folder from `PRISM_LANDING_MEDIA`, which the flake sets to the input. An npm build or check
of the landing page in a checkout names a checkout of this repository in `PRISM_LANDING_MEDIA` instead.

After a retake: commit here (only the files the capture wrote, with `loops/media.json`), push, then in the Prism
repository `nix flake update landing-media` and commit `flake.lock` in the pull request that needs the new loops.
