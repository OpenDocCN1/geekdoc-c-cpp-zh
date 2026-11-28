

```
25 {
26     const int NEW_SIZE = 5;
27
28     // Make iArray reference a different array.
29     iArray = new int[NEW_SIZE];
30
31     // Set the new array's elements to 99.
32     for (int index = 0; index < iArray.Length; index++)
33     {
34         iArray[index] = 99;
35     }
36 }
```

让我们更仔细地查看 goButton_Click 事件处理程序：

- 第 4 行创建一个名为 numbers 的 int 数组，并用值 1、2 和 3 对其进行初始化。
- 第 7–11 行在 outputListBox 控件中显示数组的内容。请查看图 7-18，并注意数组的值为 1、2 和 3。
- 第 14 行调用 ChangeArray 方法，并将 numbers 数组作为参数传递。
- ChangeArray 方法执行后，第 17–21 行在 outputListBox 控件中显示 numbers 数组的内容。请查看图 7-18，并注意数组的值仍为 1、2 和 3。显然，该方法未更改数组。

让我们来看看 ChangeArray 方法：

- 请注意，在第 24 行中，该方法接受一个 int 数组作为参数。参数变量的名称为 iArray。请记住，当我们在第 14 行调用此方法并将 numbers 作为参数传递时，iArray 参数和 numbers 变量引用内存中的同一个数组。
- 第 26 行声明一个名为 NEW_SIZE 的 int 常量，其值设为 5。
- 第 29 行在内存中创建一个包含五个元素的新 int 数组。对该数组的引用被赋给 iArray 参数变量。如图 7-19 所示，这会导致 iArray 参数变量不再引用作为参数传递的数组。相反，iArray 参数引用新数组。

### 图 7-19 第 29 行执行后

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_437_0.png)

- 第 32–35 行中的 for 循环将值 99 赋给 iArray 引用的数组的每个元素。这不会影响 numbers 数组。

当将 ref 或 out 关键字与数组参数一起使用时，接收方法不仅可以访问数组，还可以访问用于传递数组的引用变量。例如，Student Sample Programs 的 Chap07 文件夹中的 Change Array 2 项目与 Change Array 1 项目相同，区别在于 ChangeArray 方法中的 iArray 参数使用 ref 关键字声明。以下代码显示了 Go 按钮的 Click 事件处理程序和 ChangeArray 方法。

```
1 private void goButton_Click(object sender, EventArgs e)
2 {
3     // Create an int array.
4     int[] numbers = { 1, 2, 3 };
5
6     // Display the number array's contents.
7     outputListBox.Items.Add("The array's original contents:");
8     foreach (int value in numbers)
9     {
10         outputListBox.Items.Add(value);
11     }
12
13     // Pass the number array to the ChangeArray method.
14     ChangeArray(ref numbers);
15
16     // Display the number array's contents.
17     outputListBox.Items.Add("After calling ChangeArray:");
18     foreach (int value in numbers)
19     {
20         outputListBox.Items.Add(value);
21     }
22 }
23
24 private void ChangeArray(ref int[] iArray)
25 {
26     const int NEW_SIZE = 5;
27
28     // Make iArray reference a different array.
29     iArray = new int[NEW_SIZE];
30
31     // Set the new array's elements to 99.
32     for (int index = 0; index < iArray.Length; index++)
33     {
34         iArray[index] = 99;
35     }
36 }
```

请注意，在第 24 行中，iArray 参数使用 ref 关键字声明，在第 14 行中，ref 关键字用于将 numbers 作为参数传递给 ChangeArray 方法。在此代码中，iArray 参数引用 numbers 变量。对 iArray 参数所做的任何操作实际上都是对 numbers 变量所做的操作。图 7-20 显示了第 29 行如何导致 numbers 变量引用新的五元素数组。

### 图 7-20 Change Array 2 应用程序中第 29 行执行后

```
private void goButton_Click(object sender, EventArgs e)
{
    // Create an int array.
    int[] numbers = { 1, 2, 3 };
    and so forth...
    ChangeArray(ref numbers);
    and so forth...
}
private void ChangeArray(ref int[] iArray)
{
    const int NEW_SIZE = 5;
    // Make iArray reference a different array.
    iArray = new int[NEW_SIZE];
    // Set the new array's elements to 99.
    for (int index = 0; index < iArray.Length; index++)
        iArray[index] = 99;
}
```

图 7-21 显示了用户单击 Go 按钮后不久的应用程序窗体。从程序输出可以看出，在调用 ChangeArray 方法后，numbers 变量引用一个五元素数组，且每个元素的值均为 99。

### 图 7-21 Change Array 1 应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_439_0.png)

### 检查点

- 7.11 当将数组作为参数传递时，什么被传递给参数变量？
- 7.12 接收数组作为参数的方法是访问实际数组，还是仅访问数组的副本？
- 7.13 当将 ref 或 out 关键字与数组参数一起使用时，结果是什么？

## 7.5 一些有用的数组算法

### 顺序查找

程序通常需要查找存储在数组中的数据。已开发出各种称为搜索算法的技术，以便在较大的数据集合（例如数组）中定位特定项目。在本节中，我们将讨论所有搜索算法中最简单的一种——顺序查找。顺序查找算法使用循环顺序遍历数组，从第一个元素开始。它将每个元素与要查找的值进行比较，并在找到该值或到达数组末尾时停止。如果要查找的值不在数组中，该算法将一直搜索到数组末尾但未找到。

让我们看一个示例。在 Student Sample Programs 的 Chap07 文件夹中，你会找到一个名为 American Colonies 的项目。该应用程序是一款测试美国历史知识的游戏。如图 7-22 所示，应用程序窗体在 ListBox 控件中显示一个州列表。ListBox 中显示的州中只有一个是最初的美国殖民地。你选择认为是殖民地的州，然后单击 OK 按钮来查看你是否正确。

### 图 7-22 American Colonies 应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_440_0.png)

以下代码摘自该应用程序。它展示了一个名为 SequentialSearch 的方法和 OK 按钮的 Click 事件处理程序。

```
1 // The SequentialSearch method searches a string array
2 // for a specified value. If the value is found, its
3 // position is returned. Otherwise, -1 is returned.
4 private int SequentialSearch(string[] sArray, string value)
5 {
6     bool found = false; // Flag indicating search results
7     int index = 0; // Used to step through the array
8     int position = -1; // Position of value, if found
9
10    // Search the array.
11    while (!found && index < sArray.Length)
12    {
13        if (sArray[index] == value)
14        {
15            found = true;
16            position = index;
17        }
18    }
19    index++;
20 }
21     // Return
22     // return position;
23
24 }
25
26     private void okButton_Click(object sender, EventArgs e)
27     {
28         string selection; // To hold the user's selection
29
30         // Create an array with the colony names.
31         string[] colonies = { "Delaware", "Pennsylvania", "New Jersey",
32             "Georgia", "Connecticut", "Massachusetts",
33             "Maryland", "South Carolina", "New Hampshire",
34             "Virginia", "New York", "North Carolina",
35             "Rhode Island" };
36
37         if (selectionListBox.SelectedIndex != -1)
38         {
39             // Get the selected item.
40             selection = selectionListBox.SelectedItem.ToString();
41
42             // Determine if the item is in the array.
43             if (SequentialSearch(colonies, selection) != -1)
44             {
45                 MessageBox.Show("Yes, that was one of the colonies.");
46             }
47             else
48             {
49                 MessageBox.Show("No, that was not one of the colonies.");
50             }
51         }
52     }
```

从第 4 行开始的 SequentialSearch 方法在字符串数组中搜索指定值。它接受一个字符串数组和一个字符串搜索值作为参数。如果在数组中找到搜索值，则该方法返回该值的下标。如果在数组中未找到搜索值，则该方法返回 -1。让我们更仔细地看看该方法：

- 第 6 行声明一个名为 found 的 bool 变量。found 变量用作标志。将 found 设置为 false 表示未找到搜索值。将 found 设置为 true 表示已找到搜索值。请注意，found 初始化为 false。
- 第 7 行声明一个名为 index 的 int 变量，用于遍历数组的元素。请注意，index 初始化为 0。
- 第 8 行声明一个名为 position 的 int 变量。如果在数组中找到搜索值，则将其下标保存在 position 变量中。请注意，position 变量初始化为 -1。
- 从第 11 行开始的 while 循环在数组中搜索指定值。只要 found 不为 true 且 index 小于数组长度，它就会继续迭代。
- 第 13 行中的 if 语句判断 sArray[index] 是否等于 value。如果为 true，则表示在数组中找到了搜索值。在这种情况下，第 15 行将 found 设置为 true，第 16 行将 index 赋给 position。
- 第 19 行递增 index。
- 循环结束后，第 23 行返回 position 变量的值。如果在数组中找到了搜索值，则 position 变量将包含该值的下标。如果在数组中未找到搜索值，则 position 变量仍将设置为 -1。

