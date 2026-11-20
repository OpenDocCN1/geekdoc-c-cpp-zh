

## 处理组合框事件

当用户从组合框中选择一个项目时，会生成一个动作事件。在大多数应用程序中，您只需忽略此事件，因为通常在用户选择项目时不需要立即执行任何操作。相反，选定的项目会在用户单击按钮时进行处理。

如果您希望在用户选择项目时提供即时反馈，可以通过调用组合框的 addActionListener 方法来设置事件处理程序。在大多数情况下，最简单的方法是创建一个包含用户选择项目时要执行的代码的方法，然后通过 Lambda 表达式将此方法传递给 addActionListener 方法。

```java
private void combo1Changed()
{
    String s = (String)combo1.getSelectedItem();
    if (s.equals("Dopey"))
    JOptionPane.showMessageDialog(combo1,
    "He's my favorite tool!",
    "Good Choice",
    JOptionPane.INFORMATION_MESSAGE);
}
```

以下是每当用户更改组合框选择时调用此方法的代码：

```java
combo1.addActionListener(e -> combo1Changed());
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_656_0.png)

当用户选择项目时，组合框也会生成项目事件。事实上，当用户选择项目时，组合框会生成两个项目事件，这可能会有点令人困惑。第一个事件是在先前选定的项目被取消选择时生成的。然后，当选择新项目时，会生成另一个项目事件。在大多数情况下，您处理的是组合框动作事件，而不是项目事件。

## 使用列表

列表是一个功能强大的 Swing 组件，用于在框中显示对象列表。根据列表的配置方式，可以允许用户在列表中选择一个项目或多个项目。此外，您可以对列表中项目的显示方式进行精细控制。

列表几乎总是与滚动窗格（在第 VI 卷第 3 章中介绍）一起使用，以允许用户滚动列表的内容。图 4-2 显示了一个带有列表组件的示例框架。

![](img/a7a3ea72276c112c1453bb006c12f3e8_657_0.png)

### 图 4-2：带有列表的框架。

列表和组合框有几个重要的区别：

- 列表没有允许用户编辑选定项目的文本字段。相反，用户必须直接从列表中选择项目。
- 列表不会下拉。相反，列表项目显示在您可以指定大小的框中。
- 列表不提供滚动条，因此您几乎总是将列表组件添加到滚动窗格中，以便用户可以滚动浏览列表。
- 列表允许用户选择多个项目。默认情况下，列表组件允许用户选择任意组合的项目。但是，您可以配置列表，以允许选择单个值或单个相邻值范围。
- 要在列表中选择多个项目，请按住 Ctrl 键并单击要选择的项目。要选择一系列项目，请单击第一个项目；然后按住 Shift 键并单击最后一个项目。
- 创建列表后，您无法直接更改列表中的值。如果您想创建一个值可以更改的列表，则必须采取一些额外步骤（如本章后面“更改列表项目”部分中所述）。

您使用 JList 类来创建组合框。表 4-2 列出了该类最常用的构造函数和方法。

| 构造函数/方法 | 描述 |
| --- | --- |
| `JList()` | 创建一个空列表。 |
| `JList(ListModel list)` | 创建使用指定列表模型的列表。 |
| `JList(Object[] items)` | 创建列表并用数组中的值填充它。 |
| `JList(Vector[] items)` | 创建列表并用向量中的值填充它。 |
| `void clearSelection()` | 清除所有选择。 |
| `int getSelectedIndex()` | 返回第一个选定项目的索引，如果未选择任何项目，则返回 -1。 |
| `int[] getSelectedIndexes()` | 返回包含每个选定项目索引的数组。如果未选择任何项目，则数组为空。 |
| `Object getSelectedValue()` | 返回第一个选定项目，如果未选择任何项目，则返回 null。 |
| `Object[] getSelectedValues()` | 返回包含所有选定项目的数组。如果未选择任何项目，则数组为空。 |
| `boolean isSelectedIndex(int index)` | 如果指定索引处的项目被选定，则返回 true。 |
| `boolean isSelectionEmpty()` | 如果未选择任何项目，则返回 true。 |
| `void setFixedCellHeight(int height)` | 设置每行的高度。 |
| `void setFixedCellWidth(int width)` | 设置每行的宽度。 |
| `void setSelectedIndex(int index)` | 选择指定索引处的项目。 |
| `void setSelectedIndices(int[] indices)` | 选择数组中指定的索引处的项目。 |
| `void setSelectionMode(int mode)` | 设置选择模式。允许的值为 ListSelectionModel.SINGLE_SELECTION、ListSelectionModel.SINGLE_INTERVAL_SELECTION 和 ListSelectionModel.MULTIPLE_INTERVAL_SELECTION |
| `void setVisibleRowCount(int count)` | 设置列表显示的行数。 |

## 创建列表

要创建列表并指定其项目，请将数组传递给 JList 构造函数。然后调用 setVisibleRowCount 方法来设置要显示的行数，将列表添加到滚动窗格，并将滚动窗格添加到稍后可以添加到框架的面板中。示例如下：

```java
String[] toppings = {"Pepperoni", "Sausage",
                     "Linguica", "Canadian Bacon",
                     "Salami", "Tuna", "Olives",
                     "Mushrooms", "Tomatoes",
                     "Pineapple", "Kiwi",
                     "Gummy Worms"};
```

```java
list1 = new JList<>(toppings);
list1.setVisibleRowCount(5);
JScrollPane scroll = new JScrollPane(list1);
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_659_0.png)

有关 JScrollPane 类的更多信息（包括如何指定要显示的滚动条），请参阅第 VI 卷第 3 章。

要控制用户可以进行的选择类型，请使用 setSelectionMode 方法。可以将此方法传递给 ListSelectionModel 类定义的三个字段之一：

- `ListSelectionModel.SINGLE_SELECTION`: 用户一次只能选择一个项目。
- `ListSelectionModel.SINGLE_INTERVAL_SELECTION`: 用户可以选择多个项目，前提是它们都在单个范围内。
- `ListSelectionModel.MULTIPLE_INTERVAL_SELECTION`: 用户可以选择任意组合的项目。

此语句将列表限制为单个选择：

```java
list1.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
```

请注意，默认情况下允许任意组合的多个选择。

## 从列表中获取项目

对于仅允许单个选择的列表，可以通过调用 getSelectedValue 方法来检索选定的项目。在使用之前，必须将值强制转换为适当的类型，如本示例所示：

```java
String topping = (String)list1.getSelectedValue();
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_659_1.png)

如果列表允许多个选择，getSelectedValue 方法仅返回第一个选定的项目。要获取所有选择，必须改用 getSelectedValues 方法。此方法返回一个对象数组，包含用户选择的每个项目。检索这些对象时，必须将每个对象强制转换为适当的类型；Java 不提供任何方法来强制转换整个数组。

您可以从本章前面图 4-2 所示列表框的动作监听器中调用以下方法：

```java
public void buttonOKClicked()
{
   String s = (String)combo1.getSelectedItem();
   JOptionPane.showMessageDialog(combo1,
      "You picked " + s,
      "Your Favorite",
      JOptionPane.INFORMATION_MESSAGE );
}
```

这里 getSelectedItem 方法检索选定的项目，将其强制转换为 String，并将其保存到名为 s 的 String 变量中。然后显示一个 JOptionPane 消息框以显示用户的选择。

如果您愿意，可以通过调用 getSelectedIndex 方法来获取选定项目的索引。如果组合框包含与数组或集合中存储的对象对应的字符串值，则可能会使用此方法。然后，可以使用检索到的索引值从集合中获取实际对象，如本示例所示：

```java
public void buttonOKClicked()
{
   Object[] toppings = list1.getSelectedValues();
   String msg =
      "You selected the following toppings:\n";
   for (Object topping : toppings)
      msg += (String)topping + "\n";
   JOptionPane.showMessageDialog(list1,
      msg,
      "Your Pizza",
      JOptionPane.INFORMATION_MESSAGE );
   list1.clearSelection();
}
```

这里 getSelectedValues 方法返回一个包含用户选择的配料的数组。接下来，使用增强 for 循环构建一个字符串，将每个选定的配料单独列在一行上。然后使用 JOptionPane 类在消息框中显示 msg 字符串。

## 更改列表项目

默认情况下，创建列表后无法更改 JList 组件中的项目。如果您想创建一个项目可以更改的列表，则必须使用另一个类 — DefaultListModel — 来创建一个称为列表模型的对象，该对象包含您想要在 JList 中显示的项目

