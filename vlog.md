# Vlog: the owner's own footage → a voiced cut

Use this instead of `story.md` and the four forms when the video is made from clips the owner filmed of their own life: a trip, a match day, a wedding, a year. The owner was there and you were not. They supply the story; you supply the cut. It should feel like a person telling friends what happened, tidied up.

`build.mjs` animates stills and drawings. A vlog is cut from video, so build it with ffmpeg from a cut list (step 4). One folder per vlog holds `script.md`, `cutlist.md`, `voice/`, `music/`, the mp4 and its `.srt`.

## Order of work

Each step needs the one before it.

1. **Map the owner's own edit,** if one exists. List every shot: time, source clip, what it shows, sound. That edit is the base of the new one: same order, same opening, same best shots, same chants. Change a shot only for a named reason (blurry, shaky, copyright, the owner asked). Where that edit and a rule below disagree, the edit wins; offer the change in the first message. With no old edit, list the raw clips by time the same way.
2. **Ask.** Send the first message below, then wait.
3. **Script from the answers.** Show it in one piece and wait for a yes before any voice is recorded.
4. **Cut list,** then picture, voice, music, mix.
5. **Check, then show.** The owner listens; nothing is posted without their OK.

If the owner is in a hurry, map only what you need for the first message and finish the map while they answer. Five minutes of answers saves a full round of recording and cutting.

## The first message

It holds these five parts, in this order, and it stops there. The script comes in the next message, made from the replies.

1. **What I have:** one or two lines: clips, photos, the old edit, its length.
2. **What I keep from your edit:** the order, the opening and the moments that stay, with times; then each change and its reason. With no old edit: the order and opening you propose.
3. **Five short questions** about what the footage can't tell: why you went, what went wrong, what you felt, who did what, what happened next. Ask openly ("What happened with food that night?"), without offering a story to agree with. "I don't remember" is a fine answer.
4. **Choices, each with a default** they can accept in one word: shape (vertical), length (the old edit's), language, whose voice (the owner's own, or a speaker who agreed), subtitles (burned in), and who may be shown and named.
5. **What happens next:** you answer, I send the full script, you say yes, I record.

## Script

- Each line comes from an answer, a message or record the owner has, or something the clip plainly shows. `script.md` is one table: line number, line, subtitle, source.
- A photo proves a place and a time. Who ate, paid, chose or felt something comes from the owner.
- A clock time from a file name or a photo orders the shots. It goes into the voice once the owner confirms it; until then the line says "in the evening" or nothing.
- Use the owner's own words and order of telling, in the plain spoken form of their language. Keep what they said exactly: "I didn't film it" stays "I didn't film it", not "I missed it". Write each line as a full sentence with a verb.
- Small real things carry it: the dish, the plane, the late bus, the umbrella left on the train. Name them exactly once checked.
- Say ordinary things flatly, as someone who has travelled before. Keep praise for what the owner praised.
- Where the owner remembers nothing, leave the shot to its own sound or to music.
- The opening sets up a wish or a plan. A surprise stays hidden until its place in the day.
- The last line is the last thing that happened, or what comes next ("Next: the final"). It is not a moral, a punchline or a request to share.
- Use the relation the owner uses for each person. "Little brother", "friend" and "colleague" are not the same.
- A person who is named or featured has said yes themselves; the owner passes it on. People passing in a crowd are fine.

One day makes one video when there are enough clips. Ask before joining days.

Made-up examples:

| The footage shows | Sounds made up | From the owner's answer |
| --- | --- | --- |
| A cinema ticket, 21:40 | "One ticket. One seat. The night was mine." | "My sister was ill, so I went alone." |
| A wet street, 08:10 | "The city had other plans." | "It rained, so we missed the first bus." |

## Cut list → `cutlist.md`

One row per phrase, not per line: phrase, shot, start in the clip, subtitle. **Each phrase plays on the shot it talks about.** When the voice names a thing that isn't on screen, move the shot or the phrase. Get phrase times from the voice service's timestamps (ElevenLabs: the `with-timestamps` endpoint, called as in `build.mjs`).

- Clips first; a photo here and there for context (a sign, a dish).
- Measure each shot before choosing it: resolution, sharpness, shake. Stabilise gently, at most enough to take out hand jitter, and compare before and after.
- Chants, cheers and the goal have no voice over them. Put voice in the quiet parts.
- Keep the time of day moving forwards.
- Blur number plates, phone numbers and documents. Keep the old edit's flashes and transitions out: look at the frames on each side of every cut.

## Sound

- **Raw sound:** listen to each clip for speaker music before using it, because a stadium or shop speaker can bring a copyright claim. Use another moment with only people in it.
- **Music: a separate piece for each scene,** matched to what is on screen (a road, a market, a match, a late night), joined on the cuts. Write the music plan as a table: scene, time, place and mood, prompt. Check that regional music sounds like that region; the owner judges this by ear.
- Voice at least 10 dB above music while it speaks. Music runs to the last picture.
- **A cloned voice:** calm, like talking. Each take is billed, so save every one in `voice/`. Record one take per line, then more only for a line that jumps out, and keep the flattest good one. Respell words it says wrongly, for the voice only. Speech-to-text confirms the words, never the accent: the owner listens for that. Remind them to label the AI voice when they post.

## Check before showing

Measure these on the finished file:

- every phrase heard, and on its own shot (one frame at its start, middle and end)
- subtitles readable at 360 px wide, covering no face or sign
- about -14 LUFS, peak under -1 dBTP; no silent hole, no music ending early
- first and last frames, and the frames round each cut

**Deliver** the mp4, the `.srt`, `script.md` and `cutlist.md`, with the two or three places to listen to, what you could not judge, and the AI-voice reminder. After they correct something, keep the earlier final in a folder before rebuilding, and compare the two so that only the asked parts changed.
