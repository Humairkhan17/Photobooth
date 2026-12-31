# Pocket Booth
Single HTML file: vanilla JS, Canvas, Media APIs, Web Audio. No install, no build step.

Run locally: `python3 -m http.server 8000`, then open http://localhost:8000
Production: upload index.html to any HTTPS static host (cameras require HTTPS).

## Test report (headless Chromium, fake camera, 360px and 1280px)
Passed: 3-shot capture; filter, mirror, rotate, undo, redo; PNG, JPEG, story and first single-photo download; music play state; video recording finished; no page errors or horizontal overflow. Camera denial message passed (one viewport).
Not tested: real iPhone/Android devices, Safari, Firefox, camera flip, photo upload, own audio, audible sound, contents of exported files, the published page's save and camera prompts, performance, accessibility audit. No unit or integration tests, no TypeScript.

## Limitations
- Not Next.js/React: one file, built lean.
- Added stickers go on the strip and video, not single photos. Crop is zoom plus horizontal position.
- Vanilla CSS animations, not Framer Motion. Stickers are emoji and text.
- Edits apply to all photos. Music is three simple generated loops.
- Video is MP4 or WebM depending on browser; music is only in the video, not images.
- English only. Nothing is saved after closing the page.

## Upgrade test (headless Chromium, fake camera, 360px and 1280px)
Passed: 14 filters plus original give different output; 27 templates selectable; sticker add, drag, resize, rotate, remove; PNG, JPEG, story downloads; video recording; final preview; no horizontal overflow. Only console error: Google Fonts blocked in the test sandbox (fallback fonts used).
Not tested: real phones, Safari, smoothness of animations or live filters, fonts as rendered.
No build step, so there is no production build to run.
