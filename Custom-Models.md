**自定义模型** 是包含特定格式内以 JSON 格式定义的模型，保存为 JSON 格式的文件（例子：不是每个 JSON 文件都是自定义模型）。它们允许你简易地改变你演员将会看起来长什么样子。除了这个，自定义模型还可以由 [模型方块](./Model-Block) 用于放置装饰品或自定义物品。

自定义模型也支持 OBJ（和材料）文件来加载自定义几何立体。

## “我不使用自定义模型，那么我应该把玩家皮肤放在哪里呢？”

如果你刚刚着手 Blockbuster，那么你想做的第一件事情应该是弄出一个带有皮肤的演员，对吗？你也许会对皮肤放在哪里感到迷惑。`steve/skins`？ `alex/skins` 还是 `fred/skins`？

嗯，这里有一份简单的说明：

- 如果你用的 `64x64` 像素，那么……
    - 如果你的皮肤有着 3 像素的细胳膊，把你的皮肤放进 `alex/skins`。
    - 如果不是的话，把你的皮肤放进 `fred/skins`。
- 如果你用的 `64x32` 像素，那么把你的皮肤放进 `steve/skins`。

## 如何创建自定义模型

自定义模型可以在游戏内编辑器创建。

## OBJ 和材料

OBJ 在 Blockbuster 工作的方式非常简单。OBJ 和材料只会在明确支持的时候才加载。你必须在模型编辑器中启用 OBJ 和材料文件（`.mtl`）的支持（在全局设置面板中，有两个框 `提供 OBJ` 和 `提供 MTL`）。

当启用支持后，Blockbuster 将会根据那些设置尝试加载 OBJ 和 MTL 文件。OBJ 和材料文件的文件名必须 **完全的** 是 `model.obj` 和 `model.mtl` 不然的话他不会工作。

当 OBJ 数据加载后，Blockbuster 会尝试去使用来自 OBJ 中存在的肢体和纹理坐标来替代。如果自定义模型中肢体的名称与 OBJ 中对象的名称匹配，则其数据将被用作肢体。

不幸的是，OBJ 不支持锚点，所以你不得不自己在模型编辑器里指定一个锚点。

另外，如果你没有使用材料文件，那么 OBJ 物体们 **将会共享** 在伪装菜单里选择的或者默认的自定义模型材质。

### 自动载入 OBJ 文件

如果你想最大化地掌握一个模型的控制权，你也许要一个 `model.json` 文件，但是必须提前调整好，可能操作起来会变得复杂。所以这就是为什么这里会有一个更简单的方式让你为简单的 OBJ 模型创建 `model.json`。

是这样的，它整体地把 OBJ 文件中所找到的物体创建成一个模型，然后用它作为通常模型。可以说做自动生成了 `model.json` 文件，但它还是让设置一个 OBJ 模型变得简单了些。

### 更多的关于材质

材料文件支持一范围的对材料设定的属性，然而 Blockbuster 并不关心他们，因为 Minecraft 的渲染系统工作起来就是这样。它只会关心一部分。对于每个材料文件，Blockbuster 只会阅读以下几个在材料中定义的属性：

- `Kd` – 材料所发散的颜色。如果 `map_Kd` 没有被指定，那么这个材料的网格都会被这个颜色全部覆盖。
- `map_Kd` – 告诉 Blockbuster 这个材料到底用不用材质。
- `map_Kd_linear` (**非标准的** 属性) – 告诉 Blockbuster 要不要把这个材料平滑处理。

#### 材料的材质

Textures specified in materials are behaving differently from the main texture selected in morph picker. For every material, Blockbuster creates a folder within `skins/` folder where you can place a texture. The texture within a material folder should be called `default.png`.

For example, if your OBJ has 3 materials named `a`, `b` and `c` which provide textures (`map_Kd` is present in material definition), then that's how the model's file structure should look like this:

    model.json
    model.obj
    model.mtl
    skins/
    |-- a/
        |-- default.png
        b/
        |-- default.png
        c/
        |-- default.png
