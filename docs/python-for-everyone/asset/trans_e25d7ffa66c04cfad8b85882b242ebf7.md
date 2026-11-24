

- 11. 检查列表是否已排序的大-O 运行时间是多少？

- 12. 考虑对列表进行排序的算法。将 k 设置为列表的长度。找出前 k 个元素中的最大值。将其删除。（有关删除所需访问次数，请参见自测 9。）递减 k 并将删除的元素放置在第 k 个位置。如果 k 为 1，则停止。该算法的大-O 运行时间是多少？

## 练习一下

现在你可以尝试本章末尾的这些练习：R12.4、R12.7、R12.8。

## 专题 12.1

### 大-O、大-Omega 和大-Theta

在本章中，我们比较随意地使用了大-O 表示法来描述函数的增长行为。以下是大-O 表示法的正式定义：假设我们有一个函数 T(n)。通常，它表示给定输入规模为 n 的算法的处理时间。但它也可以是任何函数。另外，假设我们有另一个函数 f(n)。它通常被选择为简单函数，例如 f(n) = n^k 或 f(n) = log(n)，但它也可以是任何函数。我们写作

$T(n) = O(f(n))$

如果 T(n) 的增长率受 f(n) 界定。更正式地说，我们要求对于大于某个阈值的所有 n，比率 T(n)/f(n) <= C，其中 C 为某个常数值。

如果 T(n) 是 n 的 k 次多项式，则可以证明 T(n) = O(n^k)。本章后面，我们将遇到 O(log(n)) 或 O(n log(n)) 的函数。有些算法耗时更长。例如，对序列进行排序的一种方法是计算其所有排列，直到找到一个按递增顺序排列的排列。这种算法需要 O(n!) 时间，这确实非常糟糕。

### 表 1 常见大-O 增长率

| 大-O 表达式 | 名称 |
|---|---|
| O(1) | 常数 |
| O(log(n)) | 对数 |
| O(n) | 线性 |
| O(n log(n)) | 线性对数 |
| O(n^2) | 二次 |
| O(n^3) | 三次 |
| O(2^n) | 指数 |
| O(n!) | 阶乘 |

严格来说，T(n) = O(f(n)) 意味着 T 的增长速度不快于 f。但 T 增长得慢得多也是允许的。因此，从技术上讲，指出 T(n) = n^2 + 5n - 3 是 O(n^2) 甚至 O(n^3) 是正确的。

计算机科学家发明了额外的记号，以更准确地描述函数的增长行为。表达式

$T(n) = \Omega(f(n))$

表示 T 的增长速度至少和 f 一样快，或者更正式地说，对于大于某个阈值的所有 n，比率 T(n)/f(n) >= C，其中 C 为某个常数值。（$\Omega$ 符号是希腊字母大写欧米伽。）例如，T(n) = n^2 + 5n - 3 是 $\Omega(n^2)$ 甚至 $\Omega(n)$。

表达式 T(n) = $\Theta$(f(n)) 表示 T 和 f 以相同的速率增长——也就是说，T(n) = O(f(n)) 和 T(n) = $\Omega$(f(n)) 都成立。（$\Theta$ 符号是希腊字母大写西塔。）

$\Theta$ 符号对增长行为给出了最精确的描述。例如，T(n) = n^2 + 5n - 3 是 $\Theta(n^2)$ 但不是 $\Theta(n)$ 或 $\Theta(n^2)$。

这些记号对于算法的精确分析非常重要。然而，在日常交谈中，人们通常仍使用大-O，同时给出尽可能好的估计。

## 专题 12.2

### 插入排序

![](img/750b92790cdabe8df976962ba8bc905d_628_0.png)

插入排序是另一种简单的排序算法。在该算法中，我们假设列表的初始序列

values[0] values[1] ... values[k]

已经排序。（当算法开始时，我们将 k 设置为 0。）我们通过在适当位置插入下一个列表元素 values[k + 1] 来扩展初始序列。当到达列表末尾时，排序过程完成。

例如，假设我们从以下列表开始：

![](img/750b92790cdabe8df976962ba8bc905d_628_1.png)

当然，长度为 1 的初始序列已经排序。我们现在添加值为 9 的 values[1]。该元素需要插入元素 11 之前。结果是

![](img/750b92790cdabe8df976962ba8bc905d_628_2.png)

接下来，我们添加值为 16 的 values[2]。该元素不需要移动。

![](img/750b92790cdabe8df976962ba8bc905d_628_3.png)

我们重复该过程，将 values[3] 或 5 插入初始序列的最开头。

![](img/750b92790cdabe8df976962ba8bc905d_628_4.png)

最后，values[4] 或 7 被插入其正确位置，排序完成。

以下函数实现了插入排序算法：

```
# Sorts a list, using insertion sort.
# @param values the list to sort
#
def insertionSort(values) :
    for i in range(1, len(values)) :
        next = values[i]

        # Move all larger elements up.
        j = i
        while j > 0 and values[j - 1] > next :
            values[j] = values[j - 1]
            j = j - 1

        # Insert the element.
        values[j] = next
```

该算法的效率如何？设 $n$ 表示列表的大小。我们执行 $n - 1$ 次迭代。在第 $k$ 次迭代中，我们有一个已经排序的 $k$ 个元素的序列，需要将新元素插入该序列。对于每次插入，我们需要访问初始序列的元素，直到找到可以插入新元素的位置。然后，我们需要将序列的其余元素向后移动。因此，访问了 $k + 1$ 个列表元素。因此，访问总次数为

```
2 + 3 + \cdots + n = \frac{n(n + 1)}{2} - 1
```

> 插入排序是一个 $O(n^2)$ 算法。

我们得出结论，插入排序是一个 $O(n^2)$ 算法，其效率级别与选择排序相同。

插入排序有一个理想的属性：如果列表已经排序，其性能为 $O(n)$——请参见练习 R12.17。这是一个在实际应用中很有用的属性，因为数据集通常是部分排序的。请参阅源代码中的 ch12/insertiondemo.py，查看一个使用插入排序进行排序的示例程序。

![](img/750b92790cdabe8df976962ba8bc905d_629_0.png)

插入排序是许多人用来排序扑克牌的方法。一次拿起一张牌并将其插入，使牌保持有序。

## 12.4 归并排序

在本节中，你将学习归并排序算法，这是一种比选择排序高效得多的算法。归并排序背后的基本思想非常简单。

假设我们有一个包含 10 个整数的列表。让我们姑且乐观一点，希望列表的前半部分已经完全排序，后半部分也是，如下所示：

```
5 9 10 12 17   1 8 11 20 32
```

现在，将两个已排序的列表合并为一个已排序的列表很简单，每次从第一个或第二个子列表中取出一个新元素，并每次选择较小的元素：

![](img/750b92790cdabe8df976962ba8bc905d_629_1.png)

归并排序算法通过将列表切成两半，递归地对每一半进行排序，然后合并已排序的两半来对列表进行排序。

事实上，如果你和一位朋友需要整理一堆文件，你可能以前也做过这种合并操作。你和朋友将文件堆分成两半，各自对各自的一半进行排序，然后将结果合并在一起。

这听起来不错，但似乎无法为计算机解决问题。它仍然必须对列表的前半部分和后半部分进行排序，因为它不能找几个朋友来帮忙。然而，如果计算机不断将列表分成越来越小的子列表，对每一半进行排序并将它们合并在一起，它执行的步骤比选择排序少得多。

让我们编写一个实现此想法的 mergesort.py 模块。当 mergeSort 函数对列表进行排序时，它会创建两个列表，每个列表的大小都是原始列表的一半，并递归地对它们进行排序。然后，它将两个已排序的列表合并在一起：

```
def mergeSort(values):
    if len(values) <= 1: return
    mid = len(values) // 2
    first = values[:mid]
    second = values[mid:]
    mergeSort(first)
    mergeSort(second)
    mergeLists(first, second, values)
```

mergelists 函数虽然繁琐但很直接。你将在接下来的代码中找到它。

![](img/750b92790cdabe8df976962ba8bc905d_630_0.png)

在归并排序中，先对每一半进行排序，然后合并已排序的两半。

```
ch12/mergesort.py
1 ##
2 # The mergeSort function sorts a list, using the merge sort algorithm.
3 #
4 #
5 ## Sorts a list, using merge sort.
6 # @param values the list to sort
7 #
8 def mergeSort(values) :
9     if len(values) < 1 : return
10    mid = len(values) // 2
11    first = values[:mid]
12    second = values[mid:]
13    mergeSort(first)
14    mergeSort(second)
15    mergeLists(first, second, values)
16
17 ## Merges two sorted lists into a third list.
18 # @param first the first sorted list
19 # @param second the second sorted list
20 # @param values the list into which to merge first and second
21 #
22 def mergeLists(first, second, values) :
23    iFirst = 0 # Next element to consider in the first list.
24    iSecond = 0 # Next element to consider in the second list.
25    j = 0 # Next open position in values.
26
27    # As long as neither iFirst nor iSecond is past the end, move
28    # the smaller element into values
```

