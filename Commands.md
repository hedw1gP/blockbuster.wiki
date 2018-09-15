本页面是更为详细的 Blockbuster **命令** 文档。所有 **命令** 由字母表排列。*次级命令* 是以逻辑顺序来排列的。

### 命令句法解释

|标示|说明|
|------|-----------|
|由`<` 和 `>`包围|必须参数。|
|由`[` 和 `]`包围|可选参数。|
|在参数里的 `|`|或者 （举个例子, `<a|b>` 就是 `a` 或 `b`的任何一个）。|
|在参数后的 `...` |多个值，含义通常会在合适的地方解释。|

# 动作命令

动作 **命令** 提供了一些 *次级命令* 用来播放/录制 **玩家录制**。其内部包括了用于录制 **玩家录制**，播放 **玩家录制**，停止 **玩家录制**，以及用来管理 **客户端** 上玩家录制的 *次级命令*。

更多信息，前往 **[玩家录制](./Player-Recording)** 和 **[演员](./Actors)** 页面。

## 录制玩家录制

如要录制或或停止录制一个玩家录制，你应该用以下 **命令** 句式：

    /action record <filename> [x] [y] [z]

这将开始录制名为 `<filename>` 的 **玩家录制**。你也可以自愿制定 **导演方块** 的 `[x]`, `[y]`, `[z]` 坐标用来在录制时同时播放除了有同样 `<filename>` 的所有 **演员**。这个功能会在你想让同一 **导演方块** 中的 **演员** 的 **玩家录制** 保持同步起到作用（`/action record` 也被导演方块的录制按钮所用）。

当你想停止录制，你既可以重新使用以上命令，也可以用以下 *次级命令*：

    /action stop

## 回放玩家录制

如要回放一个已录制的 **玩家录制**，你应该使用一下 **命令** 语句：

    /action play <filename> [name_tag] [model] [skin] [invincibility]

这将以 *幽灵演员* 方式播放 **玩家录制**。若只指定了 `<filename>`，就会以默认 **演员** 来回放 **玩家录制**，否则就会以 `[name_tag]` 的名字，`[model]` 的 **自定义模型**，`[skin]` 皮肤和 `[invincibility]`（是否隐身）来播放一个 **演员**。

除了 `[invincibility]`，所有的参数都是字符串。`[invincibility]` 既可以是 `0`、`false`，也可以是 `1`、`true`。

**重要**: 不幸的是，你不能使用本命令指定一个 Metamorph 的伪装。这个命令只能使用 Blockbuster 的 **自定义模型**。

## 管理客户端已加载的玩家录制

由于 **玩家录制** 的工作方式缘故，Blockbuster mod 也提供一些 **命令** 用来在某些意外情况下的 **玩家录制** 管理。基本上就是强制重载和卸载 **玩家录制**。

你可以用以下 *次级命令* 句式来从服务器上请求 **玩家录制**：

    /action request <filename>

这将会让客户端去请求服务器上的 **玩家录制**，并储存在内存中（直到服务端决定卸载 **玩家录制**）。

你也可以从客户端上清除已加载的 **玩家录制**。使用以下 *次级命令*：

    /action clear

# 导演命令

导演 **命令** 用于开始，停止或切换对应坐标上的 **导演方块** 的回放。用以下 **命令** 句式：

    /director <play|toggle|stop> <x> <y> <z>

每次使用命令都会有反馈信息。若 **命令** 无法找到 **导演方块**，它会告诉你在给予的坐标上没有 **导演方块**。

如果你在 **导演方块** 播放时再 `play`，**命令** 会告诉你已经在播放了。如果你在 **导演方块** 停止时再 `stop`，**命令** 会报告一个错误，告诉你 **导演方块** 没有在播放。

这个 *次级命令* 也有下面的一个格式，可以让你编辑导演方块的 2 个标签：

    /director <loop|disable_state> <x> <y> <z> <flag>
    
这个格式可以让你编辑导演方块的 `Loops` 和 `Disable states` 标签。`<flag>` 参数是一个布尔值，它可以是 `0`、`false`，也可以是 `1`、`true`。

阅读 **[导演方块](./Director-Block)** 页面，来了解更多。

# 模型命令

模型命令是用于 **客户端** 的命令。内含一些用于模型和材质的实用工具。

## 重载模型

如要重新载入模型，你可以使用以下 *次级命令* 句式：

    /model reload [force]

This will reload models in Blockbuster mod. If `[force]` argument is omitted, then only the models whose files (`model.json`, `model.obj` or `model.mtl`) were modified will be reloaded. Otherwise, if `[force]` was specified as `1` or `true`, Blockbuster will reload all models, no matter whether the model was modified or not.

This command is useful for server owners, it allows you to reload server side models without reloading the server.

Also, keep in mind that Blockbuster by default is reloading models (with no force) once you enter one of the Blockbuster or Metamorph GUIs on the client side.

## 导出模型

如要从游戏中导出一个模型，你应该用以下模型 **命令** 句式：

    /model export <mob_type> [data_tag]

你可以使用 「Tab 自动完成」 来轮选可用的 `<mob_type>`。

如果模型成功导出了，一条带有指向导出的 **自定义模型** 的链接会留在屏幕上。否则可能是因为以下原因导致失败：

- 不是一个活体类型。
- 读写错误（没有足够空间，没有权限写入等等……）

**提示**： 这个命令并不完美，而且只适用于导出游戏里生物的简易形状。你也许会用集成模型编辑器来达到你想要的状态。

## 清除材质缓存

有了 `/model clear` 命令，你可以清除所有的 Blockbuster 皮肤缓存。

    /model clear [path]

本 **命令** 会遍历一遍在 Minecraft 材质管理器中所有已缓存的材质然后删除它们（同时从材质管理器和 GPU 内存）。这也许在你遇到令人头疼的 *紫黑* 错误材质（改了皮肤文件名或者移动了路径）或只是想要重载下 Blockbuster 的皮肤（无需调用整个材质包重载）的情况下有用。

可选指定 `[path]` 参数，这样就会直接重载那一列的 Blockbuster 皮肤。

## 在材质缓存中替换材质

`/model` 命令也允许你在材质管理器中替换不同的已缓存的皮肤。

    /model replace_texture <target> [replace]

`<target>` 和 `[replace]` 这两个参数都是以 `域名:某个/资源/的/路径` 为格式的（比如 `minecraft:textures/entity/pig/pig.png`）。

如果指定了 `[replace]`，这个 **命令** 将会用 `[replace]` 的材质去替换 `<target>`。确保 `[replace]` 材质已在材质管理器中加载了。运行命令后，你就能看见效果。

这是一个例子：

    /model replace_texture minecraft:textures/entity/pig/pig.png minecraft:textures/entity/enderman/enderman.png

这个 **命令** 将用末影人的材质替换到猪的材质。确保这两个材质都 **已加载** 了（就是在世界里放置出这两个生物）。

如要撤销这个操作，不用指定 `[replace]` 就行。

    /model replace_texture minecraft:textures/entity/pig/pig.png

这个命令将会把猪的材质还原。

**提示**：这条 **命令** 需要了解 Minecraft 的引擎。

# 放到头上命令

“放到头上” 是一个简单的命令，可以让你把当前主要手拿着的物品放到头的装备槽里。命令句式很简单：

    /on_head

# 录制命令

从 `1.4.7` 起，Blockbuster 加入了一个新 **命令**。这个 **命令** 包含了一些用于 **玩家录制** 的次级命令。它可以用来获得关于 **玩家录制** 和单独动作的信息，搜索编辑动作。

In `1.5`, Blockbuster introduces player recording editor GUI for editing actions. You can use it instead of `/record add`, `/record search` and `/record remove`, but there are also other useful *sub-commands* which aren't featured in the GUI, since those aren't as difficult to use.

更多信息，查看 **[玩家录制](./Player-Recording)** 和 **[动作](./Actions)** 页面。

## 获取玩家录制信息

使用 `/record info` 次级命令，你可以获取有关玩家录制的信息。使用以下命令句式：

    /record info <filename>

这个命令将会输出关于 **玩家录制** 的一些属性，比如格式版本，帧之间的延迟，内含有多少帧，等等。

## Duplicating player recording file

With `/record dupe` sub-command, you can create duplicate given player recording to a new file:

    /record dupe <filename> <new_filename>

This will create a copy of player recording `<filename>` file in the player recording folder under a `<new_filename>` file. This way you can back up easily player recording files, or use `/record clean` and `/record origin` to create some effects involving duplicate player recordings. 

## Get information about an action

With `/record get` sub-command, you can get the type and data of action. Use following syntax of the command:

    /record get <filename> <tick>

This command will output a list of actions, stating its type, index (at its `<tick>`) and data tag at tick `<tick>` in **player recording** named `<filename>`.

This command will inform you if there's no action at `<tick>`, no available **player recording** named `<filename>` or the `<tick>` argument is out of bounds.

## Search for actions of specific type

With `/record search` sub-command, you can find actions for given type. Use following syntax of this sub-command:

    /record search <filename> <action_type> [limit] [output_tags]

This command will output ticks and indices, at which action with type `<action_type>` was found. You can also limit amount of entries to be output by specifying `[limit]` (-1 for unlimited) and whether you also want to see content of this action by specifying `[output_tags]` boolean (`1`, `true` or `0`, `false`) argument.

You can use *tab completion* for `<action_type>` argument.

## Modifying actions

First, let me explain indices. Every `<tick>` might store several actions, as it is explained in other documents related to **player recording**. To refer to given action in a `<tick>`, we use `[index]` argument. First action always starts at `0` index.

### Adding

And finally, with `/record` **command**, you're able to modify (add and remove) any action within **player recording**. Use following syntax of the **command**:

    /record add <filename> <tick> <action_type> [data_tag]

This **command** wil add an action at `<tick`> in **player recording** named `<filename>` with `<action_type>` with optional `[data_tag]` in the end of the list.

You can use *tab completion* for `<action_type>` argument.

Some actions don't require usage of `[data_tag]`, while other do. `[data_tag]` argument is similar to structure of `/summon` command's `<data_tag>` [argument](http://minecraft.gamepedia.com/Commands#summon). For more information about constructing the `[data_tag]` argument, see **[actions](./Actions)** page.

### Removing

To remove an action, use `/record remove` *sub-command*:

    /record remove <filename> <tick> [index]

This **command** will remove an action in **player-recording** `<filename>` at given `<tick>` and `[index]`. If `[index]` argument is omitted, then this command will remove all actions at given `<tick>`.

## Modifying frames

### Changing origin

If you want to change the initial position (and maybe rotate the player recording from original origin), use following *sub-command* syntax:

    /record origin <filename> [rotation] [x] [y] [z]

This command will change the origin point of frames and actions to either `[x]`, `[y]` and `[z]` (if all three of them are specified), or to current player's position. Besides that, you can also specify `[rotation]` in degrees, which will rotate all frames and actions, across Y axis, relative to original origin point.

### Cleaning/replacing frame values

With `/record clean` command you can modify specific frame properties, and set it to a given value.

    /record <filename> <property> [value] [from] [to]

This command will take given player recording by `<filename>` and replace all values of given `<property>` from `[from]` to `[to]` to either given `[value]` (it accepts `~` relative values) or frame value found at `[from]` frame.

If `[from]` isn't specified, then this command will use `0` (first frame) as a default value.  
If `[to]` isn't specified, then this command will use length of the player recording.  
While `<property>` argument controls which property you want to modify. It can be one of those:

* `x` – position's x coordinate
* `y` – position's y coordinate
* `z` – position's z coordinate
* `yaw` – body's yaw angle
* `yaw_head` – head's yaw angle
* `pitch` – head's pitch angle

To make it appear less abstract, here are several examples.

#### Removing vertical head shaking

Let's say you recorded a dialogue scene, and you made a lot of vertical head shaking, and you need to remove that. Let's say you want to remove that only in a small section of the scene, somewhere around `100` and `400` ticks.

Use following command to remove vertical head shaking:

    /record clean dialogue_1 pitch ~ 100 400

`~` allows you to specify a relative value, in this case making the `[value]` argument omitting it. Which in result simply replaces all pitch values from `100` to `400` to original pitch value at frame `100`.

#### Creepy head turn

Let's say you're making a scene where the character's head suddenly turns another direction. Let's say this character's player recording filename is `monster`, this character must turn his head somewhere at around `200` ticks (i.e. ~10 seconds after beginning), and his head's rotation is 180˚.

To make the character suddenly turn his head, you need to use `/record clean` with following arguments:

    /record clean monster yaw_head 0 200

`yaw_head` specifies to change the yaw of the head, while `0` will change the actor's head yaw from 180˚ to 0˚ in all frames from `200` till the end of the of the player recording file.

In this situation you can also use `~180` or `~-180` instead of `0`.

## Prolonging a player recording

If you want to add a pause after and before playback of player recording, use following *sub-command* syntax:

    /record prolong <filename> <post_delay> [pre_delay]

`<post_delay>` adds a pause after player recording finished playing back on an actor, which makes it stay longer before disappearing, while `[pre_delay]` allows to specify a pause before playback starts.

## Teleporting to a given frame

To teleport to given frame in player recording, use following *sub-command* syntax:

    /record tp <filename> <tick>

This will teleport yourself to given tick in player recording by name `<filename>`. `<tick>` argument must be more or equal to `0` and less than player recording's length (use `/record info` to find it out).

## Side note regarding string arguments 

All string arguments (`<filename>`, `<model>`, `<skin>`, etc.) can't have spaces! 

That's due to the fact how Minecraft's command handler parses arguments, so make sure that you name your `<model>`, `<skin>` or `<filename>` arguments have no spaces.
