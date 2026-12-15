# Processing Log: Umm al-Barāhīn (as-Sanūsiyya)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

Source: SeekersGuidance course on Imam as-Sanusi's Umm al-Barahin by Shaykh Hamza Karamali, YouTube playlist PLMD65DMBWQG4ietyE5RYM-j4o2RKIjbOY (40 videos, about 20 h, English with Arabic quotations). The videos were already in Talip's archive (SeekersGuidance download, `#SEEKERSGUIDANCE/AQIDAH/Sharh Umm al-Barahīn`) and were moved on 2026-12-09 to `#Durūs/'Aqidah/Umm al-Barahin/Shaykh Hamzah Karamali`; they keep their names and topic subfolders (overview.json `files`), and match the playlist one to one by position (video ids in `youtube_ids`). Whisper large-v3, beam 5, word timestamps, no VAD, no hotwords, language auto, leading silence skipped. First subject of the new `aqidah` library folder.

## Timeline
- 2026-12-09 14:43 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 21-40: all imported.
- 2026-12-09 14:50 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 12-20 (taken over from the local GPU, which reads the mp4 slowly from Proton Drive): all imported.
- 2026-12-09 15:01 (local): Whisper on the local GTX 1070 Ti (int8_float32, large-v3, no VAD), lessons 1-11: all done; validate 1-40: 39 OK, 1 flagged (36: 1-word loop).
- 2026-12-09 15:07 (local): Second run of lesson 36 (local, int8) merged with the first (merge_whisper.py, consolidated). Still flagged for a 1-word loop at 21.4 min in both runs: read, it is the teacher hesitating ('why why what what'), not a Whisper loop. Topics, README and log done; series complete.

## Problems and Findings

- The local GPU was slow on this series for a reason outside Whisper: reading each mp4 from Proton Drive took about 20 minutes per lesson while transcribing took 1-4 minutes. So Modal took lessons 12-40, the local GPU did 1-11.
- Lessons 23 and 24 (course numbers 22 and 23) are episodes 06 and 08 of his separate series 'Why Islam is True', placed into the course by SeekersGuidance.
- Not checked by a person; topics are the video titles.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8): 1 lessons, 2026-12-09 to 2026-12-09, mean runtime 5.1 min
- Whisper on **local** (int8_float32): 11 lessons, 2026-12-09 to 2026-12-09, mean runtime 3.1 min
- Whisper on **modal-t4** (float16): 28 lessons, 2026-12-09 to 2026-12-09, mean runtime 2.5 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 40 transcripts in the text folder, 41 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 28 min |  | 2026-12-09 14:30, without VAD | 3.2 min | 3935 | 142 | 0.92 | OK |  |  |
| 2 | 21 min |  | 2026-12-09 14:33, without VAD | 2.5 min | 3044 | 145 | 0.92 | OK |  |  |
| 2 | 32 min |  | 2026-12-09 14:37, without VAD | 3.9 min | 4390 | 136 | 0.95 | OK |  |  |
| 3 | 35 min |  | 2026-12-09 14:41, without VAD | 4.2 min | 4892 | 139 | 0.94 | OK |  |  |
| 4 | 10 min |  | 2026-12-09 14:42, without VAD | 1.2 min | 1600 | 161 | 0.94 | OK |  |  |
| 5 | 18 min |  | 2026-12-09 14:44, without VAD | 2.0 min | 2579 | 147 | 0.93 | OK |  |  |
| 6 | 28 min |  | 2026-12-09 14:47, without VAD | 3.2 min | 4275 | 153 | 0.94 | OK |  |  |
| 7 | 37 min |  | 2026-12-09 14:51, without VAD | 3.9 min | 5156 | 140 | 0.93 | OK |  |  |
| 8 | 56 min |  | 2026-12-09 14:57, without VAD | 6.1 min | 7946 | 142 | 0.94 | OK |  |  |
| 9 | 15 min |  | 2026-12-09 14:59, without VAD | 1.6 min | 2161 | 148 | 0.94 | OK |  |  |
| 10 | 19 min |  | 2026-12-09 15:01, without VAD | 1.9 min | 2491 | 134 | 0.94 | OK |  |  |
| 11 | 17 min |  | 2026-12-09 13:45, without VAD, modal-t4 | 1.4 min | 2613 | 154 | 0.94 | OK |  |  |
| 12 | 5 min |  | 2026-12-09 13:44, without VAD, modal-t4 | 0.3 min | 493 | 96 | 0.92 | OK |  |  |
| 13 | 11 min |  | 2026-12-09 13:45, without VAD, modal-t4 | 0.9 min | 1473 | 136 | 0.93 | OK |  |  |
| 14 | 58 min |  | 2026-12-09 13:48, without VAD, modal-t4 | 4.3 min | 7675 | 133 | 0.93 | OK |  |  |
| 15 | 28 min |  | 2026-12-09 13:46, without VAD, modal-t4 | 2.2 min | 4070 | 143 | 0.93 | OK |  |  |
| 16 | 26 min |  | 2026-12-09 13:47, without VAD, modal-t4 | 2.2 min | 3880 | 150 | 0.94 | OK |  |  |
| 17 | 16 min |  | 2026-12-09 13:47, without VAD, modal-t4 | 1.4 min | 2270 | 141 | 0.94 | OK |  |  |
| 18 | 28 min |  | 2026-12-09 13:49, without VAD, modal-t4 | 2.2 min | 4297 | 151 | 0.95 | OK |  |  |
| 19 | 32 min |  | 2026-12-09 13:50, without VAD, modal-t4 | 2.8 min | 4777 | 151 | 0.94 | OK |  |  |
| 20 | 48 min |  | 2026-12-09 13:31, without VAD, modal-t4 | 3.6 min | 7003 | 145 | 0.93 | OK |  |  |
| 21 | 61 min |  | 2026-12-09 13:33, without VAD, modal-t4 | 4.9 min | 9238 | 150 | 0.94 | OK |  |  |
| 22 | 30 min |  | 2026-12-09 13:31, without VAD, modal-t4 | 3.0 min | 4498 | 149 | 0.97 | OK |  |  |
| 23 | 108 min |  | 2026-12-09 13:38, without VAD, modal-t4 | 9.5 min | 16178 | 150 | 0.97 | OK |  |  |
| 24 | 35 min |  | 2026-12-09 13:34, without VAD, modal-t4 | 2.4 min | 4554 | 132 | 0.93 | OK |  |  |
| 25 | 28 min |  | 2026-12-09 13:34, without VAD, modal-t4 | 2.6 min | 4042 | 143 | 0.93 | OK |  |  |
| 26 | 26 min |  | 2026-12-09 13:35, without VAD, modal-t4 | 1.9 min | 3407 | 133 | 0.94 | OK |  |  |
| 27 | 22 min |  | 2026-12-09 13:35, without VAD, modal-t4 | 1.7 min | 3106 | 143 | 0.93 | OK |  |  |
| 28 | 14 min |  | 2026-12-09 13:35, without VAD, modal-t4 | 1.2 min | 2040 | 144 | 0.93 | OK |  |  |
| 29 | 13 min |  | 2026-12-09 13:36, without VAD, modal-t4 | 1.0 min | 1851 | 147 | 0.93 | OK |  |  |
| 30 | 22 min |  | 2026-12-09 13:37, without VAD, modal-t4 | 1.7 min | 3359 | 154 | 0.94 | OK |  |  |
| 31 | 34 min |  | 2026-12-09 13:38, without VAD, modal-t4 | 2.7 min | 5093 | 152 | 0.93 | OK |  |  |
| 32 | 41 min |  | 2026-12-09 13:39, without VAD, modal-t4 | 3.2 min | 6356 | 154 | 0.94 | OK |  |  |
| 33 | 34 min |  | 2026-12-09 13:40, without VAD, modal-t4 | 2.5 min | 4966 | 147 | 0.94 | OK |  |  |
| 34 | 30 min |  | 2026-12-09 13:41, without VAD, modal-t4 | 3.1 min | 4825 | 163 | 0.93 | OK |  |  |
| 35 | 42 min |  | not recorded | not recorded | 6558 | 156 | 0.95 | FLAGGED: 1-word loop 8x at 21.4 min |  |  |
| 36 | 31 min |  | 2026-12-09 13:42, without VAD, modal-t4 | 2.5 min | 4795 | 155 | 0.94 | OK |  |  |
| 37 | 31 min |  | 2026-12-09 13:42, without VAD, modal-t4 | 2.6 min | 4972 | 158 | 0.95 | OK |  |  |
| 38 | 19 min |  | 2026-12-09 13:43, without VAD, modal-t4 | 1.9 min | 3252 | 173 | 0.94 | OK |  |  |
| 39 | 11 min |  | 2026-12-09 13:43, without VAD, modal-t4 | 1.0 min | 1888 | 166 | 0.93 | OK |  |  |
<!-- TABLE END -->
