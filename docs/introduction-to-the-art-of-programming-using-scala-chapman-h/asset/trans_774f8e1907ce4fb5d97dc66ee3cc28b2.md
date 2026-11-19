

Java 库。它被称为 BasicStroke。不过这个名字有点误导，因为这一种 Stroke 类型拥有你可能需要的所有功能。

有多种形式可用于创建新的 BasicStroke，它们从简单的宽度调整到启用带圆角的虚线不等。以下是不同的选项。

- new BasicStroke(width:Float)
- new BasicStroke(width:Float, cap:Int, join:Int)
- new BasicStroke(width:Float, cap:Int, join:Int, miterlimit:Float)
- new BasicStroke(width:Float, cap:Int, join:Int, miterlimit:Float, dash:Array[Float], dashPhase:Float)

虽然第一个相当直接，但其他一些设置需要一些解释。

cap 值指定你希望线条末端的处理样式。该值有三个选项。

- BasicStroke.CAP_BUTT
- BasicStroke.CAP_ROUND
- BasicStroke.CAP_SQUARE

CAP_BUTT 和 CAP_SQUARE 选项都会产生方形末端。区别在于，方形端盖样式会将末端延长线条宽度的一半超过端点。CAP_ROUND 样式在末端放置一个圆，其半径为 Stroke 宽度的一半。

连接样式决定线条之间的接合处如何绘制。要理解为什么需要它，只需想象两个线段作为矩形，在一条边上有一个共同的中点。如果不填充它，就会缺少一个楔形。有三种填充选项。

- BasicStroke.JOIN_BEVEL
- BasicStroke.JOIN_MITER
- BasicStroke.JOIN_ROUND

JOIN_BEVEL 设置只需用一条直线连接外角即可。JOIN_ROUND 设置用一个扇形填充缺失部分。JOIN_MITER 设置将外边缘延长直到它们相交，形成一个尖点。JOIN_MITER 选项的一个潜在问题是，如果线条以非常小的角度相交，斜接长度可能会变得非常长。这就是为什么你可以指定一个斜接限制，作为斜接的最大长度。

构造 BasicStroke 的最长形式允许你创建虚线或点线。它接受一个 Float 数组，用于指定虚线序列。数组中的数字告诉线条将绘制多长，然后不绘制多长，以此重复。dashPhase 允许你让虚线从序列中间某处开始。

为了说明其中一些功能，我们将向示例代码中添加两行。在绘制 Ellipse2D 之前，我们添加这一行。

```
g.setStroke(new BasicStroke(6f))
```

这将使椭圆使用的线条宽度为六像素，并且更加明显。在绘制 QuadCurve 之前，我们插入这一行。

![](img/ac77fa5629f6b6775571d77945ea990e_326_0.png)

图 12.4：在为两个绘制而非填充的元素添加了一些 Stroke 设置后，绘图的外观如下。

```
g.setStroke(new BasicStroke(4f,BasicStroke.CAP_ROUND,
BasicStroke.JOIN_BEVEL,1f,
Array(8f,8f,14f,14f),0f))
```

这会创建一条四像素粗、线段末端带有圆形端盖的虚线。添加这两行后的结果如图 12.4 所示。

## 12.2.2.3 字体

当我们调用 drawString 方法时，文本将使用当前 Font 在指定位置写入。值得注意的是该位置是什么。为了帮助说明这一点，我们将在 paint 方法末尾添加以下代码。

```
g.setPaint(Color.black)
g.drawString("A test string to print.",20,20)
g.drawString(new BasicString(1.0f))
g.drawLine(20,200,20,20)
```

这会将颜色设置为黑色，绘制一个 String，然后再次将 Stroke 设为细线，并绘制一条从与 String 相同位置向左延伸的线。添加此代码后的结果如图 12.5 所示。从中可以看出，String 的位置不像大多数形状那样是左上角。对于 String，如果文本要写在横线纸上，位置将是底行的开头。因此，像 "g" 和 "p" 这样的字母会低于 y 坐标，但大部分文本在其上方。所有内容都位于 x 坐标的右侧。

![](img/ac77fa5629f6b6775571d77945ea990e_327_0.png)

图 12.5：将 String 写入图形的简单示例。

你可以通过调用 setFont 方法来更改使用的 Font。该方法接受一个 java.awt.Font 类型的单个参数。要构建一个 Font，我们只需调用 new Font(name:String, style:Int, size:Int)。名称可以是机器上安装的任何有效 Font。一个潜在问题是，如果程序在不同的计算机上运行，你可能没有相同的字体。为保险起见，Font 类中提供了一些默认值。

- Font.DIALOG
- Font.DIALOG_INPUT
- Font.MONOSPACED
- Font.SANS_SERIF
- Font.SERIF

style 参数可以由以下值组成。

- Font.BOLD
- Font.ITALIC
- Font.PLAIN

你可以使用按位或 | 将这些组合起来，这在 4.5 节中讨论过。大小应为磅值。

在绘制图形时面临的挑战之一是弄清楚绘制时 String 会有多大。做到这一点的最简单方法是使用 Font 类型的 `getStringBounds(str: String, frc: java.awt.font.FontRenderContext)` 方法。如果你不是在制作特殊的 Font，可以在 Graphics2D 对象上调用 `getFont()` 方法来获取当前使用的 Font。获取 `FontRenderContext` 的最简单方法是在 Graphics2D 对象上调用 `getFontRenderContext()`。获取边界将返回一个 `Rectangle2D`，它将界定 String 的绘制区域。你可以获取该矩形的位置、宽度和高度，以确定想要将 String 放置在何处，使其居中或实现你想要的任何效果。

## 12.2.2.4 裁剪

通常，你绘制到 Graphics2D 的内容会被其绘制源的边缘截断。到目前为止，该边缘将是 Panel 的范围。它也可能是图像的边界，我们将在 12.3 节中看到。但是，有时你希望将边界人为地裁剪到更小的区域。例如，当你绘制的 Strings 或图像大于在显示中为其分配的区域时。与其让它们“泄漏”到其他区域，不如将它们裁剪掉。在 Java2D 中，你可以使用 setClip 方法将裁剪区域设置为任何 Shape 对象。这为你提供了很大的灵活性。大多数时候你可能希望裁剪到一个矩形，但你也可以使用 Ellipse2D、RoundRectangle2D，甚至像 Area 这样更复杂的东西。

在绘制同一图像时移动裁剪区域可以产生一些有趣的效果。如果裁剪区域是一个圆，看起来就像在移动聚光灯。更复杂的裁剪区域可以产生其他类似类型的效果。

## 12.2.2.5 变换

我们将考虑的最后一个设置是变换。下一节完全专门讨论变换主题，因此这将是简要介绍。当你在 Graphics2D 对象上设置变换时，它将影响随后绘制的所有元素，包括 Strings 和图像。变换可以简单到移动事物或旋转元素，也可以是更复杂的组合。使用变换的一个简单示例是编写方向不是从左到右的文本。

## 12.2.3 仿射变换

正如刚才提到的，你绘制到 Graphics2D 对象的内容可以通过变换进行更改。更具体地说，它们可以在经过仿射变换后绘制。Java2D 定义了 java.awt.geom.AffineTransform 类型来表示这些。仿射变换是保持平行线的变换。因此，如果两条线在应用变换前是平行的，那么应用变换后它们也必须是平行的。隐含的意思是线条也会被保留。有四种基本的仿射变换类型。

- 平移
- 旋转
- 缩放
- 剪切

