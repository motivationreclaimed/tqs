# Paste everything below the line into a new chat in the new Claude account

Before pasting: in the new Claude account, connect your NEW GitHub account and Buffer if you can (Settings, Connectors).
It will ask you for anything it is missing.

---

Set up the fully automated Quran Shorts channel "The Quran Sounds", migrated from my old Claude account. Do all of it yourself; only ask me what you truly cannot find out. I have a NEW GitHub account; the old one (motivationreclaimed) is not mine to push to any more.

1. Copy the project into a repo on MY NEW GitHub account:
   - The complete project (engine code, verified audio and verse timings, background clips, fonts, Quran text, posting log, rulebook) is public at https://github.com/motivationreclaimed/tqs. Clone it (git clone https://github.com/motivationreclaimed/tqs), check it contains audio/, clips/, data/, engine/, fonts/, text/, state/posted.json and START_HERE.md, then create a new PUBLIC repo named "tqs" on my new GitHub account and push everything (main branch) to it. Set that new repo as "origin". If you cannot create or push to a repo on my GitHub, tell me exactly what to connect or click.
   - The attached TQS_setup.zip (if I attached it) has the same rulebook, code, timings and log, in case the old repo is unavailable. Audio and clips are only in the repo (too big for the zip).
   - Turn on GitHub Pages for the new repo, source = branch "gh-pages" (the engine creates that branch on the first run). Videos are served from https://<my-new-user>.github.io/tqs/<file>.mp4 and Buffer downloads them from there. The engine reads the repo owner from git remote origin automatically.
   - The repo is public: never put passwords, tokens or API keys in it.

2. Read START_HERE.md, NEW_ACCOUNT_TASK_PROMPT.md and RUNBOOK.md completely. START_HERE.md is the rulebook and wins over everything. Everywhere they say motivationreclaimed/tqs, use my new repo instead.

3. Posting is through Buffer, twice a day, every day (13:00 and 19:00 UK time), starting 15 Dec 2026 or today if later (my old account's last scheduled post was 14 Dec 16:00 UTC). Each Short goes to YouTube Shorts + Instagram + TikTok. A Short over 40 seconds never goes to YouTube.
   - Make sure you can post to Buffer (a Buffer connector, or ask me for a Buffer API key and keep it out of the repository).
   - Find my Buffer channel ids for YouTube, Instagram and TikTok, put them in config.buffer.json, copy it over config.json, commit and push.

4. Test first: in engine/, run python3 run.py plan for ONE item, check it with python3 run.py sheet, and send me the video before posting anything. After I approve, schedule the first week.

5. Create two scheduled tasks with the instructions in NEW_ACCOUNT_TASK_PROMPT.md (clone MY NEW repo, not the old one): one twice a week (Sunday and Wednesday evening) and one gap check three times a week (Mon, Thu, Sat morning), so the Buffer queue is never empty.

The rules that matter most (all are in START_HERE.md):
- This is the Holy Quran. If you have even the slightest doubt that the Arabic text or translation do not match the audio, do not post that video; move to the next one.
- Only Mishary Alafasy and Abdul Basit, switching reciter every post. Shorts about 30 seconds. No long or 16:9 videos.
- Every post is a new ayah never posted before (state/posted.json). Recitation only with the strong echo; no music.
- Captions: no emojis, no em dashes, max 5 hashtags, title under 100 characters, the error-report line with tqs@reclaivo.com.
- Never stop posting, never post duplicates, never put keys in the repository, and do not change anything I did not ask for.

Tell me in a few lines when everything is set up and what you scheduled.
