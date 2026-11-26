
在这个示例中，解决方案和主项目都称为“字体演示”，因为 Visual Studio 在生成新解决方案时为两者使用相同的名称。现在，让我们向 Content 项目添加一个新字体。请记住，Content 项目是存放所有游戏资源的地方。

- 1. 在解决方案资源管理器中选择 Content 项目以将其高亮显示，如图 3.3 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_56_0.png)

- 2. 打开“项目”菜单并选择“添加新项”。或者，你可以在解决方案资源管理器中右键单击 Content 项目（Font DemoContent (Content)）以打开上下文菜单，选择“添加”、“新建项”。

- 3. “添加新项”对话框（如图 3.4 所示）出现。从列表中选择 Sprite 字体。保持名称不变（SpriteFont1.spritefont）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_56_1.png)

一个新的 .spritefont 文件已添加到 Content 项目中，如图 3.5 所示。Visual Studio 会立即打开新文件，以便你可以对字体详细信息进行任何所需的更改。默认字体名称为 Segoe UI Mono，这是一种等宽字体。这意味着字体中的每个字符都具有相同的宽度（占用相同的水平空间）。有些字体是比例字体，这意味着每个字符的宽度不同（例如，“W”和“I”的间距就差别很大）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_57_0.png)

SpriteFont1.spritefont 文件只是一个文本文件，类似于 C# 源代码文件，但它采用 XML（可扩展标记语言）格式。你可以在 .spritefont 描述符文件中尝试字体选项，但通常你需要更改的字段只有 FontName 和 Size。删除所有内容后，字体文件如下所示：

```
<?xml version="1.0" encoding="utf-8"?>
<XnaContent xmlns:Graphics="Microsoft.Xna.Framework.Content.Pipeline.Graphics">
<Asset Type="Graphics:FontDescription">
<FontName>Segoe UI Mono</FontName>
<Size>14</Size>
<Spacing>0</Spacing>
<UseKerning>true</UseKerning>
<Style>Regular</Style>
<CharacterRegions>
<CharacterRegion>
<Start>32</Start>
<End>126</End>
</CharacterRegion>
</CharacterRegions>
</Asset>
</XnaContent>
```

Visual Studio 解决方案（.sln）和项目（.csproj）文件也包含 XML 格式的信息！

## 表 3.1 XNA 字体

| 字体名称 | 字体名称 | 字体名称 |
| :--- | :--- | :--- |
| Andy Bold | Jing Jing | Kootenay |
| Lindsey | Miramonte | Miramonte Bold |
| Moire Bold | Moire ExtraBold | Moire Light |
| Moire Regular | Motorwerk | News Gothic |
| News Gothic Bold | OCR A Extended | Pericles |
| Pericles Light | Pescadero | Pescadero Bold |
| Quartz MS | Segoe Keycaps | Segoe Print |
| Segoe Print Bold | Segoe UI Mono | Segoe UI Mono Bold |
| Wasco Sans | Wasco Sans Bold | Wasco Sans Bold Italic |
| Wasco Sans Italic | | |

出于实际目的，“解决方案”和“项目”是可互换的术语，指代同一事物。本书不会试图对它们进行区分。

## 学习使用 SpriteFont 类

我们可以在 XNA 项目中创建任意数量的字体，并随时使用它们以不同的样式打印文本。对于项目中要使用的每种字体，请创建一个新的 .spritefont 文件。文件名用于加载字体，如下文所示。即使你想以不同的磅值使用相同的字体样式，也必须创建单独的 .spritefont 文件（尽管我们将学习如何将字体缩放为渲染选项）。

## 亲自试一试

### 加载 SpriteFont 资源

要使用 SpriteFont 资源，首先在程序顶部添加一个变量。让我们来看看步骤：

- 1. 添加一个名为 SpriteFont1 的新变量。如果需要，可以为该变量指定不同的名称。这里仅出于说明目的，将其命名为与资源相同的名称，以关联两者。

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    //create new font variable
    SpriteFont SpriteFont1;
}
```

- 2. 使用 SpriteFont1 变量创建（实例化）一个新对象，并同时使用 Content.Load() 方法加载字体。注意括号中的类名 <SpriteFont>。如果你不熟悉模板编程，这可能看起来有点奇怪。这种编码方式使代码更整洁，因为无论你指示 Content.Load() 方法加载什么类型的对象，其调用方式都相同。

```
protected override void LoadContent()
{
    // Create a new SpriteBatch, which can be used to draw textures.
    spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
    SpriteFont1 = Content.Load<SpriteFont>("SpriteFont1");
}
```

如果 Content 类不使用带模板的 Load() 方法，我们将需要为每种游戏资源类型调用不同的方法，例如 Content.LoadSpriteFont()、Content.LoadTexture2D() 或 Content.LoadSoundEffect()。

在这里使用 Load() 的模板形式还有另一个重要原因：我们可以创建自己的自定义内容加载器来加载自己的资源文件！XNA 凭借此功能具有很强的可扩展性。假设你想加载由自定义关卡编辑器工具保存的数据文件。与其手动将关卡文件转换为 XNA 已经可以读取的文本或 XML，不如直接编写自己的自定义内容加载器，然后使用类似这样的代码来加载它：

```
Content.Load<Level>("level1")
```

能够编写这样的代码非常强大，并体现了类似于“后期绑定”的概念。这意味着 C# 编译器在编译时可能不知道某一行代码所引用的确切对象类型，但该问题会在程序运行时稍后解决。这里发生的情况并不完全如此，但这是一个类似的概念，也是我能想到的模板编程最简单的示例。

这些只是可能性。让我们回到手头的 SpriteFont 代码！

## 打印文本

现在我们已经加载了 .spritefont 资源文件，并且 XNA 在运行 LoadContent() 中的代码后已在内存中创建了位图字体，该字体可供使用。我们可以使用 SpriteFont 对象通过 SpriteBatch.DrawString() 在屏幕上打印文本。请务必始终在任何绘制代码周围配对使用 SpriteBatch.Begin() 和 SpriteBatch.End() 语句。

该指令同时适用于文本和精灵，我们将在第 5 小时“绘制位图”中学习相关内容。

### 打印文本

以下是使用我们创建的新字体在屏幕上打印一些文本的步骤：

- 1. 在代码清单中向下滚动到 Draw() 方法。
- 2. 添加以粗体显示的代码。

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

// TODO: Add your drawing code here

string text = "This is the Segoe UI Mono font";
Vector2 position = new Vector2(20, 20);

spriteBatch.Begin();
spriteBatch.DrawString(SpriteFont1, text, position, Color.White);
spriteBatch.End();

base.Draw(gameTime);
```

按 F5 运行程序。WP7 模拟器将启动，如图 3.6 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_61_0.png)

图 3.6 在字体演示程序中打印文本。

此处使用的 `SpriteBatch.DrawString()` 版本是该方法的最简单版本，但还有其他重载版本可用。*重载方法*是指类似于 `DrawString()` 的方法，它具有两个或多个不同的参数集，以使其对程序员更有用。实际上，`DrawString()` 有六个版本。以下是使用第六个也是最复杂的版本的示例。运行时，文本输出的变化非常显著，如图 3.7 所示！

```
float rotation = MathHelper.ToRadians(15.0f);
Vector2 origin = Vector2.Zero;
Vector2 scale = new Vector2(1.5f, 5.0f);
spriteBatch.DrawString(SpriteFont1, text, position, Color.White,
    rotation, origin, scale, SpriteEffects.None, 0.0f);
```
