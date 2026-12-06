# GeoASCII developer notes

`geoascii.user.js` draws GeoGuessr's WebGL panorama as ASCII on an overlay canvas.

## Rendering priorities

1. Never show the raw panorama for the current round.
2. Never show the previous round's ASCII.
3. Draw the new round's ASCII as soon as a usable frame exists.

A short dark overlay between rounds is the intended fallback for 1 and 2.

## Round transitions

- `coverPanoramaIfPossible()` creates the overlay as soon as the panorama container exists, before any WebGL frame is ready.
- `resetForPanoramaTransition()` blanks the old frame and starts first-frame mode, which retries at `FIRST_FRAME_FPS` until a visible frame is drawn.
- `imageDataHasVisibleContent()` stops blank WebGL frames from replacing a good one.
- GeoGuessr can reuse the same canvas between rounds, so that canvas is blocked for `TRANSITION_SAME_CANVAS_BLOCK_MS`. A frame that still matches the previous round is blocked for up to `TRANSITION_BLOCK_FALLBACK_MS`.
- `updateCachedElements()` must reset on a new panorama container before it replaces the cached one, or the render loop misses the transition.

## Avoid these regressions

- Don't pause rendering just because a map element exists (for example `[data-qa*="map"]`). It gives false positives, especially in NMPZ, and causes black screens and a menu that closes itself.
- Pause only while the guess map is being dragged or scrolled, plus the short release delays. Pausing on hover causes lag after the cursor leaves the map.
- Clear map drag state on `blur`, `touchcancel` and `visibilitychange`, or rendering can stay paused.
- Clear the overlay only when the panorama canvas changes or the player starts the next round. Clearing on every DOM mutation makes the view flash black while turning.

## Settings

- Normal mode shows up to 4096 colours (16 levels per channel). `CMD Colours` limits it to the 16 classic command prompt colours and is off by default.
- Turning a slider off uses its default but keeps the custom value. Read settings through the `effective*()` functions, not the raw values.

## Check

```sh
node --check geoascii.user.js
```
