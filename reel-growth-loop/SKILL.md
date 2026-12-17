---
name: "reel-growth-loop"
description: "Run Thilak's Ripping-style reel loop: find winners, script, produce, score before posting with viralcheck.py, post, analyse results, repurpose winners."
---

# Reel growth loop (Ripping-style, built from our own tools)

Ripping (getripping.com, a paid Claude Code plugin) runs six stages: Swipe, Script, Produce, Post, Analyze, Repurpose, plus a "Virality Brain" that scores a reel before posting. We run the same loop with tools we already have. Use this when Thilak asks for a new reel end to end, a pre-post check, a results review, or to repurpose a winner.

## 1. Swipe: find winners
- Use the daily scout docs and the ig-viral playbook (via the instagram-agent skill) to find reels and videos in the AI-tools niche that beat their own account's usual numbers. Rank by outlier ratio (views / that account's median), not raw views.
- YouTube channels: list latest uploads with Firecrawl's youtube-com provider (videos/channel_videos) and transcripts with videos/video_transcript.
- Save picks to the project as `claude/swipe-<date>.md` (title, link, outlier ratio, hook formula).

## 2. Script
- ig-reel playbook: three hook options from different formulas, scored with hookscore.py; ship only a hook scoring 50+.
- Standing rules: no dates, no em dashes, no hype words, no invented numbers, sources on screen, 60-70 s, one comment keyword CTA (e.g. BRAIN) that has a real lead magnet behind it, credit the original creator.
- Voice profile: project doc `claude/instagram-voice.md`.
- Script playbook from our own winners (FAST, ECC, 7 GitHub repos, 3D moves): read project doc `claude/script-playbook-2026-12-10.md` before writing any script and apply every rule: practical numbered list with a why-line per item, belief change, a named person who would send it plus a send line in the last third, one goal per reel, keyword only with a built PDF, a one-word-answer question when the goal is comments, 60-70 s, a change on screen every 2 s, and a last line that echoes a hook word. News-question reels and short promos did not earn saves or shares, so avoid them.
- Use the scripting upgrades in `viral-content-playbook` section 9 (named-authority + built-X + specific-number hook, every beat tagged with the on-screen proof it shows, keyword line first in the caption, tool-name keywords with one evergreen guide per tool).
- Write the script as a beat sheet: one row per spoken line with the second it lands, the visual that proves it, and the caption chip. Flag any line that has no visual and any stretch over 2 s with nothing new on screen before voicing.
- Competitor teardowns (for example `claude/godofprompt-teardown-2026-12-01.md`) feed the Swipe step: copy the structure and timing, never the words, faces or brand names.

## 3. Produce
- Use the one-click pipeline (`claude/one-click-reel-pipeline.md`) or the low-token-reel-pipeline skill. Styles come from reference-video-design-learning (latest: Ripping product-UI style, `claude/ripping-style-lessons-2026-11-05.md`).
- Always loudnorm the final mix to about -14 LUFS, true peak -1 dBTP.

## 4. Check before posting (our Virality Brain)
- If `/home/claude/auto/viralcheck.py` is missing, read project doc `claude/viralcheck.py` and write it there.
- Run: `python3 /home/claude/auto/viralcheck.py final.mp4 --words words.json --speed <voice tempo>`
- It reports a score out of 100, an estimated retention curve (heuristic, say so), visual beats per 10 s, loudness, and fixes pinned to the second: stretches over 2.5 s with nothing new on screen, a slow first frame, a weak hook pace, voice pauses, dead air, missing loop word, wrong length or aspect.
- Fix every pinned item, re-render, re-run until 80+ (STRONG). Show Thilak the report next to the final video.

## 5. Post
- Only after Thilak says yes. Host via Higgsfield upload; Instagram and TikTok through Zernio; YouTube Short through Metricool. AI-content labels on.

## 6. Analyse
- 48-72 h after posting, pull views, average watch time, shares, saves and follows (Metricool analytics tools, Zernio where available).
- Compare each reel to the account's median ("x usual") and to its viralcheck score. Append a row to project doc `claude/reel-results.md`: date posted, title, hook formula, viralcheck score, views, x usual, avg watch, saves, follows.
- Note which hooks and styles beat the median; feed them into the next Swipe and Script.

## 7. Repurpose winners
- Any reel at 2x usual or better: write three new hooks from it, a 4-6 slide carousel (`claude/carousel-format.md`), and a 5-frame Story sequence; offer a follow-up reel.