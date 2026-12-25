---
name: video-short
description: "Turn a raw talking-head recording into a finished 1080x1920 Short, Reel, or TikTok with B-roll, motion graphics, captions, and music. Shows the plan in chat, then iterates on drafts the user comments on frame by frame. Use when someone wants to edit a raw recording into a vertical video or add captions, B-roll, or motion graphics to one."
---

# Video Short

Input: a raw talking-head recording. Output: `renders/<project>-vN.mp4` at 1080x1920 and 30 fps, a 720p copy in `renders/share/` small enough to send, and the `edit.md` that produced it.

You make every editorial call; the scripts measure, render, and serve the review page. Commands, the `edit.md` format, graphics, and style keys live in [reference.md](reference.md).

On first use, run `setup.sh`. If it lists missing tools, tell the user Video Short needs them and offer to install them with the commands it prints. A Gemini API key with billing enabled is optional, for generated images, video, and music. Ask the user to save it in `~/.config/video-short/.env` rather than paste it into chat.

## 1. Cut

Make one folder per Short, named with a short slug, where the user asks, else `projects_dir` from the style file, else the current folder. Leave the recording untouched and point `Source:` at it.

Run `transcribe.py` and read every line of `work/transcript_raw.md`. The transcript keeps ums, stutters, and restarts, so retakes show in the text. When the recording is longer than the Short, such as a full tutorial, first pick its strongest 30 to 60 seconds. Assume the viewer has no context and will watch quickly once: keep 1 to 2 self-contained ideas and cut setup tangents. Cuts can be one or a few ranges from anywhere in the file. Write `## Cuts` in `edit.md`:

- Keep the last complete take of any repeated line. Drop false starts, stray fillers, and dead air.
- Cut between words, never inside one. Use the word times in the `.json` to find a restart mid-sentence, then check each cut against the audio's silences, since word times can drift.
- Start about 0.1s before the first word and end about 0.1s after the last. Leave a natural breath after commas and list items. Never speed up the voice.

Run `cut.py --look` and read the gridded stills, taken from the kept footage, for `Framing: x, y`, the face center. A landscape recording crops to vertical around that point. Add `--grade` to compare a subtle ffmpeg grade side by side, or use `Grade: none` when the footage already looks good.

Run `cut.py`, then read `work/transcript_clean.md`. Fix any clipped word or surviving retake and run it again. All scene times use this cut timeline.

## 2. Plan

Ask the user whether they have sources for the Short: the tweets, articles, posts, and demos behind each claim. When they do, their sources drive the visuals, because a viewer can tell when the visuals are what the speaker is actually talking about. When they don't, search online, and have the user confirm the B-roll you found in the plan before you build on it. Then write `## Scenes` in `edit.md`, one row per shot, with start and end on spoken words. When the user shares a reel they like, study it first with contact sheets and cut strips for its pacing, layouts, and transitions; borrow how it moves, never its words or assets.

- **Hook in the first 3 seconds.** Ask whether a viewer would now watch to the end. Open on the hook line with the speaker or the strongest visual, and make it clear with the sound off, since most phone viewers start muted. Plant one question there that the Short answers before it ends. Close on the speaker, and when it fits, bring back the hook's visual so the Short comes full circle.
- **Layouts:** `a-roll` (full-screen speaker), `punch` (tighter speaker for emphasis), `split` (visual on top, speaker below), `b-roll` (visual full screen). For news and commentary, the main visual is a `receipt:` in a split: the cited tweet, article, or page as a clean card, cropped to the lines that matter with the key line marked, held while the speaker discusses it.
- **Keep the speaker present** for at least half the Short, and end each full-screen B-roll shot within about 3.5 seconds, because viewers connect with a face.
- **Visuals show what the words don't:** the product doing the thing, the result, the proof. Captions already carry the words. Show the real product or UI. When the recording is messy (a retyped prompt, scrolling, side panels, tiny text), rebuild that moment as a clean mockup in the product's own look, using the real text and numbers, and show only the result that matters. Never invent numbers or results.
- **Everything off-camera moves.** Real footage first. Otherwise a list card that adds a row per spoken item, a `number:` that counts up to a stat the speaker says, or a `graphic:` you write for anything else, such as a flow or a before and after. Never use a still image as B-roll; an image is only the first frame of a generated video clip, a `page:` capture that scrolls, or a receipt. Skip dim UI panels and waveforms, which lose viewers. When a graphic leads into a clip, end it on the clip's first frame so the cut disappears.
- **Readable and clean.** A graphic fills its panel, with text a viewer can read on a phone at a glance. Never put a card or overlay over the speaker's face.
- **Pace by the kind of Short.** Commentary and news hold each receipt for as long as the speaker discusses it, often 4 to 8 seconds, with plain talking stretches between; constant swaps there read as random. Demos and spoken lists cut faster, around 1 to 2 seconds a shot, giving each named thing its own clip or card row on its spoken word. Either way, put the first visual change within about a second, on the first strong word. Use each clip once.

Find B-roll in this order: the user's sources and own footage, including the screen-share parts of a longer recording, then official demos and the media in posts or launch pages about the topic. Look at frames across every clip's range before proposing it. Reject clips that carry their own captions, kinetic text, or rapid cuts, such as promo videos, since they flash stray words on screen, and any shot that would crop the speaker's face or a line of source text. Use each clip's useful seconds with `@start-end`, and `hold` its last frame instead of letting a short clip loop. Keep every line of on-screen text whole: capture web pages with `capture.py`, which reflows them to phone width, and show them as `page:` drifting down one complete section. Zoom only when UI is unreadable at panel size: one slow push to a complete card or field with margin on every side. Don't chain zooms. Use footage the user has the right to use. Show a brand's logo only from its official file, never redrawn or generated; without one, write the name.

When the user has a Gemini key and a shot has no good footage, propose generating it: a Nano Banana image, a Gemini Omni Flash video clip, or a Lyria music bed. Generate only what the user approves, because each call costs money.

Add `## Caption fixes` for misspelled names, and `## Emphasis` for the rare term that earns a box in the caption, such as a product name or the main number, so captions stay quiet. For music, use the user's track, a generated bed they approve (Lyria, or Suno when connected), or none. Prompt a named genre with drive, where drums and bass carry the groove and no lead melody competes with the voice. Generate it to the Short's length, share it for a listen, and land graphic entrances on its beats. The style's `music_prompt` sets the default genre. When the user names a song or artist, describe its genre, tempo, and instruments in the Lyria prompt instead of the name. When the speaker mentions the music, raise it there with `Music lift`. Leave sound effects off unless the user asks.

Show the plan in chat and wait for a go:

- One line per scene: time, layout, what's on screen, and the words spoken.
- Each B-roll clip you found online: its link and what it shows in the seconds you'd use, for the user to keep, swap, or drop.
- What you propose to generate, if anything, and the music.

## 3. Draft and review

Run `render.py --draft`, then `qa.py` on it, and fix failed checks. Before opening review, give `work/qa/opening.jpg`, `work/qa/contact.jpg`, and `work/qa/cuts/*.jpg` to a fresh subagent with only the hook line (judge them yourself if your agent has no subagents) to check for flicker, awkward cuts, unreadable phone text, fake-looking generated clips, or static beats; fix or rebuild any weak graphic or shot and re-render. Then run `review.py` in a persistent shell session and open its printed URL. Verify the moving picture and seeking in the real browser. The server keeps playback available after Send.

Run `review.py --poll WORK` while the user reviews. In Claude Code, run it with `run_in_background: true` and end your turn; Claude Code wakes you when Send delivers notes. In other harnesses, run it in the foreground and keep the turn active. The page shows whether an agent is listening. Read each returned batch and its frames, apply the notes to `edit.md`, render, and rerun `review.py --no-open` with the same project. After verifying the next draft, run `review.py --ack WORK BATCH_ID` and poll again. Keep unacknowledged notes until applied. Repeat until an approval batch arrives. If review pauses, tell the user that later notes remain saved until listening resumes.

## 4. Final

Run `render.py`, then `qa.py`, and fix any failed check. Look at `opening.jpg`, `contact.jpg`, and `cuts/*.jpg` in `work/qa/`:

- Captions never cover the mouth or chin.
- Every cut lands on the right word, with no blank, frozen, or stretched frames.
- Text and clip details are readable at phone size.

You can't hear the mix, so ask the user to listen for music level and clipped words. Run [eval.md](eval.md), then share the video path, duration, and loudness.

After every requested final clip passes QA and is delivered, move only this task’s unused temporary crops, tracking files and intermediate renders to Trash. Keep originals, editable inputs, review notes, requested versions and anything needed for playback or a re-render. If review is still open or Trash is unavailable, leave the files in place.

## Style

Fonts and colors come from a style file: `--style`, then `style.json` in the project, then `~/.config/video-short/style.json`, then the bundled default. When the user gives a note about the look, offer to save it to their style file so every Short gets it.
