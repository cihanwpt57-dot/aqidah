# Processing Log: Why Islam is True

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: YouTube playlist PL4mTEQpP9b5FW5-X64voMH1v-cGOUoloK (SeekersGuidance, 13 videos, newest first), downloaded 2026-12-11 with yt-dlp as mp3 (quality 5). Files named NNN = the teacher's number in the video title (01-12), not the playlist position; video ids in overview.json youtube_ids. Playlist entry 5 (a 3-minute appeal by Shaykh Faraz Rabbani) left out.
- Whisper: faster-whisper 1.2.1, large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language auto, local GTX 1070 Ti int8_float32.

## Timeline

- 2026-12-11 00:12 (local): 12 lessons downloaded (5.4 h audio).
- 00:29-01:12 (local): Whisper 1-12 (37.7 min runtime in all), validate.py: 12 OK, 0 flagged.

## Problems and Findings

- None found by validate.py. Not checked: nothing was listened to.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 12 lessons, 2026-12-11 to 2026-12-11, mean runtime 3.4 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 12 transcripts in the text folder, 12 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 min |  | 2026-12-11 00:29, without VAD | 1.1 min | 1315 | 135 | 0.97 | OK |  |  |
| 2 | 24 min |  | 2026-12-11 00:32, without VAD | 3.1 min | 3550 | 146 | 0.97 | OK |  |  |
| 3 | 18 min |  | 2026-12-11 00:35, without VAD | 2.1 min | 2556 | 145 | 0.97 | OK |  |  |
| 4 | 20 min |  | 2026-12-11 00:37, without VAD | 2.4 min | 2866 | 142 | 0.98 | OK |  |  |
| 5 | 27 min |  | 2026-12-11 00:40, without VAD | 3.1 min | 3695 | 135 | 0.98 | OK |  |  |
| 6 | 31 min |  | 2026-12-11 00:44, without VAD | 3.7 min | 4647 | 150 | 0.98 | OK |  |  |
| 7 | 24 min |  | 2026-12-11 00:48, without VAD | 3.3 min | 3778 | 159 | 0.98 | OK |  |  |
| 8 | 109 min |  | 2026-12-11 01:02, without VAD | 14.1 min | 16256 | 149 | 0.98 | OK |  |  |
| 9 | 7 min |  | 2026-12-11 01:03, without VAD | 0.9 min | 1044 | 155 | 0.98 | OK |  |  |
| 10 | 11 min |  | 2026-12-11 01:05, without VAD | 1.3 min | 1602 | 142 | 0.97 | OK |  |  |
| 11 | 39 min |  | 2026-12-11 01:09, without VAD | 4.6 min | 5552 | 142 | 0.98 | OK |  |  |
| 12 | 9 min |  | 2026-12-11 01:11, without VAD | 1.0 min | 1212 | 136 | 0.98 | OK |  |  |
<!-- TABLE END -->
