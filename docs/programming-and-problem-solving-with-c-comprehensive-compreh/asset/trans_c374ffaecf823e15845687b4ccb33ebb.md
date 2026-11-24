

![](img/bd41361c8cd4e736eeb035c1237fbe0f_917_0.png)

## 图 13.7 将项目插入有序列表

```
Set index = length - 1
WHILE index >= 0 AND item < data[index]
    Set data[index + 1] = data[index]
    Decrement index
Set data[index + 1] = item
Increment length
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_917_1.png)

请注意，即使列表为空，此算法也能正常工作。当列表为空时，**length** 为 0，而 While 循环体不会被执行。因此，**item** 被存储到 **data[0]**，且 **length** 递增为 1。如果 **item** 是最小的，算法是否有效？如果是最大的呢？让我们来看看：如果 **item** 是最小的，循环体将执行 **length** 次，且 **index** 为 -1。因此，**item** 被存储到位置 0，即其应在的位置。如果 **item** 是最大的，循环体不会被执行。**index** 的值仍为 **length**-1，因此 **item** 被存储到 **data[length]**，即其应在的位置。

你是否会感到惊讶，一般情况也能处理特殊情况？这种情况并非时时发生，但发生频率足够高，以至于以一般情况作为起点是良好的编程实践。如果我们从特殊情况入手，通常能得出正确的解决方案，但可能没有意识到无需单独处理特殊情况。因此，应从一般情况入手，然后仅将一般情况无法正确处理的那些情形视为特殊情况。

此算法是另一种通用排序算法——_插入排序_ 的基础，在该算法中，值会一次一个地插入到原本为空的列表中。当输入数据必须排序时，常使用插入排序；每个值在读取时都会被放置到其合适的位置。我们在本章末尾的问题解决案例研究中使用了这种技术。

## 顺序查找

在未排序列表中查找项目时，直到到达列表末尾才会发现项目缺失。如果列表已经排序，当我们超过项目应在的位置时，就知道该项目缺失。例如，假设列表包含以下值：7

- 11
- 13
- 76
- 98
- 102

如果我们要查找 12，只需将 12 与 7、11 和 13 进行比较，即可知道 12 不在列表中。

如果搜索项目大于当前列表元素，则移动到下一个元素。如果项目等于当前元素，则我们找到了要查找的内容。如果项目小于当前元素，则我们知道它不在列表中。在最后两种情况中的任何一种中，我们都会停止查找。我们可以用以下代码以算法的方式重述此过程，其中如果找到了搜索项目，found 将被设置为 true：

```
// Sequential search in a sorted list
index = 0;
while (index < length && item > data[index])
    index++;
found = index < length && item == data[index];
```

平均而言，以这种方式搜索已排序列表查找项目所需的迭代次数，与搜索未排序列表相同。这种新算法的优势在于，我们能更早发现项目缺失。因此，它略高效一些。然而，搜索已排序列表还有更好的方法。

## 二分查找

在已排序列表上的第二种搜索算法，无论是查找项目还是发现项目缺失，都比顺序查找快得多。这种算法称为二分查找。二分查找基于逐次逼近的原理。算法将列表分为两半（除以 2——这就是为什么它被称为二分查找），并决定下一步在哪一半查找。对所选部分的列表进行分割的过程会重复，直到找到项目或确定项目不在列表中为止。

这种方法类似于我们查字典的方式。我们在字典中间打开它，并将要查找的单词与翻到的页面上的单词进行比较。如果我们要查找的单词位于此单词之前，我们就在字典的左半部分继续搜索。否则，我们就在右半部分继续搜索。我们重复此过程，直到找到单词。如果单词不在那里，我们就会意识到要么拼写有误，要么字典不完整。

二分查找的算法如下所示。在此算法中，值列表位于数组 data 中，要查找的值是 item（参见图 13.8）。

- 1. 将 item 与 data[middle] 进行比较。如果 item = data[middle]，则我们已找到它。如果 item < data[middle]，则在 data 的前半部分查找。如果 item > data[middle]，则在 data 的后半部分查找。
- 2. 将 data 重新定义为下一步要搜索的那一半，并重复步骤 1。
- 3. 当找到 item 或知道它缺失时停止。当无处可查且仍未找到它时，我们知道它缺失。

这个算法应该很容易理解。每次比较时，最好的情况是我们找到了要查找的项目；最坏的情况是我们从考虑中排除了剩余列表的一半。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_920_0.png)

我们需要跟踪可查找的第一个位置（**first**）和最后一个位置（**last**）。在任一时刻，我们只在 **data[first]** 到 **data[last]** 之间查找。当函数开始时，**first** 设置为 0，**last** 设置为 **length**-1，以涵盖整个列表。

我们之前的三种搜索算法都是布尔观察器操作。它们只是回答一个简单的问题：该项目在列表中吗？让我们将二分查找编码为一个 void 函数，它不仅询问项目是否在列表中，还询问是哪一个（如果项目存在）。为此，我们需要向参数列表添加两个参数：一个布尔标志 **found**（用于告知项目是否在列表中）和一个整数变量 **position**（用于告知是哪个项目）。如果 **found** 为 false，**position** 未定义。

```
void SortedList::
BinarySearch(ItemType item, bool& found, int& position)
// Uses binary search algorithm to search list for item.
// If item is found, found is true and position is its index;
// else found is false and position is undefined
{
int first = 0; // Lower bound on list
int last = length - 1; // Upper bound on list
int middle; // Middle index on list
found = false;
while (last >= first && !found)
{
middle = (first + last) / 2;
if (item < data[middle])
// item is not in data[middle..last]
last = middle - 1;
else if (item > data[middle])
// item is not in data[first..middle]
first = middle + 1;
else
// item == data[middle]
found = true;
}
if (found)
position = middle;
}
```

**BinarySearch** 应该是 **SortedList** 类的公共成员吗？不。该函数返回找到项目的数组元素索引。对 **SortedList** 的客户端来说，数组索引毫无用处。包含列表项目的数组被封装在类的私有部分中，客户端无法访问。如果你查看 **SortedList** 类声明，你会发现函数 **BinarySearch** 是一个 *私有*（非公共）类成员。我们打算在实现公共操作 **IsThere** 和 **Delete** 时将其用作辅助函数。文档反映了它是辅助函数：函数声明没有文档，而函数定义说明了所使用的算法。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_922_0.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_922_1.png)

图 13.9A 和 B 二分查找函数代码演练（项目为 13）让我们来演练二分查找算法。要查找的值是 24。图 13.9A 显示了第一次迭代期间 first、last 和 middle 的值。在此次迭代中，24 与 data[middle] 中的值 103 进行比较。因为 24 小于 103，last 变为 middle-1，first 保持不变。图 13.9B 显示了第二次迭代期间的情况。这次，24 与 data[middle] 中的值 72 进行比较。因为 24 小于 72，last 变为 middle-1，first 同样保持不变。

在第三次迭代（图 13.9C）中，middle 和 first 都是 0。值 24 与 data[middle] 中的值 12 进行比较。因为 24 大于 12，first 变为 middle+1。在第四次迭代（图 13.9D）中，first、last 和 middle 都相同。再次，24 与 data[middle] 中的值进行比较。因为 24 小于 64，last 变为 middle-1。现在 last 小于 first，过程停止；found 为 false。

二分查找是我们迄今为止研究过的最复杂的算法。下表显示了使用与前一个示例相同的数据搜索值 106、400 和 406 时的 first、last、middle 和 data[middle]。请仔细查看此表中的结果。

