# HyperFrames repro: sub-compositions double-mount when video metadata loads after capture starts

Repro project for [heygen-com/hyperframes#2550](https://github.com/heygen-com/hyperframes/issues/2550).

A real-world-weight composition (50.5 s, 9:16, ~760 KB DOM with per-word caption spans, a
full-length 28 MB `<video>` + 9 MB `<audio>`, two `data-composition-src` sub-compositions).
All media is generated (ffmpeg `testsrc2` + sine tone) — the original footage was swapped
out with same-duration/size equivalents; the bug reproduces identically.

## Reproduce

```bash
# SLOW environment (Docker linux/amd64) → sub-composition DOUBLE-MOUNTS
docker run --rm -v "$PWD":/proj -w /proj --platform linux/amd64 node:24 \
  npx --yes hyperframes@0.7.60 render

# FAST environment (native macOS/Linux) → renders correctly
npx --yes hyperframes@0.7.60 render
```

Then look at the `flowchart-vertical` window (t = 11.3–14.3 s), e.g.:

```bash
ffmpeg -ss 14 -i renders/<output>.mp4 -frames:v 1 t14.png
```

- **Slow env:** TWO phase-offset flowchart trees (the sub-composition was mounted twice —
  `data-composition-id` collision, uniquified to `…-1`, broken scoped GSAP selectors).
- **Fast env:** one correct instance.

Removing the `<video>` renders a single clean instance in both environments — the video's
`loadedmetadata` → `timeline_rebind_after_media_metadata` re-mount is the trigger. Full
mechanism analysis in the issue.

Note: `hyperframes@0.7.60` requires Chrome; in Docker pass `HYPERFRAMES_BROWSER_PATH` if
autodetection fails. The `media_load_failed` warning about an empty-`src` `<video id="secondary">`
is unrelated (that element ships empty in this composition).
