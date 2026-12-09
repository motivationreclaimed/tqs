# Paste everything below the line into a new chat in the new Claude account

(Connect GitHub and Buffer to that Claude account first if you can. It will ask for anything it is missing.)

---

Set up the fully automated Quran Shorts channel "The Quran Sounds", migrated from my old account. Do all of it yourself; only ask me what you truly cannot find out.

1. Get the project: git clone https://github.com/motivationreclaimed/tqs (public; it holds the engine, verified audio and timings, background clips, fonts, Quran text and the posting log state/posted.json). Read START_HERE.md, NEW_ACCOUNT_TASK_PROMPT.md and RUNBOOK.md completely. START_HERE.md is the rulebook and wins over everything else. This setup zip also contains the rulebook, code, timings, text, fonts and posting log; the audio files and background clips come from the GitHub repo.

2. Posting is through Buffer, twice a day, every day (13:00 and 19:00 UK time), starting 15 Dec 2026 (my old account's Publer posts run until 14 Dec 16:00 UTC). Each Short goes to YouTube Shorts + Instagram + TikTok. A Short over 40 seconds never goes to YouTube.
   - Make sure you can post to Buffer (a Buffer connector, or ask me for a Buffer API key and keep it out of the repository, which is public).
   - Find my Buffer channel ids for YouTube, Instagram and TikTok and put them in config.buffer.json, then use it as config.json.
   - If you cannot push to the GitHub repo or host videos on its GitHub Pages (gh-pages branch), ask me to connect GitHub, or set up an equivalent public video host for Buffer to download from.

3. Do a test: render one Short with python3 run.py plan (only one item), check it with python3 run.py sheet, and send it to me before posting anything. Then schedule the first week.

4. Create two scheduled tasks with the instructions in NEW_ACCOUNT_TASK_PROMPT.md: one twice a week (Sunday and Wednesday evening) and one gap check three times a week (Mon, Thu, Sat morning), so the Buffer queue is never empty.

The rules that matter most (all are in START_HERE.md):
- This is the Holy Quran. If you have even the slightest doubt that the Arabic text or translation do not match the audio, do not post that video; move to the next one.
- Only Mishary Alafasy and Abdul Basit, switching reciter every post. Shorts about 30 seconds. No long or 16:9 videos.
- Every post is a new ayah never posted before (state/posted.json). Recitation only with the strong echo; no music.
- Captions: no emojis, no em dashes, max 5 hashtags, title under 100 characters, the error-report line with tqs@reclaivo.com.
- Never stop posting, never post duplicates, never put keys in the repository, and do not change anything I did not ask for.

Tell me in a few lines when everything is set up and what you scheduled.
