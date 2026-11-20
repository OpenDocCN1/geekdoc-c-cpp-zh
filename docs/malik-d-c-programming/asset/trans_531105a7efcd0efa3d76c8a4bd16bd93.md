

使用本节开发的符号，我们可以得出结论：示例 18-3 中的算法是 O(1) 阶，示例 18-4 中的算法是 O(n) 阶。表 18-8 总结了前面讨论的搜索算法的算法分析。

## 表 18-8 长度为 n 的列表的比较次数

| 算法 | 成功搜索 | 不成功搜索 |
|---|---|---|
| 顺序搜索 | \(\frac{n+1}{2} = \frac{1}{2}n + \frac{1}{2}\), O(n) | n = O(n) |
| 二分搜索 | 2log<sub>2</sub>n - 3 = O(log<sub>2</sub>n) | 2log<sub>2</sub>n = O(log<sub>2</sub>n) |

## 基于比较的搜索算法的下界

顺序搜索和二分搜索算法通过将目标元素与列表元素进行比较来搜索列表。因此，这些算法被称为基于比较的搜索算法。本章前面的部分表明，顺序搜索是 n 阶，二分搜索是 log<sub>2</sub>n 阶，其中 n 是列表的大小。显而易见的问题是：我们能否设计出一个阶小于 log<sub>2</sub>n 的搜索算法？在回答这个问题之前，我们先求出基于比较的搜索算法的比较次数下界。

**定理：** 设 L 是大小 n > 1 的列表。假设 L 中的元素已排序。如果 SRH(n) 表示使用基于比较的算法在最坏情况下识别元素 x 是否在 L 中所需的最小比较次数，则 SRH(n) ≥ log<sub>2</sub>(n + 1)。

**推论：** 二分搜索算法是使用比较方法解决搜索问题的最优最坏情况算法。

从这些结果可以得出，如果我们想要设计一个阶小于 log<sub>2</sub>n 的搜索算法，那么它不能是基于比较的。

## 排序算法

文献中有多种排序算法。在本章中，我们讨论一些常用的排序算法。为了比较它们的性能，我们还对这些算法提供了一些分析。这些排序算法可以应用于基于数组的列表或链表。我们将指明正在开发的算法是针对基于数组的列表还是链表。

### 对列表排序：冒泡排序

文献中有许多排序算法可用。本节描述了使用称为冒泡排序的排序算法对列表进行排序。

假设 list[0..n - 1] 是包含 n 个元素的列表，索引从 0 到 n - 1。我们想要重新排列（即排序）列表中的元素，使其按递增顺序排列。冒泡排序算法的工作原理如下。

在一系列 n - 1 次迭代中，列表中相邻元素 list[index] 和 list[index + 1] 进行比较。如果 list[index] 大于 list[index + 1]，则交换元素 list[index] 和 list[index + 1]。

由此可见，较小的元素向顶部移动，较大的元素向底部移动。

在第一次迭代中，我们考虑 list[0..n - 1]。如第一次迭代后所见，列表中最大的元素被移动到列表的最后一个位置，即位置 n - 1。在第二次迭代中，我们考虑 list[0..n - 2]。第二次迭代后，列表中第二大的元素被移动到位置 n - 2，即列表中倒数第二个位置。在第三次迭代中，我们考虑 list[0...n - 3]，以此类推。如所见，每次迭代后，列表未排序部分的大小都会缩小。

考虑包含五个元素的 list[0..4]，如图 18-6 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1335_0.png)

图 18-6 五个元素的列表

### 第 1 次迭代：排序 list[0...4]

图 18-7 显示了列表元素在第一次迭代中如何重新排列。

![](img/aa84ba351d82a9d82a66bc1df372151c_1335_1.png)

图 18-7 第一次迭代期间的列表元素

请注意，在图 18-7 的第一个图中，list[0] > list[1]。因此，交换 list[0] 和 list[1]。在第二个图中，比较 list[1] 和 list[2]。因为 list[1] < list[2]，所以它们不交换。图 18-7 的第三个图比较 list[2] 与 list[3]；因为 list[2] > list[3]，所以 list[2] 与 list[3] 交换。然后，在第四个图中，我们比较 list[3] 与 list[4]。因为 list[3] > list[4]，所以交换 list[3] 和 list[4]。

第一次迭代后，最大元素位于最后一个位置。因此，在下一次迭代中，我们考虑 list[0...3]。

### 第 2 次迭代：排序 list[0...3]

图 18-8 显示了列表元素在第二次迭代中如何重新排列。

![](img/aa84ba351d82a9d82a66bc1df372151c_1336_0.png)

图 18-8 第二次迭代期间的列表元素

元素的比较和交换与第一次迭代相同。这里，只考虑列表元素 list[0] 到 list[3]。第二次迭代后，最后两个元素位于正确位置。因此，在下一次迭代中，我们考虑 list[0...2]。

### 第 3 次迭代：排序 list[0...2]

图 18-9 显示了列表元素在第三次迭代中如何重新排列。

![](img/aa84ba351d82a9d82a66bc1df372151c_1336_1.png)

图 18-9 第三次迭代期间的列表元素

第三次迭代后，最后三个元素位于正确位置。因此，在下一次迭代中，我们考虑 list[0...1]。

### 第 4 次迭代：排序 list[0...1]

图 18-10 显示了列表元素在第四次迭代中如何重新排列。

![](img/aa84ba351d82a9d82a66bc1df372151c_1337_0.png)

图 18-10 第四次迭代期间的列表元素

第四次迭代后，列表已排序。

以下 C++ 函数实现了冒泡排序算法：

```
template <class elemType>
void bubbleSort(elemType list[], int length)
{
   for (int iteration = 1; iteration < length; iteration++)
   {
      for (int index = 0; index < length - iteration;
            index++)
      {
         if (list[index] > list[index + 1])
         {
            elemType temp = list[index];
            list[index] = list[index + 1];
            list[index + 1] = temp;
         }
      }
   }
} //end bubbleSort
```

示例 18-11 说明了如何在程序中使用冒泡排序算法。

### 示例 18-11（冒泡排序）

```
#include <iostream>
#include "searchSortAlgorithms.h"

using namespace std;

template <class elemType>
void print(elemType list[], int length);

int main()
{
    int intList[] = {2, 56, 34, 25, 73,
                     46, 89, 10, 5, 16};    //Line 1
    cout << "Line 2: Before sorting, intList: "; //Line 2
    print(intList, 10);                        //Line 3
    cout << endl;                              //Line 4
    bubbleSort(intList, 10);                   //Line 5
    cout << "Line 6: After sorting, intList: "; //Line 6
    print(intList, 10);                        //Line 7
    return 0;
}

template <class elemType>
void print(elemType list[], int length)
{
    for (int i = 0; i < length; i++)
        cout << list[i] << " ";
    cout << endl;
}
```

### 示例运行：

Line 2: 排序前，intList: 2 56 34 25 73 46 89 10 5 16
Line 6: 排序后，intList: 2 5 10 16 25 34 46 56 73 89

第 1 行的语句声明并将 intList 初始化为包含 10 个 int 类型分量的数组。第 3 行的语句在对该数组进行排序之前输出数组 intList 的值。第 5 行的语句使用函数 bubbleSort 对列表进行排序。请注意，intList 及其长度（元素个数）都作为参数传递给函数 bubbleSort。第 7 行的语句输出排序后的 intList。

### 分析：冒泡排序

在搜索算法的情况下，我们唯一关心的是键（项目）比较的次数。排序算法既进行键比较，也移动数据。因此，在分析排序算法时，我们既考察键比较的次数，也考察数据移动的次数。

假设要使用冒泡排序对长度为 n 的列表 L 进行排序。考虑本章中给出的函数 bubbleSort。该函数包含嵌套的 for 循环。因为 L 的长度为 n，外层循环执行 n - 1 次。对于外层循环的每次迭代，内层循环执行一定次数。让我们考虑外层循环的第一次迭代。在外层循环的第一次迭代期间，内层循环的迭代次数为 n - 1。因此有 n - 1 次比较。同样，在外层循环的第二次迭代期间，内层循环的迭代次数为 n - 2，以此类推。因此，比较的总次数为：

$(n - 1) + (n - 2) + \cdots + 2 + 1 = \frac{n(n-1)}{2} = \frac{1}{2}n^2 - \frac{1}{2}n = O(n^2)$。

在最坏情况下，if 语句的主体始终执行。因此，在最坏情况下，赋值次数为：

$3\frac{(n-1)}{2} = \frac{3}{2}n^2 - \frac{3}{2}n = O(n^2)$。

如果列表已经排序（即最佳情况），赋值次数为 0。可以证明，平均而言，冒泡排序进行大约 $\frac{n(n-1)}{4}$ 次项目赋值。但是，本章给出的冒泡排序的比较次数始终是 $\frac{n(n-1)}{2}$。

因此，对大小为 1000 的列表进行排序，冒泡排序大约进行 500,000 次键比较和 250,000 次项目赋值。下一节介绍了选择排序算法，该算法减少了项目赋值的次数。

> 本章末尾的练习 9 给出了冒泡排序算法的一个版本，其中最佳情况下的比较次数为 O(n)。

## 冒泡排序算法与类 unorderedArrayListType

类 unorderedArrayListType（在第 13 章中设计）不包含任何排序算法。既然你知道如何实现冒泡排序算法，现在可以学习如何在类 unorderedArrayListType 中使用它。

要在类 unorderedArrayListType 中使用二分搜索算法，我们向该类添加函数 binary search，并使用适当的参数调用函数 bubbleSort。（请注意，我们还添加了用于使用二分搜索算法的函数。）

```
template <class elemType>
class unorderedArrayListType: public arrayListType<elemType>
```

