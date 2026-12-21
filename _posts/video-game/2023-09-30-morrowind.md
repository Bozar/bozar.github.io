---
title: "《上古卷轴 3：晨风》2023 年模组推荐列表"
date: 2023-09-30
tags: [电子游戏]
---

原本打算趁着《星空》发布买一台 XSX，现在却开始重玩滚三了。陶白白啊陶白白，与你那时的面貌相比，我更爱你现在备受摧残的面容。模组推荐列表见文末附录（共计 34 个），先来简单介绍一下模组内容。

首先，我安装了 [OpenMW 引擎](https://openmw.org/)，根据 [这份清单](https://modding-openmw.com/lists/i-heart-vanilla/) 添加了两个全局修复补丁：

- PFP \| Patch for Purists
- MOP \| Morrowind Optimization Patch

贝塞斯达官方发布过 [八个插件](https://en.uesp.net/wiki/Morrowind:Plugins)，我只安装了 Bitter Coast Sounds，所以没必要额外安装补丁。

我把其余模组按照内容分成八类：材质替换、人物升级、人物能力、旅行、交易、金币、药水、书籍。

## 材质替换

- BLR \| Bethesda Logo Remover
- MSS \| Color Vvardenfell Map Menu and Splash Screens
- BRF \| Better Readable Beauty Font

BLR 移除了游戏开场动画，如果要移除游戏载入后出现的第二段动画，可以进入模组目录，复制一份 `bethesda logo.bik`，重命名为 `mw_logo.bik`。MSS 修改了载入界面和主菜单背景。RF 提供了更清晰的英文字体。

- FAF \| Familiar Faces by Caleb
- SPR \| Signposts Retextured
- TRI \| Trays Itemized
- WSH \| Weapon Sheathing
- SSF \| Weapon Sheathing - Staff and Spear Flip

FAF 略微修改了原版人物的脸型。SPR 把所有路标改成了英文。TRI 在盘上添加了物品。最后两个模组给人物模型添加了所携带的武器。

- FRF \| Fix those bastard rope fences

这个模组缩小了绳子和人物模型的体积，以免妨碍玩家行动。如果发现 NPC 被地形卡住了，使用控制台命令 `ra` 使其返回原位。

## 人物升级

- EXD \| Expansion Delay
- SKT \| Skip Tutorial
- LLM \| Linoras Leveling Mod
- SBH \| Talrivian's State-Based HP Mod

EXD 推迟了黑暗兄弟会的出现时间。SKT 允许玩家跳过船上的新手教程。LLM 让属性更容易提升：只要某个技能升过一级，对应的属性就能提升五点。SBH 调整了生命值的计算方式，玩家不再需要优先升满耐力了。

## 人物能力

- HMR \| Almost Vanilla HP and Magicka Regeneration
- CAO \| CarryOn
- NTY \| No Thank You

HMR 让 PC 能够恢复极少量生命和魔法。CAO 首先让最大负重翻倍，其次让移动速度随着负重量逐渐减少。NTY 让玩家与神殿交互时新增了“取消”选项。

- OVM \| Oblivion Style Vampires in Morrowind
- SDF \| Fugius Sun Damage Fix

OVM 把吸血鬼这种“疾病”分为四个阶段，在前三个阶段可以与 NPC 正常互动。然而，为了成为不惧阳光的究极生物，还要解决几个问题。首先，如何应对阳光伤害？很简单，制作长效回血物品即可。其次，怎样避免使用交通工具快速旅行后猝死？安装模组 SDF。最后，怎样消除阳光伤害的“红眼”视觉效果？Reddit 用户们提供了 [两种解决方法](https://www.reddit.com/r/Morrowind/comments/5dq2a1/)。

- 原版玩家：
	- 打开 `morrowind.ini`。将 `ShowHitFader=1` 修改为 `ShowHitFader=0`。
- OpenMW 玩家：
	- 打开 `OpenMW\settings.cfg`。在 `[GUI]` 标签下添加一行：`hit fader = false`。

## 旅行

- TSN \| Advanced Travel Service NPCS
- DCA \| Dwemer Clock Alternative
- MCP \| Manual Compass

TSN 让跳蚤大巴司机和渡船船夫在夜间手持火炬或灯笼。DCA 和 MCP 分别给游戏添加了一个时钟和指南针。另外我还在新游戏开始后手动输入了一条控制台命令：`set timescale to 6`，这使得游戏中的一小时相当于现实中的十分钟，与原数值 30 相比（一小时相当于两分钟），游戏内的时间过得更慢了。

## 交易

- CSG \| Cheap Soul Gems
- NPM \| No Pushover Merchants
- SPR \| Speechcraft Rebalance

这三个模组让交易变得更难一些，它们分别降低了灵魂石的售价、提高了商人的技能等级、改变了口才技能的使用机制。

## 金币

- GOW \| Gold Weight
- IDB \| IndyBank
- GAD \| Septim Gold and Dwemer Dumacs

GOW 让金币有重量。IDB 在游戏内添加了五个银行，玩家能够在这里存取款，以及把现金转换成支票。GAD 修改了金币模型，使其看起来更加沉甸甸、金闪闪。

## 药水

- CSP \| Cheap Selfmade Potions
- LWP \| Longer But Weaker Potions

CSP 调低了自制药水的售价。LWP 让自制药水的强度变低，但是持续时间边长。

## 书籍

- ABC \| All Books Color-Coded and Designed
- MMM \| Melchior's Magnificent Manuscripts
- USB \| Unskilled Books

ABC 和 MMM 修改了书籍模型。USB 让阅读技能书不会提供技能点。

## 附录：推荐列表

缩写-名称-下载地址，按照名称的字母顺序排列。

- TSN \| [Advanced Travel Service NPCS](https://www.nexusmods.com/morrowind/mods/42995)
- ABC \| [All Books Color-Coded and Designed](https://www.nexusmods.com/morrowind/mods/50536)
- HMR \| [Almost Vanilla HP and Magicka Regeneration](https://www.nexusmods.com/morrowind/mods/47854)
- BLR \| [Bethesda Logo Remover](https://www.nexusmods.com/morrowind/mods/51252)
- BRF \| [Better Readable Beauty Font](https://www.nexusmods.com/morrowind/mods/49201)
- CAO \| [CarryOn](https://www.nexusmods.com/morrowind/mods/44972)
- CSP \| [Cheap Selfmade Potions](https://www.nexusmods.com/morrowind/mods/53123)
- CSG \| [Cheap Soul Gems](https://www.nexusmods.com/morrowind/mods/53115)
- MSS \| [Color Vvardenfell Map Menu and Splash Screens](https://www.nexusmods.com/morrowind/mods/49930)
- DCA \| [Dwemer Clock Alternative](https://www.nexusmods.com/morrowind/mods/14889)
- EXD \| [Expansion Delay](https://www.nexusmods.com/morrowind/mods/47588)
- FAF \| [Familiar Faces by Caleb](https://www.nexusmods.com/morrowind/mods/50093)
- FRF \| [Fix those bastard rope fences](https://www.nexusmods.com/morrowind/mods/45741)
- SDF \| [Fugius Sun Damage Fix](https://www.nexusmods.com/morrowind/mods/50613)
- GOW \| [Gold Weight](https://www.nexusmods.com/morrowind/mods/51435)
- IDB \| [IndyBank](https://www.nexusmods.com/morrowind/mods/14887)
- LLM \| [Linoras Leveling Mod](https://www.nexusmods.com/morrowind/mods/23676)
- LWP \| [Longer But Weaker Potions](https://www.nexusmods.com/morrowind/mods/52068)
- MCP \| [Manual Compass](https://www.nexusmods.com/morrowind/mods/50256)
- MMM \| [Melchior's Magnificent Manuscripts](https://www.nexusmods.com/morrowind/mods/45626)
- MOP \| [Morrowind Optimization Patch](https://www.nexusmods.com/morrowind/mods/45384)
- NPM \| [No Pushover Merchants](https://www.nexusmods.com/morrowind/mods/47604)
- NTY \| [No Thank You](https://www.nexusmods.com/morrowind/mods/49681)
- OVM \| [Oblivion Style Vampires in Morrowind](https://www.nexusmods.com/morrowind/mods/42209)
- PFP \| [Patch for Purists](https://www.nexusmods.com/morrowind/mods/45096)
- GAD \| [Septim Gold and Dwemer Dumacs](https://www.nexusmods.com/morrowind/mods/1634)
- SPR \| [Signposts Retextured](https://www.nexusmods.com/morrowind/mods/42126)
- SKT \| [Skip Tutorial](https://www.nexusmods.com/morrowind/mods/27266)
- SCR \| [Speechcraft Rebalance](https://www.nexusmods.com/morrowind/mods/53177)
- SBH \| [Talrivian's State-Based HP Mod](https://www.nexusmods.com/morrowind/mods/52183)
- TRI \| [Trays Itemized](https://www.nexusmods.com/morrowind/mods/43257)
- USB \| [Unskilled Books](https://www.nexusmods.com/morrowind/mods/38827)
- WSH \| [Weapon Sheathing](https://www.nexusmods.com/morrowind/mods/46069)
- SSF \| [Weapon Sheathing - Staff and Spear Flip](https://www.nexusmods.com/morrowind/mods/49043)
