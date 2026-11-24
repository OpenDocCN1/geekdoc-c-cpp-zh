

![](img/750b92790cdabe8df976962ba8bc905d_635_0.png)

## 对范围进行分区

继续递增 i 而 values[i] < pivot，并继续递减 j 而 values[j] > pivot。下图显示该过程停止时的 i 和 j。

![](img/750b92790cdabe8df976962ba8bc905d_635_1.png)

## 扩展分区

现在交换位置 i 和 j 上的值，进一步扩大两个区域。继续进行，直到 i < j。以下是分区函数的代码：

```
def partition(values, start, to) :
    pivot = values[start]
    i = start - 1
    j = to + 1
    while i < j :
        i = i + 1
        while values[i] < pivot :
            i = i + 1
        j = j - 1
        while values[j] > pivot :
            j = j - 1
        if i < j :
            temp = values[i] # Swap the two elements.
            values[i] = values[j]
            values[j] = temp
    return j
```

平均而言，快速排序算法是一个 O(n log(n)) 算法。快速排序算法只有一个不幸的方面。其最坏情况运行时行为是 O(n^2)。此外，如果将枢轴元素选为区域的第一个元素，那么当输入集已经排序时就会出现这种最坏情况——这是实践中常见的情况。通过更巧妙地选择枢轴元素，我们可以使最坏情况发生的可能性极低。这种“调优”的快速排序算法被广泛使用，因为它们的性能通常非常出色。

![](img/750b92790cdabe8df976962ba8bc905d_635_2.png)

在快速排序中，将元素分为两组，分别保存较小和较大的元素。然后对每组进行排序。实践中常见的另一种改进是，当列表较短时切换到插入排序，因为对于短列表，使用插入排序的操作总数更少。有关演示快速排序算法的程序，请参阅源代码中的 ch12/quicksort.py。

## 计算机与社会 12.1 第一位程序员

![](img/750b92790cdabe8df976962ba8bc905d_636_0.png)

在口袋计算器和个人计算机出现之前，航海家和工程师使用机械加法机、计算尺以及对数和三角函数表来加快计算速度。这些表格——其数值必须手工计算——臭名昭著地不准确。数学家查尔斯·巴贝奇（1791–1871）有这样的洞见：如果能制造出一台自动生成印刷表格的机器，就可以避免计算和排版错误。巴贝奇着手为此目的开发一台机器，他称之为差分机，因为它使用连续差分来计算多项式。例如，考虑函数 f(x) = x²。写下 f(1)、f(2)、f(3) 等的值。然后取连续值之间的差：

| 1 |   |   |   |   |
|---|---|---|---|---|
| 8 | 7 |   |   |   |
| 27 | 19 | 12 |   |   |
| 64 | 37 | 24 | 6 |   |
| 125 | 61 | 30 | 6 |   |
| 216 | 91 |   |   |   |

这种方法非常有吸引力，因为机械加法机早已为人所知。它们由齿轮组成，每个轮子有 10 个齿，用于表示数字，并配有处理一个轮子到下一个轮子进位的机制。乘法机易碎且不可靠，难以编程。另一方面，[它们]易碎且不可靠。巴贝奇建造了差分机的成功原型，并用自己的钱和政府拨款继续制造这台打印表格的机器。然而，由于资金问题和制造困难，[它]从未达到所需的精度，因此从未完工。

重复该过程，对第二列中连续值取差，然后再重复一次：

| 1 |   |   |   |   |
|---|---|---|---|---|
| 8 | 7 |   |   |   |
| 27 | 19 | 12 |   |   |
| 64 | 37 | 24 | 6 |   |
| 125 | 61 | 30 | 6 |   |
| 216 | 91 |   |   |   |

现在差值全部相同。你可以通过一种加法模式来检索函数值——你需要知道模式边缘的值和常数差值。你可以亲自试一下：在纸上写下高亮显示的数字，然后通过添加北面和西北面位置的数字来填充其他数字。

![](img/750b92790cdabe8df976962ba8bc905d_636_1.png)

巴贝奇差分机的复制品

在研制差分机期间，巴贝奇构想了一个他称为分析机的更宏大的愿景。差分机设计用于执行有限的一组计算——它只不过是今天的口袋计算器。但巴贝奇意识到，这样的机器可以通过存储程序和数据来实现可编程。分析机的内部存储将由 1,000 个寄存器组成，每个寄存器 50 个十进制数字。程序和常数将存储在穿孔卡上——这种技术在当时通常用于织机上的图案编织。

Ada 奥古斯塔，洛夫莱斯伯爵夫人（1815–1852），是拜伦勋爵的独生女，是查尔斯·巴贝奇的朋友和赞助人。Ada Lovelace 是最早意识到这种机器潜力的人之一，不仅用于计算数学表格，还用于处理非数字数据。许多人认为她是世界上第一位程序员。

## 12.6 搜索

在列表中搜索元素是一项极其常见的任务。与排序一样，正确的算法选择可以产生巨大的差异。

### 12.6.1 线性搜索

假设你需要查找朋友的电话号码。你在电话簿中查找朋友的名字，自然可以很快找到，因为电话簿是按字母顺序排列的。现在假设你有一个电话号码，必须知道它属于谁。你当然可以拨打该号码，但假设对方无人接听。你可以逐个查看电话簿中的号码，直到找到该号码。这显然需要大量的工作，除非你走投无路，否则不会尝试。

> 线性搜索会检查列表中的所有值，直到找到匹配项或到达末尾。

这个思想实验展示了在未排序数据集中搜索与在已排序数据集中搜索之间的区别。接下来的两个部分将正式分析这种区别。

如果你想在任意顺序出现的值序列中查找一个数字，无法加快搜索速度。你只需遍历所有元素，直到找到匹配项或到达末尾。这称为线性搜索或顺序搜索。这是 Python 的 in 运算符在确定给定元素是否包含在列表中时使用的算法。

> 线性搜索在 O(n) 步骤内定位列表中的一个值。

线性搜索需要多长时间？如果我们假设目标元素存在于列表 values 中，那么平均搜索会访问 n/2 个元素，其中 n 是列表的长度。如果不存在，则必须检查所有 n 个元素以验证其不存在。无论哪种情况，线性搜索都是一个 O(n) 算法。

以下是一个在整数列表 values 上执行线性搜索的函数。在搜索目标时，搜索函数返回匹配项的第一个索引，如果目标不出现在 values 中，则返回 -1。

```
ch12/linearsearch.py

##
# This module implements a function for executing linear searches in a list.
#
#
# Finds a value in a list, using the linear search algorithm.
# @param values the list to search
# @param target the value to find
# @return the index at which the target occurs, or -1 if it does not occur in the list
#
def linearSearch(values, target) :
    for i in range(len(values)) :
        if values[i] == target :
            return i

    return -1
```

```
ch12/lineardemo.py

##
# This program demonstrates the linear search algorithm.
#

from random import randint
from linearSearch import linearSearch

# Construct random list.
n = 20
values = []
for i in range(n):
    values.append(randint(1, 100))
print(values)

done = False
while not done:
    target = int(input("Enter number to search for, -1 to quit: "))
    if target == -1:
        done = True
    else:
        pos = linearSearch(values, target)
        if pos == -1:
            print("Not found")
        else:
            print("Found in position", pos)
```

## 程序运行

```
[46, 99, 45, 57, 64, 95, 81, 69, 11, 97, 6, 85, 61, 88, 29, 65, 83, 88, 45, 88]
Enter number to search for, -1 to quit: 64
Found in position 4
Enter number to search for, -1 to quit: -1
```

## 12.6.2 二分搜索

现在让我们在先前排序过的数据序列中搜索一个目标。当然，我们仍然可以进行线性搜索，但结果表明我们可以做得好得多。考虑以下已排序的列表 values：

![](img/750b92790cdabe8df976962ba8bc905d_638_0.png)

我们想看看目标 15 是否在数据集中。让我们通过查找目标是在列表的前半部分还是后半部分来缩小搜索范围。数据集前半部分的最后一个值 values[4] 是 9，小于目标。因此，我们应该在列表的后半部分查找匹配项，即在序列中：

![](img/750b92790cdabe8df976962ba8bc905d_638_1.png)

此序列的中间元素是 20，因此目标必须位于序列中：

![](img/750b92790cdabe8df976962ba8bc905d_638_2.png)

这个非常短的序列前半部分的最后一个值是 12，小于目标，因此我们必须查看后半部分：

![](img/750b92790cdabe8df976962ba8bc905d_638_3.png)

