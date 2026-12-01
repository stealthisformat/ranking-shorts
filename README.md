# Ranking Shorts: a free Claude skill

Make "Top 10, ranked" vertical videos (YouTube Shorts / TikTok / Reels) with Claude:
- ranks revealed in a shuffled order, with #1 saved for last
- a live leaderboard that fills slot by slot
- word-by-word captions
- a different background for every item
- music and sound effects

Everything syncs to your voice-over automatically.

You give it a topic, a voice-over and some images. It gives you `short.mp4` and `cover.jpg`. It runs on your own computer, with no API keys and no subscription.

## ⬇️ Download
**[ranking-shorts-skill.zip](https://github.com/stealthisformat/ranking-shorts/raw/main/ranking-shorts-skill.zip)** (don't unzip it)

## Install (one time, about 2 minutes)
1. Install **Python 3.12** from [python.org](https://www.python.org/downloads/). On Windows, tick **"Add Python to PATH"**.
2. Open the **Claude desktop app → Code tab** and choose a new empty folder (for example `Desktop/shorts`).
3. Drag `ranking-shorts-skill.zip` into the chat and type: **install this skill**. Click Allow if asked.

Manual install: unzip into `~/.claude/skills/` so you get `~/.claude/skills/ranking-shorts/SKILL.md`.

## Make a video
In the same folder, type:

> make a ranking short about the 10 most expensive mistakes in history

Claude writes the script and the on-screen text. Then:
1. record the script, or generate it with a voice tool, and save it as `voice.mp3` in the project folder
2. add one background image per item (Claude gives you the prompts)
3. say **render it**

A 60-second Short renders in a few minutes on a normal laptop.

## What's inside the zip
- `SKILL.md`: what Claude follows (script rules, format, steps)
- `scripts/make_short.py`: the renderer (Pillow + numpy + ffmpeg + faster-whisper)
- `templates/short.json`: a starter project
- `examples/comebacks/`: a real example, "The 10 Biggest Comebacks in Money, Ranked"
- `fonts/`: Montserrat ExtraBold (SIL Open Font License)

Free to use for your own videos. Please don't resell it.
