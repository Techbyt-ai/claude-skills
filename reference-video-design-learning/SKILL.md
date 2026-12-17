---
name: "reference-video-design-learning"
description: "Learn graphics, motion and topic patterns from Thilak's reference reels and add them to the reusable toolkit."
---

# Learn from reference videos

Every time Thilak sends a reference video, treat it as a lesson: learn the graphics and motion, add them to the toolkit below, and use them where they fit. Take inspiration from the graphics, not the colours, unless he says otherwise.

## Process
1. Sample the video: `ffmpeg -vf fps=1.6,scale=320:-1,tile=6x4` contact sheet plus 4-5 full-size frames. Also sample one or two transitions at 8 fps (`-ss <t> -t 1.2 -vf fps=8,...,tile=5x2`) to see how cuts and captions animate.
2. Write down: layout, card style, type, motion devices, background treatment, timing rhythm.
3. Add the new devices to the toolkit below (keep this list growing) and save a lessons doc to the project (`claude/<style>-style-lessons-<date>.md`).
4. Rebuild the current reel in that language, check stills, render, check frames, then send.

## Toolkit learned so far
- Mint white/green motion graphics (reel engine `auto/mint.py`).
- AI colour spectrum with shifting backgrounds (data-driven engine in `auto/engine/`).
- ViralGrow showreel devices: dot to pill smear, avatar pill docking in a headline, word swap in a fixed slot, phone fan, 3D tilted wall.
- Gym Workout-log language (icy-blue app world): gradient glass cards with big radius, tilted 3D UI entries, giant blurred italic backdrop words, dashed guide lines with sparkles, dot-grid calendar card, avatar badge, blue gradient emphasis words.
- Ripping product-UI language (doc `claude/ripping-style-lessons-2026-11-05.md`): dark charcoal and light off-white worlds alternating, faint pixel-grid squares background with one soft glow, single accent colour; word-by-word kinetic captions (each word lands larger then settles), accent swap on the key word, ghost line of the previous sentence behind, full-width hero word slam, inline emoji; product-UI cards as b-roll (count-up numbers, self-drawing line chart with glowing dot and milestone chips, grey bar chart with one glowing outlier and a "40x usual" pill, live name lists, locked compare cards that unlock, gauges, funnels, dashed connector lines to HOOK/TOPIC/PACING chips, red marker strikethrough); pixel-burst transitions (card shatters into squares, next card assembles), pixel-block reveals, fake cursor clicking buttons, tick badge pop with square confetti, 3D tilted platforms, sliding phone mock-ups; comment-keyword CTA then profile card Follow to Following. New beat every 1.5-2.2 s.

- makingyoulearn news-card language (14 Nov 2026, see skill news-card-explainer-reel): cream background, black headline chips with one highlight block, outlet proof cards, name cards, ticker pills, UI mocks, "Send this to someone who..." share line.
- 10-styles showcase (14 Nov 2026, see skill ten-styles-showcase-reel): one subject in ten styles, numbered list left, tilted phone frame right, prompt bar with slash style name, "Comment STYLES for all ten"; viral on saves and shares.
- Also note each reference's likes, comments, shares and saves when visible, and compare with our own Zernio analytics (claude/performance-audit.md) to judge whether the format fits our audience.

## Standing reel rules
- No dates, no BREAKING, no em dashes or hype words, no invented numbers; sources on screen.
- Triple hook in the first 3 s; faceless; always above 60 s; end with Follow for more plus @ai.techbyt (Instagram), @techbythilak (TikTok), @ai.techbyt (YouTube).
- Serious tone for sad or heavy stories.
- Reuse the saved Follow for more voice clip; do not spend ElevenLabs credits unless he agrees.
- Render: Playwright seek(t) HTML to JPEG frames to ffmpeg; two halves concatenated; loudnorm audio.
- Push flow: host via Higgsfield upload, post Instagram and TikTok through Zernio, YouTube Short through Metricool.