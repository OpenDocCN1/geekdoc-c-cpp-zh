

![](img/072322c3be4443731901ac3fb2a79d1a_715_0.png)

## 图 13.9a 和 b 二分查找函数代码演练（项为 13）

让我们对二分查找算法进行代码演练。要查找的值是 24。图 13.9a 显示了第一次迭代期间 first、last 和 middle 的值。在此次迭代中，24 与 data[middle] 中的值 103 进行比较。因为 24 小于 103，last 变为 middle-1，first 保持不变。图 13.9b 显示了第二次迭代期间的情况。这次，24 与 data[middle] 中的值 72 进行比较。因为 24 小于 72，last 变为 middle-1，first 同样保持不变。

在第三次迭代（图 13.9c）中，middle 和 first 都是 0。值 24 与 data[middle] 中的值 12 进行比较。因为 24 大于 12，first 变为 middle+1。在第四次迭代（图 13.9d）中，first、last 和 middle 都相同。再次，24 与 data[middle] 中的值进行比较。因为 24 小于 64，last 变为 middle-1。现在 last 小于 first，过程停止；found 为 false。

二分查找是我们迄今为止研究过的最复杂的算法。下表显示了使用与前面示例相同的数据查找值 106、400 和 406 时的 first、last、middle 和 data[middle]。请仔细查看本表中的结果。

![](img/072322c3be4443731901ac3fb2a79d1a_716_0.png)
![](img/072322c3be4443731901ac3fb2a79d1a_716_1.png)

## 图 13.9c 和 d（续）

| 项目 | first | last | middle | data[middle] | 循环终止条件 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 106 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 6 | 7 | 6 | 106 | found = true |
| 400 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 9 | 10 | 9 | 300 | |
| | 10 | 10 | 10 | 400 | found = true |
| 406 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 9 | 10 | 9 | 300 | |
| | 10 | 10 | 10 | 400 | |
| | 11 | 10 | | | last < first |

请注意，在本表中，无论我们查找的是 106、400 还是 406，循环都从未执行超过四次。事实上，在包含 11 个组件的列表中，它从未执行超过四次，因为每次循环都将列表减半。下表按查找某个项所需的平均迭代次数比较了顺序查找和二分查找。

| 列表长度 | 平均迭代次数 | |
|---|---|---|
| | 顺序查找 | 二分查找 |
| 10 | 5.5 | 2.9 |
| 100 | 50.5 | 5.8 |
| 1000 | 500.5 | 9.0 |
| 10,000 | 5000.5 | 12.4 |

如果二分查找快这么多，为什么不一直使用它？就循环次数而言，它当然更快，但二分查找循环内执行的计算比其他查找算法更多。因此，如果列表中的组件数量较少（例如，少于 20 个项），顺序查找算法更快，因为它在每次迭代中执行的工作更少。随着列表中组件数量的增加，二分查找算法变得相对更高效。但是，请记住，二分查找要求列表已排序，而排序需要时间。在决定使用哪种查找算法时，请牢记三个因素：

- 1. 要搜索的列表长度
- 2. 列表是否已排序
- 3. 列表将被搜索的次数

鉴于 BinarySearch 函数（SortedList 类的私有成员），实现 IsThere 函数（类的公有成员）很容易。

```
bool SortedList::IsThere(ItemType item) const
// Calls helper function BinarySearch to look for item
{
    bool found;
    int position;    // Not used but required for BinarySearch
    BinarySearch(item, found, position);
    return found;
}
```

IsThere 的函数体调用 BinarySearch，在变量 found 和 position 中获得搜索结果。就像孩子们的“传话”游戏一样，IsThere 从 BinarySearch 接收 found 的值，并简单地将其传递给客户端（通过返回语句）。IsThere 的函数体不关心在哪里找到了该项，因此它忽略了 position 参数中返回的值。我们在设计 BinarySearch 时为什么要包含这个第三个参数？答案是，接下来我们将要介绍的 Delete 操作会调用 BinarySearch 并确实使用 position 参数。

## 删除

在 List 类的 Delete 函数中，我们通过将列表中的最后一个组件移上来填充被删除项的位置来删除一个项。虽然此算法适用于未排序的列表，但不适用于已排序的列表。将最后一个组件移动到列表中的任意位置几乎肯定会打乱组件的排序顺序。相反，我们需要一种针对已排序列表的新算法。

让我们调用 BinarySearch 来告知要删除的项的位置。然后，我们可以通过将所有剩余数组元素上移一个位置来“挤出”被删除的项：

```
If found
    Shift remainder of list up
    Decrement length
```

列表上移算法如下：

```
Set data[position] = data[position+1]
Set data[position+1] = data[position+2]
.
.
.
```

这是该算法的代码版本：

```
void SortedList::Delete (ItemType item)
// Calls helper function BinarySearch to find if the item is in the list
// and the index position if there
{
    bool found; // True if item is found
    int position; // Position of item, if found
    int index; // Index and loop control variable

    BinarySearch(item, found, position);

    if (found)
    {
    // Shift data[position..length-1] up one position
    // for (index = position; index < length - 1; index++)
    data[index] = data[index+1];
    length--;
    }
}
```

下面是一个类似的客户端程序，它读取单词而不是数字：

![](img/072322c3be4443731901ac3fb2a79d1a_718_0.png)

```
outData.open("words.ans");
inData >> oneWord; // Get a word
while (inData && !words.IsFull())
{
    if (words.IsThere(oneWord))
    words.Insert(oneWord);
    inData >> oneWord;
}
// Output original list
// Set up for an iteration
outData << words.GetLength() << " unique words." << endl;
while (words.HasNext())
{
    oneWord = words.GetNextItem();
    outData << oneWord << endl;
}
inData.close();
outData.close();
return 0;
}
```

SortedList 类中唯一必要的更改是从
typedef int ItemType; // Type of each component
到
using namespace std;
typedef string ItemType; // Type of each component

![](img/072322c3be4443731901ac3fb2a79d1a_719_0.png)
![](img/072322c3be4443731901ac3fb2a79d1a_719_1.png)

## 理论基础

### 查找和排序的复杂度

![](img/072322c3be4443731901ac3fb2a79d1a_720_0.png)

我们在第 6 章中引入了 Big-O 表示法，作为比较不同算法所做工作量的一种方法。让我们将其应用于本章开发的算法，并看看它们之间如何比较。在每个算法中，我们从包含若干个值 N 的列表开始。

在最坏情况下，我们的 `List::IsThere` 函数扫描所有 N 个值来定位一个项。因此，它需要 N 个步骤才能执行。平均而言，`List::IsThere` 大约需要 N/2 个步骤来找到一个项；但是，请记住，在 Big-O 表示法中，我们忽略常数因子（以及低阶项）。因此，函数 `List::IsThere` 是一个阶 N 算法，即 O(N) 算法。

`IsThere` 的替代版本也是一个 O(N) 算法，因为尽管我们在每次循环迭代中节省了一次比较，但执行的迭代次数相同。但是，在不改变迭代次数的情况下使循环更高效，会减少算法工作公式中 N 乘以的常数（步骤数）。因此，函数 `List::IsThere` 的替代版本被认为比 `List::IsThere` 快一个常数因子。

那么我们为已排序列表中的顺序查找所提出的算法呢？对于列表中缺少该项的情况，迭代次数会减少。然而，我们所做的只是将原本需要 N 步骤的情况，平均时间减少到 N/2 步骤。因此，这个算法也是 O(N)。

现在考虑 `BinarySearch`。在最坏情况下，它在每次迭代中消除剩余列表组件的一半。因此，最坏情况下的迭代次数等于 N 需要除以 2 多少次才能只剩下一个值。这个数是通过取 N 的以 2 为底的对数（写作 log2 N）来计算的。以下是不同 N 值的 log2 N 示例：

| N | Log2 N |
|---|---|
| 2 | 1 |
| 4 | 2 |
| 8 | 3 |
| 16 | 4 |
| 32 | 5 |
| 1024 | 10 |
| 32,768 | 15 |
| 1,048,576 | 20 |
| 33,554,432 | 25 |
| 1,073,741,824 | 30 |

如您所见，对于超过 10 亿个值的列表，`BinarySearch` 只需 30 次迭代。它绝对是搜索大列表的最佳选择。诸如 `BinarySearch` 之类的算法被称为对数阶算法。

