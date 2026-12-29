---
title: "DeepSeek Harness：我的技能训练指导"
date: 2026-12-17
tags: [教程]
---

- 2026-12-29 更新：
	- 重新改用回形针了。用两枚回形针，从顶部和底部固定草稿纸。
- 2026-12-23 更新：
	- 其实我用 B5 尺寸的草稿纸，不是 A4。
	- 现在我用琴谱夹固定草稿纸，不再使用回形针。
	- “附录 B：适用于小说阅读的 RTTR 文件”的最新版本详见 [我的博客文章](https://bozar.github.io/2026/12/05/read-novel.html)。

## AI Agent 对我来说有什么用处

> 有需要，就唤醒我。
>
> 约翰-117，《光环》

我有几个爱好，每一个都需要不同的技能：吹半音阶口琴，开发游戏（主要是传统 Roguelike 游戏），学英语，阅读和写作。我经常问自己三个问题。

- 目前走在正轨上吗？
	- 为了实现目标甲，学习技能乙是否有用？
- 怎样有效率地实现目标？
	- 我打算用三个月、每周三小时实现某个目标，有没有可行方案？
- 怎样克服障碍？
	- 我大概知道遇到了什么问题，也设想了几个解决方案。我的猜想对吗？选择哪个方案？

如果花费一点时间，我能够通过试错、搜索互联网、询问别人解决问题。然而这要花费时间。时间就是金钱，我的朋友。因此，我希望有一位跨领域专家，提供私人定制的指导意见。这位专家应当严格、耐心、高效，而且无论什么时候唤醒它，我都不会内疚。AI agent 正是这样一位理想的专家。

当我询问如何背乐谱时，这位跨领域专家查看了我写的 [命令行工具代码](https://github.com/Bozar/vocabulary-builder)，指出只要略微修改两份文件，就能消除歧义，更好地显示乐谱。当我反馈说 Skiena 在《算法设计手册（The Algorithm Design Manual）》里写的真实案例（war story）比《追忆似水年华》更加催眠后，专家量身定制了替换方案：“从你自己的游戏开发日志里吸取教训，游戏开发本身蕴含着足够多的案例。”专家和我用了一个星期打磨技能训练指南，没有放过一个逻辑漏洞，始终恪守写在 `AGENTS.md` 里的规则：`Be warm and kind. Say the nice thing when it's true. Say the true thing when it stings. Disagree in one sentence, with your reason. Never flatter.`。

## 为什么选择 DeepSeek Harness

> 探索未至之境。
>
> DeepSeek Harness

因为 DSH 物美价廉（`DeepSeek-V4.1-Flash-1017`，推理等级：高）。

## 如何写出第一轮提示词

- 我见那壳中幽魂，睿智有如国王。如何恳请他分享智慧？那是个问题。

本文所说的“智慧”仅限于此：怎样处理某件事情？这个“某件事情”是我在兴趣爱好领域遇到的问题。问题一旦解决后，我将改变在现实生活中的行为。咨询 agent 之前，先要不断实践，不断思考，尝试自行解决问题。只有在失败三次后，或者要执行长达一周的方案前，停下来起草一份写给 agent 的提示词。这份提示词应当包含以下绝大部分信息，最好全部囊括。详见实际案例：“附录 A：学习数据结构与算法的提示词”。

- 目标：我想做什么事情？
- 问题：我遇到什么障碍？
- 资源：我能用哪些东西实现目标？
- 知识：我知道哪些与目标和问题有关的事情，无论它们能否派上用处？
- 限制：有哪些事情是我绝对不能做，或者绝对必须做的？
- 途径：我是否尝试过解决问题，或者有什么方案？

## 回答读起来感觉不对怎么办

- 狩猎知识直到将其死死咬住，像 [巴斯克维尔的廷达罗斯猎犬](https://github.com/Bozar/OneMoreLevel/blob/master/user/doc/hound.md) 那样狩猎。

哪怕提出的问题有价值，有价值的答案也不太可能在第一轮对话中浮现。我像华生医生一样困惑到最后一轮，而且我没法事先预测最后一轮何时出现。因此在这个章节，我仅讨论当回答看不懂、感觉不对时要怎么做。别继续敲键盘了。停下来，想一想。不要怀疑 DSH 的推理能力，也不要怀疑自己。DSH 的能力足以胜任技能训练指导，我也知道如何阅读。那么问题出在哪里？

- 如果回答过于宽泛，我可能忘了提供“知识”和“限制”，或者我的问题过于笼统了。补充缺失信息，或者询问一个更加明确的问题。
- 如果回答只是几条规则（苹果有益健康）而不是行动（每天下午六点吃一个苹果），我可能忘了提供“问题”或者“途径”。补充缺失信息。
- 如果回答确实与行动有关，但是我觉得完全没用，那就不妙了。要么我知识不够，理解不了回答；要么我技能水平有限，做不到回答要求的事情。总而言之，这个回答目前对我没有意义。问一下自己：我真的必须马上解决这个问题吗？如果不需要，忽略它。否则，再问一个问题。怎样把这个障碍分割成若干小块，每一块都是一个能够解决的小障碍？
- 如果我同意前三分之一的回答内容，不同意中间的三分之一，不理解剩下的三分之一，这表明提问方向是正确的。把回答分成三部分：已知并且同意的，已知并且反对的，未知的。针对后两部分，让 agent 补充更多解释和实例，直到整个回答都变成“已知并且同意”为止。
- 如果我同意某个回答，可是依旧感觉不对劲，DSH 和我当中有一个可能犯错了。翻阅书籍、咨询另一个 AI agent，交叉对照一下回答。再次确认我是否理解回答中提到的每一个术语。牢记波利亚在《怎样解题》里说过的话：“回到定义（Go back to definitions.）。”

## 怎样后处理聊天记录中的回答

> 沉浸于思考的人并没有无所事事。劳动既有有形的，也有无形的。
>
> 雨果，《悲惨世界》

聊天记录中的回答仅仅是一段蛰伏的数据，等到经过后处理变成技能训练指南，才能派上用处。这份指南包括一份必需的 HTML 聊天记录，以及一份可选的 markdown 文件。如果回答清晰准确，那么我寻找的答案（技能训练指南）就是某一轮回答——比方说，一份耗时 12 周（36 小时）的数据结构与算法学习计划。在我的 DSH 里，生成 HTML 文件用到两个命令：首先用 `/export`（内置命令）导出一份聊天记录的 zip 文件，然后用 `/convert-session-log`（DSH 写的自定义技能）将其转换成 HTML。请读者根据实际情况自行选择转换方式。

然而更多时候，答案由分散在许多轮的回答组成。除了生成聊天记录，我还得仔细梳理整份记录，写一份 markdown 格式的 RTTR 文件。RTTR 是指规则（Rule）、工具（Tool）、任务（Task）和理由（Reason）。

- 规则：一份列表，写明了实践技能时应该做什么，不应该做什么。
- 工具：用来完成任务的东西。
- 任务：一份列表，写明了要做哪些事情。
- 理由：解释了为什么制定这些规则、安排这些任务。

“规则”应当没有歧义、篇幅简短。不要和“工具”与“任务”重叠。将一条长规则拆分为两条短规则。将解释移动到“理由”。理由至少需要一个数据作为支撑，否则它只是一个观点。理由类似代码注释。没必要解释一切，仅解释未来的我认为有争议的内容。如果目前没什么可说的，不要添加理由。

我先自己写 RTTR 文件，然后让之前回答问题的 agent 检查修改。详见实际案例：“附录 B：适用于小说阅读的 RTTR 文件”。请注意检查修改将比回答问题花费更多时间。举例来说，DSH 用 6 轮（4 小时）回答了我关于背乐谱的所有疑问，随后又耗费 19 轮（7 天）和我一起改进 RTTR 文件。最后总计花费 11.1M 的 token，大约一块钱。我有罪啊，神父，不是因为偷了烛台，而是因为偷了知识。

## 如何减轻思考和写作的负担

- 阿基里斯（Achilles），已就位。
- 贝雅特丽齐（Beatrice），已就位。
- 卡隆（Charon），已就位。
- 但丁（Dante），已就位。
- 所有人就位。倒计时 5、4、3、2、1。行动。

现在手头有哪些工具？Agent，（HTML 和 markdown 格式的）文本文件，以及我的大脑。不过还缺少最后一件工具。我的大脑上下文窗口十分狭窄，因此要把大脑内存里的数据转储到一个缓冲区，还需要另一个银行储存冷数据。文本文件就是数据银行，那么缓冲区在哪里？

准备一摞散装的 A4 纸，用回形针固定。抽出一张纸，沿着长边对折两次后摊开。我既能按顺序写满四栏，把它当作普通的笔记本，也能在第一栏写提纲，将提纲内的每一项内容分别写入后续栏位。我还能同时写两张四栏 A4 纸，将它们对折一次后并排放置，来回参考。详见图 1 实例。最后，废弃购物小票的背面可以拿来写待办事项和摘要，用来快速查阅。四栏 A4 纸和购物小票好比不插电的 tmux。

![图 1：写在两份四栏 A4 纸上的《美少女战士》乐谱，草稿（左）和编辑稿（右）。](/assets/images/tutorial/2026-12-17-dsh-skill-drill-cn/01-sailor-moon.webp)

图 1：写在两份四栏 A4 纸上的《美少女战士》乐谱，草稿（左）和编辑稿（右）。

四名小队成员就位后（agent、四栏 A4 纸、文本文件、还有我的大脑），我已经准备好迎接任何挑战。现在是我的（My）回合（GO）！

## 附录 A：学习数据结构与算法的提示词

注意：附录是存档文件。可能包含拼写错误、前后不一致和内容错误。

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

## 附录 B：适用于小说阅读的 RTTR 文件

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
