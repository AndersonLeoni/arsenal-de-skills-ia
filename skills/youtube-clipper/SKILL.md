---
name: youtube-clipper
description: "Clip a YouTube video into short highlights with semantic chapters, precise cuts and subtitles. Adapted from op7418/Youtube-clipper-skill (MIT)."
---
# YouTube Clipper

Adapted from [op7418/Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill) (MIT).

Use when the user wants short highlights from a long YouTube video.

## Flow
1. Get the transcript and split the video into semantic chapters.
2. Pick highlight moments by idea completeness, not by keyword alone. Show the candidate list with timestamps before cutting.
3. Cut precisely with ffmpeg, frame vertical when the destination is Shorts/Reels, and keep the speaker's face safe from captions.
4. Add subtitles from the transcript, in the user's language, and a short social summary per clip.
5. Respect rights: clip the user's own videos or content they have permission to reuse. Name the source in the caption.
6. Verify each clip (start/end mid-sentence, caption timing, loudness) before delivering.
