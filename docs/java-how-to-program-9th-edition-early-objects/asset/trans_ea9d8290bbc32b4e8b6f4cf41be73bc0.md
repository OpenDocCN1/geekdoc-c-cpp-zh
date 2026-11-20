

方法应简单地调用 paint()。在你的类中声明一个名为 timer 的 Timer 类型实例变量。在你的类的构造函数中，编写以下语句：
timer = new Timer(1000, this);
timer.start();

这将创建 Timer 类的一个实例，该实例将每 1000 毫秒（即每秒）调用此对象的 actionPerformed 方法。

15.20（随机行数屏幕保护程序）修改你对练习 15.19 的解决方案，使用户能够输入在应用程序清除自身并重新开始绘制线条之前应绘制的随机线条数量。使用 TextField 获取该值。用户应能够在程序执行期间随时向 JTextField 中输入新数字。使用内部类为 JTextField 执行事件处理。

15.21（带形状的屏幕保护程序）修改你对练习 15.19 的解决方案，使其使用随机数生成来选择要显示的不同形状。使用 Graphics 类的方法。

15.22（使用 Java 2D API 的屏幕保护程序）修改你对练习 15.21 的解决方案，以使用 Java 2D API 的类和绘图功能。绘制矩形和椭圆等形状，并使用随机生成的渐变。使用 GradientPaint 类生成渐变。

15.23（海龟图形）修改你对练习 7.21—海龟图形—的解决方案，以使用 TextFields 和 JButtons 添加图形用户界面。绘制线条而不是星号 (*)。当海龟图形程序指定移动时，将位置数转换为屏幕上的像素数，方法是将位置数乘以 10（或你选择的任何值）。使用 Java 2D API 功能实现绘图。

15.24（骑士巡游）生成骑士巡游问题（练习 7.22、练习 7.23 和练习 7.26）的图形版本。每走一步，棋盘上的相应单元格应更新为正确的步数。如果程序的结果是完整巡游或封闭巡游，程序应显示适当的消息。如果愿意，可使用 Timer 类（参见练习 15.19）来帮助为骑士巡游制作动画。

15.25（乌龟和野兔）生成乌龟和野兔模拟（练习 7.28）的图形版本。通过绘制从窗口左下角延伸到右上角的圆弧来模拟山脉。乌龟和野兔应沿山赛跑。实现图形输出，以便在每一步都准确地在圆弧上打印乌龟和野兔。[提示：将赛跑长度从 70 扩展到 800，以便为自己提供更大的图形区域。]

15.26（绘制螺旋线）编写一个应用程序，使用 Graphics 方法 drawPolyline 绘制一个类似于图 15.33 所示的螺旋线。

![](img/7bdfb16b216e105fe58410de9f72b932_706_0.png)

图 15.33 | 使用方法 drawPolyline 绘制的螺旋线。

15.27（饼图）编写一个程序，输入四个数字并将它们绘制为饼图。使用 Arc2D.Double 类和 Graphics2D 类的 fill 方法执行绘图。为饼图的每一块绘制不同的颜色。

15.28（选择形状）编写一个应用程序，允许用户从 JComboBox 中选择一个形状，并在 paintComponent 方法中以随机位置和尺寸绘制它 20 次。JComboBox 中的第一个项目应为默认形状，即首次调用 paintComponent 时显示的形状。

15.29（随机颜色）修改练习 15.28，以随机选定的颜色绘制每个随机大小的 20 个形状。在颜色数组中使用所有 13 个预定义的 Color 对象。

15.30（JColorChooser 对话框）修改练习 15.28，允许用户从 JColorChooser 对话框中选择应绘制形状的颜色。

## （可选）GUI 和图形案例研究：添加 Java 2D

15.31 Java 2D 引入了许多用于创建独特且令人印象深刻的图形的新功能。我们将把这些功能的一个小子集添加到你在练习 14.17 中创建的绘图应用程序中。在此版本中，你将使用户能够为填充形状指定渐变，并更改绘制线条和形状轮廓的描边特征。用户将能够选择构成渐变的颜色，并设置描边的宽度和虚线长度。

首先，你必须更新 MyShape 层次结构以支持 Java 2D 功能。在 MyShape 类中进行以下更改：

- a) 将抽象方法 draw 的参数类型从 Graphics 更改为 Graphics2D。
- b) 将所有 Color 类型的变量更改为 Paint 类型，以启用对渐变的支持。[注意：回想一下，Color 类实现了 Paint 接口。]
- c) 在 MyShape 类中添加一个 Stroke 类型的实例变量，并在构造函数中添加一个 Stroke 参数来初始化新的实例变量。默认描边应为 BasicStroke 类的一个实例。

类 MyLine、MyBoundedShape、MyOval 和 MyRectangle 各自应在其构造函数中添加一个 Stroke 参数。在 draw 方法中，每个形状在绘制或填充形状之前应设置 Paint 和 Stroke。由于 Graphics2D 是 Graphics 的子类，我们可以继续使用 Graphics 方法 drawLine、drawOval、fillOval 等来绘制形状。调用这些方法时，它们将使用指定的 Paint 和 Stroke 设置绘制相应的形状。

接下来，你将更新 MyPanel 以处理 Java 2D 功能。将所有颜色变量更改为首先声明一个 Stroke 类型的实例变量 currentStroke 并为其提供一个 set 方法。更新所有单独的形状构造函数以包含 Paint 和 Stroke 参数。在 paintComponent 方法中，使用类型为 graphic2D 的 Graphics2D 引用，并在每次调用 MyShape 方法 draw 时使用 Graphics2D 引用。

接下来，使新的 Java 2D 功能可以从 GUI 访问。创建一个用于设置 Java 2D 选项的 GUI 组件 JPanel。将这些组件添加到 DrawFrame 顶部，位于当前包含标准形状控件的面板下方（参见图 15.34）。这些 GUI 组件应包括：

- a) 一个复选框，用于指定是否使用渐变进行绘制。
- b) 两个 JButton，每个都显示一个 JColorChooser 对话框，以允许用户选择渐变中的第一种和第二种颜色。（这些将替换练习 14.17 中用于选择颜色的 JComboBox。）
- c) 一个用于输入 Stroke 宽度的文本字段。
- d) 一个用于输入 Stroke 虚线长度的文本字段。
- e) 一个用于选择是绘制虚线还是实线的复选框。

如果用户选择使用渐变进行绘制，则将 DrawPanel 上的 Paint 设置为用户选择的两种颜色的渐变。表达式

![](img/7bdfb16b216e105fe58410de9f72b932_708_0.png)

图 15.34 | 使用 Java 2D 进行绘图。

```
new GradientPaint(0, 0, color1, 50, 50, color2, true)
```

创建一个 GradientPaint，它每 50 像素从左上角循环到右下角。变量 color1 和 color2 表示用户选择的颜色。如果用户不选择使用渐变，则只需将 DrawPanel 上的 Paint 设置为用户选择的第一种颜色。

对于描边，如果用户选择实线，则使用表达式

```
new BasicStroke(width, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND)
```

其中变量 width 是用户在行宽文本字段中指定的宽度。如果用户选择虚线，则使用表达式

```
new BasicStroke(width, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND, 30, dashes, 0)
```

其中 width 同样是行宽字段中的宽度，而 dashes 是一个具有一个元素的数组，其值是虚线长度字段中指定的长度。在 DrawPanel 中创建形状时，应将 Paint 和 Stroke 对象传递给形状对象的构造函数。

## 让与众不同

### 15.32（面向低视力人士的大字显示）

互联网对所有人（无论是否有残障）的普及正变得越来越重要，因为这些工具在我们的个人和商业生活中扮演着越来越重要的角色。根据世界卫生组织（www.who.int/mediacentre/factsheets/fs282/en/）最近的一项估计，全球有 1.24 亿人患有低视力。要了解更多关于低视力的信息，请查看 www.webaim.org/simulations/lowvision.php 上的基于 GUI 的低视力模拟。低视力人士在阅读电子文档和网页时可能更喜欢选择字体和/或更大的字体大小。Java 有五个内置的“逻辑”字体，保证在任何 Java 实现中都可用，包括 Serif、Sans-serif 和 Monospaced。编写一个 GUI 应用程序，提供一个 TextArea，用户可以在其中输入文本。允许用户从 JComboBox 中选择 Serif、Sans-serif 或 Monospaced。提供一个粗体 JCheckBox，如果选中，则使文本加粗。包括“增加字体大小”和“减少字体大小”按钮，允许用户分别每次将字体大小调大或调小 1 磅。起始字体大小为 18 磅。出于本练习的目的，将 JComboBox、JButtons 和 JCheckBox 上的字体大小设置为 20 磅，以便低视力人士能够阅读上面的文本。

