# Processing Log: Lum'at al-I'tiqad (Ibn Qudamah), English lessons

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: unlisted YouTube playlist PL5XYYASAThg_v596Bk2zb-Vm-m19N6IkO, embedded on hanbalidisciples.com, 13 videos, about 13.9 h, downloaded as mp3 on 2026-12-12.
- Whisper large-v3 (faster-whisper 1.2.1) on the local GTX 1070 Ti, `int8_float32`, beam 5, word timestamps, no VAD, `condition_on_previous_text` off, no hotwords, language `auto` (English lessons with Arabic quotations).
- Local GPU only (Talip, 2026-12-12: no Kaggle until he says so).

## Timeline

- 2026-12-12 16:13-18:06: Whisper, lessons 1-13 (queued after the language repairs of al-Waraqat and Ibn Juzayy).
- 2026-12-12 evening: `repair_language.py`, `review_language.py --apply`, `consolidate_whisper.py --apply`, `validate.py` (11 OK, 2 flagged).

## Problems and Findings

- **Wrong-language passages (language `auto`):** 18 marked passages, 2 replaced with an English reading, 1 of them put back by `review_language.py`; one replacement remains (lesson 13).
- **Lesson 4 flagged (15 words without duration at 0.2 min):** the opening du'a came out as an English translation with a repeated phrase ("upon those who follow him in his way" 3 times). Left as is.
- **Lesson 2 flagged (segment repeated 6 times):** short repeated segments; the text reads normally around it. Left as is.
- The teacher is Hanbali and teaches Hanbali creed: not a Shafi'i source.

## Not checked

- Nothing was listened to. Short wrong-language bits (under 12 Arabic words) are not searched for. Topics are the YouTube titles, not checked against the text.
- No second Whisper run: a second opinion needs another compute type (float16), which the local card cannot do, and Kaggle was not to be used.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 13 lessons, 2026-12-12 to 2026-12-12, mean runtime 8.1 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 13 transcripts in the text folder, 14 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 68 min |  | 2026-12-12 16:13, without VAD | 9.0 min | 9913 | 146 | 0.95 | OK |  |  |
| 2 | 52 min |  | 2026-12-12 16:21, without VAD | 7.2 min | 6655 | 127 | 0.95 | FLAGGED: segment repeated 6x |  |  |
| 3 | 71 min |  | 2026-12-12 16:30, without VAD | 9.4 min | 9302 | 132 | 0.93 | OK |  |  |
| 4 | 59 min |  | 2026-12-12 16:38, without VAD | 8.4 min | 7774 | 132 | 0.94 | FLAGGED: 15 words without duration at 0.2 min |  |  |
| 5 | 63 min |  | 2026-12-12 16:47, without VAD | 8.9 min | 8275 | 132 | 0.94 | OK |  |  |
| 6 | 52 min |  | 2026-12-12 16:54, without VAD | 7.0 min | 6633 | 127 | 0.94 | OK |  |  |
| 7 | 41 min |  | 2026-12-12 17:00, without VAD | 5.6 min | 5649 | 137 | 0.93 | OK |  |  |
| 8 | 46 min |  | 2026-12-12 17:07, without VAD | 6.7 min | 6714 | 146 | 0.94 | OK |  |  |
| 9 | 67 min |  | 2026-12-12 17:16, without VAD | 9.1 min | 9155 | 136 | 0.94 | OK |  |  |
| 10 | 83 min |  | 2026-12-12 17:28, without VAD | 12.2 min | 11908 | 144 | 0.95 | OK |  |  |
| 11 | 73 min |  | 2026-12-12 17:39, without VAD | 11.0 min | 10023 | 138 | 0.95 | OK |  |  |
| 12 | 71 min |  | 2026-12-12 17:49, without VAD | 10.6 min | 10150 | 142 | 0.95 | OK |  |  |
| 13 | 87 min |  | 2026-12-12 18:06, without VAD | 0.2 min | 13336 | 154 | 0.95 | OK |  |  |
<!-- TABLE END -->
