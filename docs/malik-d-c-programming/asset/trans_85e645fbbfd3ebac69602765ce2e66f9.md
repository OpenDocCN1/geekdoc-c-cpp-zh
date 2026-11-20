

以下 C++ 函数实现了前面的算法：

```
template <class elemType>
void insertionSort(elemType list[], int length)
{
    for (int firstOutOfOrder = 1; firstOutOfOrder < length;
         firstOutOfOrder++)
    {
        if (list[firstOutOfOrder] < list[firstOutOfOrder - 1])
        {
            elemType temp = list[firstOutOfOrder];
            int location = firstOutOfOrder;

            do
            {
                list[location] = list[location - 1];
                location--;
            }
            while (location > 0 && list[location - 1] > temp);

            list[location] = temp;
        }
    } //end insertionSort
}
```

编写程序测试插入排序算法留作练习。（参见本章末尾的编程练习 8。）

> 插入排序也可以应用于链表。一般算法相同，细节留作练习。参见本章末尾的编程练习 9。

## 分析：插入排序

设 L 为长度为 n 的列表。假设要对 L 使用插入排序进行排序。for 循环执行 n - 1 次。在最佳情况下，当列表已经有序时，for 循环的每次迭代中，if 语句的求值结果为 false，因此有 n - 1 次关键字比较。因此，在最佳情况下，关键字比较次数为 n - 1 = O(n)。让我们考虑最坏情况。在这种情况下，for 循环的每次迭代中，if 语句的求值结果为 true。此外，在最坏情况下，for 循环的每次迭代中，do...while 循环执行 firstOutOfOrder - 1 次。因此，在最坏情况下，关键字比较次数为：

1 + 2 + ... + (n - 1) = n(n - 1)/2 = O(n^2).

可以证明，插入排序算法中关键字比较的平均次数和项目赋值的平均次数为：

1/4 n^2 + O(n) = O(n^2).

表 18-9 总结了冒泡排序、选择排序和插入排序算法的行为。

### 表 18-9 长度为 n 的列表的冒泡排序、选择排序和插入排序算法的平均情况行为

| 算法 | 比较次数 | 交换次数 |
|---|---|---|
| 冒泡排序 | \(\frac{n(n-1)}{2} = O(n^2)\) | \(\frac{n(n-1)}{4} = O(n^2)\) |
| 选择排序 | \(\frac{n(n-1)}{2} = O(n^2)\) | \(3(n-1) = O(n)\) |
| 插入排序 | \(\frac{1}{4}n^2 + O(n) = O(n^2)\) | \(\frac{1}{4}n^2 + O(n) = O(n^2)\) |

## 基于比较的排序算法的下界

在前面的章节中，我们讨论了选择排序和插入排序算法，并指出这些算法的平均情况行为是 \(O(n^2)\)。这两种算法都是基于比较的；也就是说，列表是通过比较各自的键来排序的。在讨论任何其他排序算法之前，让我们讨论一下基于比较的排序算法的最佳情况。

我们可以使用一种称为比较树的图来跟踪基于比较的算法的执行。设 L 为 n 个不同元素的列表，其中 n > 0。对于任何 j 和 k，其中 \(1 \le j \le n\) 和 \(1 \le k \le n\)，要么 L[j] < L[k]，要么 L[j] > L[k]。因为每次键比较都有两种结果，所以比较树是一棵二叉树。在绘制此图时，我们将每次比较绘制为一个称为节点的圆圈。节点标记为 j,k，表示 L[j] 与 L[k] 的比较。如果 L[j] < L[k]，则沿左分支进行；否则，沿右分支进行。图 18-18 显示了长度为 3 的列表的比较树。（在图 18-18 中，矩形，称为叶子，表示节点的最终顺序。）

![](img/aa84ba351d82a9d82a66bc1df372151c_1348_0.png)

图 18-18 对三个项目进行排序的比较树

我们将图中的顶部节点称为 **根** 节点。连接两个节点的直线称为 **分支**。从节点 x 到另一个节点 y 的一系列分支称为从 x 到 y 的 **路径**。

与从根到叶子的每条路径相关的是 L 的元素的一个唯一排列。这种唯一性是因为排序算法只移动数据并进行比较。此外，从根到叶子的任何路径上的数据移动都与初始输入无关。对于 n 个元素的列表，n > 0，有 n! 个不同的排列。这些 n! 排列中的任何一个都可能是 L 的正确顺序。因此，比较树必须至少有 n! 个叶子。

现在让我们考虑所有基于比较的排序算法的最坏情况。我们不加证明地给出以下结果。

**定理：** 设 L 为 n 个不同元素的列表。任何仅通过比较键来对 L 进行排序的排序算法，在其最坏情况下，至少进行 O(nlogn) 次关键字比较。

如前面章节所分析，选择排序和插入排序算法都是 O(n^2) 级别。本章剩余部分讨论的排序算法平均情况下是 O(nlogn) 级别。

## 快速排序：基于数组的列表

在前面的章节中，我们指出基于比较的算法的下界是 O(nlogn)。本章前面讨论的冒泡排序、选择排序和插入排序算法都是 O(n^2) 级别。在本节和接下来的两节中，我们讨论平均情况下是 O(nlogn) 级别的排序算法。第一个算法是快速排序算法。

快速排序算法使用分治技术对列表进行排序。列表被分区为两个子列表，然后对它们进行排序并合并为一个列表，使合并后的列表有序。因此，一般算法是：

```
if (the list size is greater than 1)
{
    a. Partition the list into two sublists, say lowerSublist and
       upperSublist.
    b. Quick sort lowerSublist.
    c. Quick sort upperSublist.
    d. Combine the sorted lowerSublist and sorted upperSublist.
}
```

将列表分区为名为 lowerSublist 和 upperSublist 的两个子列表后，使用快速排序算法对子列表进行排序。换句话说，我们使用递归来实现快速排序算法。

这里描述的快速排序算法适用于基于数组的列表。链表的算法可以以类似的方式开发，并留作练习。

在快速排序算法中，列表的分区方式使得合并有序的 lowerSublist 和 upperSublist 是微不足道的。因此，在快速排序中，所有排序工作都在分区列表中完成。由于所有排序工作都在列表分区期间发生，我们首先详细描述分区过程。

要将列表分区为两个子列表，首先选择列表中的一个元素称为 pivot。pivot 用于将列表分为两个子列表：lowerSublist 和 upperSublist。lowerSublist 中的元素小于 pivot，upperSublist 中的元素大于或等于 pivot。例如，考虑图 18-19 中的列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1349_0.png)

图 18-19 分区前的列表

有几种方法来确定 pivot。但是，选择 pivot 的方式是希望 lowerSublist 和 upperSublist 的大小大致相等。为了说明目的，让我们选择列表的中间元素作为 pivot。我们描述的分区过程使用 pivot 作为中间元素来分区此列表，在我们的例子中是 50，如图 18-20 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1350_0.png)

图 18-20 分区后的列表

从图 18-20 可以看出，在将列表分区为 lowerSublist 和 upperSublist 后，pivot 位于正确的位置。因此，在对 lowerSublist 和 upperSublist 进行排序后，合并两个有序子列表是微不足道的。

分区算法如下（我们假设 pivot 选择为列表的中间元素）。

- 1. 确定 pivot，并将 pivot 与列表的第一个元素交换。
   假设索引 smallIndex 指向小于 pivot 的最后一个元素。smallIndex 索引初始化为列表的第一个元素。
- 2. 对于列表中的其余元素（从第二个元素开始）：
   如果当前元素小于 pivot，
   - a. 增加 smallIndex。
   - b. 将当前元素与 smallIndex 指向的数组元素交换。
- 3. 将第一个元素，即 pivot，与 smallIndex 指向的数组元素交换。

步骤 2 可以使用 for 循环实现，循环从列表的第二个元素开始。

步骤 1 确定 pivot 并将 pivot 移动到第一个数组位置。在步骤 2 的执行期间，列表元素按图 18-21 所示排列。（假设包含列表元素的数组名为 list。）

![](img/aa84ba351d82a9d82a66bc1df372151c_1350_1.png)

图 18-21 步骤 2 执行期间的列表

