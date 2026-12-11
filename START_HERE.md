# The Quran Sounds: migration package (read this first)

This package moves the whole channel operation to a new account. Everything that was built, decided or uploaded
in the old chat is in here: the rendering engine, verified audio and timings, background videos, fonts, Quran text,
the posting log and every rule the owner set. Posting moves from Zapier + Publer to **Buffer, twice a day**.

Prepared 9 Dec 2026.

---

## 1. What is in this package

| Folder | What it is |
|---|---|
| `START_HERE.md` | This file: every rule, the full process, and the Buffer setup |
| `NEW_ACCOUNT_TASK_PROMPT.md` | Paste-ready instructions for the new account's scheduled task |
| `tqs/` | The complete project: engine code, config, verified surahs, audio, background clips, fonts, Quran text, reciter photos, posting log, RUNBOOK (old account's step list) |
| `tqs/engine/` | Python + ffmpeg renderer and checks (`run.py`, `render.py`, `verify.py`, `qlib.py`, `thumb.py`) |
| `tqs/audio/` | The surah MP3s used by the engine (Mishary, Abdul Basit and the other tested reciters) |
| `tqs/clips/` | The processed background clips the renderer uses (nature, no people, no birds in thumbnails) |
| `tqs/data/<reciter>/<surah>/` | Verified verse timings (`timings.json`) and approval notes (`approval.json`, incl. skipped verses) |
| `tqs/text/` | Tanzil Uthmani Arabic + Saheeh International English (unmodified) |
| `tqs/fonts/` | Amiri Quran (Arabic), Liberation Serif / Sans |
| `tqs/reciters/` | Reciter photos (only used for long-video thumbnails, which are switched off) |
| `tqs/state/posted.json` | Every post ever made / scheduled. **This is what stops ayahs being repeated. Keep it.** |
| `tqs/config.json` | Live settings of the old account (Publer). `config.buffer.json` is the new one (see section 6) |
| `verified_surahs/` | Working copies of every surah that was downloaded and verified (incl. other reciters) |
| `original_uploads/` | Everything the owner uploaded in the old chat, untouched: background videos, MP3s, fonts, text files, notes, images |
| `PROJECT_NOTES.md` | The original running notes from the first days (13-15 Nov) |

The old GitHub repository `github.com/motivationreclaimed/tqs` (public) has the same project. The new account uses a
DIFFERENT GitHub account: copy the project into a new public repo `tqs` there and work only from that. The engine
takes the repo owner from `git remote origin` (or config `github_repo`), so video links become
`https://<new-user>.github.io/tqs/<file>.mp4` automatically once GitHub Pages is on (branch `gh-pages`). **It is public: never put a password,
API key or token in it.**

---

## 2. The channel

- Name: **The Quran Sounds**. Contact / error-report email: **tqs@reclaivo.com**.
- YouTube channel id: UCdTannqu76hMX-9phScnpEg. Also Instagram and TikTok.
- Content: Quran recitation Shorts (9:16) with Arabic text and English translation over calm nature footage.

## 3. The owner's rules (all of them, latest wins)

### Accuracy, above everything
- This is the Holy Quran. **"If you have even the slightest doubt that the Arabic text or the translation are not
  matching to the audio, even the slightest bit of doubt, stop."** / **"If you have a gut feeling that the captions
  and the audio may be incorrect, you do not post it. You move to the next video."**
- Audio and verse timings must come from the **same Quran.com recording** (chapter MP3 +
  `api.quran.com/api/v4/chapter_recitations/{id}/{surah}?segments=true`). Before rendering, `verify.py` checks:
  duration matches the timings, all verses present and in order, word counts match the text, every verse end falls on a pause.
- Text: Tanzil Uthmani Arabic + Saheeh International. Tanzil puts the Bismillah inside verse 1 (and a variant before
  95:1 and 97:1): it is stripped, only what is recited is shown.
- Never cut a verse. Whole verses only.
- Every render is self-checked automatically (audio purity, timing, text). Then a contact sheet (`run.py sheet`)
  is looked at: surah name + verse numbers match, Arabic and English present and readable, nothing cut off,
  no person/face or anything un-Islamic in the background. Any doubt: skip that video (`run.py failed`).

### Audio
- **Recitation only.** No music, no nature sounds, no clip sound, nothing else. (There is no music in this
  channel; the owner never supplied any and asked for none.)
- **Strong echo on ALL audio** (27 Nov). Done by `ECHO` in `engine/render.py`
  (`aecho=0.8:0.88:90|180|320:0.45|0.3|0.18`). The audio check compares the video with the original recitation
  plus the same echo, so anything else added still fails.

### Reciters (current)
- **Only Mishary Rashid Alafasy and Abdul Basit Abdus-Samad (mujawwad, Quran.com reciter 1)** until a reliable reciter
  that is not Content ID blocked is found. All others tested (Husary, Minshawi, Al-Shatri, Shuraim, Sudais) got
  blocked/claimed and are in `disabled_reciters`. Hani Ar-Rifai failed verification; Al-Tablawi's Quran.com file is a
  different reciter. An-Naba (Mishary) skipped (owner's MP3 was a TvQuran file). Abdul Basit Al-Baqarah failed (file drift): skip.
- **Switch reciter every post** (Mishary, Abdul Basit, Mishary, ...).

### Content
- **Every post is a NEW ayah that was never posted before** (any reciter). `state/posted.json` is the record.
  Surah Al-Mulk, Ar-Rahman and Ya-Sin first ayahs were already posted many times: never again (the code enforces it).
  About 520 unused ayahs remain (Abdul Basit's run out first; add more of his surahs, verified, before then).
- Shorts only, **about 30 s** (`force_short_mode` 30). Keep the majority under a minute.
- **No long videos, no 16:9 videos** (`youtube_long_ok` false).
- **A Short longer than 40 s is NOT posted to YouTube** (Instagram + TikTok only). Content ID claimed Shorts over
  1 minute get blocked; under 1 minute they stay up.
- Never post the identical video twice. When material runs out: reuse with different background clips.
- Never stop posting.

### Video style
- 9:16, 1080x1920, H.264, 30 fps. **No fade-in** (frame 0 is the thumbnail, opens on the first verse). Fade-out kept.
- Backgrounds: calm nature clips (Pixabay/Pexels), soft cinematic grade, darker, vignette, neutral-cool, gentle zoom,
  crossfades, rotated on a timer, never looped. **No people/faces, nothing un-Islamic.** Storm/tornado clip removed.
- Fonts: Arabic = Amiri Quran; English = bold Liberation Serif (Times style); labels CAPS bold, letter-spaced.
  Text white / light silver, **no yellow or gold**. Dark band behind the text. Text kept in the middle, away from
  TikTok's top bar, bottom caption and right-hand buttons.
- One verse-end ornament per verse. Word-by-word highlight is disabled (it rendered wrongly in RTL).
- Layout on screen: SURAH NAME + verse ref, Arabic, English with (s:v), reciter name, THE QURAN SOUNDS.

### Captions
- First line (YouTube title): `Surah <Name> (<s:a-b>) | <Reciter>`, **under 100 characters**.
- Then: "Beautiful Quran recitation of Surah ... (meaning) by ..., with Arabic text and English translation
  (Saheeh International). A soothing recitation to listen, reflect and find peace."
- Then: "If you notice any error in this video, please let us know: tqs@reclaivo.com"
- **No emojis, no em dashes, max 5 hashtags.** `run.py caption()` writes all of this.

### Posting
- One post per Short to YouTube Shorts + Instagram + TikTok together.
- New schedule: **Buffer, twice a day, every day** (no trial period). Default times 13:00 and 19:00 UK; change in
  `config.buffer.json` (`slots_utc`).
- If an upload fails: post a different (correct) video in that slot. Never leave a slot empty.
- If a call times out it may have succeeded: check before retrying. **Never post duplicates.**

### Working with the owner
- **Do not change anything the owner did not ask for.** (The owner was angry once when account routing was changed
  without asking.)
- Keep reports short.

## 4. How a video is made (pipeline)

1. `run.py next_unit` picks the next unit, e.g. `short:mishary:2:8-9` (reciter, surah, verses): fresh ayahs only,
   other reciter than the last post, skip verses listed in `approval.json` `skip_verses`.
2. `render.py` cuts the exact verses from the surah MP3 using the verified timings, adds the echo, builds the
   subtitles (libass) with Arabic + English per verse, lays them over background clips, encodes 9:16.
3. Checks: audio purity (correlation against the echoed original, threshold 0.95 and relative to a reference),
   length, verse order. Fails = skip, next unit.
4. `run.py sheet` makes `/tmp/tqs_out/sheet.png` (2 frames per video) for the visual check.
5. Videos are hosted on GitHub Pages: `publish_batch` force-pushes them to the `gh-pages` branch and returns
   `https://<owner>.github.io/tqs/<file>.mp4` of the repo it runs in (waits 90 s for Pages). Buffer takes the video from that URL.
6. Post, then `python3 run.py posted "<unit>" "<buffer post id>" --at "<ISO time>"`, commit and push the log.

Requirements: Python 3 with numpy, ffmpeg built with libass (and libsvtav1 only for long videos), git.

### Adding a new surah or reciter
Download the chapter MP3 from Quran.com's audio and the matching `segments=true` timings, put them under
`verified_surahs/<reciter>/<sss>/`, run `engine/verify.py`, listen to the start and a few verse ends, then copy into
`tqs/data` + `tqs/audio` (see `add_surah.sh`). Add the reciter to `engine/qlib.py` RECITERS. Test with a private
upload, but note a private upload is **not** a reliable Content ID test.

## 5. Handover timing

The old account has Shorts scheduled in Publer **up to 14 Dec 2026 (16:00 UTC)** (see the end of
`state/posted.json`). The new account starts on **15 Dec 2026**. Before the first new run, the old account's
scheduled tasks should be switched off so both never post at once.

The `posted.json` in this package includes everything up to 14 Dec, so no ayah gets repeated.

## 6. Buffer setup in the new account

1. In Buffer, connect the channel's **YouTube** (Shorts), **Instagram** (Reels) and **TikTok**.
2. Give the new Claude account a way to post to Buffer: a Buffer connector if one is offered in Claude's connectors,
   otherwise a Buffer API key stored in the scheduled task's environment (never in the repo).
3. Put the three Buffer channel ids into `config.buffer.json` (`buffer.youtube_channel_id`, `instagram_channel_id`,
   `tiktok_channel_id`), then copy it over `config.json`.
4. Per Short: create one Buffer post per channel (or one multi-channel post) with the video URL, caption,
   scheduled time; YouTube title = caption first line; YouTube left out when the Short is over 40 s.
5. Set up the scheduled task with `NEW_ACCOUNT_TASK_PROMPT.md`.

Note: the engine's `plan` step still writes Publer-style `publer_account_ids`. In the new account, map them:
Instagram 6af8e513..., TikTok 6af8e58d..., YouTube 6af8e6b0... -> the Buffer channel ids. If YouTube's id is
missing from an item's list, that Short is over 40 s: do not post it to YouTube.

Old (do not use in the new account): Zapier connector "ZapierTQS", Publer workspace 6af8e43b1740237b1ce2be92.
