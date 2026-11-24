

请注意，列表尚未完全排序，但许多小数字现在位于前面，许多大数字位于后面。

我们将重复此过程，直到列表排序完成。每次都会使用不同数量的列。Shell 最初使用二的幂作为列数。例如，对于包含 20 个元素的列表，他建议使用 16、8、4、2，最后是一列。只有一列时，就是普通的插入排序，因此我们知道列表会被排序。令人惊讶的是，前面的排序大大加快了过程。

然而，已经发现了更好的序列。我们将使用以下列数序列：

```
c₁ = 1
c₂ = 4
c₃ = 13
c₄ = 40
...
cₖ₊₁ = 3cₖ + 1
```

也就是说，对于包含 20 个元素的列表，我们先进行 13 排序，再进行 4 排序，最后进行 1 排序。该序列几乎与已知最佳序列一样好，且易于计算。

我们不会实际重新排列列表，而是计算每列元素的位置。

例如，如果列数 c 为 4，则四列在列表中的位置如下：

| 65 |   | 38 |   | 14 |   | 24 |   | 73 |
| 46 | 2 |   | 33 |   | 99 | 87 |   |   |
| 14 | 96 | 13 | 89 | 36 |   |   |   |   |
| 52 | 39 | 4 | 77 | 81 |   |   |   |   |

请注意，相邻列元素之间的距离为 c。第 k 列由元素 values[k]、values[k + c]、values[k + 2 * c] 等组成。

现在让我们调整插入排序算法来排序这样的列。原始算法（将外层循环重写为 while 循环）如下：

```
i = 1
while i < len(values) :
    next = values[i]

# Move all larger elements up.
j = i - 1
while j >= 0 and values[j - 1] > next :
    values[j] = values[j - 1]
    j = j - 1

# Insert the element.
values[j] = next
i = i + 1
```

外层循环访问元素 values[1]、values[2] 等。在第 k 列中，对应的序列是 values[k + c]、values[k + 2 * c] 等。也就是说，外层循环变为

i = k + c
while i < len(values) :
    ...
    i = i + c

在内层循环中，我们最初访问 values[j]、values[j - 1] 等。我们需要将其更改为 values[j]、values[j - c] 等。内层循环变为

```
while j >= c and values[j - c] > next :
    values[j] = values[j - c]
    j = j - c
```

将所有内容整合在一起，我们得到以下函数：

```
# # Sorts a column, using insertion sort.
# # param values the list to sort
# # param k the index of the first element in the column
# # param c the gap between elements in the column
#
def insertionSort(values, k, c) :
    i = k + c
    while i < len(values) :
        next = values[i]
        # Move all larger elements up.
        j = i
        while j >= c and values[j - c] > next :
            values[j] = values[j - c]
            j = j - c
        # Insert the element.
        values[j] = next
        i = i + c
```

现在我们准备实现 Shell 排序算法。首先，我们需要找出从列数序列中需要多少个元素。我们生成序列值，直到它们超过要排序的列表大小：

```
columns = []
c = 1
while c < len(values) :
    columns.append(c)
    c = 3 * c + 1
```

对于每个列数，我们排序所有列：

```
s = len(columns) - 1
while s > 0 :
    c = columns[s]
    for k in range(c):
        insertionSort(values, k, c)
    s = s - 1
```

性能如何？让我们与快速排序和插入排序进行比较：

```
# Construct random lists.
values = []
for i in range(n) :
    values.append(randint(1, 100))
values2 = list(values)
values3 = list(values)
startTime = time()
shellSort(values)
endTime = time()
print("Elapsed time with Shell sort: %.3f seconds" % (endTime - startTime))
startTime = time()
quickSort(values2, 0, n - 1)
endTime = time()
print("Elapsed time with quicksort: %.3f seconds" % (endTime - startTime))
```

```
for i in range(n) :
    if values[i] != values2[i] :
        raise RuntimeError("Incorrect sort result.")

startTime = time()
insertionSort(values)
endTime = time()
print("Elapsed time with insertion sort: %.3f seconds " % (endTime - startTime))
```

我们确保用所有三种算法对同一列表进行排序。此外，通过将 Shell 排序的结果与快速排序算法的结果进行比较，来检查 Shell 排序结果的正确性。

最后，我们与插入排序算法进行比较。结果表明，Shell 排序相对于插入排序有了巨大的改进：

```
Enter list size: 2000
Elapsed time with Shell sort: 0.210 seconds
Elapsed time with quicksort: 0.128 seconds
Elapsed time with insertion sort: 44.220 seconds
```

然而，快速排序的性能优于 Shell 排序。出于这个原因，Shell 排序在实际中不被使用，但它仍然是一个有趣的算法，且出人意料地有效。

你也可以尝试使用 Shell 最初的列大小进行实验，可能会觉得很有趣。在 shell1Sort 函数中，只需将

```
c = 3 * c + 1
with
    c = 2 * c
```

你会发现，该算法比改进后的序列慢大约三倍。但这仍然比普通插入排序快得多。

你会在配套代码中找到一个名为 shellTimer.py 的程序，它将 Shell 排序与快速排序和插入排序进行比较。

## 章节摘要

### 描述选择排序算法。

![](img/750b92790cdabe8df976962ba8bc905d_649_0.png)

- 选择排序算法通过反复查找未排序尾部区域中的最小元素并将其移到前面来对列表进行排序。

### 测量函数的运行时间。

- 要测量函数的运行时间，请在函数调用前后立即获取当前时间。

### 使用大 O 表示法描述算法的运行时间。

- 计算机科学家使用大 O 表示法来描述函数的增长率。
- 选择排序是一个 O(n^2) 算法。将数据集加倍意味着处理时间增加四倍。
- 插入排序是一个 O(n^2) 算法。

![](img/750b92790cdabe8df976962ba8bc905d_649_1.png)

### 描述归并排序算法。

![](img/750b92790cdabe8df976962ba8bc905d_650_0.png)

- 归并排序算法通过将列表对半切开、递归排序每一半，然后合并排序后的两半来对列表进行排序。

### 对比归并排序和选择排序算法的运行时间。

- 归并排序是一个 O(n log(n)) 算法。n log(n) 函数的增长速度远慢于 n^2。

### 描述线性搜索算法和二分搜索算法的运行时间。

- 线性搜索会检查列表中的所有值，直到找到匹配项或到达末尾。
- 线性搜索在 O(n) 步骤内在列表中定位一个值。
- 二分搜索通过确定值出现在前半部分还是后半部分，然后在其中一半中重复搜索，从而在已排序列表中定位一个值。
- 二分搜索在 O(log(n)) 步骤内在已排序列表中定位一个值。

### 练习开发算法的大 O 估计。

- 如果每个步骤包含固定数量的操作，则 n 次迭代的循环具有 O(n) 运行时间。
- 如果每个步骤需要 O(n) 时间，则 n 次迭代的循环具有 O(n^2) 运行时间。
- 连续执行多个步骤的大 O 运行时间是各步骤大 O 时间中的最大值。
- 如果第 i 个步骤需要 O(i) 时间，则 n 次迭代的循环具有 O(n^2) 运行时间。
- 每个步骤将工作量减半的算法在 O(log(n)) 时间内运行。

![](img/750b92790cdabe8df976962ba8bc905d_650_1.png)

- R12.1 搜索和排序有什么区别？
- R12.2 检查越界错误。在编程第 12.1 节的选择排序算法时，程序员必须做出 < 与 <=、len(values) 与 len(values) - 1、from 与 from + 1 之间的常规选择。这是越界错误的温床。请对长度为 0、1、2 和 3 的列表进行算法的代码走查，并仔细检查所有索引值是否正确。
- R12.3 对于以下表达式，每个表达式的增长阶是什么？
- a. n^2 + 2n + 1
- b. n^10 + 9n^9 + 20n^8 + 145n^7
- c. (n + 1)^4
- d. (n^2 + 1)^2
- e. n + 0.001n^3
- f. n^3 - 1000n^2 + 10^9

