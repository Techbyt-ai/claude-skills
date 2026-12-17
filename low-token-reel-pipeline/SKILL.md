---
name: "low-token-reel-pipeline"
description: "Build Thilak's reels cheaply: reuse the saved engine, write only a small data file, check with contact sheets, and render once."
---

# Make reels with fewer tokens

The expensive part of past reels was rewriting large HTML files, re-reading them, and viewing many full-size frames. Avoid that.

## Rules
1. **Reuse, do not rewrite.** Use the data-driven engine in `/home/claude/auto/engine/` (`build.py data.json out.html`, `render.py`). A new reel is one small `data.json` (sentence times, scenes of type hook/stat/graph/stack/table/proof/ring/cta/follow), not a new HTML page.
2. **Never read big files whole.** Do not Read `jobs.html`, `promo.html` or other large pages. Use Grep for the one block you need, and patch with Edit or a short Python replace.
3. **Script first, then voice once.** Write and fact-check the script in a small project doc before any build. Generate the voice once. Reuse the saved Follow for more clip and the voice bank. Time words locally with faster-whisper (free), never re-voice to fix timing.
4. **Check cheaply.** Make one contact sheet of 5-6 frames at about 270 px wide (`ffmpeg ... scale=270:-1`, `hstack`) and view that once. Zoom in on a single frame only when something looks wrong.
5. **Render once.** Split frames into two halves, render in parallel, concat with `-c copy`, mux audio with the standard loudnorm command. Fix all layout issues from stills before the full render, not after.
6. **Batch tool calls.** Upload video and cover, confirm both, then post to Instagram, TikTok and YouTube in as few turns as possible.
7. **Short replies.** Report result in a few sentences. Skip recaps and long file listings.
8. **Reference videos.** Add new design devices to `reference-video-design-learning` and implement them as engine theme options so later reels reuse them for free.

## Standard order
Script doc, data.json, build, stills contact sheet, voice, whisper timing, render, one frame sheet, send, then push (Higgsfield upload, Zernio for Instagram and TikTok, Metricool for YouTube).