
列表末尾。我们可以将 **项目** 的副本插入到 **data[length]** 中——即列表末尾之后的数组组件——以充当哨兵。这样一来，我们就能保证在列表中找到 **项目**。然后我们可以消除检查列表末尾的条件（**index < length**）。

```
bool List::IsThere(ItemType item) const // Alternative version
// Copy of item is stored at end of the list to ensure it is found
{
    int index = 0;
    data[length] = item; // Store item at position beyond end
    while (item != data[index])
        index++;
    return (index < length);
}
```

这个算法真的更好吗？消除一个条件可以节省计算机测试它所需的时间。在此例中，我们在循环的每次迭代中都能节省时间，因此节省的时间会迅速累积。不过请注意，我们是以牺牲空间为代价来提高效率的。如果列表已满，我们必须将数组大小声明为比用户限制大 1，以容纳哨兵值。

```
const int MAX_LENGTH = 100; // Maximum number of components + 1
```

也就是说，我们必须修改文档说明，或将数组声明更改为：

```
ItemType data[MAX_LENGTH + 1];
```

该注释描述了此循环的处理过程。请回顾，原型（规范）文档面向用户，不包含实现细节。如果代码使用了不寻常的算法，则应在函数的定义文档中注明此事实，该文档面向代码的维护者。

## 迭代器

迭代器用于复合类型，以允许用户逐个组件处理整个结构。为了让用户按顺序访问每个项目，我们提供三个操作：一个用于初始化迭代（一个类似于使用文件的 **打开** 过程），一个用于确定是否还有更多项目，以及一个在每次调用时返回“下一个组件”副本的操作。然后用户可以设置一个循环来处理每个组件。我们将这些操作称为 **重置列表**、**是否有下一个** 和 **获取下一个项目**。请注意，**重置列表** 和 **是否有下一个** 本身不是迭代器，而是支持迭代的辅助函数。另一种迭代器会获取一个操作并将其应用于列表中的每个元素。

重置列表函数类似于文件的打开操作，其中文件指针位于文件开头，以便第一个输入操作访问文件的第一个组件。第一个项目在哪里？在位置 0；因此 currentPos 必须初始化为 0。由于构造函数为第一次迭代设置了列表，重置列表仅在后续迭代中调用。但是，如果它在第一次迭代中被调用，也不会造成任何损害：currentPos 只是被设置了两次。

获取下一个项目操作类似于输入操作；它访问下一个项目（即 currentPos 处的项目），递增 currentPos，并返回它访问的项目。如果最后一个项目已被访问，会发生什么情况？是否有下一个 将返回 false。是否有下一个 如何识别何时已访问最后一个项目？通过测试 currentPos 是否等于 length。

```
void List::ResetList()
{
  currentPos = 0;
}

bool List::HasNext() const
{
  return (currentPos != length);
}

ItemType List::GetNextItem()
{
  ItemType item;
  item = data[currentPos];
  currentPos++;
  return item;
}
```

重置列表 和 获取下一个项目 旨在用于客户端程序中的循环，以遍历列表中的所有项目。获取下一个项目 规范中的前置条件可防止尝试访问不在列表中的数组元素。请回顾温度程序。是否有下一个 和 获取下一个 项目 各被使用一次来打印原始列表；重置列表、是否有下一个 和 获取下一个 项目 各被使用一次来打印更正后的列表。

## 软件维护案例研究：为 List 类添加排序功能

虽然我们正在实现一个未排序列表 ADT，但有时 List 类的用户可能希望在打印列表之前将列表组件重新排列为某个顺序。例如，用户可能希望将一组股票编号按升序或降序排列，或者用户可能希望将一组单词按字母顺序排列。在软件开发中，将列表项目按顺序排列是一种非常常见的操作，称为排序。

排序。将列表的组件按顺序排列（例如，将单词按字母顺序排列，或将数字按升序或降序排列）。

如果给你一张写有 20 个数字一列的纸，并要求你将这些数字按升序写出，你可能会执行以下操作：
- 遍历列表，寻找最小的数字。
- 在纸的第二列中写下它。
- 从原始列表中划掉该数字。
- 重复该过程，始终在原始列表中剩余的数字里寻找最小的数字。
- 当所有数字都被划掉时停止。

我们可以直接在 C++ 中实现此算法，但需要两个数组——一个用于原始列表，另一个用于排序后的列表。如果列表很大，我们可能没有足够的内存来存储两份副本。另外，如何“划掉”数组组件？我们可以通过将值替换为类似 INT_MAX 的虚拟值来模拟划掉值。也就是说，我们将被划掉的变量的值设置为不会干扰其余组件处理的内容。但是，我们手动算法的一个小变体允许我们就地对组件进行排序。我们不必使用第二个数组；可以通过将值与当前占据该位置的组件交换位置，将值放入列表中其适当的位置。

我们可以按如下方式描述该算法：在列表中查找最小值，并将其与列表中第一个位置的组件交换。在列表中查找次小值，并将其与列表中第二个位置的组件交换。此过程持续进行，直到所有组件都位于其适当位置。图 13.5 说明了该算法的工作原理。

请注意，我们对列表进行 length-1 次遍历，因为 count 从 0 运行到 length-2。当 count 等于 length-1 时，不需要执行循环，因为在前面的组件排序后，最后一个值 data[length-1] 已位于其适当位置。

这种排序称为直接选择排序，属于一类称为选择排序的排序。有多种类型的排序算法。选择排序的特点是在每次迭代中找到未排序部分中剩余的最小值（或最大值），并将其与由迭代计数器索引的值交换。交换两个变量的内容需要一个临时变量，以免丢失任何值（参见图 13.6）。

以下是 List 类排序操作的代码。请注意，函数声明的文档说明操作的作用；函数定义的文档说明函数如何执行操作。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_910_0.png)

### 图 13.5 直接选择排序

![](img/bd41361c8cd4e736eeb035c1237fbe0f_910_1.png)

### 图 13.6 交换两个变量 x 和 y 的内容

```
void Sort();
// Post: List items have been put into ascending order either alphabetical
//     or numeric depending on ItemType.
// void List::Sort ()
// // Post: Straight selection sort has been used to sort the list items
// {
ItemType temp;
int passCount; // Outer loop control variable
int searchIndex; // Inner loop control variable
int minIndex; // Index of minimum so far
for (passCount = 0; passCount < length - 1; passCount++)
{
minIndex = passCount;
// Find the index of the smallest component
// In data[passCount..length-1]
for (searchIndex = passCount + 1; searchIndex < length;
searchIndex++)
if (data[searchIndex] < data[minIndex])
minIndex = searchIndex;
// Swap data[minIndex] and data[passCount]
temp = data[minIndex];
data[minIndex] = data[passCount];
data[passCount] = temp;
}
}
```

在每次循环遍历中，我们在列表的其余部分（data[passCount] 到 data[length-1]）中查找最小值。因此，minIndex 被初始化为 passCount，内层循环从 searchIndex 等于 passCount+1 运行到 length-1。退出内层循环后，minIndex 包含最小值的位置。（请注意，if 语句是循环中唯一的语句。）我们也可能将一个组件与其自身交换——如果剩余列表中没有比 data[passCount] 更小的值，就会发生这种情况。我们可以通过检查 minIndex 是否等于 passCount 来避免这种不必要的交换。由于此比较将在外层循环的每次迭代中进行，因此不检查这种可能性并偶尔将某个东西与其自身交换更高效。如果我们要排序的组件比简单的数字复杂得多，我们可能会重新考虑此决定。

以下是在温度程序中插入的行以及值排序后的正确输出。

```
temps.sort();
```
