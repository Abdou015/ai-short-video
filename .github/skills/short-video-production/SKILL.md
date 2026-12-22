---
name: short-video-production
description: Create scripts, shot plans, captions, 9:16 timelines, and platform exports for YouTube Shorts, TikTok, and Instagram Reels.
---

# Short Video Production

Use this skill for social short-form video work.

## Workflow

1. Read the creative brief and inspect available source assets.
2. Confirm the target platform, duration, language, brand style, and required call to action.
3. Write or revise a script before rendering assets.
4. Map script lines to visual beats and subtitles.
5. Build the 9:16 timeline at the chosen frame rate.
6. Run technical and content checks.
7. Export one variant per target platform.

## Vertical framing

Use 1080x1920 for the main timeline unless the repository has a defined output standard. Preserve subject faces and important text within the following rough safe zones:

- Top UI: avoid the top 250 pixels.
- Bottom UI: avoid the bottom 350 pixels.
- Side margins: keep important elements 100 pixels inside each edge.

## Pacing

- Communicate the promise in 1-3 seconds.
- Use 1-4 second visual beats for most educational or story content.
- Change composition, b-roll, or emphasis every few seconds without overloading the viewer.
- End with one clear action.

## Captions

- Use a high-contrast background or text shadow.
- Limit on-screen words to roughly 1-3 seconds of reading time.
- Split long sentences at natural phrases.
- Verify names, URLs, numbers, and technical terms manually.
- Preserve original meaning and avoid fabricated quotations.

## Audio

- Normalize to a documented loudness target rather than relying on peak volume alone.
- Keep dialogue unobscured by music.
- Separate voice, music, and effects tracks when the source format allows it.

## FFmpeg starting point

Use this only as an informed template, not a substitute for project-specific media:

```bash
ffmpeg -i input.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" \
  -r 30 -c:v libx264 -preset medium -crf 18 -c:a aac -b:a 160k \
  -movflags +faststart output.mp4
```

## Validation checklist

- Resolution and sample aspect ratio are correct.
- Frame rate matches the timeline.
- Duration matches the brief.
- Audio exists and is synchronized.
- No source media is missing.
- Captions match spoken audio.
- Brand assets render at correct size and color.
- Output files are small enough for the target platform.
- A 9:16 preview has been manually inspected for safe zones.
