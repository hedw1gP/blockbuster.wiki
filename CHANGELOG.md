# 更新日志

Blockbuster 的更新日志。

## 版本 1.6.4

這是一個快速的補丁更新，修復了我在發布1.6.3之後發現的幾個主要問題，我的锅...

与 `McLib 1.0.4`，`Metamorph 1.1.10` 和 `Aperture 1.3.5` 兼容。这并不意味着将来的 `Metamorph` 和 `Aperture` 版本将不兼容，但是较旧的版本很可能不兼容。

- 加入了绿色的配置选项
- 加入了负的前延迟和后延迟（Agirres建议）
- 现在原版粒子伪装又可以被`肢体部分`进行嵌套使用了
- 修复了切换模型后的肢体姿势和身体部位列表
- 修复了场景之间切换时场景不保存的问题
- 修复了场景在编辑时被删除的问题（无脑的复制粘贴）
- 修复了无法重置动画姿势的问题

## 版本 1.6.3

此更新引入了对MagicaVoxel（*.vox）模型，场景（存储在文件中并由GUI中管理的远程导向功能）的本地支持，许多新选项，一些不错的调整和工作流增强功能，以及与往常一样的错误和崩溃修复。

<a href="https://www.youtube.com/watch?v=4n5p83KAG4k&t"><img src="https://i.ytimg.com/vi/4n5p83KAG4k/hqdefault.jpg"></a>

与 `McLib 1.0.4`，`Metamorph 1.1.10` 和 `Aperture 1.3.5` 兼容。这并不意味着将来的 `Metamorph` 和 `Aperture` 版本将不兼容，但是较旧的版本很可能不兼容。

* 加入了对`.vox`模型的支持
* 加入了场景（导演块的远程替代品）（Agirres的提醒）
* 加入了“第一次使用Blockbuster吗？” 情态（显示有关mod的相关教程信息）
  * 简体中文用户可直接引导至[简中官方频道](https://space.bilibili.com/472615413)
* 在F3屏幕上添加了显示 `录制ID` 的功能
* 加入了`image`变形裁剪选项（左，上，右，下）
* 加入了 `record` 变形随机跳过选项（由Andruxioid建议）
* 加入了 `BB gun` 的淡入/淡出选项（由Joziah2建议）
* 在仪表盘中添加了一个按钮（打开模型文件）来打开models文件夹
* 在自定义模型变形编辑器中添加了一个按钮，该按钮允许更改模型而无需进行NBT编辑
* 在导演方块加入了`传送回来`选项以将录制完演员后传送回开始录制的位置
* 加入了`/record reverse <filename>`命令以反向播放演员（由STH建议）
* 加入 `/record flip <filename> <axis:X|Z> <coordinate> [center]`以允许创建镜像场景
* 在仪表盘中将URL从我的主要频道更改为次要频道
* 更改了模型加载系统，以允许将任何文件名用于`OBJ，MTL` 或`vox`模型文件（但材质文件的名字需要保持一致，也就是说，如果你放进去了一个tractor.obj 文件，那么MTL 文件也要命名为tractor.mtl ）：引述自Chunk7翻译的开发版[更新日志](https://www.yuque.com/docs/share/2d25f540-b5c8-4e56-95f5-d801e77d3d99)
* 更改了`Dashboard`键绑定以允许按住`Control`键打开仪表盘
* 修复了聊天前缀的错误配置名称（感谢Lucatim）
* 修复了与 `poor morph` 搜索相关的崩溃
* 修复了 `/model convert`不自动完成文件名的问题
* 修复了挖掘和其他的零零碎碎的能破坏方块的功能执行过于频繁的BUG（来自SillySheep的翻译）
  * Fixed digging, mining and other stuff actually destroy blocks in case it was too fast（提供原文参考）
* 修复了播放相机配置文件时，演员在Aperture的预览中消失（播放结束后）的问题
* 修复了身体部位与 `Idle` 复选框不完全同步（setRotationAndAngles问题）
* 修复了自定义模型和音序器之间没有任何过渡变形
* 修复了纹理中的半透明像素显得不透明（由Chunk7报告）
* 修复了 `billboard` 图像变形选项无法正确处理身体部位的问题
* 修复了与 `序列发生器` 一起使用时，自定义模型动画姿势无法正确合并的问题（SillySheep报告）

## 版本 1.6.2

此更新加入了粒子伪装，更好用户体验的 GUI 相关的几个功能，以及一些视觉上的微小调整和许多错误的修复。

<a href="https://youtu.be/aToxS732NfE"><img src="https://img.youtube.com/vi/aToxS732NfE/0.jpg"></a>

与 McLib `1.0.4`，Metamorph `1.1.10` 和 Aperture `1.3.3` 兼容。这并不意味着未来的 Metamorph 和 Aperture 版本会不兼容，但是较旧的版本很可能会不兼容。

* 加入了在模型编辑器、姿势编辑器或身体部分菜单中，通过按住 `Ctrl / Command` 键的同时，单击鼠标左键来选择肢体的功能
* 加入了更多的 `/record` 子命令
  * `/record fade <filename> <fade_out>` 来交叉淡出最后 `<fade_out>` 帧的玩家录制
  * `/record cut <filename> <before> <after>` 来剪裁出所有 `<before>` 与 `<after>` 之间的帧
  * `/record restore <filename> <iteration>` 用来还原（通过交换录制文件的方式）玩家录制到 `<iteration>` 版本的玩家录制
* 为模型方块加入了 `全局` 和 `启用` 选项
* 加入了在 Z 轴上启用飞行动作（ wings ）的功能（仅对于 挥手 而言）
* 在模型编辑器中添加了 `拿着物品` 选项，以禁用拿起物品时手臂会抬起一定角度这一动作
* 加入了可以发射原版粒子和伪装粒子的 `粒子` 伪装
* 改变了 `/model convert` 命令使其更加灵活
* 改变了 `/record prolong` 命令用于输出延长版的玩家录制
* 改变了模型方块需要在潜行状态下放置时，才会为其分配 Y 轴旋转属性的功能（并添加了一个 `转向你` 的按钮来让它转向你的面前）
* 改变了导演方块和模型方块在 F3 界面下的渲染样式，现在的样式是四边形而不是直线（由 Andruxioid 建议）
* 更改了录制 ID 不能输入空格的规则
* 修复了 Aperture 滑块的频闪问题（由 Andruxioid 报告），同时还修复了双击的问题
* 修复了在相机编辑器中重置伪装的问题（由 KazerLight 报告）
* 修复并研究了 3D 功能缺失像素的问题...（问题是在左边和右边使用了错误的尺寸值，即宽度而不是深度）
* 修复了 3D 的边缘几何结构，以正确的纹理映射（实现位标志）
* 修复了 BB 枪允许 0 次反弹的问题
* 修复了录制 ID 与伪装重叠的问题（由 Kanguste 报告）
* 修复了全局缩放不对原版实体阴影起效的问题（由 Joziah2 报告）
* 修复了进入 Aperture 时的实体旋转问题（由 Reunion Studio 报告）
* 修复了由于 MrCrayfish 模组的家具而使演员失踪和无法同步的问题（由 Dracay 和 LadyMania 报告）
* 修复了玩家录制中动作中断的问题，并修复了 URL 皮肤造成的 NPE 崩溃（由 Jubb 报告）
* 修复了序列发生器在初始化时会跳过第一个序列的小问题
* 修复了材质的文件拓展名为大写时不会显示的问题（由 Chunk7 报告）

## 版本 1.6.1

这是一次小更新，加入了动画姿势、一部分很有用的选项、一些精华的小改进和许许多多的崩溃 / bug 修复。

与 McLib `1.0.3`、Metamorph `1.1.9` 和 Aperture `1.3.2` **兼容**。这不意味着未来的 Metamorph 和 Aperture 版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/CI0WGNFLV4k"><img src="https://img.youtube.com/vi/CI0WGNFLV4k/0.jpg"></a>

* 加入了在 `序列发生器` 伪装中的随机顺序播放
* 加入了在 `录制` 伪装的循环播放
* 加入了能把玩家送上天的 BB 枪选项
* 加入了一个用来关闭模型方块渲染的选项
* 加入了为自定义模型伪装的动画姿势选项
* 加入了 `空` 默认伪装
* 加入了一个快捷键，可以用来录制在导演方块菜单中，选中的玩家录制
* 加入了暂存 5 个旧的玩家录制的选项
* 加入了默认绑定的按键，用于录制、控制回放的播放状态（分别是 右 Alt 和 右 Ctrl）
* 修改了让具有 `0` 透明度的肢体不渲染
* 改变了当打开相机编辑器预览时，破坏/攻击动作不再影响到角色的健康值（由 Slightly Insulted 的 Ray 建议）
* 改变了导演方块 GUI，避免每次打开都选择到第一个回放
* 改变了录制列表，会显示与导演方块相关的回放
* 改变了左上角的录制字幕：玩家录制文件的名称和已经录制到了第几个 tick。
* 修复了因空伪装导致抛出的空指针（由 Braigar 报告)
* 修复了前部延迟在客户端上无法正常工作的问题
* 修复了使用自定义模型时无法使用 GIF 的问题
* 修复了 GIF 有一个黑帧的问题
* 修复了 Aperture 1.3.2 及未来版本的工作问题
* 修复了 `/model export_obj` 导出了一个镜像且分离（在有交点的情况下）的模型版本
* 修复了在导演方块复制没有回放的回放，而指数越界的问题（由 Afegor 报告）
* 修复了一个关于演员使用播放按钮而崩溃的问题，之前是 Olrik&Flynn 报告的，但显然我没有完全修好（由 Serene Studios 报告）
* 修复了一些关于渲染的，肢体高光和身体部分是同样的模型的问题（由 Andruxioid 报告）

## 版本 1.6

这次厚实的大型更新也许没有 `1.5` 大，但它还是带着许多可以扩宽短片创作范围的，超棒的功能的！另外，这次更新也使 Blockbuster 比 `1.5.3` 的时候更加稳定。

这次更新添加了三种新的 Blockbuster 特殊独占伪装，有：图像，序列，录制和结构伪装。还同时添加了其他的几个主要功能：多皮肤，改进的材质选择器，自定义模型平滑投影，在回放时隐藏所有的导演方块（如果打开了在回放中隐藏），在身体部分上的物品槽支持，一些新的图像和自定义模型伪装属性，和许多的 bug 修复！

与 McLib `1.0.1`， Metamorph `1.1.8` 和 Aperture `1.3.1` **兼容**。这不意味着未来的 Metamorph 和 Aperture 版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/wpfiLTrzTLs"><img src="https://img.youtube.com/vi/wpfiLTrzTLs/0.jpg"></a> 

#### 通用

* 加入了以下配置选项：
    * 加入了 `演员 > 修复 Y 轴运动` 选项，将会使用客户端的实际 Y 坐标值，而不是来自服务器的，用来修复在跳跃时的下蹲，但会导致不平滑的垂直移动
    * 加入了 `演员 > 总是渲染演员` 选项，用来总是渲染演员实体，忽略碰撞箱大小（由 Andruxioid 建议）
* 加入了多皮肤功能到材质选择器，用来合成多个材质到一个材质上
* 加入了材质管理器面板，用来浏览 Minecraft 已加载的材质
* 加入了动态 GIF 支持（解决方案来自 [MrCrayfish 的家具 mod](https://github.com/MrCrayfish/MrCrayfishFurnitureMod) 和 [DhyanB](https://github.com/DhyanB/Open-Imaging/blob/master/src/main/java/at/dhyan/open_imaging/GifDecoder.java)）
* 加入了 **BB 枪** 物品，用来设置一个类似于枪的武器，可以用来射出投射物，并且拥有很多调节选项
* 加入了按等级划分的模型加载和排序，在 `config/blockbuster/models`（由 Jubb 建议）
* 改变了玩家录制编辑器方格矩阵中的 tick 位置
* 改变了材质选择器，用来加入浏览文件夹的功能
* 修复了因演员使用播放按钮而导致的崩溃（由 ChrissyPixy 报告）
* 修复了在列表中的重复的玩家录制
* 修复了在 blockbuster_core mod 的 `@VERSION`（应该是 Andruxioid 报告的） 
* 修复了 URL 皮肤无法和挤压的层和 /model texture 工作的问题（由 Jubb 报告）
* 修复了可点击的物品槽，通过伪装选择器
* 修复了因 tick 越界而导致的崩溃（我想应该和播放前延时有关）（由 STH 报告）
* 修复了关于图像伪装的空指针问题，当这些弱智 png 链接前往的是他们那些弱智网站，而不是真正的 PNG 文件
* 修复了 1.11.2 色度方块全部显示为绿色（由 SlySuptic 报告）
* 修复了模型方块在头上的物品变换
* 修复了当在材质管理器选择一个材质导致崩溃的问题（由 Andruxioid 报告）
* 修复了当在玩家死亡后，物品栏 GUI 未同步
* 修复了配置简介文本显示（由 GroupM 报告）
* 修复了在模型方块中，阴影没有同步的问题
* 移除了在主菜单中的模型编辑器按钮

#### Aperture 整合

* 修复了玩家录制列表，不让它完全覆盖玩家录制编辑器
* 修复了崩溃的相机编辑器初始化（由 ycwei982 和 zoombie 报告）
* 修复了在 Aperture 整合中，会导致踢出玩家的数据包（由 FairFox 发现）
* 修复了读取并播放相机模式无法在部分服务器上工作（由 Olrik&Flynn 报告）
* 修复了当录制编辑器的元素显示在相机编辑器里，导致的一些奇怪的不同步（由 Andruxioid 和 Agirres 报告）
* 修复了当使用 /record prolong 命令设置播放前/后的延时，无法在相机编辑器里面正常工作

#### 自定义模型

* 加入了 `平滑` 阴影选项到自定义模型和模型编辑器中，会让三角物的投影变得非常平滑
* 修复了默认的模型在启动时没有被完全加载
* 修复了小空间的导出怪物模型，加入了搜索框（由 Joziah2 建议）
* 修复了当从自动 OBJ 生成 JSON 模型时的 `body` 肢体
* 修复了往 `model.json` 写入材料
* 修复了挤压的图层，来支持镜像

#### 导演方块

* 加入了按下 F3 即可显示导演方块的渲染（和模型方块一样）（由 ChatpKSK 建议）
* 改变了当播放一个导演方块（并开启了在播放时隐藏），让所有的导演方块都隐藏（由 GroupM 建议）
* 改变了隐藏方块时，当走过方块将不会撞上它（由 Jubb 建议）
* 改变了重命名前缀的方式（替换所有东西，直到最后一个 `_` 和数字）
* 改变了 `录制` 按钮，使其拥有着和另外的按钮同样的宽度
* 修复了假玩家在服务器端上的问题，在 `Director#collectActors()`（由 FairFox 和 Cactuz 建议）
* 修复了方块实体导演尝试查找隐藏方块导致的非法实体（由 Andruxioid 和 terbin 报告）
* 修复了导演方块的循环模式克隆多个演员（由 HerrBergmann 和 Lycoon 报告）
* 修复/避免了在录制 ID 中输入不可见的字符

#### 伪装

* 加入了新的伪装类型：
	* 加入了 `序列` 伪装，可以选择多个伪装，在它们之间调整，基于给定的每个序列之间的延迟（以及随机），用来创建带有动画的伪装
	* 加入了 `录制` 伪装，用来在一个玩家录制中录制里面的伪装的玩家录制，然后在这一个 `录制` 伪装中循环播放那个玩家录制。这样就可以创建出诸如活动的乘客，使用肢体部分系统等等。（不严谨地参照了 HerrBergmann 的想法）
	* 加入了 `结构` 伪装，用来使用通过结构方块保存的 `nbt` 结构（由 El\_Redstoniano 建议）
* 加入了在肢体系统中的物品槽支持
* 加入了一些选项到 `图像` 伪装：
	* `光` 选项，用来关闭在图像上的光线布置（由 Morris 建议）
	* `看向玩家` 选项用来让图像伪装一直正面对着玩家
* 加入了一些选项到自定义模型伪装：
	* `缩放` 选项用来缩放模型（就像在模型编辑器中的全局缩放）
    * `GUI 缩放` 用来在 GUI 部分中缩放模型
* 改变了肢体部分的默认 X 轴旋转值，为 `180.0`
* 改变了伪装选择器，点击空白区域，可取消选择当前的伪装
* 修复了因 `getPose()` 而导致的空指针崩溃（由 STH 报告）
* 修复了与自定义相关的空指针崩溃（由 Andruxioid 报告）
* 修复了肢体部分在服务器上崩溃（由 Skorpion_G 报告）
* 修复了在缩放图像伪装时的投影（换句话说，启用了正常的重缩放）
* 修复了肢体部分系统在伪装编辑 GUI 中不显示

## 版本 1.5.3

这个小更新比起前两次小更新要大得多。这次更新添加了身体部分系统，图片伪装，新的 Aperture 整合，URL 材质，几个小改进和大量的 bug/崩溃修复。

与 McLib `1.0`， Metamorph `1.1.7` 和 Aperture `1.2` **兼容**。这不意味着未来的 Metamorph 和 Aperture 版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/sWlh0LUvvMc"><img src="https://img.youtube.com/vi/sWlh0LUvvMc/0.jpg"></a> 

* 加入了 `mclib` 库作为新的依赖
* 在 Blockbuster 自定义模型系统中，加入了身体部分，它将允许在模型上添加次级的模型
* 加入了自定义模型和图片伪装编辑器
* 加入了 **图片伪装**，只用来显示图片
* 加入了在模型编辑器的 `Wheel` 和 `Wing` 动画选择框
* 加入了 **聊天动作前缀** 配置选项
* 加入了 `/model export_obj <model> [pose]` 次级命令，用来导出 Blockbuster 中的自定义模型到 OBJ
* 加入了 `/model convert <fred|steve> <skin>` ，可以将 `64x64` 转换成 `64x32`，反之亦然。
* 加入了 `/spectate <target>` 命令
* 加入了 `map_Kd_path` 指令到 MTL 解析器，允许为材料指定默认的材质（由 AzureZhen 建议）
* 加入了 `mounted` 参数到 `/record clean`
* 在装备槽中加入了鞘翅层的支持
* 加入了在导演方块中，用来重命名录制 ID 前缀的按钮
* 加入了在模型编辑器中的两个按钮，一个用来复制一个姿势的属性到另一个姿势，还有一个用来复制肢体
* 加入了将自定义模型混合成默认方块肢体的功能，可以使用半透光的皮肤
* 加入了资源位置的 URL 支持
* 加入了一个可以用来回放目前在仪表盘界面中编辑的导演方块的按键（由 Olrik&Flynn 建议）
* 添加了在相机编辑器中的录制编辑器
* 修复了因把肢体自己作为寄主而导致的崩溃，并且删除了该功能（由 El_Redstoniano 报告）
* 修复了因没有模型的时候显示了难看的模型伪装而导致的崩溃（由 KazerLight 报告）
* 修复了因模型管理器在集成的服务器上释放内存而导致的崩溃（在错误线程的 GL 上下文）
* 修复了因空的装备槽导致的崩溃（由 Qsycho 报告）
* 修复了因物品回放和演员而导致的崩溃（由 Olrik&Flynn 报告）
* 修复了拉弓动作没有识别子级肢体的问题（由 MineLol 和 ZeNoob 报告）
* 修复了当在相机编辑器中拖动时间轴时没有正确显示伪装的问题（由 GroupM 报告）
* 修复了一个关于 3D 挤压的肢体和通常模型的问题（由 ItzCactus 报告）
* 移除了自定义模型伪装构建器
* 移除了在模型编辑器主菜单的导出生物模型的按钮（由 NlL5 报告）
* 更新了 **中文** 翻译字符串（感谢 ycwei982)
* 更新了 **俄语** 翻译字符串（感谢 Andruxioid）

## 版本 1.5.2

本次补丁更新加入了更多颜色的键控抠像方块，并且修复了很多东西（包括我在 `1.5.1` 中毁掉的姿势编辑器）。

* 给绿幕方块加入了更多的颜色
* 加入了一个在导演方块界面中的用来更新玩家数据的按钮（假玩家选项所用）
* 在玩家录制编辑器界面中加入了显示标题，而不是显示动作 ID
* 加入了 `active_hands`，`fall_distance`，`sprinting` 和 `sneaking` 参数到 `/record clean`
* 加入了 `/model texture <location> [linear] [mipmap]` 命令
* 修复了在 `1.5.1` 中被我毁掉的姿势编辑器（对不起是我的错）
* 修复了一些自定义头方块的流注转换动作，拿物品和模型方块渲染
* 修复了没有材质的 OBJ 部分没有使用模型所选择的材质的问题
* 修复了在拖动动作时，单击空单元格所导致的崩溃问题（由 Chunk7 报告）
* 修复了一些在导演方块界面中复制一个回放的同步问题（启用，假玩家和健康值单元格）
* 修复了作为假玩家在固定在床上时在床里面挥手的问题
* 修复了在玩家录制编辑器中重设的动作列表
* 修复了我在客户端的代码的命令崩溃，指定的是 `I18n`（由 LatvianModder 报告）
* 优化了 3D 层，来避免在没有元素的时候创建空的显示列表
* 重命名了 **绿幕方块** 到 **色度方块**
* 重写动作系统以使用注册表

## 版本 1.5.1

本次补丁更新修复了一些在 `1.5` 特有的 Bug，也修复了一些其他的旧的 Bug。同时，这次补丁带给了 `1.10.2` 和 `1.11.2` 一些小惊喜，现在可以在这些游戏版本上使用之前 `1.12.2` 独有的 `1.5` 物品模型功能。

与 Metamorph `1.1.6` 和 Aperture `1.1` **兼容**。这不意味着未来的 Metamorph 和 Aperture 版本不会兼容，但旧版的可能不兼容了。

* 给 `1.11.2` 和 `1.10.2` 的构建加入了 `1.12.2` 的物品模型渲染
* 加入了当模型被移除时的 GL 资源清理手续
* 修复了 `ClientHandlerActorPause` 的 NPE（由 KazerLight 报告）
* 修复了 `ResourceLocation`，变为 `TextureLocation` 在 1.11.2+ 分支（由 AzureZhen 报告）
* 修复了混合着 MTL 和方块肢体的问题
* 修复了当切换到不同的文件时最后一个编辑的动作没有保存的问题
* 修复了 `blockbuster.gui.record_editor.actions.equip.leggings`
* 修复了一个骑着演员的问题
* 修复了光影配置没有保存的问题
* 修复了当添加肢体时拥有者相同名称的 Bug（由 \_TroloTroll\_ 报告）
* 让姿势编辑器拷贝一个伪装到选定的伪装槽（而不是通过编辑目前的）
* 让 `invert`（倒转）选项在 `looking` 启用的时候偏航使用 Z 轴而不是 Y 轴
* 让回放按钮和确认破坏导演方块的界面不暂停游戏
* 让无法在世界中访问的导演方块和模型方块变成 `null`
* 让模型在 `holding` 按钮被按下的时候重新构造

## 版本 1.5（图形用户界面和自定义模型）

Blockbuster `1.5` 是一个改进了几乎整个 mod 的大型更新。`1.5` 的主要内容是：对 OBJ 的改进支持，更新后的图形用户界面，改进的伤害控制和绿幕功能。

与 Metamorph `1.1.6` 和 Aperture `1.1` **兼容**。这不意味着未来的 Metamorph 和 Aperture 版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/g5zrqiI_Udk"><img src="https://img.youtube.com/vi/g5zrqiI_Udk/0.jpg"></a> 

#### 通用

* 添加了绿色方块，用来建立绿幕
* 添加了绿色天空的选项，让天空完全变绿（和绿色方块在一起用最好）
* 添加了自定义伪装保留，如果没有找到模型，它仍会创建一个没有模型的伪装
* 加入了俄语本地化（感谢 Andruxioid）
* 修复了另一个专用服务器崩溃（由 AzureZhen 报告）
* 修复了专用服务器不会保留伪装信息的问题（不加载自定义模型）
* 移除了从生成蛋刷出的演员的回放和激活装置链接演员（过时的功能）
* 移除了 Globgabgalab
* 更新了中文本地化（感谢 ycwei982）

#### GUI（图形用户界面）

* 加入了可以用来编辑玩家录制动作的玩家录制编辑 GUI
* 添加了在伪装选择器中的姿势编辑器
* 重制了大部分的 GUI 到一种基于仪表盘设计的 GUI
* 重制了模型方块 GUI
* 重制了导演方块 GUI
* 重制了模型编辑器 GUI
    * 添加了一个可以基于一个生物创建模型的按钮

#### 导演方块

* 加入了更好的拷贝技术（由 Olrik&Flynn 建议）
* 添加了导演方块配置选项：开始和停止命令，重复，关闭红石信号的改变，在播放时隐藏方块和展示名字
* 加入了新的回放特性：开始时的生命值，启用的回放和使用假的玩家而不是演员。

#### 自定义模型

* 将后端自定义模型的代码从 Metamorph 移回了 Blockbuster
* 在 OBJ 代码中加入了四方体的支持
* 加入了来自 C4D 导出的 OBJ 模型支持（由 Andruxioid 建议）
* 加入了 OBJ 材料文件的支持（必须自己手动打开 `providesMtl` 模型属性）
    * 加入了对于非标准的 `map_Kd_linear` 方式，表明这个材质应该使用线性插值
    * 添加了对于材料材质的 mipmap 支持
    * 添加了特殊的 NBT 标签用来指定对于给定的材料的自定义材质
* 加入了可以用来关闭默认 Minecraft 的阴影的 `shading` 肢体属性
* 加入了可以用来关闭 lightmap 阴影（在黑暗中发光）的 `lighting` 肢体属性
* 加入了可以用来分配一个可以被装备模型创建的装备槽的 `slot` 肢体属性
* 加入了可以让肢体看起来立体，像 MPM/CNPC mod 的样子的 `is3D` 肢体属性（由 snifferrish 建议）
* 加入了可以在图形用户界面中设定模型的缩放的 `scaleGui` 模型属性
* 加入了 `skins`模型属性，允许模型指定一个额外的模型，从中可以顺着它自己的皮肤引用他的皮肤（由 Andruxioid 建议）
* 加入了模型黑名单功能，就是用模型的文件夹名称加一个 `__` 实现的
* 加入了在默认模型中更多的姿势
* 改进了自动载入 OBJ 功能，可以自动创建出在 OBJ 文件中找到的相同名称的物体的肢体
* 改进了默认模型 `steve`，`alex` 和 `fred` ，加入了锚点肢体，让调整姿势更简单
* 改进了模型重载代码，当模型文件改变后只会重载模型

#### 命令

* 加入了可以把手上拿的东西放在头部槽的 `/on_head` 命令 
* 加入了一些 `/record` 次级命令用来扩展玩家录制编辑：
    * `/record origin` – 允许基于玩家的位置或者给定的坐标改变总体位置（感谢 Olrik&Flynn）
    * `/record dupe` – 允许复制一个玩家录制（感谢 Agirres）
    * `/record prolong` – 允许让真正的玩家录制提前或推迟播放
    * `/record tp` – 允许玩家传送到指定的玩家录制中的一帧（感谢 Olrik&Flynn）
    * `/record clean` – 允许在给定的范围中清理/设定帧的特性（感谢 Olrik&Flynn）
* 加入了 `[path]` 参数到 `/model clear` 命令，可以指定只清理一个模型的皮肤
* 加入了 `[force]` 参数到 `/model reload` 命令，可以强制重新加载模型，还有，`/model reload` 现在也会在客户端上重载模型了
* 修复和稍微改进了 `/model export` 命令

#### 伤害控制
* 恢复在损坏控制会话期间删除的磁贴实体
* 删除在损坏控制会话期间创建的实体

#### 模型方块

* 加入了一个可以在物品栏/作为拿着的物品的渲染出模型方块的功能（仅适用于 1.12.2）
* 加入了模型方块的全局渲染
* 加入了旋转顺序，通用滑块缩放，可选实体样的阴影（由 _TroloTroll_ 建议）和物体叠放设定到模型方块
* 修复了模型方块会连接到附近的栅栏（由 _TroloTroll_ 报告）
* 移除了破坏的粒子

#### 录制

* 修复了使用物品的动作不会根据演员手上拿着的东西来操作的问题
* 修复了当物品在使用某些动作时从演员的手上消失的问题
* 从物品 ID 切换到了 `ItemStack` 来同等追踪物品

在 [CurseForge](https://minecraft.curseforge.com/projects/blockbuster) 上下载。别忘了安装 [Metamorph](https://minecraft.curseforge.com/projects/metamorph)。

## 版本 1.4.10 (模型方块)

​
这次更新添加了两个新的功能，然后也清理了一下代码（是为了下次更新，别急，这还是个开头）。

与 Metamorph `1.1.5` 和 Aperture `1.1` **兼容**。这不意味着未来的 Metamorph 和 Aperture 版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/r3BpwMBDxwk"><img src="https://img.youtube.com/vi/r3BpwMBDxwk/0.jpg"></a> 

​
* 加入了可以附加变化（基本上是冻结演员的替换），以方块形式放置伪装的**模型方块**。
* 加入了无需 JSON 模型的 OBJ 模型加载支持（更多信息请看百科）
* 加入了 `item_use_block` 动作，允许你录制放烟花，使用骨粉，打火石等等的动作
* 加入了 `/model reload` 命令，允许在服务器一侧重载模型
* 加入了 `/director loops` 命令， 允许重复播放导演方块
* 添加了在游戏内菜单（暂停）的模型编辑器入口
* Blockbuster GUI 不再会暂停游戏
* 命令 `/model clear` 现在会从缓存材质中移除属于 Blockbuster 的所有材质，而不仅仅是缺失的（黑紫方块材质）
* 移除了冻结演员勾选框功能
* 移除了用于兼容 1.3 的黑科技
* 移除了属于模型和 `/model request` 命令的代码
* 升级 1.12 build 到 1.12.2

在 [CurseForge](https://minecraft.curseforge.com/projects/blockbuster) 上下载。别忘了安装 [Metamorph](https://minecraft.curseforge.com/projects/metamorph)。

## 版本 1.4.9 (相机更新)

本次更新主要是针对我的新 [Aperture](https://minecraft.curseforge.com/projects/aperture) mod (用图形界面来设置相机的Mod)。这就意味着所有Blockbuster相机代码都被删掉了。

除了相机功能更新，还有一些小小的修补，主要用来修补一些烦人的bug。哦，还有自定义模型已经支持OBJ了。

与 Metamorph `1.1.4` 和 Aperture `1.0.1` **兼容**。这不意味着未来的Metamorph和Aperture版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/R-g6fIUBtR4"><img src="https://img.youtube.com/vi/R-g6fIUBtR4/0.jpg"></a>

#### 通用

* 支持Aperture Mod
    * 如果你拿着链接到了导演方块的播放按钮，你将可以通过拖拽时间轴或播放相机配置，来预览玩家录制
    * 添加了按下播放按钮时启动相机
    * 添加了Blockbuster相机编辑的选项
* 停止更新Minecraft `1.9.4`, 加入了Minecraft `1.12`。
* 调整播放按钮的瞬移功能，不仅可以让你瞬移到导演方块旁，还能让你回去。 (感谢badr)
* 更加智能的瞬移功能 (寻找一个没有东西的坐标，然后让玩家看方块)

#### 演员

* 加入了 `.obj` 模型的支持
* 加入了第三方mod提供能坐的椅子上的兼容
* 加入了演员 `冻结` 选项 #34
* 移除了处于隐藏状态的实体投影
* 移除了当在播放回放时退出游戏，结果被困住的演员
* 当演员被生成，身体会和头部对齐

#### 命令

* 当你在导演方块设置GUI按下 `录制` 按钮，`/action record` 会学习历史命令。(感谢 Tom Soel)
* 删除了 `spawn` 在 `/director` 命令的次级命令
* 删除了 `/camera` 命令
* 删除了 `/load_chunks` 命令

#### GUI

* 加入了在导演方块里确定模型的界面(感谢 Sanchan, badr 和其他人)
* 在伪装选项里加入了标签(感谢 Minebox)
* 加入了OBJ模组显示
* 加入了一些GUI元素用来设置 `origin` 和 `providesObj`

#### 录制

* 加入了方块放置 `place_block` 动作时的声音 (感谢 MadDreamer)
* 修复了攻击动作 (需要将难度调到简单，用来击打玩家)
* 挥手的时候发出刷刷声 （可以调节，默认关闭）

在 [CurseForge](https://minecraft.curseforge.com/projects/blockbuster) 上下载。别忘了安装 [Metamorph](https://minecraft.curseforge.com/projects/metamorph)。

## 版本 1.4.8 (模型编辑器集成)

是小更新。本更新主要是把 [McME](https://mchorse.github.io/mcme/) 加入集成到本mod。为什么要改进模型编辑器？因为这会调动创造自定义模型的积极性。在游戏内编辑模型时，你将可以及时感受到自定义模型看起来咋样。同时关于McME，也许会有一些bug，类似于在游戏中看到的，与自定义模型编辑器看到的角度不一样，在编辑器中角色在手上拿东西时，看起来咋样，等等。

**重要**: 玩家录制储存的方式有变。在`1.4.8`录制的文件， **无法** 在1.4.7 和以下的版本中使用。然而你仍可以在`1.4.8`中用`1.4.7`的动作。

<a href="https://youtu.be/CoJ_6Byh6LA?list=PL6UPd2Tj65nEwg2bfY-NduLihPy6fgnvK"><img src="https://img.youtube.com/vi/CoJ_6Byh6LA/0.jpg"></a>

#### 相机

* 加入一个能调整默认路径节点插值的设置项。
* 加入了平滑三次曲线插值相机，类似于原版中的电影视角，但可以被Minema所用。查看`选项 > 控制 > Blockbuster Misc.`
* 加入了平滑相机开启状态时，用于翻滚和FOV的加速线性插值。
* 加入了用于路径关键点的 `hermite` （艾米插值）插值类型。 (`/camera edit 0 hermite`)

#### 命令

* 加入了次级命令：
    * `/model clear` – 清除黑紫相间材质的映射缓存
    * `/model replace_texture` – 用材质映射替换另一个已加载的材质
    * `/load_chunks` – 强制加载在渲染区域内范围的区块 (只适用于在世界中已生成的区块)
* 更新了 `/record` 次级命令，用来适用一帧多动作功能：
    * 加入了 `/record add` 和 `/record remove`
    * 移除了 `/record set`
* 更新了 `/camera duration` s次级命令来考虑到相机的附属数值 (比如 `/camera step` 和 `/camera rotate`)

#### 导演方块

* 在播放或停止时，导演方块旁会显示状态
* 修复了在演员使用播放按钮时导致崩溃的问题 (感谢 Badr)

#### 通用

* 加入了用于自定义模型和皮肤刷新的设置项
* 加入了总是渲染演员名字的设置项
* 加入了在玩家进入世界后，Blockbuster会提醒玩家，ta正使用着不推荐版本的Metamorph
* 加入了可控的伤害控制 (by default disabled, see mod options)
* Compatible with Metamorph `1.1.3`
* Fixed grammar and phrasing in config comments (thanks to reck829)

#### GUI

* Added a button in main menu and a keybind to access the model editor
* Added a **model editor** GUI with following features:
    * Saving and loading models
    * Add, edit and remove limbs
    * Add, edit and remove poses
    * Edit general model properties (name, texture size, etc.)
    * Rotate and scale model in GUI
    * Limb swinging and swiping, hit box rendering, and item holding buttons
    * Texture picker
* Added current camera playback tick in F3 screen
* Added sliders in actor configuration GUI to rotate an actor (reck829's suggestion)
* When you duplicate a replay in director block GUI, recording ID field will get incremented (`record -> record_1`, `horse_5 -> horse_6`, etc.) (thanks to sanchan)

#### Recording

* Added recording of breaking block animation (`break_animation`)
* Added recording of item usage (`use_item`)
* Added `Drop` (boolean) property for `place_block` action which is responsible for dropping an according block
* Fixed `mounting` action mounting again and over again
* Switched to recording multiple actions per a frame

## Version 1.4.7 (Metamorph integration)

Another patch update. This patch update is what I waited for a long time! This update integrates Blockbuster with Metamorph. This makes Blockbuster able to perform Metamorph's abilities, attacks and abilities as well as to use Metamorph's morphs for actor morphing. From now and on, Blockbuster isn't a standalone mod. It requires [Metamorph](https://github.com/mchorse/metamorph).

**Important**: due to integration, the format of custom models and skins was changed, so before trying out this update, make sure to back up your world as it may make all your actors morphless (invisible actors with shadows).

Special thanks to **[The Minebox](https://www.youtube.com/user/TheMinebox)**, **Badr**, **[Tom Soel](https://twitter.com/TomSoel)** and **[Vasily12345](https://www.youtube.com/user/MinecraftLifeSeries)** for beta-testing and suggesting features for this update!

<a href="https://youtu.be/EY8pvphu724"><img src="https://img.youtube.com/vi/EY8pvphu724/0.jpg"></a>

#### General

* Added config options:
    * Recording countdown (suggested by The Minebox)
    * Disable teleport to director block with playback (suggested by badr)
    * Enable command action recording
    * Camera step and rotation factors for keys
directions
* Adapted `MORPH` action to Metamorph's integration
* Adapted actor and director GUIs to Metamorph's integration
* Removed `/morph` command and morphing capability from Blockbuster
* Replaced `Custom Model` and `Skin` fields with morph picker
* Works with [Metamorph](https://minecraft.curseforge.com/projects/metamorph) `1.1.1`

#### Actors

* Added default `fred` custom model (4px wide arms with overlays)
* Flipped texture of **actor configuration** item (thanks to Tom Soel)
* Increased item pick-up delay (from `10` to `40`)
* Implemented item pick-up animation (item magnet-like animation)
* Made actors rideable (sneak + right click is to start record)

#### Camera

* Added `cubic` path fixture interpolation
* Added keys for more precise player position and angle adjustments (under *Blockbuster Camera Control* category)

#### Commands

* Added `/camera path` subcommands:
    * `/camera path add` – add a point in a path fixture
    * `/camera path edit` – edit a point in a path fixture
    * `/camera path remove` – remove a point from path fixture
    * `/camera path move` – move a point to another index in a path fixture
    * `/camera path goto` – go to a point in a path fixture (like `/camera goto`, but specific for path fixtures)
* Added `/camera step` which moves player absolutely or relatively
* Added `/camera rotate` which rotates player absolutely or relatively
* Added `/director spawn` subcommand (spawns actors in director block at given tick in pause mode)
* Added `/record` command with four sub-commands:
    * `/record get` – output the data tag of the action in given player recording and tick
    * `/record set` – set an action in given player recording at given tick
    * `/record info` – output the information about given player recording
    * `/record search` – find actions of specified type in given player recording

#### Director block

* Added a replay thumbnail in **director block** GUI (thanks to badr)
* Added director block break confirmation (thanks to Tom Soel)
* Added duplicate button in **director block** GUI (thanks to badr)
* Added error messages and red labels when `Recording ID` field is empty (thanks to The Minebox)
* Fixed toggle replay bug in **director block** GUI (thanks to badr)
* When *registering device* item is attached to director block, using the item will bring up **director block** GUI

#### Recording

* Added `COMMAND` action (which executes command based on actor)
* Added `MORPH_ACTION` action (which basically executes morph's action)
* Corrected `ATTACK` action's direction vector
* Fixed NPE crash at the end of playback with mounts (thanks to Tom Soel)

There were also few bugs during testing which lead to game crash, but they're not listed here, since they were fixed during the release (thus it will be inappropriate add them since they weren't present in previous update).

## Version 1.4.6

Another patch update. This patch is quite useful and contains one bug fix and two very useful config options. This patch fixes annoying scrolling in **director block** GUI and adds two config options for controlling render and tracking range of the actors, allowing players to render actors from much further distance (up to 1024 blocks away).

* Added `actor_rendering_range` config option (client related)
* Added `actor_tracking_range` config option (server related)
* Added a label on top of text field in **director block** GUI
* Added `DAMAGE` action which does self-damage to the entity actor
* Added the ability to *commit suicide* during recording (simply use `/kill` command during recording)
* Fixed reset scrolling bug in **director block** GUI

## Version 1.4.5

Another patch update. This patch adds an attack action, fixes hand held items position slightly, and adds two options.

* Added `ATTACK` action (now you can hit entities, yay! Unfortunately, it's always `2.0` damage)
* Added two mod options:
    * Apply fall damage (by default is `true`)
    * Record attack action on hand swipe (by default is `false`)
* Fixed hand held items positions (they were a little bit off)
* Fixed X-axis aligned first person display of arms

## Version 1.4.4

Another patch update. This patch fixes bugs which were found by users. Those are mostly actor bugs.

* Apply fall damage on actors (reported by AlpesH312)
* Make actors trigger pressure plates (reported by Tilairgan, long time ago)
* Fix (for 1.11 version) holding hand status (reported by Juan Lopez on YT)

## Version 1.4.3

Another patch update. This patch is aimed at fixing few things and maybe some enhancements.

* Change the recording command message to `To record $name, click here.` (for understanding which actor to record)
* Fix `steve` and `alex` armor desynchronization
* When invoked `/action record` with director block coordinates and if director block is playing, then stop director block playback

## Version 1.4.2

This is a small patch that adds few user requested features. Somebody might be excited for this.

* Added legacy compatibility for pre-`1.3` director blocks (requested by NlL5)
* Added support for arm postures and item animations (suggested by RedComet2000)
    * Comes in effect after making a new player recordings (since some new data needs to be recorded)
* Added `Hands` field in player recording frame data structure

## Version 1.4.1

This is a small patch that fixes several things, and adds one configuration option.

* Added `Switch to Spectator` configuration option in `Camera` category
* Added creation of `alex` and `steve` skins folders (thanks to badr and to people who didn't knew where to put their skins)
* Fixed `Error executing task` while saving of player recordings

## Version 1.4 (Slow-Mo update)

This is a big update that improves the quality of recording. Now you can use [Minema mod](https://github.com/daipenger/minema/releases) to record high quality videos of your machinimas (with shaders... **HYPE mode activated**).

The player recording code was almost rewritten from scratch and camera code was altered enough to support frame-based playback and synchronization with actor playback. In simple words, now you can capture smooth high-quality machinimas with Minema!

**Showcase video** for 1.4:  
<a href="https://youtu.be/EiNlOLCzc_s?list=PL6UPd2Tj65nEwg2bfY-NduLihPy6fgnvK"><img src="https://img.youtube.com/vi/EiNlOLCzc_s/0.jpg"></a>

* Added actor spawn egg to Blockbuster tab
* Added button "Record" which simplifies recording of ghost actors
* Added camera tracking (server will remember which camera profile you had)
* Added command `/model` with two sub-commands:
    * `/model export` – previously known as `/export-model`
    * `/model request` – request models and skins from server
* Added configuration (see Mod Options in main/in-game menu)
    * General
        * Send models and skins when player logs in?
        * Clean downloads folder when exiting from server
    * Recording
        * Recording frame delay
        * Automatic record unload time
        * Turn on automatic record unloading?
        * Record tick synchronization rate
    * Camera
        * Default fixture duration
        * Duration increase/decrease step
        * Interpolate target fixtures?
        * Target interpolation value
* Added more detailed tooltips to items and blocks
* Added support for camera's *Field-Of-View* (`fov`) and *roll* (rotation across Z-axis) parameters
* Added sub-commands for `/camera`:
    * `/camera default` – reset camera's roll and FOV
    * `/camera fov` – set FOV of the camera
    * `/camera roll` – set roll of the camera
* Added sub-commands for `/action`:
    * `/action clear` – clears cached records on the client
    * `/action request` – requests server to send a record to current client
* Added support for `ResourceLocation` skins (you can reference Minecraft or other mod resources using `domain:path` format)
* Changed default scale of the actors to correspond to real players (@NlL5)
* Converted camera profile format to JSON
* Converted player recording format to NBT
* Fixed actor detaching (@NlL5)
* Improved player recording (smooth as silk)
* Improved camera playback (synchronized with actors ticks)
* Improved formatting of commands
* Switched camera duration to tick units (`20` ticks per second)
* Removed shadows for invisible actors (@NlL5)
* Removed camera duration formatting (`s`, `m` and `h` suffixes are gone)
* Renamed the "Undocumented Feature" to "Camera Marker."

**Important**: camera and recording files from previous versions not supported by this update (I'm sorry, I'm really really bad at supporting formats). Next version will be less likely to break the format. Sorry...

## Version 1.3

This is a big update that brings custom models and morphing into the game. This update adds support for custom models and player morphing. Your machinimas will be much interesting, because now you can record not only players, but also `mobs`, `blocks`, or even your own custom creatures. All thanks to custom models!

**Showcase video** for 1.3:  
<a href="https://youtu.be/WXrBEQZrQ7Q?list=PL6UPd2Tj65nGxteZIdEE_fIga7_HoZJ9w"><img src="https://img.youtube.com/vi/WXrBEQZrQ7Q/0.jpg"></a>

* Added support for JSON custom models for actors
* Added support for player morphing based on JSON custom models
* Added multiplayer support (models and skins can be saved in world saves, and loaded by clients)
* Added client-side `morph` command that allows player to morph into custom models in multiplayer
* Added client-side `export-model` command that allows users to export in-game models into JSON format (basic non-optimal export, better than nothing, though)
* Added three optional arguments to `/action record`
* Added support for placing multiblock blocks (like bed or door)
* Fixed crash on dedicated server (previously known to be fixed)
* Improved a little bit `look` and `follow` camera fixtures
* Merged functionality of director map block with director block
* Renamed top-level package from `noname` to `mchorse`
* Removed director map block
* Updated actor GUI for using custom models
* Updated director block GUI for manipulating replays

See McME [repository](https://github.com/mchorse/mcme)
and [web page](https://mchorse.github.io/mcme/) for more information about the model
editor.

**Important**: This update breaks save data compatability with previous versions. So if you're going to use this update with previously created worlds, all director blocks are going to be cleared (unintentionally), and actors will lose their `Filename` fields.

## Version 1.2.1

This is a small patch that enhances existing elements of the mod. Nothing new, just enhancements and fixes.

**Showcase video** for 1.2.1:  
<a href="https://youtu.be/mDCYX1oRKYk?list=PL6UPd2Tj65nHvEH-_F_brz6LQDdlsCIXJ"><img src="https://img.youtube.com/vi/mDCYX1oRKYk/0.jpg"></a>

* Added `/entitydata` skin client synchronization
* Added `/action stop` sub-command
* Added time formatting for argument `<duration>` (seconds `s`, minutes `m`, and hours `h` were added)
* Added feedback messages to `/director` command
* Added lots of camera shortcuts for better camera control
* Added colors for profile rendering
* Changed registering item behavior – now it ties to director block instead of actor which allows register actors without running here and there many times
* Changed playback button behavior – now it toggles playback instead of play only
* Changed playback button behavior on sneak and use – now you teleport to director block
* Changed path fixture behavior when you `/camera edit` it, instead of adding/removing, you pass it index of point, and edit the point's position
* Fixed director block GUIs – now scroll bar is draggable, and buttons are clickable
* Improved skin picker in actor GUI – now it supports tab completition and much easier to use when you have tons of skins

## Version 1.2

Third version of Blockbuster mod. This release focuses on improving cameras.
Old entity-like camera was removed, and more flexible and complex cameras were
added. Now, instead of riding cameras every time when you doing screen recording,
you can just press play button and sit down, because you setup once, play camera
how many times you want.

**Showcase video** for 1.2:  
<a href="https://youtu.be/gq7sg-njyUk?list=PL6UPd2Tj65nHjnaQqL3gscufRcVDBezPm"><img src="https://img.youtube.com/vi/gq7sg-njyUk/0.jpg"></a>

* Added camera profile. Camera profile is a list of camera fixtures that can be
  imported/exported and played
* Added camera fixtures. Camera fixture is the definition of how camera should
  behave. Following fixtures were added:
    * Idle fixture – static camera shot
    * Path fixture – linear-interpolated camera path way
    * Follow fixture – camera follows given entity from specified angle
      (specified angle is determined when the fixture is being added)
    * Look fixture – camera looks at given entity from specified point of view
      (specified point of view is determined when the fixture is being added)
    * Circular fixture – camera circles around given point for specified amount
      of circles in degrees
* Added `camera` command which allows players to manage profiles and fixtures
* Added camera profile rendering
* Added camera key bindings for:
    * Removing last fixture
    * Adding idle, look or follow fixture to current camera profile
    * Toggle camera profile rendering
    * Start or stop camera profile
* Added lava and water support to place block action
* Added playback button GUI and lores
* Fixed actor's rotation when he is spawned with `/action play` command
* Merged `play-director` and `stop-director` into `director` command
* Merged `record` and `play` into `action` command
* Removed camera item, camera entity, camera jump key bindings, and camera
  entities support in director block

## Version 1.1

Second version of Blockbuster mod. This release removes the "Name Tag" mechanism
(redundant running here and there with intention to register/give recording name
to the actor/director map block) and substituted this with *nice looking* GUIs.

Basically, this release mostly focuses on enhancing GUI and the look of the mod.

**Showcase video** for 1.1:  
<a href="https://youtu.be/mjvWD9rIO0U"><img src="https://img.youtube.com/vi/mjvWD9rIO0U/0.jpg"></a>

* Update to Minecraft 1.9.4 and Forge 12.17.0.1976 (thanks to [Lightwave](http://www.minecraftforge.net/forum/index.php?action=profile;u=36902))
* Added GUIs for director and director map blocks
* Added HUD overlay while player recording (red circle with caption in top-left
  corner of the screen)
* Added arm pose while holding a bow
* Added `stop-director` command which allows you to stop playback of director at
  specified position
* Renamed _skin manager device_ to _actor manager device_
* Changed actor behavior regarding name of the recording, now file name of the
  recording is not depends on the actor's name tag, but stored in separate
  field in actor's class. Use _actor configuration device_ to change to which
  file actor is being recorded (see Recording ID field)
* Changed (improved) camera and actor configuration GUIs
* Changed camera's model and texture
* Fixed place block action, now actors can place any block (before, they couldn't place redstone wire)
* Fixed crash on dedicated server
* Removed "Name Tag" mechanism
* Reduced the amount of console messages
* Recording format was broken, so old recordings won't work

P.S.: where "*nice looking* GUIs" is a subjective statement

## Version 1.0

First version of Blockbuster mod. This release provides really basic features
that allows to capture simple Minecraft machinimas and cinematics for
adventure maps.

**Showcase video** for 1.0:  
<a href="https://youtu.be/LPJb49VUUqk"><img src="https://img.youtube.com/vi/LPJb49VUUqk/0.jpg"></a>

* Supports Minecraft 1.9.0 and Forge 12.6.1.1907
* Added director and director map blocks
* Added skin manager, camera, camera configuration, register, and playback button items
* Added camera and actor entities
* Added commands `record`, `play`, and `play-director`
* Implemented player's recording (thanks to [Mocap mod](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/1445402-minecraft-motion-capture-mod-mocap-16-000))
* Implemented camera configuration and actors skin change
* Implemented camera switching
* Implemented actor skin resource pack (skins can be loaded from world's save folder or config folder)
  (world's save folder is SP only)
* Fixed bugs which occured during development
