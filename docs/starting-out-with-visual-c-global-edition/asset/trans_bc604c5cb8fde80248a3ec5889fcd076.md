

注意在第1行中，该方法有一个名为 sList 的参数变量，且该参数的数据类型是 List<string>。参数变量是对 List<string> 对象的引用。当你调用此方法时，必须传递一个 List<string> 对象作为参数。

当你调用方法并传递 List<string> 对象作为参数时，你只需传递引用该 List 的变量。以下代码展示了如何调用 DisplayList 方法（之前所示）：

```
1 // Create a List of strings.
2 List<string> nameList = new List<string>() { "Chris",
3 "Kathryn", "Bill" };
4
5 // Pass the List to the DisplayList method.
6 DisplayList(nameList);
```

第2行和第3行的语句创建一个包含字符串 "Chris"、"Kathryn" 和 "Bill" 的 List。第6行调用 DisplayList 方法，将 nameList 对象作为参数传递。

注意：List 对象（如数组一样）始终按引用传递。

## 从 List 中移除项目

你可以使用 RemoveAt 方法移除 List 中特定索引处的项目。以下代码展示了示例：

```
1 // Create a List of strings.
2 List<string> nameList = new List<string>() { "Chris",
3 "Kathryn", "Bill" };
4
5 // Remove the item at index 0.
6 nameList.RemoveAt(0);
```

第2行和第3行的语句创建一个包含字符串 "Chris"、"Kathryn" 和 "Bill" 的 List。然后，第6行的语句移除索引 0 处的字符串。执行此语句后，List 包含字符串 "Kathryn" 和 "Bill"。

如果你知道要从 List 中移除的项目的值，但不知道该项目的索引，可以使用 Remove 方法。你将要移除的项目作为参数传递，Remove 方法会在 List 中搜索该项目。如果找到该项目，则将其移除。以下是示例：

```
1 // Create a List of strings.
2 List<string> nameList = new List<string>() { "Chris",
3 "Kathryn", "Bill" };
4
5 // Remove "Bill" from the List.
6 nameList.Remove("Bill");
```

第2行和第3行的语句创建一个包含字符串 "Chris"、"Kathryn" 和 "Bill" 的 List。然后，第6行的语句从 List 中移除 "Bill"。执行此语句后，List 包含字符串 "Chris" 和 "Kathryn"。

Remove 方法返回一个布尔值，指示该项目是否实际从 List 中移除。如果指定的项目在 List 中找到并被移除，Remove 方法返回 true。如果该项目未在 List 中找到，Remove 方法返回 false。以下代码演示了如何使用方法返回的值：

```csharp
1 // Create a List of strings.
2 List<string> nameList = new List<string>() { "Chris",
3 "Kathryn", "Bill" };
4
5 // Remove "Susan".
6 if (!nameList.Remove("Susan"))
7 {
8 MessageBox.Show("Susan was not found.");
9 }
```

第2行和第3行的语句创建一个包含字符串 "Chris"、"Kathryn" 和 "Bill" 的 List。然后，第6行的语句尝试从 List 中移除 "Susan"。List 不包含字符串 "Susan"，因此 Remove 方法返回 false。将显示消息 "Susan was not found"。执行此代码后，List 仍然包含字符串 "Chris"、"Kathryn" 和 "Bill"。

> **注意：** Remove 方法执行顺序搜索以定位指定项目。如果 List 包含大量项目，其性能将会很慢。

如果要移除 List 中的所有项目，可以调用 **Clear** 方法。以下是示例：

```csharp
nameList.Clear();
```

执行此语句后，nameList 对象为空。

## 插入项目

你可以使用 Insert 方法在 List 的特定索引处插入项目。以下代码展示了示例：

```csharp
1 // Create a List of strings.
2 List<string> nameList = new List<string>() { "Chris",
3 "Kathryn", "Bill" };
4
5 // Insert an item at index 0.
6 nameList.Insert("Joanne", 0);
```

第2行和第3行的语句创建一个包含字符串 "Chris"、"Kathryn" 和 "Bill" 的 List。然后，第6行的语句在索引 0 处插入字符串 "Joanne"。执行此语句后，List 包含字符串 "Joanne"、"Chris"、"Kathryn" 和 "Bill"。

> **注意：** 如果指定的索引小于 0 或大于 List 对象的 Count 属性，将发生异常。

## 在 List 中搜索项目

因为你可以使用下标表示法来访问 List 中的项目，所以你可以调整本章前面看到的任何数组处理算法，使其适用于 List。例如，你可以编写在 List 上执行顺序搜索、二分查找、选择排序等的代码。

然而，在 List 中搜索项目的简单方法是使用 IndexOf 方法。IndexOf 方法接受一个值作为参数，并在 List 中搜索该值。如果找到该值，方法返回其索引。如果未找到该值，方法返回 -1。以下代码展示了示例。

```
1 // Create a List of strings.
2 List<string> nameList = new List<string>() { "Chris",
3    "Kathryn", "Bill" };
4
5 // Search for "Kathryn".
6 int position = nameList.IndexOf("Kathryn");
7
8 // Was Kathryn found in the List?
9 if (position != -1)
10 {
11    MessageBox.Show("Kathryn was found at index " +
12        position);
13 }
14 else
15 {
16    MessageBox.Show("Kathryn was not found.");
17 }
```

第2行和第3行的语句创建一个包含字符串 "Chris"、"Kathryn" 和 "Bill" 的 List。第6行的语句调用 IndexOf 方法在 List 中搜索 "Kathryn"。方法返回的值被赋给 position 变量。执行此语句后，position 变量包含 "Kathryn" 的索引，或者如果在 List 中未找到 "Kathryn"，则包含 -1。第9–17行的 if 语句根据是否找到 "Kathryn" 显示两条可能消息之一。（如果执行此代码，将显示消息 "Kathryn was found at index 1"。）

IndexOf 方法有两个额外的版本，允许你指定应搜索的 List 区域。以下语句展示了其中一个示例：

```
position = nameList.IndexOf("Diane", 2);
```

请注意，向 IndexOf 方法传递了两个参数。第一个参数 "Diane" 是要搜索的项目。第二个参数 2 是搜索的起始索引。这指定搜索应从索引 2 开始，并在 List 的最后一个项目处结束。（起始索引包含在搜索中。如果传递无效索引作为参数，将发生异常。）

以下是 IndexOf 方法另一个版本的示例：

```
position = nameList.IndexOf("Diane", 2, 5);
```

在此示例中，向 IndexOf 方法传递了三个参数。第一个参数 "Diane" 是要搜索的项目。第二个参数 2 是搜索的起始索引。第三个参数 5 是搜索的结束索引。这指定搜索应从索引 2 开始，并在索引 5 处结束。（起始索引和结束索引都包含在搜索中。如果任一索引无效，将发生异常。）

> 注意：IndexOf 方法执行顺序搜索以定位指定项目。如果 List 包含大量项目，其性能将会很慢。

在教程 7-4 中，你将完成一个应用程序，该程序将文件内容读入 List，然后对 List 执行各种操作。

## 教程 7-4：完成测试分数列表应用程序

**视频笔记**
**教程 7-4：**
**完成测试分数列表应用程序**

在本教程中，你将完成 *测试分数列表* 应用程序。该应用程序的表单（如图 7-42 所示）已为你创建。当你完成该应用程序时，它将从文件中读取一组测试分数到 `List` 中。（该文件也已为你创建。）测试分数将显示在 ListBox 控件中。将计算并显示平均测试分数，以及高于平均分和低于平均分的测试分数数量。

### 图 7-42 *测试分数列表* 应用程序的表单

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_478_0.png)

- **步骤 1：** 启动 Visual Studio。在 Student Sample Programs 的 *Chap07* 文件夹中打开名为 *测试分数列表* 的项目。

- **步骤 2：** 在代码编辑器中打开 Form1 表单的代码。在本教程末尾的 Program 7-5 第10行所示处插入 `using System.IO;` 指令。此语句是必需的，因为我们将使用 `StreamReader` 类，它是 .NET Framework 中 `System.IO` 命名空间的一部分。

- **步骤 3：** 在代码编辑器仍然打开的情况下，输入 Program 7-5 第21–44行所示的 `ReadScores` 方法的注释和代码。`ReadScores` 方法的目的是接受一个 `List<int>` 对象作为参数，并将 `TestScores.txt` 文件的内容读入列表中。

- **步骤 4：** 输入 Program 7-5 第46–54行所示的 `DisplayScores` 方法的注释和代码。`DisplayScores` 方法的目的是接受一个 `List<int>` 对象作为参数，并在 `testScoresListBox` 控件中显示其内容。

- **步骤 5：** 输入 Program 7-5 第56–74行所示的 `Average` 方法的注释和代码。`Average` 方法的目的是接受一个 `List<int>` 对象作为参数，并返回 `List` 中值的平均值。

- **步骤 6：** 输入 Program 7-5 第76–96行所示的 `AboveAverage` 方法的注释和代码。`AboveAverage` 方法的目的是接受一个 `List<int>` 对象作为参数，并返回其包含的高于平均分的分数数量。

- **步骤 7：** 输入 Program 7-5 第98–118行所示的 `BelowAverage` 方法的注释和代码。`BelowAverage` 方法的目的是接受一个 `List<int>` 对象作为参数，并返回其包含的低于平均分的分数数量。

