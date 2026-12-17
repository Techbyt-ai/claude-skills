---
name: "ai-reel-editor"
description: "Edit vertical AI-news Reels and TikToks in a split-screen creator style: animated graphics on top, talking face below, one-word captions, fast cuts, follow end card. Use when assembling or restyling short videos."
---

# AI Reel Editor

Builds short AI-news videos with ffmpeg, Pillow and ASS subtitles. The style below was measured from two reference creator videos (57.8s and 48.8s, 576x1024, 25fps).

## Style spec
- **Canvas:** 1080x1920, 30fps. Safe area: keep captions and text 150px from the sides and out of the top 200px and bottom 330px.
- **Split screen (default layout):** top ~45% is a graphic or screen card, bottom ~55% is the presenter (face cam). Captions sit on the seam between them. Occasionally go full-screen on a graphic, or full-screen on the face, to reset attention.
- **Hook (first 2s):** a bold title card with a number or contrast ("100 JOBS?" then "0 INTERVIEWS" then "10 INTERVIEWS"), with a short underline accent, while the presenter starts talking underneath.
- **Pacing:** graphic changes every 2-4s; cut to the face between graphics. Never hold one image longer than about 5s.
- **Captions:** one word at a time, synced to the speech, sentence case, bold white with a semi-transparent dark rounded pill, larger on emphasis words. Emphasis can use animated or colored text for key numbers.
- **Graphic vocabulary:** typed-prompt screen recordings, UI mockups (chat window, calendar), logos as plain wordmarks, file lists, progress bars, big stat text. Draw these as images with Pillow rather than using real brand logos or real people.
- **Ending:** a comment question, then a search-bar card showing the follow handle.
- **Audio:** continuous voiceover with almost no dead air (about 6-8% near-silent). Leave music out unless the user supplies a track.

## Build pipeline
1. **Voiceover first.** Generate or receive the audio, then find sentence boundaries by measuring RMS in 200ms windows and listing silences over 0.4s. All cuts hang on these.
2. **Timeline.** Write a list of (start, end, layer) segments. Face segments use the talking clip or portrait; card segments use generated stills or screen mockups.
3. **Render each segment** with ffmpeg zoompan (upscale first to avoid jitter) or a crop of the talking clip, add a 0.1s fade-in, then concat with `-c copy`.
4. **Captions.** If word timestamps are available, use them; otherwise spread words across each sentence window by character count. Write ASS with a Cap style (DejaVu Sans Bold, outline, alignment bottom-center).
5. **Mux** the voiceover, cut to the voiceover length, and encode H.264 yuv420p.
6. **Check the work.** Extract frames at every segment midpoint into a contact sheet and look at them: text inside the frame, no leftover overlaps, follow card present.

## Lip-sync honesty
Measure it before claiming it: run MediaPipe FaceLandmarker on the clip, compute mouth aperture per frame, and correlate with the audio loudness envelope. A correlation below about 0.5, or a wide-open mouth during silence, means the sync is not usable. Cover weak stretches with graphic cards, keep face shots short, and tell the user the measured result.

## Rules
- Label AI-generated voice and likeness with the platform's own AI toggle; do not burn disclaimer text into the video unless asked.
- Attribute statistics to their source on screen (for example "per Anthropic data") and mark allegations as allegations.
- Do not copy watermarks, logos or footage from reference videos; take the structure and timing only.
- Ask before spending paid generation credits that exceed the user's stated budget; check cost first with the tool's cost preview.