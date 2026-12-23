---
title: "[RTTR] How to Memorize Sheet Music"
date: 2026-11-28
tags: [tutorial]
---

## What is this file and what is RTTR

This file comes from a conversation with DeepSeek Harness and acts as a skill-building guide for you, a real human reader. It explains how to memorize sheet music as a self-teaching chromatic harmonica player. Track [history versions](https://github.com/Bozar/bozar.github.io/blob/main/_posts/skill-drill/2026-11-28-memorize-sheet-music.md) on GitHub.

RTTR refers to Rule, Tool, Task and Reason. Some of them can be omitted from a section.

- **Rule**: A bullet list of dos and don'ts when practicing a skill.
- **Tool**: Things required to perform your task.
- **Task**: A bullet list of things to do.
- **Reason**: Explain why rules hold true and why tasks are necessary.

Rules should be unambiguous and terse. Don't overlap with Tools or Tasks. Break a long rule into two short ones. Move explanations into Reasons.

A Reason needs at least one number to support it. Otherwise it's just an opinion. It is similar to a code comment. Don't explain everything. Explain things that you will argue with yourself in the future. Don't add a reason if you have nothing to say at the moment.

## 1. When to start

### 1.1 Rule

- Start the paperwork on day 1:
	- Write a sheet file.
	- Cut and mark chunks.
- Start memorizing notes when you are 60% to 80% familiar with a piece.
	- Don't wait until you have finished recording the piece.
- Keep practicing every day if possible.
	- On a bad day, a 5-minute drill is still better than nothing.
	- Don't break the habit easily.

### 1.2 Tool

- Instrument:
	- Use *Seydel NONSLIDER Chromatic* most of the time.
	- *Hohner CX12* is an alternative choice for ear drill.
- Metronome:
	- *Seiko SQ60*
- Recorder:
	- Cellphone: Record a chunk for instant feedback.
	- *Tascam DR-05*: Record a whole memorized sheet for reference in the future.
- Software: [Vocabulary Builder](https://github.com/Bozar/vocabulary-builder)
	- Input: A formatted sheet file.
	- Output: Print the whole sheet (`print mode`) or present a memorization test (`test mode`).
	- WARNING: Never run `Vocabulary Builder` directly, because `test mode` deletes a text line on its third mark `#` in the beginning.
	- Backup the sheet file yourself. Use the wrapper Bash script in `README.md` (`vocab -h`) as a reference.

Sample sheet file:

`````````
Minuet in G Major [A-1/3] [1 4]	5-1234 511 6-4567 111
Minuet in G Major [A-2/3] [2m 1]	4-5432 3-4321 7-1231 2
Minuet in G Major [A-3/3] [2m 1]	4-5432 3-4321 2-3217 1
Minuet in G Major [B-1/4] [1 2]	3-1231 2-5675 1-6715 #4-34-2
Minuet in G Major [B-2/4] [2 5]	23-#45-67 176 72#4 5
Minuet in G Major [B-3/4] [5 1]	5-17-1 6-17-1 543 2171-2
Minuet in G Major [B-4/4] [5 1]	56-71-23 432 35-17 1
`````````

File format:

- Every text line is composed of: `{title} [{group-number}] [{chord}]\t{measure-1} {measure-2} ...`.
- You must use `tab` to separate description from sheet. Other things are merely conventions.
- Use `space` to separate two measures.
- Use hyphen (`-`) inside a measure to separate notes.
- The sheet is in C major.

`Vocabulary Builder` command line arguments:

- `vocab -h`: Show help.
- `vocab {FILE_NAME} [-p] [SCALES]`:
	- `FILE_NAME`: Path to sheet file.
	- `-p`: Optional. Use `print mode` instead of the default `test mode`.
	- `SCALES`: Optional. Keys shown in `print mode`. Default value is `0`.

Common `SCALES` values:

- 0: C.
- 3: C, F, Bb.
- 300: C, G, D.
- 303: C, G, D, F, Bb.

### 1.3 Reason

When you are 60% to 80% familiar with a piece, your muscle and ears are still actively learning the music and sensitive to mistakes. It's the best time to memorize the sheet on paper because you can make 3 mistakes at the same time and fix them in one go. It's better than making the same mistake (e.g., forget the last note of phrase 1 and the first note of phrase 2) on three different days.

## 2. A single line

### 2.1 Rule

- Memorize a line by numbers (1, 2, 3), not by letter names (C, D, E).
- Don't always begin with the first phrase when recalling or playing a line.
	- You must be able to start from any phrase.
- Listen to the relative pitch in your head.
	- Never play a note you have not heard first.
- Play air harmonica.
	- Imagine the position of your lips, the breath and finger/palm movements.
- When playing a chunk on harmonica:
	- Never look at the sheet music.
	- 1 "pass" means 3 correct & fluent repeats.
	- Retire a chunk after 3 passes on 3 different days.
- When playing a line on harmonica:
	- Chunk rules apply.
	- Start from a random chunk and continue.
	- No hesitation allowed before a seam.
- When doing ear drill:
	- Don't rely on hands. Use ears.
	- Focus on natural notes and C major scales first.
	- Don't add accidentals until you're at 9/10 on naturals.

**Subrule**: Chord recognition (Procedure)

Recognize chords from a flute/violin sheet (e.g., meter: 3/4), cheapest evidence first:

1. **The accidental**: It's usually a secondary dominant or a borrowed chord.
2. **The cadence**: Assume a section's last chord is 1 unless it clearly isn't. Then walk backwards. The phrase before a cadence is usually 5 or 4.
3. **The measure's own arpeggio**: If three adjacent notes spell one, that's the chord and nothing else is needed.
4. **Beat 1**: A strong beat note usually settles it.
	- A 4/4 bar has two strong beats: beat 1 and beat 3.
	- In 4/4, check beat 3 as well: one note leaves 3 candidates (C fits 1, 4 or 6); two usually settle it.
	- If beat 3 contradicts beat 1, the chord probably changed on beat 3.
5. **The bass**: Fallback option. Read the lowest note at each chord change from the piano sheet. One note per measure, not a harmony analysis.

**Subrule**: Chord recognition (Note)

- Don't unravel a chord by measure. Unravel it by change of harmony.
- The **role** of a note refers to:
	- A triad it belongs to ...
	- And its position in the triad.
- Check the role of the last note in a phrase:
	- If it's the root, the chord closes.
	- If it's the 3rd or 5th, it stays open and probably continues.
	- That's your "does it sound finished" test made mechanical.
- Appoggiatura: Sometimes a strong beat will refuse to fit because it's actually a leaning note. Don't repair the chord. Mark it (`4~3`: 4 leans on 3).

### 2.2 Task

- Time budget: 10 min/session
- Cut a line into chunks.
- Mark the chunk:
	- The first and last note
	- The interval
	- Its shape (going up/down or like a wave)
- Memorize the chunk.
- Join the seam.
	- Recall the landing note of chunk 1 and the first note of chunk 2.
	- Then 2+3, 3+4, etc.
- Play the chunk on harmonica at 60 bpm.
- Play the line on harmonica at 60 bpm.

**Subtask**: Ear drill

- Time budget: 3 min/session
	- Playing forward and backward are two separate subtasks.
- Play a C (Hole: 1, 5, 9), then a note in the same octave. Say the note.
	- 10 notes in the same octave every day.
- Do it in a reverse way.
	- Name an interval, "C1 + M3".
	- Play it on harmonica: C (Hole 1), then a major 3rd to the right, E (Hole 2).

### 2.3 Reason

**Key concept**: Line, Group, Measure, Phrase, Chunk, Landing note, Anchor & Leap

- Line:
	- Text line: A "physical line" in a sheet file.
	- A single word "line" refers to the second column of a text line.
	- A line contains 1 to 4 measures of sheet music.
- Group: Lines are tagged and numbered (e.g., `A-1`) based on measure positions.
	- The division is based on feelings, rather than music theory.
	- Groups are merely mnemonics.
- Measure: A segment in sheet music surrounded by two bar lines.
- Chunk: A small cluster of notes you remember in head or play on harmonica.
	- A chunk usually contains a phrase, part of a phrase, or just a tricky leap.
- Landing note: The note where a chunk pauses or ends.
- Anchor: The first and last note of a chunk.

> [EDITED-QUOTE-FROM-GEMINI]
>
> - Phrase: A coherent musical thought or unit, similar to a clause or sentence in speech, that has a clear start, middle, and resting point.
> 	- Most phrases span 2, 4, or 8 measures, though odd lengths like 3, 5, or 7 measures happen too.
> 	- In classical music, a phrase usually wraps up at a cadence (a harmonic resting point).
> 	- In popular music or song, it often aligns with a lyric line or breath.
> - Chunking: Musicians use "chunking" as a practice technique to break a complex solo, fast scale, or long piece of sheet music into small, manageable 2-to-4-measure phrases to build muscle memory faster.
> - Leap (or disjunct motion): A melodic movement from one note to another that skips over at least one scale degree, covering an interval larger than a whole step (a major second).
> - Secondary dominant: A dominant chord (V or V7) that resolves to a chord other than the home key's tonic, temporarily treating that target chord like a "one" chord.
> - Borrowed chord: A chord taken from a parallel key (e.g., C minor) or parallel mode (e.g., C Dorian) that shares the same tonic note as the home key (e.g., C major), dropped into a progression without actually changing the song's key.
> - Arpeggio: A chord whose notes are played one at a time in sequence instead of all together.
> - Appoggiatura: An ornamental "leaning note" played on an accented beat that creates brief tension before resolving by step to the main note.
> 	- For example, in a 3/4 measure over the chord "C-E-G", the "D" in "D E G" and the "F" in "F E G" are two leaning notes.
> 	- "D" and "F" do not belong to the C major triad.
> 	- They land on a strong beat.
> 	- They are approached by a leap (or start the phrase/measure directly without a step leading into it).
> 	- They resolve by a step into a chord tone (moving down or up by a step into "E").

## 3. The whole sheet

### 3.1 Rule

- Learn at most 2 new chunks a day.
- Fill in a form map before playing a line.
- When filling in a form map (replace `{}` with answers):
	- Practice the seam first, not the section.
	- Enter from a random section, never always from the top.
	- Start from the last group. Recall backwards.
- When playing lines on harmonica:
	- Pick a random entry point and continue playing.
	- Never loop from the first line: line 1 to 2, then 1 to 3, 1 to 4 ...
	- Never speed up before 3 clean no-look passes on 3 different days.
- Retire a sheet (in C major scale) if on 3 different days, you can:
	- Pick 3 random entry points and continue playing at a target tempo.
- Keep a recording of the whole piece. It will be compared with a new one in the future.
- When you set a faster tempo for a retired sheet in the future, restart from section 2.

Sample form map:

`````````
Minuet in G Major

- Group A lands on {note-number}, Role: the {position} of {triad-number}
- Group B lands on {note-number}, Role: the {position} of {triad-number}
- Seams: A to B: {last-note-number-in-A}, {first-note-number-in-B}
`````````

### 3.2 Task

- Time budget: 10 min/session x3
- Do 2 things by default when meeting a chunk in a session:
	- Play the chunk without a score.
	- Attack failing spots: either slow down, or treat the spot as a new chunk.
- Session 3-1 (instrument):
	- Review 2 weakest old chunks.
	- Learn a new chunk.
- Session 3-2 (no instrument):
	- Fill in a form map from memory.
	- Play air harmonica.
- Session 3-3 (instrument + recorder):
	- Review 2 weakest old chunks.
	- Review a random old chunk.
	- Record, listen back and note down 2 hesitations.
	- They are tomorrow's weakest chunks.

### 3.3 Reason

If you always start from the beginning (line 1 to 2, 1 to 3, 1 to 4 ...), when you reach the last line N, line 1 has been played N times, while line N is played only once. Give every line an even amount of practicing time.

## 4. After memorizing

### 4.1 Task

- Play and record an old piece after 2 weeks by memory.
- Compare the recording with the pre-memorization one.
	- Find out failing spots. Fix them by restarting section 2.

## 5. Transposition

### 5.1 Rule

- Pick a new key that is one accidental away from the current one (C to G to D, C to F to Bb).
- Use `vocab sheet.txt -p 303` to show all keys.
	- Drop a key once you can play a piece in it (e.g. `vocab sheet.txt -p 302` drops F key).
- When necessary, shift the whole piece by an octave up or down, in order to fit into a harmonica's 12 holes.
- Move anchors. Don't move every note.
- Pay attention to accidentals.

### 5.2 Task

- Play the same piece on another key.
	- Recall the target key's anchors before playing.
	- Play 3 times: first the phrase in C, then immediately in the target.
	- Finish tasks in sections 2, 3 and 4.
- Accumulate phrase shapes. Write your own fakebook.

### 5.3 Reason

Transposition is the strongest test that you memorized the piece rather than a finger pattern. You need at least 1 key other than C. The fingering you drilled in C doesn't transfer to F or G.

You can brute-force the 110+ notes of *Minuet in G Major*. But can you remember 440+ notes in 4 keys? The same piece has 10+ anchors, which reduces the workload by 90%.

Alternating exposes the mapping. Playing only in the target hides it. If you only play in F, you cannot notice it's a perfect 4th away from C. Alternating also makes you more alert to the shifts in harmonica holes and blow/draw patterns.

Honest ceiling:

- Don't expect to play a piece in any key on the fly. This is a professional skill after years' training.
- Playing a memorized piece in the four or five keys you have practiced is a practical goal.
