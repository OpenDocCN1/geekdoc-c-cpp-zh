

返回的值 mySize 是一个具有两个属性 **宽度** 和 **高度** 的 SizeF 结构。这就是我们想要的信息。SizeF 是另一个与 **矩形** 和 **点** 结构类似的 Visual C# 结构。要确定字符串大小，我们需要这样的结构。

创建 SizeF 结构涉及两个步骤。我们首先使用标准语句声明该结构：SizeF mySize;

该语句的位置取决于作用域。若要实现方法级作用域，请将其放在方法中；若要实现窗体级作用域，请将其与其他窗体级声明放在一起。声明后，使用 SizeF 构造函数创建该结构：mySize = new SizeF();

不需要参数。你可以分配宽度和高度参数，但我们不需要。我们只是使用 mySize 来确定这些属性。

让我们在之前的示例中使用 SizeF 结构。测量使用 Arial、24 号字体绘制的字符串 "Hello World!" 所需的代码是：// string size

```
SizeF mySize;
mySize = new SizeF();
mySize = myGraphics.MeasureString("Hello World!", new Font("Arial", 24));
Console.WriteLine(mySize.Width);
Console.WriteLine(mySize.Height);
```

由此我们可以确定（查看调试器输出窗口）：mySize.Width = 190.151
mySize.Height = 39.75

这些测量值是像素的浮点表示（float 类型）。SizeF 中的 'F' 意味着浮点数，而非整数。Visual C# 中还有一个 Size 结构，它提供整数信息。不过，该结构不能与 MeasureString 一起使用。

字符串的高度让我们知道在多行文本中打印每行后，所需垂直位置应增加多少。或者，它可以用于在图形对象的客户端矩形内“垂直居中”一个字符串。例如，假设我们已找到字符串的高度（mySize.Height）。要在图形对象的宿主控件（myObject）中垂直居中此字符串，y 坐标（DrawString 所需的 int 类型）将为：y = (int) (0.5 * (myObject.ClientSize.Height - mySize.Height)); 这假设字符串比图形对象的客户端矩形“短”。

同样，字符串的宽度让我们能够定义边距，并在图形对象的客户端矩形内对字符串进行左对齐、右对齐或居中对齐。对于左对齐，建立左边距并在 DrawString 方法中将 x 坐标设置为该值。如果我们知道字符串的宽度（mySize.Width），则可以使用 x 值（同样转换为 int 类型）将其在图形对象的宿主控件 myObject 的客户端区域内居中对齐：x = (int) (0.5 * (myObject.ClientSize.Width - mySize.Width)); 要对同一字符串进行右对齐，请使用：

```
x = (int) (myObject.ClientSize.Width - mySize.Width);
```

当然，上述两个公式都假设字符串比图形对象“窄”。

让我们回过头来，将这些关系应用到我们的 "Hello World!" 示例中。在窗体上垂直和水平居中文本的代码是：// vertically centered, horizontally centered text

```
Graphics myGraphics = this.CreateGraphics();
SizeF mySize = new SizeF();
string myString = "Hello World!";
Font myFont = new Font("Arial", 24);
mySize = myGraphics.MeasureString(myString, myFont);
myGraphics.DrawString(myString, myFont, Brushes.Red, (int) (0.5 * (this.ClientSize.Width - mySize.Width)), (int) (0.5 * (this.ClientSize.Height - mySize.Height)));
```

请注意，我们已将图形对象和 SizeF 对象的声明与构造合并为单行。这完全可以接受，尽管我更喜欢分行。此代码的结果是：

![](img/da3db8c23c9184c7b36b2733f0aad18a_988_0.png)

在窗体上垂直居中并右对齐文本的代码是：// vertically centered, right-justified text

```
Graphics myGraphics = this.CreateGraphics();
SizeF mySize = new SizeF();
string myString = "Hello World!";
Font myFont = new Font("Arial", 24);
mySize = myGraphics.MeasureString(myString, myFont);
myGraphics.DrawString(myString, myFont, Brushes.Red, (int) (this.ClientSize.Width - mySize.Width), (int) (0.5 * (this.ClientSize.Height - mySize.Height)));
```

其结果是：

![](img/da3db8c23c9184c7b36b2733f0aad18a_988_1.png)

使用其他画笔可以获得更有趣的效果。尝试使用带有阴影、线性渐变和纹理画笔绘制字符串。以下是 "Hello World!" 示例的代码，用于使用更大的字体和一个

```
// 'denim' textured brush
// vertically centered, horizontally centered text
// using denim brush
Graphics myGraphics = this.CreateGraphics();
SizeF mySize = new SizeF();
string myString = "Hello World!";
Font myFont = new Font("Arial Black", 36);
TextureBrush myBrush = new TextureBrush(new Bitmap(Application.StartupPath + "\\denim.bmp")); mySize = myGraphics.MeasureString(myString, myFont);
myGraphics.DrawString(myString, myFont, myBrush, (int) (0.5 * (this.ClientSize.Width - mySize.Width)), (int) (0.5 * (this.ClientSize.Height - mySize.Height)));
```

结果是（denim 位图必须位于 Bin\Debug 文件夹中，并且取自 Example 9-7 文件夹）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_989_0.png)

在此处，我们不会对 **DrawString** 方法做更多处理。不过，您将在第 10 章中再次看到 **DrawString** 方法。此方法对于从 Visual C# 应用程序获取打印信息至关重要。而且，您会发现其用法是相同的。您需要确定打印什么、使用什么字体、使用什么画笔以及在页面上的哪个位置打印。供参考，此处研究的每个示例均保存在 **LearnVCS\\VCS Code\\Class 9** 文件夹中的 **DrawString 演示** 文件夹中（此处未使用的代码被“注释掉”）。

## 多媒体效果

在当今计算机世界中，随处可见 **多媒体效果**。计算机游戏、网站和会议演示文稿中充满了动画图形和有趣的声音。将此类效果添加到我们的 Visual C# 应用程序中相对容易。

在第 8 章中，我们通过更改图片框控件中的图像，并在需要时通过修改 **Left** 和 **Top** 属性来移动控件，实现了简单的动画效果。复杂的动画依赖于在变化的背景上移动多个变化对象的能力。我们学到的简单技术在此不适用。要实现更复杂的动画，我们将使用 Visual C# **DrawImage** 方法。

动画需要移动矩形区域。我们需要移动这些矩形区域的方法。鼠标（使用鼠标事件）是一种选择。另一种考虑的选项是使用 **键盘事件** 进行移动。而且，很多时候我们想知道这些矩形区域是否重叠，以检测文件到达垃圾桶、球击中球拍或小生物吃掉能量丸等情况。我们将学习如何检测两个 **矩形相交**。

而且，多媒体演示还使用 **声音**。Visual C# 使用新的 **SoundPlayer** 类来播放声音文件。

## 使用 DrawImage 方法实现动画

要在 Visual C# 应用程序中实现动画（无论是背景滚动、精灵动画还是其他特效），我们使用 DrawImage 图形方法。在最简单的形式中，此方法在图形对象的特定位置绘制一个 Image 对象。在图形对象内更改和/或移动图像即可实现动画。而且，可以在图形对象内移动/更改多个图像。DrawImage 有许多重载版本。本章将介绍其中几个。我们鼓励您根据需要研究其他形式。

在使用 DrawImage 之前，您需要两样东西：一个用于绘制的图形对象和一个用于绘制的图像对象。图形和图像对象以通常方式声明：Graphics myGraphics; Image myImage;

我们创建图形对象（假设 myObject 是宿主对象）：myGraphics = myObject.CreateGraphics();

Image 对象通常从图形文件创建：myImage = Image.FromFile(FileName);

其中 FileName 是描述要绘制的图像的图形文件的完整路径。此时，我们可以在 myGraphics 中绘制 myImage。

在最简单的形式中，DrawImage 方法为：myGraphics.DrawImage(myImage, myRectangle);

其中 myRectangle 是一个矩形结构，用于定位 myGraphics 中的 myImage。myRectangle 由水平位置 x、垂直位置 y、宽度 w 和高度 h 指定：myRectangle = new Rectangle(x, y, w, h);

宽度和高度可以是原始图像大小，也可以放大或缩小。由您决定。

一张图片说明了 DrawImage 的工作原理：

![](img/da3db8c23c9184c7b36b2733f0aad18a_995_0.png)

请注意矩形区域的传输方式。连续的位图传输会产生运动或动画的印象。请记住，图形对象中的 w 和 h 不一定必须与宽度匹配

