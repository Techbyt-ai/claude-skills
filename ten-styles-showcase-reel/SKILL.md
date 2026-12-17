---
name: "ten-styles-showcase-reel"
description: "Build a \"10 styles\" showcase reel (one subject rendered in 10 art/animation styles, numbered list + phone frame + prompt bar + comment-keyword guide). Use for viral save-bait Claude/AI creative reels."
---

# 10-styles showcase reel

Learned 14 Nov 2026 from three viral reels Thilak sent (skaleout "10 Animation Styles, Claude & ChatGPT": 5.4K saves, 1.9K shares, 1.5K comments; rahulaiwallah "10 Claude Animation styles": 13.4K saves, 5.5K shares, 2.1K comments; vec3.motion "Flying Whale in Claude with Higgsfield MCP"). Saves and shares are 3-10x likes: this is a save-bait format. It matches what wins on @ai.techbyt (practical, "you can do this" content with a keyword guide).

## The formula
- ONE subject, TEN styles. The subject stays identical (two kids running in a meadow, a flying whale over a city, a temple boat). Only the style changes, so the viewer feels the range.
- Title on top, 2 lines max: "10 Animation Styles" / "10 Claude Animation styles" / "Flying Whale". One word in the accent colour or a serif italic (Claude orange #d97757 or the theme colour).
- Tool line under the title with brand chips: "Claude & ChatGPT", "in Claude with Higgsfield MCP". Only tools Thilak has actually used.
- Left column: numbered list 1-10. Current item is bright white or bold with its number in the accent colour; the rest are dimmed. Slash-command style names work well ("/Sumi-Ink", "/Pixel-Art") because they look copyable.
- Right side: a tilted phone or tablet frame (rounded 40px, thin bezel, soft shadow, slight 3D tilt) playing the current style's clip.
- Bottom prompt bar: Claude asterisk + "/Style-Name" + the one-line prompt ("A whale flies above the city") + a 10-dot progress indicator.
- CTA bar near the bottom: "Comment STYLES for all ten" (keyword guide PDF with every prompt).
- Two looks both work: warm dark (#140c08 base, brown/orange radial glow, faint grid) or cream (#f5efe8, black type, serif accent). Pick one per video and rotate.

## Timing (60-70 s, Thilak's rule)
- 0-3 s hook: frame 1 already shows the FULL list and the first clip playing (the grid thumbnail must not be empty). VO: "One prompt. Ten completely different worlds."
- Each style gets about 5 s: list highlight jumps to the next number, phone content crossfades or wipes, prompt bar retypes the style name. VO names the style and gives one line on when to use it.
- 55-62 s: recap of all 10 tiles in a 2x5 grid, then "Comment STYLES for all ten prompts".
- End: "Follow for more latest AI tech news" + follow card @ai.techbyt.

## Producing the 10 clips (cheapest first)
1. Free: have Claude write each style as an animated HTML/SVG scene in the reel engine (seek(t) driven), same subject and layout per scene, style changes via palette, texture and shapes (watercolour = soft blobs + paper texture, sumi-e = black ink strokes on cream, pixel art = 16px grid, woodblock = flat colour + outlines, stained glass = black leading + jewel colours, blueprint = white lines on blue, paper cut = layered shadows). Render with the existing Playwright pipeline.
2. Paid, only with Thilak's OK: generate 10 stills with one fixed prompt + style suffix (Higgsfield or ElevenLabs image), then animate with a slow push-in/parallax locally, or image-to-video for the hero styles only. State the credit cost before generating.
- Never copy another creator's artwork, characters or exact list. Pick our own subject and our own 10 styles. No famous characters or studio look-alikes (say "hand-painted anime" style descriptions only if generic; avoid naming a studio as the style).

## Keyword guide (always, per standing rule)
Build the house-format PDF: one page per style with the exact prompt, the style suffix, and a tip. Add the keyword to claude/instagram-dm-bot-flow.md so the reply agents send it.

## Checks before sending
- Contact sheet of 6 frames: list readable at phone size, highlighted item matches the clip, prompt bar text matches the VO.
- On-screen text and VO say the same style at the same moment.
- Cover in the locked cover format, same theme colour.
- Caption: no "AI-generated" label; 8-12 hashtags; mention the keyword.