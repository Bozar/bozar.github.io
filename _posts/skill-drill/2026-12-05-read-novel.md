---
title: "[RTTR] How to Make a Customized Table of Contents for a Novel"
date: 2026-12-05
tags: [tutorial]
---

## What is this file and what is RTTR

This file comes from a conversation with DeepSeek Harness and acts as a skill-building guide for you, a real human reader. It explains how to make a customized table of contents for a novel. Track [history versions](https://github.com/Bozar/bozar.github.io/blob/main/_posts/skill-drill/2026-12-05-read-novel.md) on GitHub.

RTTR refers to Rule, Tool, Task and Reason. Some of them can be omitted from a section.

- **Rule**: A bullet list of dos and don'ts when practicing a skill.
- **Tool**: Things required to perform your task.
- **Task**: A bullet list of things to do.
- **Reason**: Explains why rules hold true and why tasks are necessary.

Rules should be unambiguous and terse. Don't overlap with Tools or Tasks. Break a long rule into two short ones. Move explanations into Reasons.

A Reason needs at least one number to support it. Otherwise it's just an opinion. It is similar to a code comment. Don't explain everything. Explain things that you will argue with yourself in the future. Don't add a reason if you have nothing to say at the moment.

## 1. Mental note

### 1.1 Rule

- Load a small set of questions into your brain RAM when reading a novel.
- Answer questions when you finish reading: a scene, a chapter or a book.
- Use these answers as a guide to fill in a 4-fold sheet (see below).

### 1.2 Tool

Reference books:

- *How to Read a Book*, Mortimer J. Adler and Charles Van Doren
- *Story: Substance, Structure, Style, and the Principles of Screenwriting*, Robert McKee
- *How Fiction Works*, James Wood
- *Understanding Fiction*, Brooks and Warren

### 1.3 Task

- Scene:
	- Who owns this scene? Does he have hidden desires? What are they?
	- What value is at stake? Does it change? How does it change?
	- What's my favorite line or image?
- Chapter:
	- Do any characters have a notable change?
	- What's the conflict level? Does it shift in the same chapter?
	- Do you find answers to your questions? Do you have new questions?
- Book:
	- Describe the controlling idea in one sentence: "X leads to Y because Z."
	- The three scenes I'd hand someone to make them love it.
	- The one "thing" I'd like to steal (e.g. Nabokov's "the leggy thing").

### 1.4 Reason

The first two questions in `scene` and `chapter` are related to character and plot respectively. All questions in `book` answer your final needs (see below).

There are two types of "hidden desires": either the character doesn't say it aloud, or isn't consciously aware of it. However, don't invent details. Stick to the original text, at least for now.

"Conflicts" happen on three levels: man vs. himself, man vs. man, and man vs. nature. Be careful, sometimes the level shift happens subtly (e.g. *The Old Man and the Sea*, *Moby-Dick; or, The Whale*).

## 2. 4-fold sheet

### 2.1 Rule

- Record your own thinking products.
	- Don't record things that are available from the book or Google.
	- Don't record source text. Record prompts to them.
- Each fold (column) corresponds to a function (i.e. it means something to you, not the book).
- Sort notes by reading order, rather than chapter.
- Patch notes. Don't change existing notes or IDs.
	- Scene IDs on paper (`A01`) always increase.
	- Assign a new ID to a patch (fork, merge and amend).
- CToC is the abbreviation of customized table of contents.
- Tag: A universal ID that is used as a search key in CToC.

**Subrule**: Sheet format

`````````
Column A -- SCENES:

- A01	[V01]	CH01
	- {plot summary}
	- {value change | TEXTURE}

NOTE: If the value does not change, the scene could be a TEXTURE.

Column B -- PEOPLE:

- {who}
	- A01	{does what to}	{target}

Column C -- PROMPTS:

- A01
	- {prompt}

Column D -- QUESTIONS:

- A01
	- {question}	{answer or guess}

Fork a note -- Split a note:

- A12	FORK A01
	- {new note}
- A13	FORK A01
	- {new note}

Merge a note -- Combine two or more notes into one:

- A14	MRGE A02 A03
	- {new note}

Amend a note -- Supersede an existing note:

- A15	AMND A04
	- {new note}
`````````

> [QUOTE-FROM-LONGMAN-DICTIONARY]
>
> - Texture: the way the different parts of a piece of writing, music, art etc are combined in order to produce a final effect

### 2.2 Task

- Export your mind notes to a 4-fold sheet in your free time.

### 2.3 Reason

Paper size or number of columns does not matter. You may even directly write into a text file to make step 3 easier. What really matters -- Write down 4 function-based notes.

Keep every step (`1. Mental note`, `2. 4-fold sheet` and `3. Customized table of contents`) simple and stupid. Delay refactoring/improvement until you really have to, because "premature optimization is the root of all evil". That's why loading only 3 questions in brain RAM at every stage (`scene`, `chapter` and `book`), and patching notes, rather than modifying them.

Use scene ID (`A01` on paper and `S01` in text file) as the UUID, because a scene in a novel, unlike its counterpart in a screenplay script or a stage play script, is designated by you. It means something to you. Chapter numbers, on the other hand, can be easily Googled. Besides, use `A01` instead of `A1` for ease of searching and replacing (e.g. `A1` also matches `A10`).

In `B - PEOPLE`, there must be at least one verb linking two people. A relation without a verb is just a family tree.

## 3. Customized table of contents

### 3.1 Rule

- Never rewrite what you can re-sort.
- CToC format:
	- Keywords are all uppercase (e.g. `S02`, `USE:`).
	- Use a tab as a separator
- Keywords:
	- `## MAP`: plot line summary
	- `## SCENES`: scene description
	- `## POST-EDITS`: post-fixes when a scene ID is frozen
	- `## VOICES`: how does a character achieve his goal (e.g. cheat, threaten, plead)
	- `## MOTIFS`: the same object that appears at least twice
	- `## USES`: a `situation-scene_id` dictionary
	- `WEB`: character relation, with verbs on edges
	- `CONTROLLING IDEA:`, `TEXTURE`, `INTERIOR`, `ADDRESS`, `USE:`
	- `A01` (column A), `S01` (scene), `V01` (volume), `CH01` (chapter), `S02 IN S01`
	- `FORK`, `MRGE`, `AMND`
- Don't merge `## MOTIFS` into `## USES`.
- Don't freeze a scene ID until it's referenced outside this CToC.
	- `## POST-EDITS` begins with the first edit made after a scene ID is frozen.
	- Before that, silently renumber scene IDs after an insertion.
- If a scene has two value changes (dignity-, friendship-), it is probably two scenes.
- A scene is defined by a value change, not by length.
	- A forty-page monologue that has no value change but has a `USE:` is a `TEXTURE` in `## SCENES` or a line in `## VOICES`.
	- A three-sentence monologue which leads to a point of no return, on the other hand, could be a nested scene (`S02 IN S01`).
- Monologue:
	- Record the zigzagging path, not just the final decision ("yes/no").
	- Record the false turn, where the character later betrays his own decision.
- Monologue: Narrator to reader
	- "Character": A voice (narrator) and the reader
	- "Value": The relation between two participants
	- Mark: `ADDRESS`.
	- Record: what the narrator wants from me here.
- Monologue: Self-debate
	- "Character": Two voices in one head
	- "Value": Making a decision
	- Mark: `INTERIOR`.
	- Record: which side wins and what it costs the loser.
- Monologue: Self-debate in a free indirect way
	- Note the seam, where the narrator's voice slides into the character's and you can no longer say whose sentence it is.

**Subrule**: CToC sample

`````````
# {title, author, edition}

CONTROLLING IDEA: {description}

## MAP

- {who}'s {desire or value}
	- S01 {change 1}
	- S02 {change 2}

WEB:

- {who}
	- S01	{verb 1}	{target 1}
	- S02	{verb 2}	{target 2}

## SCENES

- S01	[V01]	CH01
	- {scene label}	[summary]
	- {value change | TEXTURE}
	- [prompt]
	- USE: {usage}

## POST-EDITS

- S12	FORK S01
	- ...
- S13	FORK S01
	- ...
- S14	MRGE S02 S03
	- ...
- S15	AMND S04
	- ...

## VOICES

- {character 1}
	- {verb 1}	S01
	- {verb 2}	S02
- {character 2}
	- {verb 1}	S01

## MOTIFS

- {motif 1}	S01 S02
- {motif 2}	S03 S04

## USES

- {use 1}	S01 S02
- {use 2}	S03 S04
`````````

### 3.2 Task

- Iterate every column in the 4-fold sheet.
	- Enqueue patched lines into a temp file.
	- Cross out these lines on paper.
- Set scene counter to `S01`.
- Iterate column A in the 4-fold sheet.
	- Peek the first item in the queue. Dequeue and use it if necessary.
	- Decide `USE:` (or none).
	- Keep if it has a value change, or if it has a `USE:`; drop if neither.
	- If the scene is dropped, go to the next scene in column A.
	- If the scene has no value change, fill in the value column with `TEXTURE`.
	- Mark character lines in column C that belong to this scene.
	- Append to `## SCENES` in CToC.
	- Increment the scene counter by 1.
- Iterate column B in the 4-fold sheet.
	- Merge lines belonging to the same character.
	- Fill in `WEB` in CToC.
- Iterate `## SCENES` in CToC.
	- Fill in `CONTROLLING IDEA`, `## MAP`, and `## USES` in CToC.
- Iterate column C in the 4-fold sheet.
	- Fill in `## VOICES` in CToC.
	- Fill in `## MOTIFS` in CToC.
- Self test: Answer each of the 3 questions in 30 seconds.
	- Which scene would you like to savor when waiting for a bus?
	- Can you expand or tweak a character's portrait?
	- How would you convert your favorite scene into a Roguelike encounter?

### 3.3 Reason

How to use a CToC? When facing one of the three situations, search a key in the CToC (`## USES`), which points to one or more scenes.

- [In real life] Invoke a scene for guidance/amusement.
- [In my writing] Quote or rewrite a character/scene.
- [In my game] Share my love with others.

Don't worry about losing a scene without a value change and a `USE:` tag. It still sits in the book and is one Google search away ("What happens between chapter 1 and 4 in *The Great Gatsby*?").

A use tag appears twice in `## SCENES` (`USE:`) and `## USES`. This is intentional. They are created under different situations and provide two types of search keys.

- `USE:`:
	- Add these tags during the creation of CToC.
	- Should I keep or drop a scene?
	- It is the source of truth.
- `## USES`:
	- Add a line when searching CToC for an answer.
	- E.g. where to find the image of a playboy?
	- It is a view regenerated from `USE:`.
	- When there is a conflict, modify `## USES` based on `USE:`.

If a detail doesn't belong to any of the three destinations, drop it:

- `## MOTIFS`: if it appears more than once
- `## VOICES`: if I can write one more similar line this character would plausibly say
- `## SCENES`: if it has a value change, or if it has a `USE:`
