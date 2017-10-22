**导演方块** 是Blockbuster mod里主要的功能之一，用来管理你用于表演的**演员**。没有**导演方块**，你也许要创建一大堆复杂红石电路来开始回放并保持你的**演员**同步。

这便是为什么我们的*R&D*集团开发出了如此高科技光电吊炸天的产品，诸如**导演方块**，有着可以用来跟踪已链接的**演员**，*幽灵演员*，还可以在回放时输出红石信号的功能。

更多信息，查看 **[演员](./Actors)**，**[命令](./Commands)** 和 **[物品](./Items)**。

## 管理导演方块演员

如要管理**导演方块**演员，你只需要右键**导演方块**即可。**导演方块** 的GUI由两个部分组成：

- 左侧边栏 – 包括一个用于添加*幽灵演员*的框，可滚动的**演员**列表，以及 `初始化` 按钮。
- 右面板 – 包括可编辑的**演员**回放，若在左侧边栏已选择了一个**演员**。

如要添加一个**演员**到**导演方块**，你既可以用*激活设备*还可以用在“导演方块”标题下的框。
To add an **actor** to **director block**, you can either use *registering item* or use the field under "Director block" title. Simply enter `<filename>` of the **player recording**, press `Enter` key, select newly created *replay* (that's how stored **actors** called in **director block**), and start editing.

Right panel has the same fields as *actor configuration* GUI, but with an expansion of metadata fields like `Name` (`[name_tag]`), `Recording ID` (`<filename>`) and `Can be killed?` (`[invincibility]`). There are also buttons in the top section for several actions:

- `Detach` button is responsible for detaching an attached actor with *registering item*. Basically it will make this *replay* into a *ghost actor* *replay*.
- `Remove` button will remove this *replay* from **director block**.
- `Record` button will send you a message in the chat with a clickable a command to start recording a *ghost actor* attached to this **director block**. Keep in mind, though, if you renamed `Recording ID` after clicking `Record` button, you'll have to click it again to generate a new command.
- `Duplicate` button will duplicate currently selected replay and add it to the end. Very helpful for creating lots of replay entries with similar morphs.

Other than that, it's the same thing as using **commands**, but more convenient and friendly.

## Redstone outlets

On the west and east sides of **director blocks**, there are two icons of *play* (white triangle) and *stop* (white square). Both of those sides can power redstone contraptions.

When a **director block** is playing, the *play* side will send redstone signal on the *play* side of **director block**. When **director block** isn't playing, it will send redstone signal on the *stop* side of the **director block**.

Keep in mind that there's always one side (*play* or *stop*) that sends redstone signal, most of the time, though, it's the *stop* side.
