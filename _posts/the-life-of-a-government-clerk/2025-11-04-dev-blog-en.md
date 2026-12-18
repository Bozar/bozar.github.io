---
title: "[Dev Blog] Make Tweaks to Improve a Finished Product"
date: 2025-11-04
tags: [game-dev]
---

- [Demo](https://youtu.be/B9cDy0LvcuE)
- [itch.io](https://bozar.itch.io/the-life-of-a-government-clerk)
- [GitHub](https://github.com/Bozar/the-life-of-a-government-clerk)
- [Wiki](https://github.com/Bozar/the-life-of-a-government-clerk/wiki)

*The Life of a Government Clerk* is a single player, turn-based, coffee break Roguelike game made with Godot engine. The game title comes from Chekhov's short story, *The Death of a Government Clerk*, while the core mechanics are inspired by Kafka's novel, *The Castle*, in which K witnessed two clerks delivering document by cart in a hotel.

In [Dev Blog: How to Design It in Polya's Way](https://bozar.github.io/2025/04/18/dev-blog-en.html), I discussed how to discover problems and work out solutions. In [Roadmap: New Abilities & New NPCs](https://bozar.itch.io/the-life-of-a-government-clerk/devlog/1013449/roadmap-new-abilities-new-npcs), I talked about development plans after version `1.0.1`. This article focuses on the release note of `1.1.0`. It will explain why I make these tweaks to improve the game. As listed below, there are three types of fixes: improving user experience (A), changing game difficulty (B) and adding new contents (C).

## Release Note: 1.1.0

User experience [A]:

- [A1] The game is playable in browser on [itch.io](https://bozar.itch.io/the-life-of-a-government-clerk).
- [A2] Highlight fewer sprites in Examine Mode.
- [A3] When interacting with Dump Site, it might trigger two more specific Warning Messages, instead of one.

Game difficulty [B]:

- [B1] New Servants do not appear in corners.
- [B2] PC's initial position is close to the center of the dungeon.
- [B3] All sprites are visible when the game starts.
- [B4] Use Field Report to transfer progress between Clerks.
- [B5] Greatly change Empty Carts' mechanics.
- [B6] Unloading a Raw File rewards fewer Phone Calls.
- [B7] Change mechanics about loading Trash.

New contents [C]:

- [C1] PC can move backward now.
- [C2] Add two new NPCs: Barnabas and Klamm.

## Improve User Experience

I don't hesitate to rewrite code for a better user experience (`A1` and `A3`, for example) unless it involves too many sub-systems. I spent some time on highlighted sprites (`A2`). One of the plans was adding more options to Examine Mode. Press Space, then press a Number Key to highlight a group of sprites (Servants, Trash, Raw File Nodes, etc.). Unfortunately, it turned out that I have to change input handling code accordingly, and viewing game state by two key strokes instead of one seems too verbose to me. Therefore I gave up the plan and found another solution instead. Press Space to enter Examine Mode just as before. However, Phone Booths are no longer highlighted. All Servants were highlighted before, but now a Servant is not highlighted unless his idle progress is more than 40%. In this way, the dungeon looks less cluttered and is more focused on key objects.

## Change Game Difficulty

I have formed a list of design principles during game development. One of them is closely related to `B1`, `B2` and `B3`: do not punish a player for bad luck.

In `1.0.1`, a new Servant might appear in a corner (being adjacent to Walls on the north and east, for example). Such a Servant is simply an osbtacle, rather than a useful resource. PC's initial position might be far away from dungeon center, which makes the game harder in the beginning. Players have little control over both situations, and I think it's unfair to punish them for a random number. By adding more generation rules, challenges become slightly easier and more fair. When exploring an unknown dungeon, players could take a wrong turn and do not discover a Raw File Node early enough. Since at least in this game, players should not be asked to make a lucky guess based on insufficient information, everything is visible from the start (`B3`)  in `1.1.0`.

Changes `B5` to `B7` are related to two principles.

- Every obstacle should have a least one solution.
- Every solution should come at a cost or bring in more obstacles.

I'd like to raise difficulty by adding more Trash to Carts every turn (`B7`). PC can answer Phone Calls or use Empty Cart to overcome this obstacle. However, Phone Calls are less effective now (`B6`). As a compensation, Empty Carts, which used to appear only when PC has 4+ Carts, now also appear when PC has fewer than 4 Carts (`B5`). The drawback is that Empty Carts can no longer add new Carts to PC indefinitely.

## Add New Contents

I'm conservative about adding new contents to a finished product (`1.0.1`). They must introduce new tactics or challenges (`C1`), or more preferably, link existing contents in a new way (`C2`). If a player wants to turn back in a one-grid-wide corridor, they have to plan ahead to make sure there is enough space bechind the last Cart. There is a special Phone Call from Klamm's Office. The call appears when there are 3+ idle Servants and answering the call worsens the situation -- all Clerks stop working until a Cup of Tea is delivered to Klamm. Luckily there are more than one way to avoid Klamm's call. Barnabas is a special Servant who is always idle. He behaves like an Empty Cart when being bumped into. Just as in *The Castle*, the poor boy wants to help but is too clumsy to stop making trouble.
