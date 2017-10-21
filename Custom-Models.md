**自定义模型** 是内置于游戏3D模型的JSON文件 (有着 `json` 文件扩展名)。这些JSON文件，换句话说，**自定义模型**，基本描述着模型在游戏中会看起来怎么样。自定义模型在**演员**和玩家中可以用于伪装。

**自定义模型** 其实是由Blockbuster构造，然后再移植到Metamorph的 (简单来说就是让它变得由Metamorph强力驱动)。

## 自定义模型储存

自定义模型可以在两个地方储存：

- 在Minecraft的 `config` 文件夹。完整路径为 `config/blockbuster/models`。这些叫做客户端模型。
- 在地图的 `blockbuster/models` 文件夹。这些叫做服务器模型。

这两个文件夹都可以储存**自定义模型**，并且文件夹应该在安装Blockbuster mod后的第一次启动Minecraft中创建出来了。

## 创建一个自定义模型

如要创建一个**自定义模型**，你可使用本[web应用](https://mchorse.github.io/mcme/)。 如要加入一个**自定义模型**到游戏内，请按照这些简单的步骤：

- 创建或下载（最基本的要求）一个JSON格式的**自定义模型**。
- 在你偏好的目录下创建一个文件夹 (对于单人玩家，你也许偏向用Minecraft的 `config` 文件夹，对于冒险地图，在地图的 `blockbuster/models` 下) 重命名为你的 **自定义模型** 名称 (不要有空格，并且必须**小写**)。
- 将JSON文件放入创建的文件夹中，重命名为 `model.json`.
- 如果你开着游戏，回到标题界面再进去。

举个例子，如果我创建了叫 "Racoon" 的**自定义模型**，我会：

- 前往 `minecraft/config/blockbuster/models` 文件夹。
- 创建 `racoon` 文件夹。
- 把我的JSON文件放在这，重命名为 `model.json`。

现在我游戏里有个 `racoon` 模型了！等等...那 `racoon` 的皮肤咋办？

## 自定义模型皮肤

**自定义模型** 也可能有*皮肤*。默认情况下，若你未选择**演员**的皮肤，它将会使用默认的测试崩溃材质映射到你的**自定义模型**。如要将*皮肤*加入到模型中，你需要：

- Create `skins` folder in your model's folder (for example, `config/blockbuster/models/racoon/skins` or world save's `blockbuster/models/racoon/skins`).
- Put there your PNG image skins.

This process assumes that you already put your **自定义模型** in the `config` or in the world save. Every skin you put there, will be available for that model only. If you'll have any issues with skin mapping, the problem is in the texture size (you should correct skin's image size to correspond with the **自定义模型**).

If you add skins if game is already up and running, you may want to execute `/model request` command to update skins (and also 自定义模型).

## OBJ models

自定义模型 by themselves aren't cool enough because they're *blocky*? Fear not, in `1.4.9`, OBJ loader was introduced and you can use custom geometry and texture UVs for you 自定义模型!

In order to load a OBJ model, you need learn few things first.

1. OBJ models **do not** replace 自定义模型 completely, but rather they replace the geometry, UVs and normal data for every corresponding limb names. So basically, you can have both OBJ and 自定义模型 cube limbs in the same model.
2. OBJ models use the same texture from `skins` folder as 自定义模型, so you'll have to include textures fro both OBJ model and default cubed limbs in the **same texture**.
3. Every limb that has the same name as an object in OBJ model, would be replaced with OBJ data (but only if `providedObj` property of 自定义模型 is set to `true` or "Provides OBJ model?" checkbox is checked in model editor).

If you got it, we're ready to add OBJ to a 自定义模型. *Video tutorial coming soon*.

### Adding OBJ model to 自定义模型

So I assume you already have some 自定义模型 that will use an OBJ model. First go into integrated model editor. Press the cog icon, check "Provides OBJ model?", press "Done" button, save the model and exit the GUI.

Now we can place the actual `.obj` file. I assume you have some `.obj` model. Copy/drag it to model's folder (where you have your `model.json` file), and rename it to `model.obj`, this file will be used for loading OBJ data.

Once you get back to Minecraft, you will or not be able to see your OBJ model rendered on 自定义模型. In any case, the OBJ loading mechanism is simply **replaces** limbs in the 自定义模型 with the same name as in the OBJ file.

Unfortunately, OBJ files don't provide the median point (i.e. the anchor), so you gotta do it manually. In `1.4.9`, there is a special field introduced in the Pose section. This field specifies the origin of OBJ file. If you input some correct values, you might get the correct anchor. Well, that's it.

## Default 自定义模型

By default, Blockbuster comes with three default **自定义模型**, `steve`, `alex` and `fred`. `steve` model looks exactly like Steve (no overlays, 64x32 skins), `alex` is Alex's model (3px wide arms, overlay layer, 64x64 skins) and `fred` is like `steve` but 64x64 (4px wide arms, overlay layer, 64x64 skins).

By default, it would probably will be sufficient to use these two models for the most cases.

To add a skin for those two models you just follow steps from above, except acquiring and putting a **自定义模型** into the model folder, and using `steve`, `alex` or `fred` for model's folder name. Path examples:

- `config/blockbuster/models/steve/skins`
- World save's `blockbuster/models/steve/skins`
- `config/blockbuster/models/alex/skins`
- World save's `blockbuster/models/alex/skins`
- `config/blockbuster/models/fred/skins`
- World save's `blockbuster/models/fred/skins`

Default models can be **overriden** (since `1.4.9`). Simple place your own `model.json` file into any of default models (`steve`, `alex` or `fred`) and refresh models.

### Which default model to use?

It might seem confusing to choose a right model for a player skin from 3 models, but let me try to explain you which model to use (and where to put a skin):

* If you have 64x32 skin, you use `steve` and put the skin into `models/steve/skins`
* If you have 64x64 skin:
    * and you want your actor to have 3-pixel wide arms, you use `alex` and put the skin into `models/alex/skins`
    * and you want your actor to have 4-pixel wide arms, you use `fred` and put the skin into `models/fred/skins`

## Aftermath

For more information, see page about [actors](./Actors).
