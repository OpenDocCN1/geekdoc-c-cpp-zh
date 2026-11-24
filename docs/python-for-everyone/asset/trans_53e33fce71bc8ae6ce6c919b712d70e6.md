

29 while iFirst < len(first) and iSecond < len(second) :
30     if first[iFirst] < second[iSecond] :
31         values[j] = first[iFirst]
32         iFirst = iFirst + 1
33     else:
34         values[j] = second[iSecond]
35         iSecond = iSecond + 1
36 
37     j = j + 1
38 
39 # Note that only one of the two loops below copies entries.
40 # Copy any remaining entries of the first list.
41 while iFirst < len(first) :
42     values[j] = first[iFirst]
43     iFirst = iFirst + 1
44     j = j + 1
45 
46 # Copy any remaining entries of the second list.
47 while iSecond < len(second) :
48     values[j] = second[iSecond]
49     iSecond = iSecond + 1
50     j = j + 1

### ch12/mergedemo.py

```
1 ##
2 # This program demonstrates the merge sort algorithm by
3 # sorting a list that is filled with random numbers.
4 #
5
6 from random import randint
7 from mergesort import mergeSort
8
9 n = 20
10 values = []
11 for i in range(n) :
12     values.append(randint(1, 100))
13 print(values)
14 mergeSort(values)
15 print(values)
```

### 程序运行

```
[8, 81, 48, 53, 46, 70, 98, 42, 27, 76, 33, 24, 2, 76, 62, 89, 90, 5, 13, 21]
[2, 5, 8, 13, 21, 24, 27, 33, 42, 46, 48, 53, 62, 70, 76, 76, 81, 89, 90, 98]
```

- 13. 为什么`mergeLists`函数末尾的两个while循环中只有一个会执行任何工作？
- 14. 手动在列表 8 7 6 5 4 3 2 1 上运行归并排序算法。
- 15. 归并排序算法通过递归处理两半来处理列表。描述一个类似的递归算法，用于计算列表中所有元素的和。

立即练习 现在你可以尝试本章末尾的练习：R12.11, P12.3, P12.16。

## 12.5 分析归并排序算法

归并排序算法看起来比选择排序算法复杂得多，并且似乎进行这些反复细分需要更长时间。然而，归并排序的计时结果看起来比选择排序好得多。

图2展示了一个表格和图表，对比了两组性能数据。如你所见，归并排序是巨大的改进。为了理解原因，让我们估计使用归并排序算法对列表进行排序所需的列表元素访问次数。首先，让我们来处理在第一半和第二半排序后发生的合并过程。

合并过程中的每一步都会向values添加一个元素。该元素可能来自first或second，在大多数情况下，必须比较两半中的元素以确定取哪一个。我们将每个元素计为3次访问（values一次，first和second各一次），总共3n次访问，其中n表示values的长度。此外，在开始时，我们需要从values复制到first和second，又产生了2n次访问，总共5n次。

如果令T(n)表示通过归并排序过程对n个元素范围进行排序所需的访问次数，则得到

```
T(n) = T\left(\frac{n}{2}\right) + T\left(\frac{n}{2}\right) + 5n
```

因为一半需要T(n/2)次访问。实际上，如果n不是偶数，则有一个大小为(n - 1)/2的子列表和一个大小为(n + 1)/2的子列表。虽然事实证明这个细节不影响计算结果，但我们暂时假设n是2的幂，例如n = 2^k。这样，所有子列表都可以均匀分成两部分。

不幸的是，公式

```
T(n) = 2T\left(\frac{n}{2}\right) + 5n
```

![](img/750b92790cdabe8df976962ba8bc905d_632_0.png)

| n | 归并排序（秒） | 选择排序（秒） |
|---|---|---|
| 10,000 | 0.105 | 9 |
| 20,000 | 0.223 | 38 |
| 30,000 | 0.344 | 85 |
| 40,000 | 0.470 | 147 |
| 50,000 | 0.599 | 228 |
| 60,000 | 0.729 | 332 |

图2 选择排序所用时间

并不明确地告诉我们$n$和$T(n)$之间的关系。为了理解这种关系，让我们使用相同的公式计算$T(n/2)$：

$$T\left(\frac{n}{2}\right) = 2T\left(\frac{n}{4}\right) + \frac{n}{2}$$

因此

$$T(n) = 2 \times 2T\left(\frac{n}{4}\right) + 5n + 5n$$

让我们再做一次：

$$T\left(\frac{n}{4}\right) = 2T\left(\frac{n}{8}\right) + 5\frac{n}{4}$$

因此

$$T(n) = 2 \times 2 \times 2T\left(\frac{n}{8}\right) + 5n + 5n + 5n$$

这推广到2、4、8，直到2的任意幂：

$$T(n) = 2^k T\left(\frac{n}{2^k}\right) + 5nk$$

回顾我们假设$n = 2^m$；因此，当$k = m$时，

$$\begin{aligned} T(n) &= 2^m T\left(\frac{n}{2^m}\right) + 5nm \\ &= nT(1) + 5nm \\ &= n + 5n \log_2(n) \end{aligned}$$

因为$n = 2^m$，所以$m = \log_2(n)$。

为了确定增长阶，我们舍去较低阶项$n$，剩下$5n \log_2(n)$。我们舍去常数因子5。通常也会舍去对数的底数，因为所有对数都通过一个常数因子相关。例如，

$$\log_2(x) = \log_{10}(x) / \log_{10}(2) = \log_{10}(x) \times 3.32193$$

因此我们说归并排序是一个$O(n \log(n))$算法。

> 归并排序是一个$O(n \log(n))$算法。$n \log(n)$函数的增长速度远慢于$n^2$。

$O(n \log(n))$归并排序算法比$O(n^2)$选择排序算法好吗？当然更好。回顾一下，使用$O(n^2)$算法对一百万条记录排序所需的时间是对一万条记录排序时间的$100^2 = 10,000$倍。使用$O(n \log(n))$算法，比率是

$$\frac{1,000,000 \log(1,000,000)}{10,000 \log(10,000)} = 100 \left(\frac{6}{4}\right) = 150$$

暂且假设归并排序对10,000个整数列表排序所需的时间与选择排序相同，即在作者的测试机上大约9秒。（实际上，它快得多。）那么对一百万个整数排序大约需要$9 \times 150$秒，即约23分钟。与之形成对比的是，选择排序完成同一任务需要超过一天。如你所见，即使花费几个小时学习更好的算法，那也是时间花得值得。

在本章中，我们才刚刚开始涉足这个有趣的话题。有许多排序算法，有些性能甚至比归并排序更好，而对这些算法的分析可能相当具有挑战性。这些重要问题通常会在后续的计算机科学课程中重新探讨。请参阅源代码中的ch12/mergetimer.py，查看一个计时归并排序算法的程序。

- 16. 鉴于本节开头表格中归并排序算法的计时数据，对100,000个值的列表排序需要多长时间？
- 17. 如果将列表大小加倍，归并排序算法对新列表排序需要多长时间？

立即练习 现在你可以尝试本章末尾的练习：R12.7, R12.14, R12.16。

## 专题 12.3

### 快速排序算法

快速排序是一种常用算法，相对于归并排序，它的优势在于排序和合并部分结果时不需要临时列表。

快速排序算法与归并排序一样，基于分治策略。要对列表values中的范围values[start] ... values[to]进行排序，首先重新排列范围中的元素，使得范围values[start] ... values[p]中的任何元素都不大于范围values[p + 1] ... values[to]中的任何元素。这一步称为对范围进行分区。

例如，假设我们从一个范围开始。

![](img/750b92790cdabe8df976962ba8bc905d_634_0.png)

以下是对范围的一个分区。请注意，分区尚未排序。

![](img/750b92790cdabe8df976962ba8bc905d_634_1.png)

你将在后面看到如何获得这样的分区。在下一步中，通过在两个分区上递归应用相同的算法来对每个分区进行排序。这样就对整个范围进行了排序，因为第一个分区中的最大元素最多等于第二个分区中的最小元素。

![](img/750b92790cdabe8df976962ba8bc905d_634_2.png)

快速排序的递归实现如下：

```
def quickSort(values, start, to):
    if start >= to: return
    p = partition(values, start, to)
    quickSort(values, start, p)
    quickSort(values, p + 1, to)
```

让我们回到对范围进行分区的问题。从范围中选取一个元素并将其称为基准值。快速排序算法有几种变体。在最简单的一种中，我们将选取范围的第一个元素values[start]作为基准值。

现在形成两个区域：values[start] ... values[t]，包含不大于基准值的元素；以及values[t] ... values[to]，包含不小于基准值的元素。区域values[t + 1] ... values[j - 1]包含尚未分析的元素。（参见下一页的图表。）在开始时，左侧和右侧区域都是空的；即，i = start - 1 和 j = to + 1。

