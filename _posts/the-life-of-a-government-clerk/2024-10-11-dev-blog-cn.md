---
title: "[开发日志] 让 PC 与静态地下城互动"
date: 2024-10-11
tags: [游戏开发]
---

- [视频](https://www.bilibili.com/video/BV1Kv1yYoE3X/)
- [GitHub](https://github.com/Bozar/the-life-of-a-government-clerk)
- [itch.io](https://bozar.itch.io/the-life-of-a-government-clerk/devlog/808806/202410-dev-blog-let-pc-interact-with-a-static-dungeon)

城堡书记员（The Life of a Government Clerk）是一款单人、回合制、短时长的 Roguelike 游戏，使用 Godot 引擎制作。英文游戏名模仿了契诃夫的小说《小官吏之死（The Death of a Government Clerk）》，核心机制的灵感源于卡夫卡的小说《城堡（The Castle）》。更具体地说，来自 K 目睹两名职员推着小车，在旅馆里分发文件的场景。

游戏处于早期开发阶段。当前版本是 [0.0.3](https://github.com/Bozar/the-life-of-a-government-clerk/tree/0.0.3)，还不能试玩。[上一篇开发日志](https://bozar.github.io/2024/09/14/dev-blog-cn.html) 的主题是游戏设计，本篇日志的重点是 Godot 脚本编程。

## 当前进度与未来计划

上一篇日志中，我提到还没想好怎样根据“运输车”数量设计出不同的 PC 能力。现在已经找到解决方案了。

- 运输车数量 == 3：PC 起始有 3 辆“运输车”。移动到被“仆人（Servant）”占据的格子需要 1 轮时间。
- 运输车数量 < 7：移动到被“仆人”占据的格子需要 2 轮时间。
- 运输车数量 >= 7：除了已有效果，PC 还将解锁第四种初级资源“百科全书（Encyclopedia）”。它和其它资源一样占用一辆运输车，但是被转化为“文件（Document）”时视作 1.75 本“书（Book）”。

`0.0.2` 版本后，开发将经历四个阶段：

- 制作一个静态地下城用于测试。
- 让 PC 与建筑和 NPC 互动。
- 让 PC 和地下城随着时间发生变化。
- 制作一个根据随机数种子生成的动态地下城。

截止到 `0.0.3` 版本，前两个阶段已经完成，详见下文，“演示视频”。

## 演示视频

### 2. 卸载物品。

请注意一名“职员（Clerk）”最多能接受两件不同种类的物品。因此，不能把两本“地图册（Atlas）”交给同一名“职员”。

### 8. 驱赶仆人：1/3。

如上文所述，运输车数量越多，驱赶“仆人”花费的时间越长。此外，如果 PC 有一根“棍棒（Stick）”（12. 驱赶仆人：3/3。），运输车数量不再影响驱赶时间。

### 14. 装载“公文”优先级最高。

与“职员”有关的机制比较复杂（详见下文）。如果“职员”已经有一份“文件”，PC 始终试图先装载“文件”，再卸载初级资源。

### 用代码描述 PC 和运输车

在 `0.0.2` 版本里，PC 已经可以拖拽、添加或移除“运输车”，但是实现这些功能的代码与上一篇日志主题无关，所以留到这里详述。

对于单人游戏开发者而言，写代码和设计游戏之间没有清晰的界线。每次写第一行代码前，我都会问自己两个问题。确实必须添加这个新功能吗？如果是的，那么能否清晰地描述该功能？

先来分享一个失败案例。游戏中曾经有一个可选的运输任务。一名“高级职员（Officer）”在某些情况下给另一名“高级职员”发送紧急通知。如果 PC 没有立即传递通知，它将失效。成功传递后获得额外收入。从游戏设计的角度看，风险和回报是合理的。但是当我开始写代码时，很快发现需要太多判定条件了，只好重新审视最初的构思。我想鼓励玩家走遍整座地下城，而不是局限在安全区内送货。紧急通知是达成该目标的方式之一，却并非唯一的方式。所以我放弃了这个想法。

现在回到本章主题。“运输车”是游戏的核心要素，不可或缺。那么接下来，第一个有待实现、同时也是最简单的功能如下。

- PC 和“运输车”排成一条直线。PC 在开头位置。
- 当 PC 移动时，在同一轮内移动全部“运输车”。
- 第一辆“运输车”移动到 PC 先前的位置。其它“运输车”依次跟随。

下一步是把游戏数据和游戏逻辑区分开。首先考虑一下怎样存储两种数据：单独一辆“运输车”和全部“运输车”。

`library/cart_state.gd` 定义了一个类（class），用来存储一辆“运输车”的数据。请注意命名规则。我用 `x_state.gd`（或者类名 `XState`）给游戏对象 `X` 的数据容器命名。类似的，`library/linked_cart_state.gd` 记录了全部“运输车”的数据。

考虑到“运输车”的总数不会超过 20 辆，另外 PC 不会频繁添加或移除车辆（估计最多每 10 轮一次），把所有 `CartState` 对象存放在数组里应该可行。不过，由于我已经为回合制系统设计了链表，详见 [Godot 4 Roguelike 教程](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/c04#create-a-data-structure-linked-list-tag-4a2)，所以把 `CartState` 存储在 `linked_cart_state.gd` 的链表里。

`library/cart.gd` 包含了与“运输车”有关的全部游戏逻辑。该脚本内只有常量和静态函数，没有任何变量。这些静态函数能被任意节点（node）或其它脚本文件直接调用。除了输入参数，它们不知道任何其它游戏数据。

## 区分节点和库脚本（Library Script）

节点树（node tree）看起来和 [Godot 4 Roguelike 教程](https://github.com/Bozar/godot-4-roguelike-tutorial/wiki/aa) 里的大致相同，只有一个小差异：节点 `PcAction/PcFov` 被移除了。我把它改成了库脚本 `library/pc_fov.gd`，因为要把节点和库脚本明确区分开。

上文说过，库脚本单纯负责处理数据。节点则有三个不同的功能。

- 发出或响应信号（signal）。
- 存储数据。
- 提供了公用属性、方法和函数。

一个节点能够直接读写内部数据。它也可以通过发布信号或调用另一个节点的公用函数，间接读写其它节点的数据。

## 代码实例

这篇开发日志的最后一部分简要展示了 PC 与 NPC 互动的代码。节点 `PcAction` 响应玩家的输入信号。如果玩家按了方向键，调用 `_move()`。

``````````
func _on_PlayerInput_action_pressed(input_tag: StringName) -> void:
	match input_tag:
		InputTag.MOVE_LEFT:
			_move(_pc, Vector2i.LEFT, _linked_cart_state)
			return

func _move(pc: Sprite2D, direction: Vector2i, state: LinkedCartState) -> void:
	# Condition 1.
	if not DungeonSize.is_in_dungeon(coord):
		return
	# Condition 2.
	elif SpriteState.has_actor_at_coord(coord):
		sprite = SpriteState.get_actor_by_coord(coord)
		sub_tag = SpriteState.get_sub_tag(sprite)
		if sub_tag in VALID_ACTOR_TAGS:
			PcHitActor.handle_input(
				sprite, self, _ref_ActorAction,
				_ref_GameProgress
			)
		...
		return
	# Condition 3.
	elif SpriteState.has_building_at_coord(coord):
		sprite = SpriteState.get_building_by_coord(coord)
		if not sprite.is_in_group(SubTag.DOOR):
			return
	# Move PC and Carts.
	Cart.pull_cart(pc, coord, state)
	ScheduleHelper.start_next_turn()
``````````

首先请注意 `_move()` 函数里针对库脚本和引用节点的命名方式：

- `LibraryScript.static_function()`
- `_ref_MyNode.public_function()`

根据游戏设计，移动 PC 和“运输车”，然后结束 PC 回合的条件是：PC 的目的地位于地下城内（判定条件 1），没有被 NPC 阻挡（判定条件 2），也没有被建筑阻挡，除非它是一扇门（判定条件 3）。库脚本 `PcHitActor` 负责处理 PC 与 NPC 的互动逻辑。

`library/pc_hit_actor.handle_input()` 根据 NPC 的组名（group name），即代码中的 `sub_tag`，调用私有函数。

``````````
static func handle_input(...) -> void:
	var sub_tag: StringName = SpriteState.get_sub_tag(actor)
	match sub_tag:
		SubTag.SERVICE:
		...
		SubTag.STATION:
		...
		SubTag.CLERK:
		...
``````````

与车站（`STATION`） NPC 互动最简单，只涉及一个节点 `PcAction`。

``````````
SubTag.STATION:
	if not _clean_cart(ref_PcAction):
		return
``````````

使用服务（`SERVICE`）稍微复杂些，需要依次调用两个节点的（`PcAction` 和 `ActorAction`）公用函数，改变 PC 和 NPC 的状态。

``````````
SubTag.SERVICE:
	service_type = ref_ActorAction.get_service_type(actor)
	# Change PC state.
	if _use_service(ref_PcAction, service_type):
		# Change actor state.
		ref_ActorAction.use_service(actor)
	else:
		return
``````````

PC 与“职员”互动时，可以卸载原始资源或者装载“公文”。游戏需要根据两个节点的数据（`PcAction` 和 `ActorAction`）才能判定行动是否成功。虽然游戏机制复杂，但是通过把游戏逻辑分散在不同节点、库脚本、公用和私有函数里，代码依然足够清晰易懂。

``````````
SubTag.CLERK:
	first_item_tag = _get_first_item_tag(ref_PcAction)
	if _can_load_document(ref_PcAction) and \
		ref_ActorAction.send_document(actor):
		_load_document(ref_PcAction)
	elif _can_unload_raw_file(ref_PcAction) and \
		ref_ActorAction.receive_raw_file(actor, first_item_tag):
		_unload_raw_file(ref_PcAction)
	else:
		return
``````````
