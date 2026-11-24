

## 插入

要向一个已经排序的列表中添加一个新值，我们可以将新值存储在 `data[length]` 处，递增 `length`，然后再次对数组进行排序。然而，这种解决问题的方法 *不是* 高效的方法。插入五个新项会导致五次独立的排序操作。

如果我们要手动将一个值插入到已排序的列表中，我们会将新值写在一旁，并画一条线显示它应该放置的位置。要找到这个位置，我们从顶部开始扫描列表，直到找到一个大于我们要插入的值的值。新值放在该位置的前面。

我们可以在 `Insert` 函数中使用类似的过程。我们通过手动算法找到列表中的正确位置。我们不将值写在一旁，而是将所有大于新值的值向下移动一位，为其腾出空间。主算法如下所示，其中 `item` 是要插入的值。

```text
WHILE place not found AND more places to look
    IF item > current component in list
        increment current position
    ELSE
        Place found
    Shift remainder of list down
    Insert item
    Increment length
```

假设 `index` 是要插入 `item` 的位置，Shift List Down 的算法是

```text
Set data[length] = data[length-1]
Set data[length-1] = data[length-2]
.
.
.
Set data[index+1] = data[index]
```

该算法在 **图 13.7** 中有所插图。它基于我们手动完成任务的方式。通常，这种改编是解决问题的最佳方式。然而，在这种情况下，进一步思考会发现一种稍微更好的方法。请注意，我们从列表的前面开始搜索（人们总是如此），并从列表的末尾向上向下移动。我们可以通过从列表的 *末尾* 开始来结合搜索和移动。

如果 `item` 是要插入的新项，我们可以将 `item` 与 `data[length-1]` 中的值进行比较。如果 `item` *小于* 此值，我们将 `data[length-1]` 放入 `data[length]`，并将 `item` 与 `data[length-2]` 中的值进行比较。此过程将持续，直到我们找到 `item`

![](img/072322c3be4443731901ac3fb2a79d1a_711_0.png)

### 图 13.7 将项插入已排序列表

大于或等于列表中的项。然后我们将 item 直接存储在其下方。以下是算法：

```text
Set index = length - 1
WHILE index >= 0 AND item < data[index]
    Set data[index + 1] = data[index]
    Decrement index
Set data[index + 1] = item
Increment length
```

```cpp
void SortedList::Insert(ItemType item)
// Search for insertion point begins at the end. Items are compared
// and shifted until insertion place is found.
{
    int index;
    index = length - 1;
    while (index >= 0 && item < data[index])
    {
        data[index+1] = data[index];
        index--;
    }
    data[index+1] = item;    // Insert item
    length++;
}
```

请注意，即使列表为空，此算法也有效。当列表为空时，length 为 0，而 While 循环体不会被执行。因此 item 被存储在 data[0] 中，length 递增到 1。如果 item 是最小的，该算法有效吗？如果是最大的呢？让我们来看看：如果 item 是最小的，循环将执行 length 次，index 为 -1。因此 item 被存储在位置 0，即它应该在的地方。如果 item 是最大的，循环体不会被执行。index 的值仍然是 length-1，因此 item 被存储在 data[length] 中，即它应该在的地方。

你是否惊讶于一般情况也能处理特殊情况？这种情况并非时常发生，但发生得足够频繁，以至于从一般情况开始是良好的编程实践。如果我们从特殊情况开始，通常会生成一个正确的解决方案，但我们可能没有意识到不需要单独处理特殊情况。因此，从一般情况开始，然后仅将一般情况无法正确处理的那些情况视为特殊情况。

此算法是另一种通用排序算法——插入排序的基础，其中值一次一个地插入到原本为空的列表中。当输入数据必须排序时，通常使用插入排序；每个值在读取时都会被放入其正确的位置。我们在本章末尾的问题解决案例研究中使用了这种技术。

## 顺序搜索

当我们在未排序的列表中搜索一个项时，直到到达列表末尾才会发现该项缺失。如果列表已经排序，当我们超过该项在列表中应该所在的位置时，就知道该项缺失。例如，假设列表包含以下值：

- 7
- 11
- 13
- 76
- 98
- 102

如果我们要查找 12，只需将 12 与 7、11 和 13 进行比较，就知道 12 不在列表中。

如果搜索项大于当前列表组件，我们将移动到下一个组件。如果项等于当前组件，我们就找到了要查找的内容。如果项小于当前组件，那么我们知道它不在列表中。在最后两种情况中的任何一种，我们都停止查找。我们可以用以下代码算法化地重现这一过程，其中如果找到了搜索项，found 将被设置为 true：

```cpp
// Sequential search in a sorted list
index = 0;
while (index < length && item > data[index])
index++;
found = (index < length && item == data[index]);
```

平均而言，以这种方式搜索已排序列表找到一个项所需的迭代次数与搜索未排序列表相同。这种新算法的优点是，我们能更早地发现某个项缺失。因此，它略高效一些。然而，在已排序列表中搜索还有更好的方法。

## 二分搜索

在已排序列表上的第二种搜索算法比顺序搜索快得多，无论是查找某个项还是发现某个项缺失。这种算法称为二分搜索。二分搜索基于逐次逼近的原理。该算法将列表分为两半（除以 2——这就是为什么它被称为二分搜索），并决定下一步在哪一半中查找。对列表所选部分的划分会重复进行，直到找到该项或确定该项不在列表中。

这种方法类似于我们在字典中查找单词的方式。我们在字典中间翻开，并将单词与翻到的页面上的单词进行比较。如果我们要查找的单词出现在这个单词之前，我们就在字典的左半部分继续搜索。否则，我们就在右半部分继续搜索。我们重复此过程，直到找到单词。如果它不在那里，我们要么意识到单词拼写错误，要么字典不完整。

二分搜索的算法如下所示。在此算法中，值列表在数组 data 中，要查找的值是 item（参见图 13.8）。

- 1. 将 item 与 data[middle] 进行比较。如果 item = data[middle]，则我们已找到它。如果 item < data[middle]，则我们在 data 的前半部分查找。如果 item > data[middle]，则我们在 data 的后半部分查找。
- 2. 将 data 重新定义为我们下一步要搜索的那一半，并重复步骤 1。
- 3. 当我们找到 item 或知道它缺失时停止。当没有其他地方可查找且我们仍未找到它时，我们知道它缺失。

这个算法应该很容易理解。每次比较时，最好的情况是我们找到了要搜索的项；最坏的情况是我们将剩余列表的一半排除在考虑之外。

![](img/072322c3be4443731901ac3fb2a79d1a_713_0.png)

我们需要跟踪可以查找的第一个位置（first）和最后一个位置（last）。在任何一时刻，我们只在 data[first] 到 data[last] 之间查找。当函数开始时，first 设置为 0，last 设置为 length-1，以涵盖整个列表。

我们之前的三种搜索算法都是布尔观察操作。它们回答一个简单的问题：这个项在列表中吗？让我们将二分搜索编码为一个 void 函数，它不仅询问项是否在列表中，还询问它是哪一个（如果项存在）。为此，我们需要向参数列表添加两个参数：一个布尔标志 found（用于告诉我们项是否在列表中）和一个整数变量 position（用于告诉我们是哪个项）。如果 found 为 false，则 position 未定义。

![](img/072322c3be4443731901ac3fb2a79d1a_714_0.png)

BinarySearch 应该是 SortedList 类的公共成员吗？不。该函数返回找到项的数组元素索引。对 SortedList 的客户端来说，数组索引毫无用处。包含列表项的数组被封装在类的私有部分中，客户端无法访问。如果你查看 SortedList 类声明，你会发现函数 BinarySearch 是一个私有（而非公共）类成员。我们打算在实现公共操作 IsThere 和 Delete 时将其用作辅助函数。文档反映了它是一个辅助函数：函数声明没有文档，而函数定义说明了所使用的算法。

