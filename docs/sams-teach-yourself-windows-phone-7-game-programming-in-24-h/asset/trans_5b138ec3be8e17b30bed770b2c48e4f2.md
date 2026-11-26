
将文件添加到 Content 项目的一种可选（且更简单）的方法是，直接将其从 Windows 资源管理器拖到解决方案资源管理器中的 Content 项目上。

- 4. 应该会弹出“添加现有项”对话框。选择要添加到项目的位图文件。文件将添加到项目中，如图 5.2 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_75_0.png)

图 5.2 ship.png 文件已添加。

- 5. 如果“属性”窗口不可见，请使用“视图” > “属性窗口”打开它。当你在 Content 项目中选择资源文件时，将显示该文件的属性。请注意 ship.png 的属性。Content Importer 和 Content Processor 属性均自动设置为“Texture - XNA Framework”。这意味着 XNA 已识别文件类型，并将其作为纹理进行处理。如果你查看下拉列表中的其他项目，应该会找到以下内容：

- 效果 - XNA Framework
- Autodesk FBX - XNA Framework
- 精灵字体描述 - XNA Framework
- WAV 音频文件 - XNA Framework
- WMA 音频文件 - XNA Framework
- WMV 视频文件 - XNA Framework
- XACT 项目 - XNA Framework
- X 文件 - XNA Framework
- XML 内容 - XNA Framework

这些是 XNA 自动识别的资源文件类型。你也可以创建自定义内容导入器，将任何类型的数据文件转换为可与 XNA 配合使用的格式——尽管你仍需编写代码来读取文件。在即将到来的章节中，我们将使用此列表中大部分项目的资源文件。

## 将位图文件作为资源加载

添加到项目中的位图文件名称很重要，但扩展名不重要。前面“亲自动手”教程中添加的 ship.png 文件在编译时会转换为名为 ship.xnb 的文件，并在内容管理器中按名称“ship”进行识别。让我们看看如何加载位图。

### 亲自动手

### 编写代码以加载位图文件

按照以下步骤编写加载位图文件的代码：

- 1. 在 Game1 类定义的顶部附近（即其他全局变量所在的位置）添加两个新变量，如所示。第一个变量的类型为 Texture2D，这是用于位图的类。第二个变量是 Vector2，用于跟踪位图在屏幕上的位置。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    //texture variable
    Texture2D shipImage;

    //position variable
    Vector2 shipPos;
}
```

- 2. 在 LoadContent() 方法中加载“ship”位图，并将位置设置为 (0,0)。

```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    //load the ship bitmap
    shipImage = Content.Load<Texture2D>("ship");
    shipPos = Vector2.Zero;
}
```

如果 XNA 在程序的主 LoadContent() 方法中无法找到代码尝试通过 Content.Load() 加载的资源文件，将生成异常错误！

## 使用 SpriteBatch 绘制位图

将位图文件作为资源项添加到 Content 项目，添加变量，并将位图加载为 Texture2D 后，我们现在可以将位图绘制到屏幕上。为此，我们需要跳转到 Draw() 方法。以下是绘制位图的最简单方法：

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    //begin drawing
    spriteBatch.Begin();

    //draw the bitmap
    spriteBatch.Draw(shipImage, shipPos, Color.White);

    //finish drawing
    spriteBatch.End();

    base.Draw(gameTime);
}
```

该程序的输出如图 5.3 所示。

SpriteBatch 是 XNA 的核心类，可以绘制位图和文本，并提供多种 Draw() 和 DrawString() 方法的变体。在下一小时中，我们将广泛使用 SpriteBatch.Draw()，探索其所有功能。让我们在这里查看 Draw() 的所有重载变体，以了解这些功能。我们将在下一小时中更详细地研究这些内容。

第一个参数始终是 Texture2D。第二个参数始终是目标——可以是 Rectangle 或 Vector2。在这两个参数之外，还有各种参数，使得可以执行以下操作：

- 旋转
- 缩放
- 动画
- 水平翻转
- 垂直翻转

图 5.3 位图演示程序。

![](img/d41fcfb94f02022f7416ccf67661ae3f_78_0.png)

我们将在即将到来的章节中学习使用这些特效，同时也将一探 SpriteBatch.Begin() 和 SpriteBatch.End() 方法的内部机制——到目前为止，这些方法一直颇具神秘感。我们目前只使用了第二个版本，尽管第一个版本也足够容易理解。第 3 到 7 个重载将在下一小时中进行考察，其余内容将随后深入探讨，因此可以将此视为仅是一个预览！部分代码可能难以阅读，因为这些是方法的定义。我之所以现在对 Draw() 进行如此详细的介绍，是因为我们将大量使用它！

```csharp
public void Draw(Texture2D texture, Rectangle destinationRectangle,
Color color);

public void Draw(Texture2D texture, Vector2 position, Color color);

public void Draw(Texture2D texture, Rectangle destinationRectangle,
Rectangle? sourceRectangle, Color color);

public void Draw(Texture2D texture, Vector2 position,
Rectangle? sourceRectangle, Color color);

public void Draw(Texture2D texture, Rectangle destinationRectangle,
Rectangle sourceRectangle, Color color, float rotation,
Vector2 origin, SpriteEffects effects, float layerDepth);

public void Draw(Texture2D texture, Vector2 position,
Rectangle sourceRectangle, Color color, float rotation,
Vector2 origin, float scale, SpriteEffects effects, float layerDepth);

public void Draw(Texture2D texture, Vector2 position,
Rectangle? sourceRectangle, Color color, float rotation,
Vector2 origin, Vector2 scale, SpriteEffects effects,
float layerDepth);
```

## 绘制带透明度的位图

本小时示例中使用的 ship.png 文件包含 alpha 通道，绘制时不会显示位图中实际船体周围的背景像素。让我们学习如何创建 alpha 通道。我将使用 Gimp，因为它是一款免费的图形编辑器，并且具有许多与超级强大的 Adobe Photoshop 类似的功能（从 www.gimp.org 下载 Gimp）。

如果图像具有 alpha 通道，XNA 将透明地绘制它，我们无需做任何额外操作即可实现这一点。这对 XNA 游戏程序员来说确实简化了生活：如果你向 XNA 提供包含透明像素的位图文件，它将带透明度绘制该图像。

> 我使用过许多图形编辑器，包括 Photoshop、PaintShop Pro、Corel-DRAW 和 Gimp。虽然每个编辑器的行为略有不同，但它们都共享一套类似的工具集，包括处理 alpha 通道的能力。此处针对 Gimp 的说明对于其他图形编辑器也基本类似。

### 亲自动手

### 创建 alpha 通道

让我们看看如何创建 alpha 通道。要为图像添加透明图层，你需要找到大多数图形编辑器中提供的“魔术棒”工具。

- 1. 选择“魔术棒”工具后，单击背景中的某个位置（背景应为纯色）。魔术棒会定位游戏对象的边缘并突出显示其周围的所有内容，如图 5.4 所示。另一种更精确的选择背景的方法是使用“拾色器”或“按颜色选择”工具。

- 2. 现在你有了可用的选区，可以创建图层蒙版。在 Gimp 中，打开“图层”菜单，选择“蒙版” > “添加图层蒙版”，如图 5.5 所示。

- 3. 将出现图 5.6 所示的“添加图层蒙版”对话框。选择“选区”选项，并勾选“反转蒙版”选项；然后单击“添加”按钮。

图 5.4 使用魔术棒工具查找游戏对象的边缘。

![](img/d41fcfb94f02022f7416ccf67661ae3f_80_0.png)

图 5.5 正在准备添加图层蒙版。

![](img/d41fcfb94f02022f7416ccf67661ae3f_80_1.png)

> **你知道吗？**
> 如果你有一张复杂的图像，并希望排除其中的许多部分以便选择真实图像的边界，则可以在按住 Shift 键的同时，使用“模糊选择”（或“魔术棒”）工具在图像的部分区域内单击，以添加新的选区。
