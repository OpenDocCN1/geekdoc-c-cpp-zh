

- d) Graphics 方法 setFont 用于为文本字段设置字体。
- e) 如果列表中的项目多于可显示的项目，JList 会显示滚动条。
- f) Mouse 对象具有一个名为 mouseDragged 的方法。

## 14.6 判断每个陈述是真是假。如果为假，请解释原因。

- a) JPanel 是 JComponent。
- b) JPanel 是 Component。
- c) JLabel 是 Container。
- d) JList 是 JPanel。
- e) AbstractButton 是 JButton。
- f) JTextField 是 Object。
- g) ButtonGroup 是 JComponent 的子类。

## 14.7 找出以下每行代码中的任何错误，并解释如何更正。

- a) import javax.swing.JFrame
- b) pane1Object.GridLayout( 8, 8 ); // set GridLayout
- c) container.setLayout( new FlowLayout( FlowLayout.DEFAULT ) );
- d) container.add( eastButton, EAST ); // BorderLayout

## 14.8 创建以下 GUI。您无需提供任何功能。

![](img/7bdfb16b216e105fe58410de9f72b932_663_0.png)

## 14.9 创建以下 GUI。您无需提供任何功能。

![](img/7bdfb16b216e105fe58410de9f72b932_663_1.png)

## 14.10 创建以下 GUI。您无需提供任何功能。

![](img/7bdfb16b216e105fe58410de9f72b932_663_2.png)

## 14.11 创建以下 GUI。您无需提供任何功能。

![](img/7bdfb16b216e105fe58410de9f72b932_663_3.png)

## 14.12（温度转换）编写一个温度转换应用程序，用于将华氏温度转换为摄氏温度。应从键盘（通过 JTextField）输入华氏温度。应使用 JLabel 显示转换后的温度。使用以下公式进行转换：

```
Celsius = 5 / 9 * ( Fahrenheit - 32 )
```

## 14.13（温度转换修改）通过添加开尔文温标来增强练习 14.12 的温度转换应用程序。应用程序还应允许用户在任何两个温标之间进行转换。使用以下公式进行开尔文与摄氏度之间的转换（除了练习 14.12 中的公式）：

```
Kelvin = Celsius + 273.15
```

## 14.14（猜数字游戏）编写一个应用程序来玩“猜数字”游戏，具体如下：您的应用程序通过在 1–1000 范围内随机选择一个整数来选择要猜的数字。然后，应用程序在标签中显示以下内容：

```
I have a number between 1 and 1000. Can you guess my number?
Please enter your first guess.
```

应使用 JTextField 来输入猜测。每次输入猜测时，背景颜色应变为红色或蓝色。红色表示用户正在变“热”，蓝色表示变“冷”。JLabel 应显示“太高”或“太低”以帮助用户锁定目标。当用户猜对答案时，应显示“正确！”，并将用于输入的 JTextField 更改为不可编辑。应提供一个 JButton 以允许用户再次玩游戏。单击 JButton 时，应生成一个新的随机数，并将输入的 JTextField 更改为可编辑。

## 14.15（显示事件）在应用程序执行期间显示所发生的事件通常很有用。这可以帮助您了解事件发生的时间以及事件的生成方式。编写一个应用程序，使用户能够生成和处理本章讨论的每个事件。应用程序应提供来自 ActionListener、ItemListener、ListSelectionListener、MouseListener、MouseMotionListener 和 KeyListener 接口的方法，以在事件发生时显示消息。使用方法 toString 将每个事件处理程序中接收到的事件对象转换为可显示的字符串。方法 toString 创建一个包含事件对象中所有信息的字符串。

## 14.16（基于 GUI 的骰子游戏）修改第 6.10 节的应用程序，以提供一个 GUI，使用户能够单击 JButton 来掷骰子。应用程序还应显示四个 JLabel 和四个 JTextField，每个 JTextField 对应一个 JLabel。应使用 JTextField 显示每次掷骰后每个骰子的值以及骰子的总和。当用户在第一次掷骰时既没有赢也没有输时，点数应显示在第四个 JTextField 中，并且应继续显示直到游戏失败。

## (Optional) GUI 和图形案例研究：扩展界面

## 14.17（交互式绘图应用程序）在本练习中，您将实现一个 GUI 应用程序，该应用程序使用 GUI 和图形案例研究练习 10.2 中的 MyShape 层次结构来创建交互式绘图应用程序。您将为 GUI 创建两个类，并提供一个启动应用程序的测试类。MyShape 层次结构的子类不需要任何其他更改。

首先要创建的类是名为 DrawPanel 的 JPanel 子类，它表示用户绘制形状的区域。DrawPanel 类应具有以下实例变量：

- a) 类型为 MyShape 的数组，将存储用户绘制的所有形状。
- b) 整数 shapeCount，用于计算数组中的形状数量。
- c) 整数 shapeType，用于确定要绘制的形状类型。
- d) MyShape currentShape，表示用户正在绘制的当前形状。
- e) Color `currentColor`，表示当前绘图颜色。
- f) 布尔值 `filledShape`，用于确定是否绘制填充形状。
- g) `JLabel statusLabel`，表示状态栏。状态栏将显示当前鼠标位置的坐标。

### DrawPanel 类还应声明以下方法：

- a) 重写方法 `paintComponent` 以绘制数组中的形状。使用实例变量 `shapeCount` 确定要绘制多少个形状。方法 `paintComponent` 还应调用 `currentShape` 的 draw 方法，前提是 `currentShape` 不为 null。
- b) 为 `shapeType`、`currentColor` 和 `filledShape` 提供设置方法。
- c) 方法 `clearLastShape` 应通过递减实例变量 `shapeCount` 来清除最后绘制的形状。确保 `shapeCount` 永远不小于零。
- d) 方法 `clearDrawing` 应通过将 `shapeCount` 设置为零来删除当前绘图中的所有形状。

方法 `clearLastShape` 和 `clearDrawing` 应调用 `repaint`（从 `JPanel` 继承）来刷新 `DrawPanel` 上的绘图，以指示系统应调用方法 `paintComponent`。

`DrawPanel` 类还应提供事件处理，以使用户能够使用鼠标进行绘图。创建一个单一的内部类，该类既扩展 `MouseAdapter` 又实现 `MouseMotionListener`，以在一个类中处理所有鼠标事件。

在内部类中，重写方法 `mousePressed`，使其将 `currentShape` 赋值为由 `shapeType` 指定类型的新形状，并将两个点都初始化为鼠标位置。接下来，重写方法 `mouseReleased` 以完成当前形状的绘制并将其放入数组中。将 `currentShape` 的第二个点设置为当前鼠标位置，并将 `currentShape` 添加到数组中。实例变量 `shapeCount` 确定插入索引。将 `currentShape` 设置为 null 并调用方法 `repaint` 以使用新形状更新绘图。

重写方法 `mouseMoved` 以设置 `statusLabel` 的文本，使其显示鼠标坐标——这将在用户在 `DrawPanel` 内移动（但不拖动）鼠标时，每次都用坐标更新标签。接下来，重写方法 `mouseDragged`，使其将 `currentShape` 的第二个点设置为当前鼠标位置并调用方法 `repaint`。这将允许用户在拖动鼠标时看到形状。另外，在 `mouseDragged` 中使用鼠标的当前位置更新 `JLabel`。

为 `DrawPanel` 创建一个接受单个 `JLabel` 参数的构造函数。在构造函数中，将 `shapeCount` 初始化为 0，向参数传递 `null`。还将数组 `shapes` 初始化为 100 个条目，将 `currentShape` 设置为 null，将 `shapeType` 设置为表示线条的值，将 `currentColor` 初始化为 null 并将 `currentColor` 设置为 `Color.BLACK`。构造函数随后应将 `DrawPanel` 的背景颜色设置为 `Color.WHITE` 并注册 `MouseListener` 和 `MouseMotionListener`，以便 `JPanel` 正确处理鼠标事件。

接下来，创建一个名为 `DrawFrame` 的 `JFrame` 子类，它提供一个 GUI，使用户能够控制绘图的各个方面。对于 `DrawFrame` 的布局，我们建议使用 `BorderLayout`，组件位于 `NORTH` 区域，主绘图面板位于 `CENTER` 区域，状态栏位于 `SOUTH` 区域，如图 14.49 所示。在顶部面板中，创建下面列出的组件。每个组件的事件处理程序都应调用 `DrawPanel` 类中的相应方法。

- a) 一个用于撤销最后绘制形状的按钮。
- b) 一个用于清除绘图中所有形状的按钮。
- c) 一个用于从 13 种预定义颜色中选择颜色的组合框。
- d) 一个用于选择要绘制形状的组合框。
- e) 一个复选框，用于指定形状是否应填充或未填充。

在 `DrawFrame` 的构造函数中声明和创建界面组件。您需要在创建 `DrawPanel` 之前创建状态栏 `JLabel`，以便可以将 `JLabel` 作为参数传递给 `DrawPanel` 的构造函数。最后，创建一个测试类来初始化并显示 `DrawFrame` 以执行应用程序。

