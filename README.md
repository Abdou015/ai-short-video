# AI Short Video

A starter repository for creating polished short-form videos for YouTube Shorts, TikTok, and Instagram Reels using GitHub Copilot agents and skills.

## Included

- **Video Director agent**: turns a topic or script into a production plan and platform variants.
- **Video Editor agent**: implements editing timelines, overlays, subtitles, exports, and quality checks.
- **Short Video Production skill**: reusable guidance for scripting, FFmpeg, captions, and platform export specs.

## Copilot locations

- `.github/agents/video-director.agent.md`
- `.github/agents/video-editor.agent.md`
- `.github/skills/short-video-production/SKILL.md`

## Recommended workflow

1. Ask `@video-director` to create a hook, 30-second script, shot list, and YouTube/TikTok/Instagram variants.
2. Ask `@video-editor` to implement the timeline and export pipeline.
3. Add source media to `assets/`, run checks, and export through the project's chosen video tool.

## Repository structure

```text
assets/       Source footage, images, audio, and brand assets
projects/     Editing projects or generated timeline files
output/       Final exports
scripts/      Rendering and validation scripts
```

## Getting started

Install the toolchain used by the implementation you choose, for example FFmpeg or an editing framework. Keep source assets under `assets/` and never commit API keys or private media.
