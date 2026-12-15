# Processing Log: Umm al-Barāhīn (as-Sanūsiyya)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: YouTube playlist PLPTN9H4nZ78yZFdYGUIs4Dh-nczmVnB3n (channel السادة الماتريدية), 50 videos, about 50.1 h, downloaded as mp3 with `yt-dlp` on 2026-12-09. Lesson number = playlist position = the channel's lesson number in the titles (1-50, the last titled "والأخير").
- Whisper: faster-whisper 1.2.1, large-v3, beam 5, word timestamps, `condition_on_previous_text` off, without VAD, without hotwords, language `ar`, no leading silence skipped.
- First runs: local GTX 1070 Ti, `int8_float32`, all 50 lessons (`transcribe.py`).
- Second runs of the 16 lessons `validate.py` flagged (5 8 13 15 16 22 24 29 30 31 34 35 38 44 49 50): modal.com Tesla T4 (`modal_run.py --out "Whisper (second run)"`). Lessons 5-24 ran once with `float16`; lessons 29-50 ran twice, once with `float16` and once with `int8_float16`, because the Modal client was restarted (see Timeline). The raw data that stayed in `Transcripts\Whisper (second run)\Raw Data` and went into the merge is the later of the two: `int8_float16` for 29, 30, 31, 34, 38, 44, 49, 50 and `float16` for 35 (word counts in the `.merge.json` files match those `runs.jsonl` lines).
- Merge: `merge_whisper.py` (first run A, second run B, the more confident word wins), then `consolidate_whisper.py` made the merged text the lesson's transcript (`Whisper/Raw Data/versions.json`: 16 lessons = merged). First-run raw data in OneDrive `Transcripts\Whisper (original)\Raw Data`, merge decisions in `Transcripts\Whisper\Raw Data\*.merge.json`.
- Times: local runs in `runs.jsonl` are local time (UTC+1); the Modal lines appear to be UTC (the raw data files were written one hour after the `date` of their line).
- File names: recordings, transcripts and raw data renamed on 2026-12-10 from the YouTube titles (`NNN - شرح أم البراهين الدرس N - الشيخ العلامة النظار سعيد فودة حفظه الله تعالى [VideoId]`, no topic) to `NNN - <Arabic topic>` with `rename_lessons.py` (mapping in `renames.json`); video ids in `overview.json` `youtube_ids`.

## Timeline

- 2026-12-09: playlist chosen and downloaded, `overview.json` committed.
- 2026-12-09 21:24 to 2026-12-10 03:47 (local): first runs of lessons 1-24 on the local GPU.
- 2026-12-10 03:53: a Windows Update reboot stopped the run at 25 of 50. Restarted in the morning under a keep-awake wrapper; lessons 25-50 ran 07:39 to 14:43. 50 of 50 committed (`Whisper: Umm al-Barahin Fuda lessons 1-50 (large-v3, local)`).
- 2026-12-10 afternoon: `validate.py` flagged 16 lessons. Second runs on Modal: lessons 5-24 at 15:23-15:35 (UTC in `runs.jsonl`). The Modal client was then killed by mistake and restarted; the restarted call skipped finished lessons, but lessons 29-50, already started remotely, finished in both calls (15:43-16:05 UTC, see Setup).
- 2026-12-10 evening: merge, consolidate, validate (48 OK, 2 flagged); topics, renaming, this log, README line; recordings shrunk to 64 kbps mono (`shrink_mp3.py 64`).

## Problems and Findings

- `validate.py` after the first runs: 34 OK, 16 flagged (5 8 13 15 16 22 24 29 30 31 34 35 38 44 49 50). After second runs and merge: 48 OK, 2 flagged: lesson 16, a 3-word loop 35 times at 12.1 min (16 words without duration at 11.9 min); lesson 38, a 1-word loop 10 times at 46.3 min. Both stay as they are; the passages were not listened to. A third engine for them was not tried.
- Lesson 6 took 59.6 min for 61.6 min of audio on the local GPU (others 10-20 min); the cause was not checked (probably the machine being in use or throttled).
- Duplicates in the playlist: the same recording appears twice under different numbers, judged from the transcripts (word-trigram overlap 0.20-0.36 against below 0.1 for all other pairs, same opening and closing words) and durations (differing by 12-76 s): 4 = 15, 5 = 16, 11 = 13, 33 = 35. Each copy was transcribed on its own; not checked by listening which copy is complete.
- Order: the playlist is not in the order of the book in places. 4, 5 and 11 belong to the attributes (12-23); 34 reads the definitions of wajib, ja'iz and mustahil again with the commentary, as lessons 3 and 6 do. Several lessons start mid-sentence, so the channel's cuts do not match the sessions. Files were not renumbered.
- The teacher reads and explains as-Sanusi's own commentary (Sharh Umm al-Barahin), not only the matn.
- Topics are suggestions from the first minutes and the matn quotations in each transcript (the video titles give only the number); not checked by listening. Lessons that continue a chapter are named after what they start with.
- Not checked: the transcripts were not read beyond samples; no diarization; no comparison with another engine.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 34 lessons, 2026-12-09 to 2026-12-10, mean runtime 15.7 min
- Whisper on **modal-t4** (float16): 8 lessons, 2026-12-10 to 2026-12-10, mean runtime 9.2 min
- Whisper on **modal-t4** (int8_float16): 8 lessons, 2026-12-10 to 2026-12-10, mean runtime 10.2 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 50 transcripts in the text folder, 66 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 16 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 16 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 89 min |  | 2026-12-09 21:40, without VAD | 16.0 min | 9053 | 102 | 0.91 | OK |  |  |
| 2 | 22 min |  | 2026-12-09 21:46, without VAD | 5.5 min | 2420 | 110 | 0.87 | OK |  |  |
| 3 | 91 min |  | 2026-12-09 22:04, without VAD | 17.9 min | 8745 | 96 | 0.88 | OK |  |  |
| 4 | 62 min |  | 2026-12-09 22:26, without VAD | 21.6 min | 6364 | 103 | 0.94 | OK |  |  |
| 5 | 44 min |  | not recorded | not recorded | 4431 | 101 | 0.92 | OK |  |  |
| 6 | 62 min |  | 2026-12-09 23:43, without VAD | 59.6 min | 6201 | 101 | 0.86 | OK |  |  |
| 7 | 61 min |  | 2026-12-09 23:57, without VAD | 13.7 min | 6099 | 100 | 0.88 | OK |  |  |
| 8 | 61 min |  | not recorded | not recorded | 6463 | 107 | 0.89 | OK |  |  |
| 9 | 63 min |  | 2026-12-10 00:30, without VAD | 17.6 min | 6158 | 97 | 0.86 | OK |  |  |
| 10 | 61 min |  | 2026-12-10 00:43, without VAD | 12.5 min | 6724 | 110 | 0.84 | OK |  |  |
| 11 | 51 min |  | 2026-12-10 00:54, without VAD | 10.9 min | 4927 | 96 | 0.86 | OK |  |  |
| 12 | 59 min |  | 2026-12-10 01:08, without VAD | 13.9 min | 6337 | 107 | 0.90 | OK |  |  |
| 13 | 51 min |  | not recorded | not recorded | 5183 | 102 | 0.88 | OK |  |  |
| 14 | 62 min |  | 2026-12-10 01:39, without VAD | 20.0 min | 6336 | 102 | 0.88 | OK |  |  |
| 15 | 63 min |  | not recorded | not recorded | 6354 | 101 | 0.88 | OK |  |  |
| 16 | 42 min |  | not recorded | not recorded | 4678 | 112 | 0.84 | FLAGGED: 3-word loop 35x at 12.1 min; 16 words without duration at 11.9 min |  |  |
| 17 | 62 min |  | 2026-12-10 02:22, without VAD | 14.4 min | 6312 | 101 | 0.91 | OK |  |  |
| 18 | 42 min |  | 2026-12-10 02:31, without VAD | 8.6 min | 4369 | 105 | 0.87 | OK |  |  |
| 19 | 62 min |  | 2026-12-10 02:44, without VAD | 13.2 min | 5984 | 97 | 0.88 | OK |  |  |
| 20 | 59 min |  | 2026-12-10 02:55, without VAD | 10.7 min | 6034 | 102 | 0.88 | OK |  |  |
| 21 | 61 min |  | 2026-12-10 03:12, without VAD | 17.0 min | 6839 | 112 | 0.90 | OK |  |  |
| 22 | 55 min |  | not recorded | not recorded | 5832 | 107 | 0.87 | OK |  |  |
| 23 | 42 min |  | 2026-12-10 03:35, without VAD | 9.8 min | 4305 | 102 | 0.88 | OK |  |  |
| 24 | 61 min |  | not recorded | not recorded | 5758 | 94 | 0.84 | OK |  |  |
| 25 | 39 min |  | 2026-12-10 07:48, without VAD | 9.5 min | 3784 | 97 | 0.88 | OK |  |  |
| 26 | 60 min |  | 2026-12-10 08:07, without VAD | 18.6 min | 6482 | 108 | 0.88 | OK |  |  |
| 27 | 61 min |  | 2026-12-10 08:22, without VAD | 14.4 min | 6344 | 104 | 0.88 | OK |  |  |
| 28 | 62 min |  | 2026-12-10 08:36, without VAD | 13.9 min | 6301 | 102 | 0.90 | OK |  |  |
| 29 | 91 min |  | not recorded | not recorded | 9066 | 100 | 0.88 | OK |  |  |
| 30 | 85 min |  | not recorded | not recorded | 8480 | 100 | 0.88 | OK |  |  |
| 31 | 62 min |  | not recorded | not recorded | 6388 | 103 | 0.89 | OK |  |  |
| 32 | 87 min |  | 2026-12-10 09:50, without VAD | 19.5 min | 8581 | 98 | 0.88 | OK |  |  |
| 33 | 60 min |  | 2026-12-10 10:02, without VAD | 12.0 min | 6168 | 104 | 0.90 | OK |  |  |
| 34 | 61 min |  | not recorded | not recorded | 5894 | 97 | 0.86 | OK |  |  |
| 35 | 60 min |  | not recorded | not recorded | 6525 | 109 | 0.90 | OK |  |  |
| 36 | 62 min |  | 2026-12-10 10:43, without VAD | 14.9 min | 6627 | 106 | 0.90 | OK |  |  |
| 37 | 61 min |  | 2026-12-10 11:01, without VAD | 17.9 min | 6364 | 104 | 0.89 | OK |  |  |
| 38 | 53 min |  | not recorded | not recorded | 5839 | 110 | 0.85 | FLAGGED: 1-word loop 10x at 46.3 min |  |  |
| 39 | 60 min |  | 2026-12-10 11:30, without VAD | 13.7 min | 6314 | 105 | 0.89 | OK |  |  |
| 40 | 62 min |  | 2026-12-10 11:45, without VAD | 14.4 min | 6443 | 104 | 0.88 | OK |  |  |
| 41 | 61 min |  | 2026-12-10 12:00, without VAD | 15.5 min | 6418 | 106 | 0.88 | OK |  |  |
| 42 | 62 min |  | 2026-12-10 12:16, without VAD | 15.4 min | 6372 | 102 | 0.90 | OK |  |  |
| 43 | 61 min |  | 2026-12-10 12:33, without VAD | 17.1 min | 6544 | 107 | 0.85 | OK |  |  |
| 44 | 61 min |  | not recorded | not recorded | 6339 | 104 | 0.89 | OK |  |  |
| 45 | 41 min |  | 2026-12-10 12:59, without VAD | 7.7 min | 3947 | 97 | 0.89 | OK |  |  |
| 46 | 63 min |  | 2026-12-10 13:17, without VAD | 17.6 min | 6689 | 107 | 0.89 | OK |  |  |
| 47 | 62 min |  | 2026-12-10 13:30, without VAD | 12.5 min | 6941 | 112 | 0.90 | OK |  |  |
| 48 | 62 min |  | 2026-12-10 13:46, without VAD | 16.0 min | 7190 | 115 | 0.92 | OK |  |  |
| 49 | 61 min |  | not recorded | not recorded | 6752 | 112 | 0.89 | OK |  |  |
| 50 | 60 min |  | not recorded | not recorded | 7082 | 118 | 0.90 | OK |  |  |
<!-- TABLE END -->
