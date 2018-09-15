本页面讲述在 **玩家录制** 里的动作。这个页面对于想要了解动作类型的人和想用 `/record add` 命令操作的人很有用。

也可以直接在玩家录制图形用户界面中去阻止所有的这些动作（还不用了解格式）。

了解更多内容请前往 **[命令](./Commands)** 和 **[玩家录制](./Player-Recording)** 页面。

## 什么是动作？

动作是在 **玩家录制** 里特殊的帧，对运行自定义动作有反馈。

动作储存在以帧为单位的复合标签，并列表储存这些标签（所以你可以在每帧里由多个动作运行）。动作保存着特定的数据类型。

## 动作

本部描述了每个在 Blockbuster 里可用的动作。有些动作在以前可用但现在可能移除或者没写出来。最近的一些动作在此列表。

每个动作副标题都标注了相应的 *字符串* 和 *ID* 值。

### 聊天 (`chat`, 1)

本动作对发送聊天消息产生反应。在这个动作里只有一个动作：

* `Message` (字符串) – 发给在线玩家的聊天信息。支持格式化，每个 `[` 字符都会被转换成 `§` 。更多信息请访问Minecraft百科的 [格式化代码](http://minecraft.gamepedia.com/Formatting_codes)。

使用 `/record add` 的例子:

    /record add notch 10 chat {Message:"看!一辆 [6摩拜[r!"}

### 挥动手 (`swipe`, 2)

本命令让演员挥动手。没有附加参数需要。

使用 `/record add` 的例子:

    /record add notch 10 swipe

### 掉落 (`drop`, 3)

<!--天德池里丢东西-->
这个命令可以让演员丢个东西。除了它的种类，你还需要输入复合标签来指定什么物品将会掉落：

* `Data` (复合标签) – 描述一个物体的数据。查看 [物品标签详解](http://minecraft.gamepedia.com/Player.dat_format#Item_structure) 来了解更多关于它的信息。

使用 `/record add` 的例子:

    /record add notch 10 drop {Data:{id:"minecraft:sand",Count:1}}

### 装备 (`equip`, 4)

这个动作每次可以让演员在总共6个空间里（两只手，头，身，腿和脚），装备或拿起一个物品。除了它的种类，你还需要输入以下参数。参数是这样的：

* `Slot` (字节) – 物品将会被装备在哪。编号应在0到5之间。
    * `0` – 主要手臂 (右手)
    * `1` – 脚
    * `2` – 腿
    * `3` – 身
    * `4` – 头
    * `5` – 副手臂 (左手)
* `Id` (短整数) – 物品的数字 ID，这是由 Mocap 解释的（忘记看代码了）。在我眼里，基本就是用来确定是否 *装备* 在这个动作里提供的物品或者 *卸下物品* 。使用 `-1` 来 *卸下* 物品。如要装备，用个比它大的数，或者等于`0` 。
* `Data` (复合标签) – 描述一个物体的数据。查看 [物品标签详解](http://minecraft.gamepedia.com/Player.dat_format#Item_structure) 来了解更多关于它的信息。

使用 `/record add` 的例子:

    /record add notch 10 equip {Slot:0,Id:0,Data:{id:"minecraft:diamond_sword",Count:1}}

### 射箭 (`shoot_arrow`, 5)

这个动作让演员射箭。除了它的种类，还有拉的力量要填：
* `Charge` (字节) – 拉弓的力量。`20` 最大。

这个动作只能射出标准的箭。

使用 `/record add` 的例子:

    /record add notch 10 shoot_arrow {Charge:20}

### 放置方块 (`place_block`, 7)

这个动作响应放置一个方块。这个动作也响应放置多个方块（蠢得要死的解决方案）。除了它的种类，还要写一些关于方块和位置的信息：

* `X` (整数) – x坐标
* `Y` (整数) – y坐标
* `Z` (整数) – z坐标
* `Meta` (字节) – 方块的变体 (0到15)
* `Block` (字符串) – 方块的ID，比如 `minecraft.stone` 或者 `minecraft.sand` 。

使用 `/record add` 的例子:

    /record add notch 10 place_block {X:0,Y:3,Z:0,Meta:0,Block:"minecraft:block"}

### 挂载 (`mounting`, 8)

与载具相关。本动作响应使用另一个实体来挂载或卸载一个演员。除了动作类型，你还要填写实体的 UUID，和一个是挂载还是卸载的标记：

* `Most` (长整形) – 最大UUID有效位
* `Least` (长整形) – 最小UUID有效位
* `Mounting` (长整形) – 最大UUID有效位

`Most` 和 `Least` 并不重要。如果你给的 UUID 对应实体不存在，演员将会尝试在周围寻找实体挂载上去（最大5个方块远）。

使用 `/record add` 的例子:

    /record add notch 10 mounting {Most:0,Least:0,Mounting:1b}

### 方块激活动作 (`interact_block`, 9)

本命令关联到方块。会对类似于按一个按钮，调节一个拉杆或者开门产生反应。除了动作类型，你还要填你想关联的方块位置：

* `X` (整数) – x坐标
* `Y` (整数) – y坐标
* `Z` (整数) – z坐标

这个动作不能对储存物品的方块生效，还有可能因为开个箱子导致游戏 **崩溃** 。

使用 `/record add` 的例子:

    /record add notch 10 interact_block {X:10,Y:4,Z:10}

### 破坏方块 (`break_block`, 10)

这个动作会破坏一个方块。查看 `interact_block` 动作，因为 `break_block` 动作的参数和 `interact_block` 相同。

使用 `/record add` 的例子:

    /record add notch 10 break_block {X:10,Y:4,Z:10}

### 伪装 (`morph`, 12)

本动作设定演员伪装（或取消伪装）。伪装类型由 Metamorph 提供。除了动作类型，你还要填写参数：

* Blockbuster的 **自定义模型** 通用参数：
    * `Model` (字符串) – **自定义模型** 的名称
    * `Skin` (字符串) – 皮肤文件名
* Metamorph的 参数:
    * `Morph` (复合):
        * `Name` (字符串) – 伪装的名字
        * 一些 Metamorph 的参数...

对于 Metamorph 的参数，有些不同的伪装，并有不同的数据。

使用 `/record add` 的例子:

    /record add notch 10 morph {Model:"steve",Skin:"notch_laughs_1"}

    # 同样的东西，只不过使用 Metamorph 参数
    /record add notch 10 morph {Morph:{Name:"blockbuster.steve",Skin:"blockbuster.actors:steve/notch_laughs_1"}}

### 攻击 (`attack`, 13)

本命令响应攻击其他实体。那个实体会接受 `2.0` 伤害值（未来可能可以自定义）。本动作没有附加参数。

使用 `/record add` 的例子:

    /record add notch 10 attack

### 受伤 (`damage`, 14)

本动作会伤害演员。目前是用来录制如果玩家输入了 `/kill` 命令的方法。呃... 除了动作种类，你还要输入演员受到的伤害值：

* `Damage` (浮点) – 多少伤害。`20.0` 是10颗心，这会杀死演员。

使用 `/record add` 的例子:

    /record add notch 10 damage {Damage:5}

### 伪装后实体的动作 (`morph_action`, 15)

本动作用来运行伪装实体的动作。如果演员伪装的实体没有动作，这动作就等于 tan90。本动作没有附加参数。

使用 `/record add` 的例子:

    /record add notch 10 morph_action

### 运行命令 (`command`, 16)

本动作响应演员运行一行命令。 `~` 会对应演员的位置。除了动作种类，你还要填写以下内容：

* `Command` (字符串) – 回放时要使用的命令

使用 `/record add` 的例子:

    /record add notch 10 command {Command:"/kill @e"}

### 破坏方块动画动作 （`break_animation`, 17)

这个动作对响应破坏方块的动画（就是裂痕大小）。除了动作种类，它也同时储存了破坏进度：

* `X` (整数) – x坐标
* `Y` (整数) – y坐标
* `Z` (整数) – z坐标
* `Progress` (整数) - 破坏进度（数值 `0~9` 是破坏程度，其他数值就直接消失裂痕）。

使用 `/record add` 的例子:

    /record add notch 10 break_animation {X:0,Y:4,Z:0,Progress:5}

### 使用物品动作 (`use_item`, 18)

这个动作对演员使用手上拿的物品时产生的动作有用。除了动作种类，它也储存了是哪只手在执行这个动作：

* `Hand` (字节) - 哪只手（`0` 代表的是主要用手，其他的随便什么数都是次要用手）。

**提示**: 演员应该要手上拿着要用的东西，这个动作才有用。

使用 `/record add` 的例子:

    /record add notch 10 use_item {Hand:0b}
    
### 在方块上使用物品动作 (`use_item_block`, 19)

这个动作对演员使用手上的物品对方块使用有用。除了动作种类，它也储存了是哪只手在执行这个动作，还有其他的一些物品方块属性：

* `Hand` (字节) – 哪只手（`0` 代表的是主要用手，其他的随便什么数都是次要用手）。
* `PosX` (整数) – 对着方块使用的那个方块的 X 坐标
* `PosY` (整数) – 对着方块使用的那个方块的 Y 坐标
* `PosZ` (整数) – 对着方块使用的那个方块的 Z 坐标
* `Facing` (字节) – 玩家是对着方块的哪一面执行动作：
    * `0` – 下
    * `1` – 上
    * `2` – 北
    * `3` – 南
    * `4` – 西
    * `5` – 东
* `HitX` (浮点) – 在方块中的撞击向量的 X 坐标（值应在 0-1 之间）
* `HitY` (浮点) – 在方块中的撞击向量的 Y 坐标（值应在 0-1 之间）
* `HitZ` (浮点) – 在方块中的撞击向量的 Z 坐标（值应在 0-1 之间）

**提示**: 演员应该要手上拿着要用的东西，这个动作才有用。

使用 `/record add` 的例子:

    /record add notch 10 use_item_block {Hand:0b,PosX:0,PosY:4,PosZ:10,Facing:1,HitX:0.25,HitY:1,HitZ:0.75}