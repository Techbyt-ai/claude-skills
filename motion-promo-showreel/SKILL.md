---
name: "motion-promo-showreel"
description: "Build premium product promo or showreel videos (landing-page style, 3D fly-overs, kinetic type) as seek(t)-driven HTML and render them to MP4 with Playwright."
---

# Motion promo showreel

Use for: "make a showreel", product promo videos, landing-page fly-overs, motion graphics in a brand's website style.

## 1. Read the brand first
- If a landing page or reference video is given, sample it before designing: `ffmpeg -vf fps=1.6,scale=320:-1,tile=6x4` contact sheet, plus 4-5 full-size frames.
- Copy the brand's palette, type and tone. Do NOT copy a real company's logo mark or use real people's photos; draw an original mark and illustrated creators.
- Pull messaging from the brand's own page. Any metric shown on screen gets a "demo" label unless it is sourced.

## 2. Style rules learned from references
- Light studio look: white or #f9fbfb floor, soft wide blurred colour glows top and bottom (filter blur 70px), one accent colour (e.g. orange #f2602d).
- Type: Geist 600 for statements, Instrument Serif italic for 1 emphasis phrase, tight tracking (-0.045em).
- 70% negative space; focal elements in the middle safe zone.
- No hard cuts. Every scene grows out of the previous focal object (match cuts): dot -> motion-smeared pill -> avatar pill -> headline slot; avatar -> phone; phone -> fan of phones -> three posted phones; chart thumbnails; wall of phones -> logo.

## 3. Signature devices (reuse these)
- Dot lands, stretches into a speeding pill with motion blur (width up, blur up mid-move).
- Avatar-stack pill that expands from a dot and docks inside the headline.
- Word swap in a fixed slot: old word rises out with blur, new word rises in from below (app -> brand -> product), last word turns full ink.
- Phone whips in on a 3D rotateY flip with blur-to-sharp, an accent ring pulses around it.
- Phone fan: 4-5 phones spread from behind the hero with rotation and depth blur, then regroup to three.
- Platform badges pop on a spring (white pill, coloured glyph, label).
- Analytics card rises with rotateX, line chart draws with area fill and a live counter, thumbnails pop, winner gets a green ring and check.
- Tilted 3D wall of phones streaming diagonally (rotateX 34, rotate -24), receding with blur.
- End card: mark pops on a spring with rotation, wordmark wipes open, tagline fades up, CTA button springs in, cursor glides and clicks.
- Landing-page fly-over (3D): page flat on the floor, camera 56 deg tilt, glide down the page from one integrated speed curve, lifted cards stand up toward the lens, per-element depth-of-field blur, rise to an overhead strip, dive into the hero as a card under a two-line title (statement + grey italic tail, words rising out of a 12px blur).

## 4. Build
- One HTML file, fixed frame (1920x1080 or 1440x1152 or 400x711), scaled to fit; `seek(t)` computes every element from time only (no timers, no CSS transitions). Expose `window.renderAt(t)`; `?render=1` hides controls; `?t=` for stills.
- Easing: cubic-bezier(0.22,1,0.36,1) for entrances, ease-in-out for moves, damped springs `1-exp(-7u)cos(8u)` for pops.
- Keep blur on leaf elements only (filters flatten 3D children).

## 5. Check and render
1. Screenshot 8-10 stills across the timeline with Playwright and read them; fix overlaps, clipping, legibility.
2. Render: Playwright page, `renderAt(i/FPS)`, JPEG screenshots piped to `ffmpeg -f image2pipe -c:v mjpeg -i - -c:v libx264 -crf 17 -pix_fmt yuv420p`; split frames across 2 processes and concat with `-c copy`.
3. Sample the final MP4 frames again before sending.
4. Say what is missing vs a GPU build (no subframe motion blur, lighter depth of field) when rendering on CPU.