

```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    //load the font
    font = Content.Load<SpriteFont>("SpriteFont1");
}
```

```csharp
protected override void UnloadContent()
{
}
```

- 8. 在屏幕上打印一条消息。使用 SpriteBatch 和 SpriteFont 对象，我们可以打印任何文本消息。这是从 Draw 方法完成的——添加以粗体突出显示的代码。

```csharp
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();

    base.Update(gameTime);
}
```

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    //print a message
    spriteBatch.Begin();
    string text = "HELLO FROM XNA!";
    Vector2 pos = font.MeasureString(text);
    spriteBatch.DrawString(font, text, pos, Color.White);
    spriteBatch.End();

    base.Draw(gameTime);
}
```

- 9. 使用 Debug、Start Debugging 或按 F5 运行程序。程序将在模拟器中启动，如图 2.14 所示。现在有一个大问题：字体太小，屏幕需要旋转到横向模式，这样我们才能读取！

- 10. 单击模拟器窗口，使小控制菜单出现在右上角。有两个图标可以将窗口向左或向右旋转，从而允许我们从竖向模式切换到横向模式。所有 XNA 项目默认都将以竖向模式启动。横向模式如图 2.15 所示。

FIGURE 2.14 欢迎消息在模拟器中显示——侧着的！

![](img/d41fcfb94f02022f7416ccf67661ae3f_50_0.png)

FIGURE 2.15 为 XNA 项目将模拟器窗口旋转到横向模式。

![](img/d41fcfb94f02022f7416ccf67661ae3f_50_1.png)

- 11. 放大字体。我们快完成了；这里我最后想向你展示一件事。打开你创建的字体文件 SpriteFont1.spritefont。将大小值从 14 改为 36。现在按 F5 重新运行项目。新的大字体如图 2.16 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_51_0.png)

FIGURE 2.16 放大字体以使其更易读。

## XNA 还是 Silverlight：最终结论？

我们现在已经看到了使用两种不同且有些竞争关系的工具（XNA 和 Silverlight）开发的两个项目。我们应该选择哪一个？在游戏开发方面，这实际上是个人偏好的问题。虽然由于其渲染能力，XNA 功能强大得多，但 Silverlight 也可以用于制作游戏，采用基于表单的控件编程。对于便携式触摸屏应用程序，答案显而易见：Silverlight。但对于严肃的游戏开发，XNA 是唯一的严肃选择。

### 摘要

我们介绍了有关 Visual Studio 2010、适用于 Windows Phone 的项目模板以及增值工具 Expression Blend 的大量信息。示例项目使用 Expression Blend 进行了展示，并附带了 Visual Studio 中的相应 Silverlight 项目，以及一个 XNA 项目。我们开局良好，已经编写了大量代码！在下一小时中，你将创建你的第一个 Windows Phone 游戏。

## 问答

Q. 鉴于 Expression Blend 在设计富媒体网页方面具有明显的吸引力，为什么有人会选择使用 Visual Studio 而不是 Expression Blend 来构建 Silverlight 网站？

A. Expression Blend 是设计师的工具。虽然它非常易于使用，并且对设计师更有用，但其超出 Blend 内置功能的能力存在一些限制，而 Visual Studio 项目则拥有用于更专业需求的附加库和 .NET，例如连接到数据库的商业网站。

Q. 鉴于在 Windows Phone 上运行的 XNA 游戏可以以横向或竖向模式运行，这两种屏幕方向各有哪些优缺点？

A. 答案不一。

## 研讨会

## 测验

- 1. Microsoft 的富 Web 内容运行时库的名称是什么？
- 2. 在 Windows Phone 上运行的 XNA 游戏的默认分辨率是什么？
- 3. 在 Windows Phone 上运行的 XNA 游戏的默认屏幕方向是什么？

## 答案

- 1. Silverlight
- 2. 800x480
- 3. 横向模式

## 练习

使用 Expression Blend 设计你自己的 Silverlight 驱动的网页，使其看起来像使用各种可用文本和图像控件的博客风格网站。

## 打印文本

本小时将 WP7 与 XNA 4.0 编程推进到下一个逻辑步骤。你已经学习了如何在 Visual C# 2010 中创建新的 Windows Phone 项目。在本小时中，我们将在学习字体和文本绘制代码的同时再次涉及该主题。在 XNA 程序中，用于处理文本和字体的功能实际上有很多有趣的特性。XNA 包含几种免版税字体，每种都可以用于以任何字体点大小绘制文本，并带有斜体和粗体等特殊效果。我们将探索字体系统的运行时功能，以不同颜色（包括 Alpha 混合）呈现文本、颜色动画，甚至缩放。

本小时你将学到：

- 创建 Font Demo 项目
- 向 Content 项目添加新字体
- 学习使用 SpriteFont 类
- 打印文本

### 创建 Font Demo 项目

乍一看，XNA 的文本输出功能似乎相当简单直接，但只要稍加了解和实验，我们就会发现 XNA 为在小型 Windows Phone 屏幕上打印文本提供了一些非常出色的功能。本书中的此处代码（如同其他地方一样）将是标准的“XNA”代码，这意味着在 XNA 支持的其他平台（即 Windows 和 Xbox 360）上，代码看起来也会相同。让我们先从创建项目开始。

在 XNA 中，字体只不过是一个文本文件——至少从程序员的角度来看是这样。当项目编译时，XNA 使用该文本文件在内存纹理上创建位图字体，并使用它在屏幕上打印文本。

这是一个耗时的过程，这就是为什么字体在程序启动时创建，而不是在运行时创建。让我们创建一个新项目并向其中添加字体。

### 亲自尝试

### 创建新的 XNA 项目

按照以下步骤在 Visual C# 2010 中创建新的 XNA 项目：

- 1. 启动适用于 Windows Phone 的 Visual Studio 2010 Express（或你正在使用的任何版本的 Visual Studio 2010）。

- 2. 从“开始”页或“文件”菜单中打开“新建项目”对话框，如图 3.1 所示。

FIGURE 3.1 创建 Font Demo 项目。

![](img/d41fcfb94f02022f7416ccf67661ae3f_54_0.png)

- 3. 从项目模板列表中选择 Windows Phone 游戏 (4.0)。

- 4. 为新项目输入名称（示例名为 Font Demo）。

- 5. 单击“浏览”按钮或直接输入文件夹名称来选择项目位置。

- 6. 单击“确定”以创建新项目。

Visual Studio 生成的新项目应与图 3.2 所示的项目类似。

![](img/d41fcfb94f02022f7416ccf67661ae3f_55_0.png)

FIGURE 3.2 新生成的 Font Demo 项目。

### 向 Content 项目添加新字体

此时，你可以按 F5 运行项目，但在 Windows Phone 模拟器中你只会看到一个蓝屏。这是因为我们还没有编写任何代码来绘制内容。在屏幕上打印文本之前，我们必须创建一个字体，并将其添加到 Content 项目中。

在 XNA 4.0 中，大多数游戏资源都会添加到解决方案中的 Content 项目，在那里它们会被编译或转换为 XNA 使用的格式。当我们提到使用 XNA 开发的 Windows Phone 游戏时，可能会使用“项目”这个通用术语，但解决方案中可能包含多个项目。“主项目”将是包含游戏源代码的项目。然而，某些资源可能仅位于源代码项目中，具体取决于代码如何访问这些资源。请将 Content 项目视为“托管”资源的容器。

> > **你知道吗？**
> > Visual Studio “解决方案”是游戏项目的整体包装器或容器，不应与其包含的“项目”混淆，后者包括包含游戏资源（位图文件、音频文件、3D 网格文件等）的 Content 项目。

