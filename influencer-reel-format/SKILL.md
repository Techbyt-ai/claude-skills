---
name: influencer-reel-format
description: House format for Thilak's AI-news Reels/TikToks - hook, chapter structure, caption style, pacing, voice delivery, visual system and CTA, learned from three reference reels. Use whenever scripting, storyboarding or editing a short AI/tech video, or when asked to make a reel "in our format".
---

# Influencer reel format

Learned from three reference Instagram reels (screen recordings, 1080x2340, 55s / 109s / 118s). Only structure, timing and layout are reused. Never reuse their copy, logos, footage, faces or brand names.

## 1. Pick one of three formats
| Format | When | Layout |
|---|---|---|
| A. Presenter split | Opinion + "N things" lists, product news | Top half: motion graphics, screen recordings, B-roll. Bottom half: presenter, locked-off, warm-lit room. Captions sit on the seam. |
| B. Full-screen motion graphics (no presenter) | Comparisons of several products (our default, matches the 22 Oct 2026 agents reel) | Pastel gradient, serif headline with ONE italic accent word, a different animated UI card per beat. |
| C. Hybrid | Tutorials, "N tools" countdowns | Presenter full-frame in a styled set, cut to full-screen dark chapter cards ("01 /05") and light UI cards. |
Default to B for 45-60s explainers, A when a face is needed for trust, C for countdowns.

## 2. Hook (0-2s)
- Open on the payoff, not a greeting. Text is on screen at frame 1.
- Patterns seen: (a) a bold claim over news-style footage; (b) a bare number-led title ("Six AI agents.", "5 ... connectors") over the full set of subjects; (c) a contrast pair ("They look the same." -> "They're not.").
- The first words promise a count or a conflict. Keep to 8 words or fewer.
- Show all subjects in a grid once, then go through them one by one.

## 3. Body: numbered chapters
- One idea per chapter, 6-12s each (format B/C) or about 8-10s (format A).
- Chapter stamp on screen: big numeral ("#02", "01 /05", "04"). In A the numeral is neon yellow-green and slams in with a short blur or glitch.
- Each chapter = name of the thing + one concrete fact + one consequence. Verify every fact before it goes in.
- Group items when it helps (e.g. "closed" vs "open source" labelled brackets).
- Show the actual UI, chat, or diagram for every claim. No chapter is only talking.

## 4. Captions
- 2-4 words at a time, lower third (B) or on the seam between graphics and presenter (A).
- Active word coloured, upcoming words faded or blurred in. Capitalised keyword chips ("REGULAR CHECK-INS") for chapter titles.
- Mixed type is the signature: clean sans for body, serif with one italic accent word for headlines.

## 5. Pacing and cuts (measured)
- Format A (118s): about one hard cut every 2.6s.
- Format C (55s): about one cut every 1.6s.
- Format B (109s): almost no hard cuts. Motion comes from animated cards morphing in place, so movement every 1-2s.
- Rule: something changes on screen at least every 2s. Never hold a static frame longer than 3s.
- Pauses: in A and C there were no silences over 0.25s. Delivery is continuous with no dead air. In B there were only five gaps over 0.25s in 109s, used at section breaks.

## 6. Voice delivery
Measured: mean loudness about -16 to -17 dB, peaks near -1 dB, so the mix is loud and compressed with no quiet passages. Pitch and emphasis could NOT be measured from the files. These are from watching:
- Energetic, conversational, rising intonation on the chapter's key fact, short drop on the consequence.
- Present-tense, short sentences, 6-14 words.
- Our version: ElevenLabs cloned voice, 1.15x tempo, normalise to about -16 dB mean, true peak at or below -1 dB.
- To refine later: record 2-3 reference clips and compare pitch range and words per minute.

## 7. Close and CTA
- Recap stack ("So basically...") one row per item, then a decision question ("So, which one?") that makes viewers pick in comments.
- Final card: single follow card or "Comment <keyword>" or link-in-bio card. The last frame matches the first so the reel loops.
- Keep the CTA to one action.

## 8. Visual system
- Palette per chapter shifts (pastel gradient for light cards, near-black with violet glow for dark cards). Keep one accent per video.
- Rounded UI cards with soft shadow, product tiles in a 3x2 grid, hub-and-spoke diagrams for "how it works".
- Keep text inside the safe area: leave the right 15% and bottom 20% clear for Instagram buttons and the caption.

## 9. Production checklist
1. Run the script through NexusWriter rules: hook, setup, payload, CTA, spoken-aloud test.
2. Fact-check each claim against primary sources and note them in the project doc.
3. Voiceover at 1.15x, then transcribe for word timings (words.json).
4. Render with render.py, matching sections 3-5.
5. Check: hook in 2s, change every 2s, captions 2-4 words, recap, CTA, loop.
6. Publish only after the user approves. Start with private or unlisted.
