---
name: ffmpeg-video-tools
description: "Edit real video/audio files locally with FFmpeg: cut, frame 9:16, captions, loudness and delivery checks. Adapted from kajisho5/ffmpeg-skill (MIT)."
---
# FFmpeg Video Tools

Adapted in Portuguese from [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (MIT). Install the upstream skill for its 41 local tools; this file is the operating flow.

Use whenever the user mentions a video/audio file, footage, captions, reels, shorts, LUFS or ffmpeg, even without saying "edit".

## Flow
1. Probe first (duration, streams, loudness). Never guess.
2. Edit without re-encoding when possible. Never overwrite the original file.
3. Frame for the destination (9:16, 1:1, 16:9), cut silences/pauses, burn or mux captions from a supplied SRT or a local transcription. Never invent caption speech.
4. Normalize loudness for the platform (typical reel target: -14 LUFS).
5. Check delivery per platform and look at a frame sheet after any visual change.
6. Plan before writing: use the tools' dry-run mode and show the plan for anything destructive.
7. This skill executes the edit; it does not decide the right cut or approve the result. The user does.
