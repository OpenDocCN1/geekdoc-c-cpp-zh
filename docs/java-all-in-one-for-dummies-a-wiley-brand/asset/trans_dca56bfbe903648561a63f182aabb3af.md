
组件。然后将列表模型对象传递给 `JList` 构造函数。列表模型负责管理由 `JList` 组件显示的列表。因此，您可以使用列表模型的方法来添加或删除项目，然后 `JList` 组件会自动更新自身以反映列表更改。

表 4-3 显示了 `DefaultListModel` 类中最常用的构造函数和方法。

| 构造函数 | 描述 |
| :--- | :--- |
| `DefaultListModel()` | 创建一个新的列表模型对象。 |
| **方法** | **描述** |
| `void add(Object element, int index)` | 在指定位置添加一个元素。 |
| `void addElement(Object element)` | 将元素添加到列表末尾。 |
| `void clear()` | 从列表中删除所有元素。 |
| `boolean contains(Object element)` | 如果指定的元素在列表中，则返回 `true`。 |
| `Object firstElement()` | 返回列表中的第一个元素。 |
| `Object get(int index)` | 返回指定位置的元素。 |
| `boolean isEmpty()` | 如果列表为空，则返回 `true`。 |
| `Object lastElement()` | 返回列表中的最后一个元素。 |
| `void remove(int index)` | 删除列表中指定位置的元素。 |
| `void removeElement(Object element)` | 从列表中删除指定的元素。 |
| `int size()` | 返回列表中的元素数量。 |
| `Object[] toArray()` | 返回一个包含列表中每个元素的数组。 |

创建默认数据模型时，它是空的，但您可以调用 `add` 或 `addElement` 方法将元素添加到列表中，如本示例所示：

```java
String[] values = {"Pepperoni", "Sausage", "Linguiça",
                   "Canadian Bacon", "Salami", "Tuna",
                   "Olives", "Mushrooms", "Tomatoes",
                   "Pineapple", "Kiwi", "Gummy Worms"};
DefaultListModel model = new DefaultListModel();
for (String value : values)
model.addElement(value);
```

此处将 values 数组中的元素添加到列表模型中。创建列表控件时，将列表模型传递给 `JList` 构造函数，如下所示：

```java
list = new JList(model);
```

您可以通过调用 `remove` 或 `removeElement` 方法从列表模型中删除元素。要从模型中删除所有元素，请调用 `clear` 方法。

## 使用旋转按钮

旋转按钮是一个旁边带有两个小箭头的文本字段。用户可以单击其中一个箭头来增加或减少文本字段中的值。通常，此文本字段包含一个数字，因此单击其中一个小箭头会递增或递减该数字。您还可以创建一个显示来自数组或集合的数据的旋转按钮。图 4-3 显示了一个带有三个旋转按钮的框架，这些按钮排列成一个简单的时间选择器。

![](img/a7a3ea72276c112c1453bb006c12f3e8_662_0.png)

要创建旋转按钮控件，请使用 `JSpinner` 类，其构造函数和方法如表 4-4 所示。请注意，第二个构造函数接受类型为 `SpinnerModel` 的对象作为参数。此表还显示了实现 `SpinnerModel` 接口的两个类的构造函数。

| 构造函数 | 描述 |
| :--- | :--- |
| `JSpinner()` | 创建一个默认旋转按钮。默认旋转按钮允许用户选择一个初始值为 0 且没有最小值或最大值的整数。 |
| `JSpinner(SpinnerModel model)` | 使用指定的 `SpinnerModel` 对象创建一个旋转按钮。 |

| 方法 | 描述 |
| :--- | :--- |
| `void addChangeListener(ChangeListener listener)` | 添加一个 `ChangeListener` 以侦听更改事件。 |
| `int getValue()` | 获取值。 |
| `void setToolTipText(String text)` | 设置工具提示文本，当用户将鼠标悬停在滑块上几秒钟时会显示该文本。 |
| **SpinnerModel 类的构造函数** | **描述** |
| `SpinnerNumberModel(int init, int min, int max, int step)` | 创建一个数字旋转按钮模型，允许用户选择从 `min` 到 `max` 的整数值，增量为 `step`。初始值设置为 `init`。 |
| `SpinnerNumberModel(double max, double step)` | 创建一个数字旋转按钮模型，允许用户选择从 `min` 到 `max` 的双精度值，增量为 `step`。初始值设置为 `init`。 |
| `SpinnerListModel(Object[] values)` | 使用指定数组中的值创建一个列表旋转按钮模型。 |
| `SpinnerListModel(List collection)` | 使用指定集合中的值创建一个列表旋转按钮模型。该集合必须实现 `List` 接口。 |

您可以创建一个允许用户选择整数值的默认旋转按钮，如下所示：

```java
JSpinner spinner = new JSpinner();
```

此旋转按钮初始值为 0，每次用户单击旋转按钮的一个箭头时，值会增加或减少 1。您可以随时检索旋转按钮的当前值，如下所示：

```java
int value = spinner.getValue();
```

对于大多数旋转按钮，您希望使用第二个构造函数，该构造函数要求您先创建一个实现 `SpinnerModel` 接口的对象。

表 4-4 列出了实现 Spinner 的两个类的构造函数。第一个是 `SpinnerNumberModel`，它创建数字旋转按钮控件，允许您控制初始值、最小值和最大值，以及用户单击箭头时添加或减去的步长值。

以下是如何使用 `SpinnerNumberModel` 创建图 4-3 中的第一个旋转按钮，它接受 1 到 12 的整数，起始值为 1：

```java
JSpinner hours = new JSpinner(
    new SpinnerNumberModel(1, 1, 12, 1));
```

以下是图 4-3 中第二个旋转按钮的代码，它允许用户选择 0 到 59 的数字：

```java
JSpinner minutes = new JSpinner(
    new SpinnerNumberModel(0, 0, 59, 1));
```

通过使用 `SpinnerListModel` 类，您还可以构建一个允许用户从列表中选择值的旋转按钮控件。该类的构造函数接受数组或实现 `List` 接口的对象。`ArrayList` 类实现了此接口，这意味着您可以使用 `SpinnerListModel` 创建一个允许用户从 `ArrayList` 对象中选择项目的旋转按钮。

以下是图 4-3 中第三个旋转按钮的代码，它允许用户指定上午或下午：

```java
String[] ampmString = { "am", "pm" };
ampm = new JSpinner(
    new SpinnerListModel(ampmString));
```

在此示例中，`SpinnerListModel` 使用包含两个元素的字符串数组：`am` 和 `pm`。

## 使用树

树是一个花哨的 Swing 组件，以大纲形式显示层次结构数据，我们计算机极客将其称为树。您可能最熟悉的树类型是磁盘驱动器的目录结构。树是从 `JTree` 类创建的。

图 4-4 显示了一个带有树控件的 Swing 框架。在此示例中，我使用树控件来表示我最喜欢的几部电视剧，以及从它们衍生出的系列。

![](img/a7a3ea72276c112c1453bb006c12f3e8_665_0.png)

图 4-4：带有树的框架。

![](img/a7a3ea72276c112c1453bb006c12f3e8_665_1.png)

树控件可能是所有 Swing 控件中最难使用的。要全面介绍它们，我需要花费整整一章（30 页或更多）的篇幅。因此，在本章剩下的短短几页中，我将只介绍基础知识：如何创建像图 4-4 所示的树组件，以及如何找出用户选择了哪个元素。

在介绍如何创建树控件的具体机制之前，您需要了解一些描述树中元素的术语：

- **节点**：树中的每个元素称为 _节点_。树中的节点必须从实现 `TreeNode` 接口的类创建。如果愿意，您可以创建实现 `TreeNode` 的自定义类。但是，对于大多数用途，您可以使用 `DefaultMutableTreeNode` 类。（不幸的是，使用树控件时，您需要多次输入该类名。）
- **根节点**：_根节点_ 是树的起始节点。每个树组件必须有一个——且只有一个——根节点。创建树组件时，您将根节点传递给 `JTree` 构造函数。
- **子节点**：出现在给定节点正下方的节点称为该节点的 _子节点_。一个节点可以有多个子节点。
- **父节点**：位于给定节点正上方的节点称为该节点的 _父节点_。除根节点外，每个节点必须有一个——且只有一个——父节点。
- **兄弟节点**：兄弟节点是同一父节点的子节点。
- **叶子节点**：_叶子节点_ 是没有任何子节点的节点。
- **路径**：路径包含该节点及其所有祖先——即其父节点、其父节点的父节点，依此类推——一直到根节点。
- **展开节点**：_展开节点_ 是其子节点可见的节点。
- **折叠节点**：_折叠节点_ 是其子节点隐藏的节点。
