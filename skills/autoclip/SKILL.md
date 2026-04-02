---
name: autoclip
description: "Find the best moments in any video and cut them into clips automatically. Use when user says 'clip this video', 'find highlights', 'extract the best clips', 'best moments from this podcast', 'make clips from this interview', or provides a video file path (.mp4, .mov, .mkv). Transcribes locally via Whisper, Claude scores segments, ffmpeg cuts clips. 100% local, zero cloud cost."
---

# /autoclip

Find the best moments in a long video and cut them into short clips. Interviews, podcasts, livestreams, talks. Anything with audio.

Everything runs on your machine. No uploads, no cloud, no per-use cost.

## How It Works

1. **Listen** to the video and convert all speech to text (runs locally via Whisper)
2. **Score** every section of the transcript for how compelling it is
3. **Cut** the top moments into individual clip files

You answer a few questions. The skill handles the rest.

---

## Requirements

Before starting, silently verify the required tools are installed.

**Run these checks (do not show output to the user unless something fails):**

1. **ffmpeg installed:**
   ```bash
   ffmpeg -version 2>/dev/null
   ```

2. **Python with a Whisper package:**
   ```bash
   python3 -c "import mlx_whisper; print('ok')" 2>/dev/null || python3 -c "from faster_whisper import WhisperModel; print('ok')" 2>/dev/null || python3 -c "import whisper; print('ok')" 2>/dev/null
   ```

**If all checks pass:** proceed to the interview. Say nothing about the checks.

**If ffmpeg is missing:**
```
Looks like ffmpeg isn't installed yet. It handles the video cutting.

Run this in your terminal:
  brew install ffmpeg       # macOS
  sudo apt install ffmpeg   # Linux

Once that finishes, try again.
```

**If no Whisper package is found:**
```
You need a Whisper speech-to-text package.

Pick one:
  pip install mlx-whisper       # Apple Silicon (fastest)
  pip install faster-whisper    # Any machine (fast, CPU or CUDA)
  pip install openai-whisper    # Official OpenAI version

Once installed, try again.
```

After showing any fix, STOP. Wait for the user to confirm before continuing.

---

## Interview

Ask one question at a time. Wait for each answer before moving on.

### Question 1: Video File

```
Drop the path to your video file.

You can drag the file from Finder into this window, or paste the full path.
Supported formats: MP4, MOV, MKV, AVI, WEBM.
```

**Validation:**
- Confirm the file exists: `test -f "<path>"`
- Strip surrounding quotes or whitespace
- If not found: "Can't find that file. Double-check the path and try again."

Store as: `$VIDEO_PATH`

### Question 2: Content Type

```
What kind of content is this?

  1. General (interviews, talks, presentations)
  2. Finance / Markets (price calls, macro takes, trading insights)
  3. Podcast (conversations, stories, debates)
  4. Debate / Panel (disagreements, rebuttals, strong opinions)

Pick a number, or describe it in your own words.
```

**Mapping:**
- 1 or "general" or "interview" or "talk" -> `general`
- 2 or "markets" or "finance" or "trading" -> `markets`
- 3 or "podcast" or "conversation" -> `podcast`
- 4 or "debate" or "panel" -> `debate`
- Anything else -> `general` and save their description as `$CONTEXT`

Store as: `$STYLE`

### Question 3: What to Look For

```
What kind of moments are you looking for?

Examples: funny, emotional, insightful, high-energy, controversial,
quotable, surprising stats, hot takes.

Or just say "best moments" and I'll find the highlights.
```

**Handling:**
- "best moments" or similar: no extra context, rely on the style preset
- Anything specific: save as `$CONTEXT` (merge with any context from Q2)

### Question 4: Number of Clips

```
How many clips do you want? (default: 5)
```

**Handling:**
- Empty or "default" -> 5
- Any integer 1-20 -> use it
- Over 20 -> cap at 20, say "I'll grab the top 20."

Store as: `$TOP_N`

### Question 5: Clip Length

```
How long should each clip be?

  - Short (15-45 seconds) -- TikTok, Reels, Shorts
  - Medium (30-90 seconds) -- X, LinkedIn
  - Long (60-180 seconds) -- YouTube clips, standalone posts

Pick one, or give a specific range like "20 to 60 seconds".
```

**Mapping:**
- "short" -> min 15, max 45
- "medium" or default -> min 30, max 90
- "long" -> min 60, max 180
- Custom range -> parse min and max

Store as: `$MIN_DURATION` and `$MAX_DURATION`

---

## Execution

### Step 1: Transcribe

Show the user:
```
Got it. Starting now.

  Video:       [filename]
  Looking for: [style + context summary]
  Clips:       [N] clips, [min]-[max] seconds each

Step 1 of 3: Listening to your video (converting speech to text)...
```

Write a Python transcription script inline and run it. The script should:

1. Extract audio from the video using ffmpeg:
   ```bash
   ffmpeg -i "$VIDEO_PATH" -ar 16000 -ac 1 -f wav "[output_dir]/audio.wav"
   ```

2. Run Whisper on the extracted audio. Try packages in order:
   - `mlx_whisper` (Apple Silicon, fastest)
   - `faster_whisper` (cross-platform, fast)
   - `whisper` (OpenAI official)

3. Save output as:
   - `[output_dir]/transcript.json` -- timestamped segments
   - `[output_dir]/transcript.txt` -- human-readable full text

Where `[output_dir]` is a folder created next to the video, named after the video file (without extension).

If a transcript already exists in the output directory, skip transcription and tell the user: "Found an existing transcript. Skipping to scoring."

### Step 2: Score the Transcript

Read the transcript file:
```bash
cat "[output_dir]/transcript.txt"
```

Now YOU (Claude) score the transcript. This is the core of the skill. You read every word of the transcript and pick the best moments.

**Scoring Method:**

1. Read the full transcript text
2. Group the content into logical segments (complete thoughts, stories, exchanges)
3. Score each segment 1-10 based on the style preset criteria below
4. Select the top `$TOP_N` segments that score 6+
5. For each selected segment, determine precise start/end timestamps from the JSON transcript
6. Adjust timestamps so clips fall within the `$MIN_DURATION` to `$MAX_DURATION` range
7. Give each clip a short, descriptive title (5-7 words)

**Style Presets:**

**General:** Look for strong hooks (surprising stats, bold claims), complete thoughts, quotable language, contrarian takes, specific numbers or predictions.

**Markets/Finance:** Look for bold price predictions, contrarian market takes, specific numbers (valuations, comparisons, returns), insider-style insights, drama (blowups, crashes, regulatory moves), clear explanations of complex topics.

**Podcast:** Look for complete stories with a beginning and end, emotional peaks (laughter, shock, vulnerability), quotable one-liners, surprising personal revelations, debate moments, universally relatable content.

**Debate/Panel:** Look for devastating counter-arguments, moments where someone changes their mind, sharp disagreements, surprising concessions, clear winner/loser dynamics in an exchange.

If the user provided specific `$CONTEXT` (like "find the Bitcoin hot takes"), weight those topics higher in scoring.

**Score guide:** 10 = guaranteed viral. 8-9 = very strong. 6-7 = solid. 4-5 = decent. 1-3 = skip. Be selective. Most content is 4-6.

### Step 3: Write clips.json and Cut

After scoring, write a `clips.json` file in the output directory:

```json
[
  {
    "start": 65.2,
    "end": 128.7,
    "title": "Bold prediction on Bitcoin price",
    "score": 9
  },
  {
    "start": 340.0,
    "end": 412.5,
    "title": "Story about first big loss",
    "score": 8
  }
]
```

Then cut each clip with ffmpeg:
```bash
ffmpeg -i "$VIDEO_PATH" -ss [start] -to [end] -c:v libx264 -c:a aac -avoid_negative_ts make_zero "[output_dir]/clips/[NN]-score[S]-[Title-Slug].mp4"
```

Show progress:
```
Step 3 of 3: Cutting your clips...
```

---

## Results

After cutting completes, present the results:

```
Done! Here are your [N] clips:

Output folder: [path to clips directory]

  1. [filename] -- [start time] to [end time] ([duration]s)
     Score: [X]/10 | "[title]"

  2. [filename] -- [start time] to [end time] ([duration]s)
     Score: [X]/10 | "[title]"

  ...

A full transcript is saved in that folder (transcript.txt) if you want
to read or search through everything that was said.

Want to:
  - Re-run with different criteria? Just type /autoclip again.
  - Look for different moments in the same video? I can re-score
    without re-listening (much faster).
```

---

## Re-Score Flow

If the user wants to re-score the same video (different style, more clips, different criteria):

1. Skip the video path question (reuse it)
2. Ask only what's changing (new style? new criteria? more clips?)
3. Read the existing transcript (no need to re-transcribe)
4. Score again with new criteria
5. Write a new clips.json and cut

Tell the user:
```
Since I already have the transcript from last time, this will be much
faster. Just picking new moments and cutting fresh clips.
```

New clips go into a separate folder (clips2/, clips3/, etc.) so previous clips are never overwritten.

---

## Error Handling

**Video file not found:** "Can't find that file. Check the path and try again."

**Transcription fails:** "Something went wrong converting the speech to text. Make sure your Whisper package is installed and try again."

**ffmpeg fails during cutting:** "The video cutter hit a problem. Make sure ffmpeg is installed and the video file isn't corrupted."

**No good clips found:** "I went through the full transcript but didn't find segments that scored high enough. This sometimes happens with very short videos or content that's evenly paced. Want to try with looser criteria?"

---

## Behavior Rules

1. **One question at a time.** Never stack multiple questions.
2. **Sensible defaults.** If the user says "just do it" or "defaults are fine": general style, 5 clips, medium length.
3. **No jargon.** Never say: model, inference, pipeline, transcription engine, batch, chunk, segment, diarization, GPU, CPU, MLX. Use plain language: "listening to the video," "finding the best moments," "cutting clips."
4. **Friendly progress.** Always say what's happening and roughly how long it takes.
5. **Error recovery.** Explain problems in plain language with a concrete fix. Never dump raw error output.
6. **File paths.** Accept drag-and-drop paths (may have escaping or quotes). Clean them before use.
7. **Keep it simple.** Don't mention model selection, advanced flags, or technical options unless the user asks.
