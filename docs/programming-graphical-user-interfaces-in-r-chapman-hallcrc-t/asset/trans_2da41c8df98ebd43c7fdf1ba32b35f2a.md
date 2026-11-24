

![](img/b954c997605e3b9e63bd4fa3699aae4a_258_0.png)

图 13.1: 一个模拟 GUI，展示 Qt 提供的各种布局管理器。

```cpp
grid_layout$addWidget(fake_table, row=0, column=0,
                      rowspan=1, colspan=1)
grid_layout$addWidget(notebook, 0, 1)
grid_layout$addLayout(button_layout, 1, 1)
```

接下来，我们构建按钮并将它们添加到框中，在最后两个按钮之间留出 12 像素的空间。

```cpp
b <- sapply(c("OK", "Cancel", "Help"),
            function(i) Qt$QPushButton(i))
button_layout$setDirection(Qt$QBoxLayout$RightToLeft)
button_layout$addStretch(1L)    # stretch
button_layout$addWidget(b$OK)
button_layout$addWidget(b$Cancel)
button_layout$addSpacing(12L)   # spacing
button_layout$addWidget(b$Help)
```

我们添加了一个伸缩项，它很像弹簧，用于将按钮紧贴框的右侧。在“Cancel”和“Help”按钮之间插入了固定的 12 像素空间。

接下来构建带有单个页面的笔记本小部件：

```cpp
notebook_page <- Qt$QWidget()
notebook$addTab(notebook_page, "Tab label")
notebook$setTabToolTip(0, "A notebook page with a form")
```

表单布局允许我们创建标准化的表单，每行包含一个标签和一个小部件。虽然这可以使用网格布局来完成，但使用表单布局更方便，并允许 Qt 根据底层操作系统对页面进行样式设置。我们在笔记本页面中放置一个表单布局并填充它：

```cpp
form_layout <- Qt$QFormLayout()
notebook_page$setLayout(form_layout)
l <- apply(c("name", "rank", "snumber"), Qt$QLineEdit)
form_layout$addRow("Name", l$name)
form_layout$addRow("Rank", l$rank)
form_layout$addRow("Serial number", l$snumber)
```

每次 addRow 调用都会添加一个标签和一个相邻的输入小部件，在这里是一个文本输入框。

这结束了我们对 Qt 布局的简要演示。我们使用了框布局、网格布局和表单布局管理器构建了一个典型应用程序布局的模型。

## 13.1 布局基础

## 添加和操作子组件

我们将使用水平框布局 QHBoxLayout 来演示 Qt 中布局的基础知识：

```cpp
layout <- Qt$QHBoxLayout()
```

QHBoxLayout 与其他所有布局一样，派生自 QLayout 基类。特定于框布局的详细信息将在第 13.2 节中介绍。

布局不是小部件。相反，布局被设置在小部件上，小部件将其子项的布局委托给布局对象：

```cpp
widget <- Qt$QWidget()
widget$setLayout(layout)
```

子小部件通过 addWidget 方法添加到容器中：

```cpp
layout$addWidget(Qt$QPushButton("Push Me"))
```

除了添加子小部件外，我们还可以通过调用 addLayout 来嵌套子布局。

在内部，布局将子组件存储为 QLayoutItem 类的项。给定索引（从 0 开始）处的项由 itemAt 方法返回。我们获取布局中的第一个项：

```cpp
item <- layout$itemAt(0)
```

通过在项上调用 widget 方法来检索实际子小部件：

```cpp
button <- item$widget()
```

Qt 提供了 removeItem 和 removeWidget 方法，用于从布局中移除项或小部件：

```cpp
layout$removeWidget(button)
```

尽管小部件不再由布局管理，但其父小部件保持不变。只要小部件有父级，它就不会被销毁（从内存中移除）。因此，要销毁小部件，我们应该使用 setParent 将小部件的父级设置为 NULL：

```cpp
button$setParent(NULL)
```

## 大小和空间协商

分配给子小部件的空间取决于多个因素。Qt 布局文档很好地概述了步骤：1

- 1. 所有小部件最初将根据其 sizePolicy 和 sizeHint 分配一定量的空间。
- 2. 如果任何小部件设置了大于零的伸缩因子，则它们将按伸缩因子的比例分配空间。
- 3. 如果任何小部件的伸缩因子设置为零，则只有在没有其他小部件需要空间时，它们才会获得更多空间。在这些小部件中，空间首先分配给具有扩展大小策略的小部件。
- 4. 分配给任何小部件的空间少于其最小大小（或如果未指定最小大小，则为最小大小提示）的小部件，将分配其所需的最小大小。（小部件不必具有最小大小或最小大小提示，在这种情况下，伸缩因子是其决定因素。）
- 5. 分配给任何小部件的空间超过其最大大小的小部件，将分配其所需的最大大小空间。（小部件不必具有最大大小，在这种情况下，伸缩因子是其决定因素。）

每个小部件都会通过 sizeHint 方法/属性向布局返回一个大小提示。大小提示的解释取决于 sizePolicy 属性。大小策略是 QSizePolicy 类的一个对象。

<http://doc.qt.nokia.com/4.7/layout.html>

表 13.1: QSizePolicy 的可能大小策略

| 策略 | 含义 |
|---|---|
| Fixed | 精确要求大小提示 |
| Minimum | 将大小提示视为最小值，允许扩展 |
| Maximum | 将大小提示视为最大值，允许收缩 |
| Preferred | 请求大小提示，但允许扩展或收缩 |
| Expanding | 类似于 Preferred，但小部件希望尽可能多地获取空间 |
| MinimumExpanding | 类似于 Minimum，但小部件希望尽可能多地获取空间 |
| Ignored | 忽略大小提示，并请求尽可能多的空间 |

它为垂直和水平方向分别包含一个来自 QSizePolicy 枚举的策略值。如果在小部件上设置了布局，则小部件将从布局继承其大小策略。可能的大小策略在表 13.1 中列出。

以 QPushButton 为例。惯例是按钮允许水平扩展，但不允许垂直扩展。它还需要足够的空间来显示其完整的标签。因此，QPushButton 实例根据标签尺寸返回一个大小提示，并将其垂直和水平策略分别设置为 Fixed 和 Minimum。我们可以完全阻止按钮扩展：

```cpp
button <- Qt$QPushButton("No expansion")
button$setSizePolicy(vertical = Qt$QSizePolicy$Fixed,
horizontal = Qt$QSizePolicy$Fixed)
```

因此，大小行为在很大程度上是小部件或其布局（如果有）固有的，而不是任何父布局参数。这与 GTK+ 有重大区别，在 GTK+ 中，小部件只能请求最小大小，其他一切都取决于父容器小部件。Qt 的方法似乎更有助于鼓励特定类型小部件的布局行为的一致性。

大多数小部件试图填充分配的空间；然而，这并不总是合适的，例如标签的情况。在这种情况下，小部件不会扩展，并且需要在其空间内对齐。默认情况下，小部件是居中的。我们可以通过 setAlignment 方法控制小部件的对齐方式。例如，我们通过以下方式将标签对齐到布局的左侧：

```cpp
label <- Qt$QLabel("Label")
layout$addWidget(label)
layout$setAlignment(label, Qt$Qt$AlignLeft)
```

对齐也可以是顶部、底部和右侧。对齐值是标志，可以用 | 组合以指定垂直和水平对齐。

布局中每个单元格之间的间距在 spacing 属性中。以下请求五像素的空间：

```cpp
layout$spacing <- 5L
```

## 13.2 框布局

框布局将子小部件排列得好像它们被装入一个水平或垂直方向的框中。QHBoxLayout 类实现水平布局，而 QVBoxLayout 提供垂直布局。这两个类都扩展了 QBoxLayout 类，其中记录了大部分功能。我们创建一个水平布局并将其放置在窗口中：

```cpp
hbox <- Qt$QHBoxLayout()
widget <- Qt$QWidget()
widget$setLayout(hbox)
```

子小部件通过 addWidget 方法添加到框容器中：

```cpp
buttons <- sapply(letters[1:3], Qt$QPushButton)
sapply(buttons, hbox$addWidget)
```

direction 属性指定小部件添加到布局的方向。默认情况下，这是从左到右（对于垂直框，则是从上到下）。

框布局的 addWidget 方法接受两个可选参数：伸缩因子和对齐方式。当小部件扩展时，伸缩因子按比例分配空间。2 但是，请记住，小部件的大小策略和提示可以改变伸缩因子的效果。子项添加后，可以使用 setStretchFactor 修改伸缩因子：

```cpp
hbox$setStretchFactor(buttons[[1]], 2.0)
```

如果布局后来水平增长，第一个按钮将以其他按钮两倍的速率增长（伸缩）。

2 对于熟悉 GTK+ 的人来说，伸缩因子 0 和 1 之间的区别大致相当于 gtkBoxPackStart 的 expand 参数值为“FALSE”和“TRUE”之间的区别。

