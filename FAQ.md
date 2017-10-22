本部分是用来回答常见问题的。

如果你遇到了其它问题，并且这里没有说明，请让我知道。

### 我不能让我的皮肤显示正常。我在用Minecraft `1.11.2`。为啥？  

如果你正使用 `1.11.2` 的Blockbuster，请确保你的皮肤文件名是全小写。Minecraft的代码是对大小写敏感的，它在检测材质时文件名必须 *小写*。所以他会把 `skins/MySkin.png` 转换成 `skins/myskin.png`，而文件名是tan90的。

要解决很简单。把所有文件重命名为小写的。`AlfredTheBUTTLER.png` 应该重命名为 `alfredthebuttler.png`。

### 我可以用皮肤了，但是看起来很糟糕！

我猜，一定是你把皮肤放错地方了。64x64的皮肤应该在 `alex/skins`（3px胳膊） 或者 `fred/skins`（4px胳膊）。64x32的应该放在`steve/skins`。

<!-- Tweet me, baby... Just kidding, it's a test whether somebody actually reads (or rather needs) Blockbuster wiki, sigh. -->

### Blockbuster 一直在崩溃！怎么办！

也许是一个Bug，或者用错了Metamorph版本。在上报bug前，请确定你用了正确Metamorph和Blockbuster的版本。

为了查找你需要什么版本的Metamorph，前往 <!-- 操他妈多复杂的 --> 更新日志：[GitHub](https://github.com/mchorse/blockbuster/blob/master/CHANGELOG.md) 或者解压 `blockbuster.jar` (随便哪个解压工具)然后用 ~~vim~~ 文本编辑器打开文件 `CHANGELOG.md`。

### 为什么中文翻译这么烂！

只有我一个人翻译整个项目，能力有限qwq

不过，你仍可以帮助翻译，详情请看[主页](./Home#关于中文翻译)。
