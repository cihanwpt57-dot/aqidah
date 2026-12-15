# ʿAqīda – Transkripte

Glaubenslehre (ʿAqīda): automatisch erzeugte Transkripte (überwiegend Whisper large-v3) von Unterrichtsreihen.
Übernommen am 15.12.2026 aus einer Proton-Drive-Sammlung („YouTube Transcripts“).

| Reihe | Lehrer | Sprache | Lektionen | Hauptfassung | Playlist |
|---|---|---|---|---|---|
| Lum'at al-I'tiqad (Ibn Qudamah), English lessons | Shaykh John Starling | Englisch | 13 | `transcripts/Lum'at al-I'tiqad/Shaykh John Starling/Whisper/` | https://www.youtube.com/playlist?list=PL5XYYASAThg_v596Bk2zb-Vm-m19N6IkO |
| Umm al-Barāhīn (as-Sanūsiyya) | Shaykh Hamza Karamālī | Englisch | 40 | `transcripts/Umm al-Barahin/Shaykh Hamzah Karamali/Whisper/` | https://www.youtube.com/playlist?list=PLMD65DMBWQG4ietyE5RYM-j4o2RKIjbOY |
| Umm al-Barāhīn (as-Sanūsiyya) | Shaykh Saʿīd Fūda | Arabisch | 50 | `transcripts/Umm al-Barahin/Shaykh Sa'id Fudah/Whisper/` | https://www.youtube.com/playlist?list=PLPTN9H4nZ78yZFdYGUIs4Dh-nczmVnB3n |
| Why Islam is True | Shaykh Hamzah Karamali | Englisch | 12 | `transcripts/Why Islam is True/Shaykh Hamzah Karamali/Whisper/` | https://youtube.com/playlist?list=PL4mTEQpP9b5FW5-X64voMH1v-cGOUoloK |

## Aufbau

- `transcripts/<Werk>/<Lehrer>/<Fassung>/<NNN> - <Thema> [Video-ID].md` – eine Lektion pro Datei, jeder Absatz beginnt mit `[mm:ss]`.
- Fassungen: `Whisper` (Whisper large-v3), `Merged` (aus mehreren Quellen korrigiert; wo vorhanden die beste Fassung),
  `Jais-ASR`, `Gemini`, `Qwen` (Vergleichstranskripte), `Arqadhi` (redigierte Mitschriften von Freiwilligen).
- `overview.json` (Angaben zur Reihe, Themen je Lektion), `renames.json` (falls vorhanden: Original-YouTube-Titel mit
  Video-ID in `[…]`), `Processing Log.md`, `<Fassung>/Raw Data/` (Rohdaten).

## Hinweise zu den Reihen

### Lum'at al-I'tiqad (Ibn Qudamah), English lessons – Shaykh John Starling

Hanbali Disciples (North Carolina) course on Ibn Qudamah al-Maqdisi's Lum'at al-I'tiqad, Hanbali creed, in English with Arabic quotations. 13 recordings, about 13.9 h.

- Hanbali creed taught by a Hanbali teacher; not a Shafi'i source. Report what was said, not a settled position.
- The playlist is unlisted on YouTube and embedded on hanbalidisciples.com (page 'Lum'at al-I'tiqad'). Lesson numbers are playlist positions: lesson 1 is a biography of Ibn Qudamah, lessons 2-13 are the channel's lessons 01-12.
- No hotwords. Topics are the YouTube titles (2026-12-12). 'Shaykh' by the naming rule.

### Umm al-Barāhīn (as-Sanūsiyya) – Shaykh Hamza Karamālī

SeekersGuidance course on Imam as-Sanusi's Umm al-Barahin (al-'Aqida as-Sughra), Ash'ari theology, in English with Arabic quotations.

- Recordings were already in Talip's archive (SeekersGuidance download, moved 2026-12-09 from #SEEKERSGUIDANCE/AQIDAH/Sharh Umm al-Barahīn); they match the YouTube playlist one to one by position (40 videos, about 20 h). Lesson numbers are playlist positions; the file names carry the course's own numbers (1a, 1b, 2-39).
- Lessons 23 and 24 (course numbers 22 and 23) are episodes 06 and 08 of his separate series 'Why Islam is True', placed into the course by SeekersGuidance.
- Each video sits in a topic subfolder next to slides, pictures or the PDF; only the videos are transcribed.
- Topics are the video titles, written out in English (2026-12-09).

### Umm al-Barāhīn (as-Sanūsiyya) – Shaykh Saʿīd Fūda

Arabic lesson series (channel السادة الماتريدية): Shaykh Saʿīd Fūda explains Imam as-Sanūsī's Umm al-Barāhīn (al-ʿAqīda as-Ṣughrā), Ashʿarī theology. 50 lessons, about 50 hours; the last is titled 'الدرس 50 والأخير'.

- Lesson number = position in the playlist = the channel's lesson number (1-50).
- Chosen 2026-12-09 (Talip: a complete Sanusiyya course by Sa'id Fuda, free on YouTube) over PLeQnH42gYB30aotjYEeMhRKlZxg3nPRmK (133 short parts, 57 h, no sign of completeness).
- Whisper large-v3, without VAD and without hotwords, language ar. Unreviewed machine output.
- Topics suggested by Claude from the opening minutes and the matn quotations of each Whisper transcript (2026-12-10), not listened to; file names carry the same topic in Arabic.
- The playlist contains the same recording twice under different lesson numbers (judged from the transcripts and durations, which differ by 12-76 s): 4 = 15 (wahdaniyya), 5 = 16, 11 = 13, 33 = 35. Each copy was transcribed on its own.
- The playlist order is not the order of the book in places: 4, 5 and 11 belong to the attribute chapter (lessons 12-23), 34 reads the definitions of the three rational judgements again with the commentary. Several lessons start mid-sentence (the channel's cuts).

### Why Islam is True – Shaykh Hamzah Karamali

English course (YouTube channel SeekersGuidance) by Shaykh Hamza Karamali: rational arguments for God's existence and attributes (necessary being, the kalam cosmological argument, infinity, God and science, God's volition and unrestricted agency). 12 lessons, about 5.4 h.

- The playlist lists the lessons newest first; the lesson number here is the teacher's own number in the video title (01-12), not the playlist position. The playlist's fifth entry, a 3-minute appeal by Shaykh Faraz Rabbani (Supporting Scholars and Students in Need), is not a lesson and was left out.
- Whisper large-v3, without VAD and without hotwords, language auto (English with Arabic terms). Unreviewed machine output.
- File names and topics set by hand from the YouTube titles (2026-12-11).
