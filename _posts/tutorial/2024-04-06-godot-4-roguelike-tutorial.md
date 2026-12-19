---
title: "Godot 4 Roguelike Tutorial"
date: 2024-04-06
tags: [game-dev, tutorial]
---

This tutorial shows how to build a single player, turn based Roguelike game with Godot 4 engine and GDScript. You can find source code on [GitHub](https://github.com/Bozar/godot-4-roguelike-tutorial). The finished game is available on [GitHub release page](https://github.com/Bozar/godot-4-roguelike-tutorial/releases) or [itch.io page](https://bozar.itch.io/godot-4-roguelike-tutorial). There is also a [demo video](https://youtu.be/kccooZw6gTY) on Youtube. It is a successor to my [Godot 3 tutorial](https://github.com/Bozar/GodotRoguelikeTutorial/wiki) with two differences.

Firstly, most part of the tutorial is about writing scripts for a Roguelike game, rather than teaching GDScript grammar or engine usage. I assume that you know the basics of Godot 4 engine and are quite familiar with traditional Roguelike games.

Secondly, the tutorial aims to build a more complicated game than its Godot 3 counterpart. Below is an overview of all chapters.

- [Chapter 00](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c00): Create a project and change settings.
- [Chapter 01](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c01): Create a colorful PC that moves 1 grid per key stroke.
- [Chapter 02](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c02): Let PC move over dungeon floors.
- [Chapter 03](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c03): Let PC interact with traps, buildings & NPCs.
- [Chapter 04](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c04): Create a scheduling system.
- [Chapter 05](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c05): Implement PC field of view.
- [Chapter 06](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c06): Implement NPC AI.
- [Chapter 07](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c07): Manage game progress: win, lose & spawn NPCs.
- [Chapter 08](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c08): Generate a dungeon from prefabs.
- [Chapter 09](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c09): Add wizard keys and menus (help & settings). Export the game.
- [Appendix A](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/aa): Provide an overview of folder structure and scene tree.
- [Appendix B](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/ab): Turn off font ligature in Godot game (not the editor).

Every chapter focuses on a specific field and can be read in any order. However, if you find them confusing or even daunting, fear not this night. Dark Knight is coming!

Source code is categorized by tags.

- `0`: The last commit of Chapter 0.
- `1a`: Chapter 1, Part A.
- `2c1`: Chapter 2, Part C, Section 1.
- `fix/3d2/1`: The first bug fix for Chapter 3, Part D, Section 2.

The game is built with Godot `4.2.1`. I also use VSCode and godot-tools (`geequlim.godot-tools`) plugin for development.
