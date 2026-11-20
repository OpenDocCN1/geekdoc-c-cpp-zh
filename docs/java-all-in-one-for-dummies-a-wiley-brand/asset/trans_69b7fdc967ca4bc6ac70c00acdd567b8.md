

| 方法 | 描述 |
|---|---|
| void append(String text) | 将指定文本添加到文本区域文本值的末尾。 |
| int getLineCount() | 获取当前文本值中的行数。 |
| String getText() | 获取字段中输入的文本值。 |
| void insert(String str, int pos) | 在指定位置插入指定文本。 |
| void requestFocus() | 请求将焦点移动到此文本字段。 |
| void replaceRange(String str, int start, int end) | 用新指定的文本替换由起始和结束位置指示的文本。 |
| void setColumns(int cols) | 设置文本区域的宽度（但在构造函数中这样做更好）。 |
| void setEditable(boolean value) | 如果为 false，则使字段只读。 |
| void setLineWrap(boolean value) | 如果为 true，当文本不适合一行时换行。 |
| void setText(String text) | 设置字段的文本值。 |
| void setToolTipText(String text) | 设置当用户将鼠标指针悬停在文本字段上几秒钟时显示的工具提示文本。 |
| void setWrapStyleWord(boolean value) | 如果为 true，则在单词边界处换行。 |

要获取用户在文本区域中输入的文本，请使用 getText 方法。以下是操作监听器中从文本区域检索文本的方法：

```
public void buttonOKClicked()
{
   String text = textNovel.getText();
   if (text.contains("All work and no play"))
   {
      JOptionPane.showMessageDialog(textNovel,
         "Can't you see I'm working?",
         "Going Crazy",
         JOptionPane.ERROR_MESSAGE);
   }
}
```

如果文本包含字符串 All work and no play，则会显示一个消息框。

请注意，除了 `getText` 方法之外，`JTextArea` 类还有方法可让你将文本添加到文本区域当前值的末尾（append）、将文本插入值的中间（insert）以及替换文本（replace）。你可以使用这些方法来编辑文本区域的值。

`JTextArea` 类的两个方法用于控制长于文本区域宽度的行的处理方式。如果以 `true` 值调用 `setLineWrap`，则显示不下的行会自动换行到下一行；如果以 `true` 值调用 `setWrapStyleWord`，则任何换行的行都会在单词之间拆分，而不是在单词中间拆分。你通常一起使用这两个方法，如下所示：

```
textItinerary = new JTextArea(10, 20);
textItinerary.setLineWrap(true);
textItinerary.setWrapStyleWord(true);
```

## JScrollPane 类

没有滚动条的文本区域用处不大。要创建带有滚动条的文本区域，请使用 `JScrollPane` 类，其构造函数和字段列于表 3-4 中。

注意：此表未显示 `JScrollPane` 类的任何方法。`JScrollPane` 类确实有方法（事实上大量方法），但其中没有哪个对普通编程特别有用，因此我没有将任何方法包含在表中。

| 构造函数 | 描述 |
| :--- | :--- |
| `JScrollPane(Component view)` | 为指定组件创建滚动窗格。 |
| `JScrollPane(Component, int vert, int hor)` | 为指定组件创建带有指定垂直和水平滚动条策略的滚动窗格。 |
| 字段 | 描述 |
| `VERTICAL_SCROLLBAR_ALWAYS` | 始终添加垂直滚动条。 |
| `VERTICAL_SCROLLBAR_AS_NEEDED` | 在必要时添加垂直滚动条。 |
| `VERTICAL_SCROLLBAR_NEVER` | 永不添加垂直滚动条。 |
| `HORIZONTAL_SCROLLBAR_ALWAYS` | 始终添加水平滚动条。 |
| `HORIZONTAL_SCROLLBAR_AS_NEEDED` | 在必要时添加水平滚动条。 |
| `HORIZONTAL_SCROLLBAR_NEVER` | 永不添加水平滚动条。 |

创建滚动窗格的常用方法是使用第二个构造函数。你使用此构造函数的第一个参数来指定要添加滚动条的组件。例如，要向 textNovel 文本区域添加滚动条，请将 textNovel 指定为第一个参数。

第二个参数告诉滚动窗格是否创建垂直滚动条。你为此参数指定的值应为表 3-4 中列出的前三个字段之一：

- VERTICAL_SCROLLBAR_ALWAYS：如果你始终希望滚动窗格显示垂直滚动条，请选择此字段。
- VERTICAL_SCROLLBAR_AS_NEEDED：如果你只希望在文本区域包含多于一次可显示的行数时才看到垂直滚动条，请指定此字段；垂直滚动条仅在需要时显示。
- VERTICAL_SCROLLBAR_NEVER：如果你永远不希望在屏幕上看到垂直滚动条，请选择此字段。

第三个参数使用三个 HORIZONTAL_SCROLLBAR 常量来指示滚动窗格是始终包含、从不包含还是仅在必要时包含水平滚动条。

因此，以下代码向文本区域添加滚动条。垂直滚动条始终显示，但水平滚动条仅在需要时显示：

```
JScrollPane scroll = new JScrollPane(textNovel,
JScrollPane.VERTICAL_SCROLLBAR_ALWAYS,
JScrollPane.HORIZONTAL_SCROLLBAR_AS_NEEDED);
```

除了文本区域之外，还可以将 JScrollPane 类与其他组件一起使用。如在第 VI 卷第 4 章中所示，滚动窗格也常与列表控件一起使用。

## 使用复选框

复选框是用户可以单击以选中或取消选中的控件。复选框通常允许用户为选项指定是或否的设置。图 3-3 显示了带有三个复选框的框架。

![](img/a7a3ea72276c112c1453bb006c12f3e8_635_0.png)

要创建复选框，请使用 JCheckBox 类。其常用构造函数和方法如表 3-5 所示。

| 构造函数 | 描述 |
| :--- | :--- |
| `JCheckBox()` | 创建一个初始未选中的新复选框。 |
| `JCheckBox(String text)` | 创建一个显示指定文本的新复选框。 |
| `JCheckBox(String text, boolean selected)` | 创建一个带有指定文本的新复选框。布尔参数确定复选框最初是选中（true）还是未选中（false）。 |
| 方法 | 描述 |
| `void addActionListener(ActionListener listener)` | 添加 ActionListener 以侦听操作事件。 |
| `void addItemListener(ItemListener listener)` | 添加 ItemListener 以侦听项目事件。 |
| `String getText()` | 获取复选框显示的文本。 |
| `boolean isSelected()` | 如果复选框已选中则返回 true，如果未选中则返回 false。 |
| `void setSelected(boolean value)` | 如果参数为 true，则选中复选框；如果参数为 false，则取消选中。 |
| `void setText(String text)` | 设置复选框文本。 |
| `void setToolTipText(String text)` | 设置当用户将鼠标指针悬停在复选框上几秒钟时显示的工具提示文本。 |

与任何 Swing 组件一样，如果你想在框架类构造函数和监听器中都引用该组件，则必须声明类变量来引用复选框组件，如下所示：

```
JCheckBox pepperoni, mushrooms, anchovies;
```

然后，你可以在框架构造函数中使用类似下面的语句来创建复选框并将它们添加到面板（在此例中为 panel1）：

```
pepperoni = new JCheckBox("Pepperoni");
panel1.add(pepperoni);
```

```
mushrooms = new JCheckBox("Mushrooms");
panel1.add(mushrooms);
```

```
anchovies = new JCheckBox("Anchovies");
panel1.add(anchovies);
```

请注意，我没有在构造函数中指定这些复选框的初始状态。因此，它们最初是未选中的。如果你想创建一个初始已选中的复选框，请按如下方式调用构造函数：

```
pepperoni = new JCheckBox("Pepperoni", true);
```

在事件监听器中，你可以使用 isSelected 方法来测试复选框的状态，并可以通过调用其 setSelected 方法来设置复选框的状态。以下是一个方法，当用户单击 OK 按钮时，它会显示一个消息框并清除所有三个复选框：

```
public void buttonOKClicked()
{
    String msg = "";
    if (pepperoni.isSelected())
    {
        msg += "Pepperoni\n";
    }
    if (mushrooms.isSelected())
    {
        msg += "Mushrooms\n";
    }
    if (anchovies.isSelected())
    {
        msg += "Anchovies\n";
    }
    if (msg.equals(""))
    {
        msg = "You didn't order any toppings.";
    }
    else
    {
        msg = "You ordered these toppings:\n" + msg;
    }
    JOptionPane.showMessageDialog(buttonOK,
    msg, "Your Order",
    JOptionPane.INFORMATION_MESSAGE);
    pepperoni.setSelected(false);
    mushrooms.setSelected(false);
    anchovies.setSelected(false);
}
```

在此处，用户选择的每种披萨配料名称都会添加到一个文本字符串中。例如，如果你选择了 pepperoni 和 anchovies，则会显示以下消息：

你订购了这些配料：
Pepperoni
Anchovies

![](img/a7a3ea72276c112c1453bb006c12f3e8_637_0.png)

如果需要，你可以向复选框添加事件监听器，以响应用户单击这些复选框时生成的事件。复选框同时支持操作监听器和项目监听器。两者之间的差别很微妙：

- 操作事件：每当用户单击复选框以更改其状态时生成。

