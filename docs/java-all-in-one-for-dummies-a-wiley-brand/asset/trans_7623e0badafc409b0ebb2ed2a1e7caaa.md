

box1.add(new JButton("Cancel"));
box1.add(new JButton("Close"));

Box 布局的真正威力在于其对 struts、rigid areas 和 glue 的使用：

- Struts: 撑条在组件之间插入指定大小的空间。你可以通过调用 createHorizontalStrut 或 createVerticalStrut 方法来创建撑条，具体取决于你想创建哪种类型的撑条。

Suppose that you want the three buttons in the preceding example to be separated by 20 pixels, and you want 20 pixels of blank space on either end of the box as well. This code does the trick:

```
Box box1 = Box.createHorizontalBox();
box1.add(Box.createHorizontalStrut(20));
box1.add(new JButton("Accept"));
box1.add(Box.createHorizontalStrut(20));
box1.add(new JButton("Cancel"));
box1.add(Box.createHorizontalStrut(20));
box1.add(new JButton("Close"));
box1.add(Box.createHorizontalStrut(20));
```

- Rigid areas: 刚性区域类似于撑条，但它同时在水平和垂直方向上间隔组件，如本示例所示：

```
box1.add(new JButton("Accept"));
box1.add(Box.createRigidArea(new Dimension(20, 40)));
box1.add(new JButton("Cancel"));
```

这里我使用一个 20×40 像素的刚性区域来分隔 Accept 按钮和 Cancel 按钮。此刚性区域的一个副作用是，它将盒子本身的高度增加到 40 像素。按钮上下方会留出空白空间。

- Glue: 胶水类似于撑条，但它会在盒子自身范围内尽可能将组件推开。这段代码使用胶水，根据盒子的宽度将第三个按钮尽可能远离前两个按钮：

```
Box box1 = Box.createHorizontalBox();
box1.add(Box.createHorizontalStrut(20));
box1.add(new JButton("Accept"));
box1.add(Box.createRigidArea(new Dimension(20, 40)));
box1.add(new JButton("Cancel"));
box1.add(Box.createHorizontalGlue()));
box1.add(new JButton("Close"));
box1.add(Box.createHorizontalStrut(20));
```

如果将此 Box 布局添加到框架的 South 区域，按钮将如图 5-4 所示。

![](img/a7a3ea72276c112c1453bb006c12f3e8_682_0.png)

## 图 5-4：使用 Box 布局排列按钮。

## 使用 Grid 布局

Grid 布局专为那些需要固定数量组件、且所有组件大小相等并按网格排列的面板而设计。你可能不会频繁使用 Grid 布局，但如果需要创建类似计算器或电话的界面，这个布局管理器正是你所需要的。

表 5-4 列出了 GridLayout 类的构造函数，用于创建网格布局。

| 构造函数 | 说明 |
| :--- | :--- |
| `GridLayout()` | 创建一个将组件排列在单行中的网格布局。此构造函数等效于 GridLayout(1, 0)。 |
| `GridLayout(int rows, int columns)` | 创建具有指定行数和列数的网格布局。如果其中一个参数为 0，则网格会扩展以填充所需的行数或列数。（两个参数都不能指定为 0。） |
| `GridLayout(int rows, int columns, int hgap, int vgap)` | 创建具有指定行数和列数的网格布局，行和列之间带有指定大小的间隔。 |

要创建使用 Grid 布局的面板，请调用 GridLayout 构造函数来指定网格的大小。其中一个参数可以是 0，以允许网格扩展到容纳你添加到面板中的所有组件所需的任意行数或列数。

以下代码创建一个类似电话的 Grid 布局面板（如本章前面所示的图 5-1）：

```java
JPanel panel = new JPanel();
panel.setLayout(new GridLayout(0,3));

panel.add(new JButton("7"));
panel.add(new JButton("8"));
panel.add(new JButton("9"));
panel.add(new JButton("4"));
panel.add(new JButton("5"));
panel.add(new JButton("6"));
panel.add(new JButton("1"));
panel.add(new JButton("2"));
panel.add(new JButton("3"));
panel.add(new JButton("*"));
panel.add(new JButton("0"));
panel.add(new JButton("#"));
```

当你向使用 Grid 布局的面板添加组件时，组件会逐行放入网格单元格中，每行从左到右依次排列。每行填满后，就会开始新的一行。

## 使用 GridBag 布局

GridBag 布局管理器是你用来布局复杂面板时最可能使用的一个。与 Grid 布局管理器类似，GridBag 允许你将面板划分为网格，但该网格具有以下特殊功能：

- 行和列不必大小相同。相反，GridBag 会根据你添加到面板中的组件自动调整每列的宽度和每行的高度。
- 你可以指定每个组件应放置在哪个单元格中，并可以控制每个组件在面板中的位置。
- 你可以创建跨越多行或多列的组件，例如宽两列的按钮或高四行的列表框。
- 如果组件不足以填充分配给它的整个区域，你可以指示 GridBag 将组件拉伸以填充其分配的整个空间。你可以指定此拉伸在水平方向、垂直方向或两个方向上进行。
- 如果组件未填充其分配的区域，你可以告诉 GridBag 布局管理器你希望组件在区域内如何定位——例如，左对齐或右对齐。

以下部分将详细介绍使用 GridBag 布局的方方面面。

## 绘制计划草图

在创建 GridBag 面板之前，你应该绘制一张草图，展示你希望组件在面板中如何显示。然后将面板切分为行和列，并从左上角开始以零为起点对行和列进行编号。图 5-5 显示了这样一张草图，由我亲手绘制。

![](img/a7a3ea72276c112c1453bb006c12f3e8_684_0.png)

在绘制好面板草图后，列出组件、它们在网格上的 x 和 y 坐标、对齐方式，以及每个组件是否跨越多行或多列。以下是一个示例：

| 组件 | x | y | 对齐方式 | 跨度 |
|---|---|---|---|---|
| 标签 "姓名" | 0 | 0 | 右 | |
| 标签 "电话" | 0 | 1 | 右 | |
| 标签 "地址" | 0 | 2 | 右 | |
| 姓名文本字段 | 1 | 0 | 左 | 2 |
| 电话文本字段 | 1 | 1 | 左 | |
| 地址文本字段 | 1 | 2 | 左 | |
| 大小框 | 0 | 3 | 左 | |
| 样式框 | 1 | 3 | 左 | |
| 配料框 | 2 | 3 | 左 | |
| 按钮框 | 2 | 4 | 右 | |

在布置好网格后，你可以编写代码，将每个组件放置到其正确位置。

### 向 GridBag 布局添加组件

在使用 GridBag 布局向面板添加组件之前，必须将 GridBag 指定为面板的布局管理器。方法是调用 setLayout 方法，并将一个新的 GridBagLayout 对象作为参数传递，如下所示：

```
JPanel panel = new JPanel();
panel.setLayout(new GridBagLayout());
```

当面板使用 GridBag 布局时，add 方法接受两个参数：要添加的组件和一个 GridBagConstraints 对象，用于指定在网格中放置组件的位置。使用 GridBag 布局的诀窍在于弄清楚如何设置 GridBagConstraints 值，以便将每个组件放置到你想要的位置。表 5-5 列出了 GridBagConstraints 类的字段。

| 字段 | 说明 |
|---|---|
| int gridx | 组件的 x 位置。 |
| int gridy | 组件的 y 位置。 |
| int gridwidth | 组件跨越的列数。默认值为 1。 |
| int gridheight | 组件跨越的行数。默认值为 1。 |
| double weightx | 一个值，用于向网格布局提示如何分配组件宽度的空间。 |
| double weighty | 一个值，用于向网格布局提示如何分配组件高度的空间。 |
| Insets insets | 一个 Insets 对象，指示围绕每个组件使用多少空间作为填充。Insets 类有一个简单的构造函数：Insets(int top, int left, int bottom, int right)。 |
| int anchor | 一个常量，指示如果组件未填充空间则应将其放置在何处。值可以是 GridBagConstraints 类的以下任意字段：CENTER、NORTH、NORTHEAST、EAST、SOUTHEAST、SOUTH、SOUTHWEST、WEST 和 NORTHWEST。 |
| int fill | 一个常量，指示是否拉伸对象以填充可用空间。值可以是 GridBagConstraints 类的以下任意字段：NONE、HORIZONTAL、VERTICAL 或 BOTH。 |

