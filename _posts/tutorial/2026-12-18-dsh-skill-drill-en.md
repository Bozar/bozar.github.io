---
title: "Skill Drilling with DeepSeek Harness"
date: 2026-12-18
tags: [tutorial]
---

- 2026-12-29 Update:
	- I roll back to clippers. Fasten a stack of paper with two clippers on the top and bottom side.
- 2026-12-23 Update:
	- I use B5-sized paper actually, not A4.
	- A stack of paper is fastend by a music book clip now, instead of a clipper.
	- The latest version of *Appendix B: An RTTR File for Novel Reading* is available on [my blog](https://bozar.github.io/2026/12/05/read-novel.html).

## What Do I Use an AI Agent for

> Wake me when you need me.
>
> John-117, *Halo*

I have hobbies in various fields, and each of them requires a different skill: playing chromatic harmonica, developing games (mainly traditional Roguelikes), learning English, and reading and writing. I keep asking myself three questions.

- Am I on the right track?
	- To achieve X, does learning Y help?
- How to do it efficiently?
	- I want to achieve X in 3 months, with 3 hours per week. Is there a feasible schedule?
- How to overcome an obstacle?
	- I have a vague assumption about why I'm stuck. I also have a few possible solutions. Is my assumption correct? Which solution should I choose?

Given time, I can answer these questions by trial and error, searching the web, and consulting a real human. However, it costs precious time. My precious. Therefore, I need a cross-field expert to give me tailored advice. The expert should also be strict, patient, efficient, and I should be able to wake it at any time without feeling guilty. An AI agent is an ideal expert for me.

When I inquired about memorizing sheet music, the cross-field expert suggested patching exactly two files in my [command-line tool](https://github.com/Bozar/vocabulary-builder) to present the sheet in a less ambiguous way. When I reported that Skiena's war stories in *The Algorithm Design Manual* were stronger sleeping pills than *In Search of Lost Time*, the expert provided me with a tailored substitution: "Learn from your own post-mortems because there are enough war stories in game development." The expert spent a week with me to work out a skill drill guide, without letting a single logical loophole slip, and stuck to the rule in `AGENTS.md`: `Be warm and kind. Say the nice thing when it's true. Say the true thing when it stings. Disagree in one sentence, with your reason. Never flatter.`

## Why Choose DeepSeek Harness

> Into the unknown.
>
> DeepSeek Harness

Because DSH is dead cheap and smart enough to get jobs done (`DeepSeek-V4.1-Flash-1017`, high reasoning effort).

## How to Write the First Prompt

- There lives a ghost in the shell, as wise as a king. How to prompt him to share his wisdom? That's the question.

I seek a very specific type of wisdom in this article: How to deal with something? This "something" is a problem that emerges from one of my hobbies, and once the problem is solved, it will change my behavior in real life. Before consulting an agent, I keep practicing, keep thinking. Try to solve a problem myself. Only after three failed attempts, or before carrying out a week-long solution, I stop and draft a prompt for an agent. The prompt should contain most (if not all) of the information below. Refer to *Appendix A: A Prompt for Learning Data Structure and Algorithm (DSA)* for a real case.

- Goal: What do I want to achieve?
- Problem: What's the obstacle before me?
- Resource: What can I use to achieve the goal?
- Knowledge: What do I already know that is related to the topic but may or may not be helpful?
- Restriction: Are there any things that I either cannot do or must do?
- Approach: Have I tried to solve the problem, or are there any plans?

## What to Do When an Answer Doesn't Click

- Hunt the truth until you can sink your teeth into it. Hunt like [the Tindalos hounds of the Baskervilles](https://github.com/Bozar/OneMoreLevel/blob/master/user/doc/hound.md).

The answer I need rarely comes in the first turn, even when the question is worth asking. I stay as confused as Dr. Watson until the final turn, and I don't know beforehand when that will come. So in this section, I'll only talk about what to do when the answer doesn't click. Stop pouring text into the input box. Think. Don't doubt DSH's reasoning ability. Nor doubt my own. DSH is overqualified as a skill drill tutor, and I know how to read. So what goes wrong?

- If the answer is too general, perhaps I forget to mention my `knowledge` and `restriction`, or my question is too broad. Provide missing information, or ask a more specific question.
- If the answer is about rules (Apples are good for health.) rather than actions (Eat an apple at 1800 every day.), perhaps I forget to present the `problem` or `approach`. Provide missing information.
- If the answer IS about actions, but I don't find it useful at all, that's the worst case. It probably means the answer is beyond my field of knowledge or above my skill level. It's meaningless to me for the moment. Ask myself: Do I really need to face this obstacle right now? If not, ignore it. Otherwise, ask another question. How to divide it into chunks, each of which is a solvable sub-obstacle?
- If I agree with one-third of the answer, disagree with the second third, and have doubts about the last third, that means I'm heading in the right direction. Divide the answer into three parts: known and agreed, known and disagreed, and unknown. Conquer the latter two parts by asking for a source or a worked example until all becomes known and agreed.
- If I agree with an answer yet it still feels wrong, either DSH or I made a mistake. Read books and consult another AI agent for cross-reference. Double-check whether I understand every term in the answer. Remember what Polya says in *How to Solve It*: "Go back to definitions."

## What to Do with the Answer in Chat

> A man is not idle because he is absorbed in thought. There is visible labor and there is invisible labor.
>
> Victor Hugo, *Les Misérables*

An answer in chat is nothing but a chunk of dormant data. I need to post-process it by turning it into a skill drill guide for me. The guide is composed of an HTML chat log, and an optional markdown file. If the answer is clear and precise, for example, a DSA learning schedule in 12 weeks (or 36 hours), just convert the chat log into a human-friendly HTML file. In my DSH, conversion takes two commands: `/export` (built-in) produces a zip file, and then `/convert-session-log` (a custom skill DSH wrote) turns it into that HTML file. Your mileage may vary.

Oftentimes, however, the answer is composed of many parts and scattered across turns. Instead of stopping at the chat log, I go over it and write an RTTR markdown file. RTTR refers to Rule, Tool, Task and Reason.

- Rule: A bullet list of dos and don'ts when practicing a skill.
- Tool: Things required to perform my task.
- Task: A bullet list of things to do.
- Reason: Explains why rules hold true and why tasks are necessary.

Rules should be unambiguous and terse. Don't overlap with Tools or Tasks. Break a long rule into two short ones. Move explanations into Reasons. A Reason needs at least one number to support it. Otherwise it's just an opinion. It is similar to a code comment. Don't explain everything. Explain things that I will argue with myself in the future. Don't add a reason if I have nothing to say at the moment.

I write the file myself, then ask the same agent who answered my question to proofread it. Refer to *Appendix B: An RTTR File for Novel Reading* for a real case. Beware that proofreading takes more time than question and answer. For example, DSH spent 6 turns in 4 hours to answer all my doubts about memorizing sheet music, and another 19 turns in 7 days together with me to improve the RTTR file. It cost 11.1M tokens, which is roughly ¥1.0. O Father, I feel guilty not because of stealing silver candlesticks, but because of shiny knowledge.

## How to Ease the Burden of Thinking and Writing

- Achilles, in position.
- Beatrice, in position.
- Charon, in position.
- Dante, in position.
- All in position. Count down 5, 4, 3, 2, 1. Go.

What do I have now? An agent, (HTML and markdown) text files, and my brain. However, there is one last piece missing. Since my human brain has a narrow context window, I need a buffer to dump data from brain RAM, and a bank for cold storage. Text files are the data bank. But where is my buffer?

Prepare a stack of loose A4 paper, pinned with a clipper. Extract a sheet of paper, fold into quarters along the long side. Write notes either sequentially across the four columns, as in an ordinary notebook, or put a bullet list in column 1 and expand each item in a separate column. I can also fill in two 4-fold sheets at the same time, fold both of them in half, and put them side by side for reference. Figure 1 shows an example. Besides, I also write TODO lists and snippets on the back of outdated receipts as a quick reminder. 4-fold loose sheets and receipts are my unplugged tmux.

![Figure 1: *Sailor Moon* sheet music on two 4-fold sheets: draft (left), edited version (right).](/assets/images/tutorial/2026-12-17-dsh-skill-drill-cn/01-sailor-moon.webp)

Figure 1: *Sailor Moon* sheet music on two 4-fold sheets: draft (left), edited version (right).

With a 4-member team (agent, sheet of paper, text file, and my brain), my body is ready to face any challenge.

## Appendix A: A Prompt for Learning Data Structure and Algorithm (DSA)

Note: Appendices are history files. They may contain typos, inconsistencies or errors.

``````````
Hi, could you please tell me how to learn data structure and algorithm efficiently? I don't need to find a job or pass an exam. I'm an indie game developer (traditional Roguelike games mainly). I have a vague idea that once I pass a certain DSA threshold, I'll know a poblem could be solved by an algorithm. I think I need training to obtain this hunch, but I don't need to know how to solve a probabliy difficult algorithm problem because books/Google are one key-stroke away.

I have programming experience:

- A Golang GUI tool to memorize vocabulary and sheet music: `https://github.com/Bozar/vocabulary-builder`
- A Roguelike game made with Godot: `https://github.com/Bozar/the-life-of-a-government-clerk`
- Algorithm exercises: `https://github.com/Bozar/data-structures-and-algorithms`

I've briefly browsed two books but didn't learn much from them:

- *Data Structures and Algorithms Made Easy*, Narasimha Karumanchi
- *The Algorithm Design Manual*, Steven S. Skiena

I've also browsed [GeeksforGeeks](https://www.geeksforgeeks.org/dsa/dsa-tutorial-learn-data-structures-and-algorithms/).

My time budget: 3 hours/week. Ideally, I'd like to finish the course in 3 months, 6 months is acceptable, but no more than a year.
``````````

## Appendix B: An RTTR File for Novel Reading

~~~~~~~~~~
# Read novel

## What is this file and what is RTTR

This file comes from a conversation with DeepSeek Harness and acts as a skill-building guide for you, a real human reader. It explains how to make a customized table of contents after reading a novel.

RTTR refers to Rule, Tool, Task and Reason. Some of them can be omitted from a section.

- **Rule**: A bullet list of dos and don'ts when practicing a skill.
- **Tool**: Things required to perform your task.
- **Task**: A bullet list of things to do.
- **Reason**: Explains why rules hold true and why tasks are necessary.

Rules should be unambiguous and terse. Don't overlap with Tools or Tasks. Break a long rule into two short ones. Move explanations into Reasons.

A Reason needs at least one number to support it. Otherwise it's just an opinion. It is similar to a code comment. Don't explain everything. Explain things that I will argue with myself in the future. Don't add a reason if I have nothing to say at the moment.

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
- Each fold (column) corresponds to a function (i.e. it means something to you, not the book).
- Sort notes by reading order, rather than chapter.
- Patch notes. Don't change existing notes or IDs.
	- Scene IDs on paper (`a01`) always increase.
	- Assign a new ID to a patch (fork, merge and amend).
- CToC is the abbreviation of customized table of contents.
- Tag: A universal ID that is used as a search key in CToC.

**Subrule**: Sheet format

- `A - SCENES`: `a01 ch01 {plot summary} {value change | TEXTURE}`
	- If the value does not change, the scene could be a `TEXTURE`.
- `B - PEOPLE`: `a01 ch01 {who}-{does what to}->{target}`
- `C - LINES`: `a01 ch01 {quote source text}`
- `D - QUESTIONS`: `a01 ch01 {question}->{answer or guess}`
- Fork a note: Split a note.
	- `a12 [FORK a01] ch01 {new note}`
	- `a13 [FORK a01] ch01 {new note}`
- Merge a note: Combine two or more notes into one.
	- `a14 [MRGE a02 a03] ch02 ch03 {new note}`
- Amend a note: Supersede an existing note.
	- `a15 [AMND a04] ch04 {new note}`

[QUOTE-FROM-LONGMAN-DICTIONARY]
- Texture: the way the different parts of a piece of writing, music, art etc are combined in order to produce a final effect
[QUOTE-FROM-LONGMAN-DICTIONARY]

### 2.2 Task

- Export your mind notes to a 4-fold A4 sheet in your free time.

### 2.3 Reason

Paper size or number of columns does not matter. What really matters: Write down 4 function-based notes on paper.

Keep every step (`1. Mental note`, `2. 4-fold sheet` and `3. Customized table of contents`) simple and stupid. Delay refactoring/improvement until you really have to, because "premature optimization is the root of all evil". That's why loading only 3 questions in brain RAM at every stage (`scene`, `chapter` and `book`), and patching notes, rather than modifying them.

Use scene ID (`a01` on paper and `S01` in text file) as the UUID, because a scene in a novel, unlike its counterpart in a screenplay script or a stage play script, is designated by you. It means something to you. Chapter numbers, on the other hand, can be easily Googled. Besides, use `a01` instead of `a1` for ease of searching and replacing (e.g. `a1` also matches `a10`).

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
	- `S01`, `CH01`, `S02 IN S01`
	- `FORK`, `MRGE`, `AMND`
- Don't merge `## MOTIFS` into `## USES`.
- Don't freeze a scene ID until it's referenced outside this CToC.
	- `## POST-EDITS` begins with the first edit made after a scene ID is frozen.
	- Before that, silently renumber scene IDs after an insertion.
- If a scene has two value changes (dignity--, friendship--), it is probably two scenes.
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

``````````
# {title, author, edition}

CONTROLLING IDEA: {description}

## MAP

- {who}'s {desire or value}	S01 {change 1}	S02 {change 2}

WEB:

- {who}	{verb 1}	S01 {target 1}	{verb 2}	S02 {target 2}

## SCENES

- S01	CH01	{scene label}	{optional: summary}	{value change | TEXTURE}	{optional: quote}	USE: {usage}

## POST-EDITS

- S12	[FORK S01]	CH01	...
- S13	[FORK S01]	CH01	...
- S14	[MRGE S02 S03]	CH02 CH03	...
- S15	[AMND S04]	CH04	...

## VOICES

- {character 1}
	- {verb 1}	S01
	- {verb 2}	S02
- {character 2}
	- {verb 1}	S01

## MOTIFS

- {motif 1}	S01, S02
- {motif 2}	S03, S04

## USES

- {use 1}	S01, S02
- {use 2}	S03, S04
``````````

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
~~~~~~~~~~
