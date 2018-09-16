本部分是用来回答常见问题的。

如果你遇到了其它问题，并且这里没有说明，请让我知道。

### Blockbuster 能用于多人游戏吗？

算是可以吧。它确实支持在多人游戏中的玩家录制，然而在自定义模型解释下的多人游戏并不是很友好。为了获取服务器上的自定义模型，玩家必须手动输入 `/model request` 命令来下载所有的自定义模型和皮肤（或者也可以开启一个叫做 *发送模型* 的设置选项）。不幸的是，OBJ模型的传输无法在 `1.4.9` 进行（因为我忘了），并且在Minecraft的核心里有些代码规定死了网络不能发送和接受很大的数据包。

### 我不能让我的皮肤显示正常。我在用Minecraft `1.11.2`。为啥？  

如果你正使用 `1.11.2` 的Blockbuster，请确保你的皮肤文件名是全小写。Minecraft的代码是对大小写敏感的，它在检测材质时文件名必须 *小写*。所以他会把 `skins/MySkin.png` 转换成 `skins/myskin.png`，而文件名是tan90的。

要解决很简单。把所有文件重命名为小写的。`AlfredTheBUTTLER.png` 应该重命名为 `alfredthebuttler.png`。

### 我可以用皮肤了，但是看起来很糟糕！

我猜，一定是你把皮肤放错地方了。64x64的皮肤应该在 `alex/skins`（3px胳膊） 或者 `fred/skins`（4px胳膊）。64x32的应该放在`steve/skins`。

<!-- Tweet me, baby... Just kidding, it's a test whether somebody actually reads (or rather needs) Blockbuster wiki, sigh. -->

### Blockbuster 一直在崩溃！怎么办！

也许是一个Bug，或者用错了 Metamorph 版本。在上报 bug 前，请确定你用了正确 Metamorph 和 Blockbuster 的版本。

为了查找你需要什么版本的Metamorph，前往 <!-- 操他妈多复杂的 --> 更新日志：[GitHub](https://github.com/mchorse/blockbuster/blob/master/CHANGELOG.md) 或者解压 `blockbuster.jar` (随便哪个解压工具)然后用 ~~vim~~ 文本编辑器打开文件 `CHANGELOG.md`。

### 我录制了一个演员杀了另外一个演员。他没死。怎么办？

演员死不了，是因为演员造成的伤害始终是 `2.0`，和他们手上拿着什么东西攻击无关。所以，如果你打了四下杀死了演员（也就是平均每次 `5.0` 伤害），然后你也需要做其中之一：

1. 不要使用那么厉害的武器了。直接打他 10 下然后假装他死了。
2. 或者，在录制的时候杀了他，然后找到演员被杀死的那一瞬间的 tick（可以使用 `/record search` 命令或者使用 Aperture 的相机编辑器），然后使用以下命令添加一个 `damage` 动作：

```
/record add %filename_of_recording% %your_tick% damage {Damage:20}
```

`%filename_of_recording%` 是演员的录制 ID，`%your_tick%` 是上面所找到的那个 tick。这个命令将会给那个演员造成 `20.0` 的伤害（应该可以致死了）。

### 我录制了我的演员去打其他人，但是当我想让他攻击我的时候，演员没对我造成伤害。怎么办？

我不知道确切的发生了什么事情，但看起来好像是因为和平难度关闭了所有的来自生物的伤害（包括演员）。把难度换到简单，让你的演员去攻击生存模式玩家。
I'm not sure why exactly this happens, but it looks like peaceful difficulty disables any damage that comes from mobs (including actors). Change your difficulty to easy to make your actor hit survival players.

### 为什么中文翻译这么烂！

只有我一个人翻译整个项目，能力有限qwq

不过，你仍可以帮助翻译，详情请看[主页](./Home#关于中文翻译)。
