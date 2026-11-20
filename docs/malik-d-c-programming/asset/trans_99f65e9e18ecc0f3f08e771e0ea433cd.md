

在计算机上，该函数执行直到系统内存耗尽，导致程序异常终止。

递归函数（算法）必须经过精心设计和分析。你必须确保每个递归调用最终都归约为基本情况。本章提供了几个示例，说明如何设计和实现递归算法。

要设计递归函数，必须执行以下操作：

- a. 理解问题要求。
- b. 确定限制条件。例如，对于列表，限制条件是列表中的元素个数。
- c. 识别基本情况，并为每个基本情况提供直接解决方案。
- d. 识别一般情况，并以其自身的较小版本为每个一般情况提供解决方案。

## 使用递归进行问题求解

示例 15-1 到 15-3 说明了如何使用递归函数在 C++ 中开发和实现递归算法。

## 示例 15-1：数组中的最大元素

在第 8 章中，我们使用循环查找数组中的最大元素。在本示例中，我们使用递归算法查找数组中的最大元素。请考虑图 15-2 给出的列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1093_0.png)

图 15-2 包含六个元素的列表

图 15-2 中列表的最大元素是 10。

假设 list 是包含列表元素的数组的名称。同样，假设 list[a]...list[b] 表示数组元素 list[a]、list[a + 1]、... 和 list[b]。例如，list[0]...list[5] 表示数组元素 list[0]、list[1]、list[2]、list[3]、list[4] 和 list[5]。同样，list[1]...list[5] 表示数组元素 list[1]、list[2]、list[3]、list[4] 和 list[5]。要编写查找 list 中最大元素的递归算法，让我们从递归的角度思考。

如果 list 的长度为 1，则 list 只有一个元素，该元素即为最大元素。假设 list 的长度大于 1。要查找 list[a]...list[b] 中的最大元素，我们先查找 list[a + 1]...list[b] 中的最大元素，然后将该最大元素与 list[a] 进行比较。也就是说，list[a]...list[b] 中的最大元素由以下给出：

```
maximum(list[a], largest(list[a + 1]...list[b]))
```

让我们应用此公式来查找图 15-2 所示列表中的最大元素。该列表有六个元素，由 list[0]...list[5] 给出。现在，list 中的最大元素是：

```
maximum(list[0], largest(list[1]...list[5]))
```

也就是说，list 中的最大元素是 list[0] 与 list[1]...list[5] 中最大元素的较大值。要查找 list[1]...list[5] 中的最大元素，我们再次使用相同的公式，因为该列表的长度大于 1。那么 list[1]...list[5] 中的最大元素是：

```
maximum(list[1], largest(list[2]...list[5]))
```

依此类推。我们可以看到，每次使用前面的公式查找子列表中的最大元素时，下一次调用中子列表的长度都会减一。最终，子列表的长度为 1，在这种情况下，子列表只包含一个元素，该元素即为子列表中的最大元素。从这一点开始，我们通过递归调用进行回溯。上述讨论转化为以下递归算法，以伪代码形式呈现：

### 基本情况：列表大小为 1

列表中唯一的元素即为最大元素

### 一般情况：列表大小大于 1

要查找 list[a]...list[b] 中的最大元素

- a. 查找 list[a + 1]...list[b] 中的最大元素，并将其命名为 max
- b. 比较元素 list[a] 和 max
- if (list[a] >= max)
- list[a]...list[b] 中的最大元素是 list[a]
- 否则
- list[a]...list[b] 中的最大元素是 max

此算法转化为以下 C++ 函数，用于查找数组中的最大元素：

```
int largest(const int list[], int lowerIndex, int upperIndex)
{
int max;
if (lowerIndex == upperIndex) //size of the sublist is one
return list[lowerIndex];
else
{
max = largest(list, lowerIndex + 1, upperIndex);
if (list[lowerIndex] >= max)
return list[lowerIndex];
else
    return max;
}
```

请考虑图 15-3 给出的列表。

| | [0] | [1] | [2] | [3] |
|---|---|---|---|---|
| list | 5 | 10 | 12 | 9 |

图 15-3 包含四个元素的列表

让我们跟踪以下语句的执行：

```
cout << largest(list, 0, 3) << endl;
```

在这里，upperIndex = 3，列表有四个元素。图 15-4 跟踪 largest(list, 0, 3) 的执行。

![](img/aa84ba351d82a9d82a66bc1df372151c_1095_0.png)

图 15-4 largest(list, 0, 3) 的执行

表达式 largest(list, 0, 3) 返回的值为 12，即 list 中的最大元素。

以下 C++ 程序使用函数 largest 来确定列表中的最大元素。

```
//Largest Element in an Array
#include <iostream>
using namespace std;
int largest(const int list[], int lowerIndex, int upperIndex);
int main()
{
   int intArray[10] = {23, 43, 35, 38, 67, 12, 76, 10, 34, 8};
   cout << "The largest element in intArray: "
        << largest(intArray, 0, 9);
   cout << endl;

   return 0;
}

int largest(const int list[], int lowerIndex, int upperIndex)
{
   int max;

   if (lowerIndex == upperIndex) //size of the sublist is one
      return list[lowerIndex];
   else
   {
      max = largest(list, lowerIndex + 1, upperIndex);

      if (list[lowerIndex] >= max)
         return list[lowerIndex];
      else
         return max;
   }
}
```

### 示例运行：

intArray 中的最大元素：76

## 示例 15-2：斐波那契数

在第 5 章中，我们设计了一个程序来确定所需的斐波那契数。在本示例中，我们编写一个递归函数 rFibNum 来确定所需的斐波那契数。函数 rFibNum 接受三个数字作为参数，分别表示斐波那契序列的前两个数字以及一个数字 n（即所需的第 n 个斐波那契数）。函数 rFibNum 返回序列中的第 n 个斐波那契数。

请回顾，第三个斐波那契数是前两个斐波那契数之和。序列中的第四个斐波那契数是第二个和第三个斐波那契数之和。因此，要计算第四个斐波那契数，我们将第二个斐波那契数和第三个斐波那契数（其本身是前两个斐波那契数之和）相加。以下递归算法计算第 n 个斐波那契数，其中 a 表示第一个斐波那契数，b 表示第二个斐波那契数，n 表示第 n 个斐波那契数。

```
rFibNum(a, b, n) = \begin{cases} a & \text{if } n = 1 \\ b & \text{if } n = 2 \\ rFibNum(a, b, n-1) + rFibNum(a, b, n-2) & \text{if } n > 2. \end{cases} \quad (15-3)
```

假设我们要确定：

```
rFibNum(2, 5, 4)
```

在这里，a = 2，b = 5，n = 4。也就是说，我们要确定第一个数字为 2、第二个数字为 5 的序列中的第四个斐波那契数。因为 n > 2：

- 1. rFibNum(2, 5, 4) = rFibNum(2, 5, 3) + rFibNum(2, 5, 2)

接下来，我们确定 rFibNum(2, 5, 3) 和 rFibNum(2, 5, 2)。让我们先确定 rFibNum(2, 5, 3)。在这里，a = 2，b = 5，n = 3。因为 n 是 3：

- 1.a. rFibNum(2, 5, 3) = rFibNum(2, 5, 2) + rFibNum(2, 5, 1)

此语句要求我们确定 rFibNum(2, 5, 2) 和 rFibNum(2, 5, 1)。在 rFibNum(2, 5, 2) 中，a = 2，b = 5，n = 2。因此，根据公式 15-3 给出的定义，可得：

- 1.a.i. rFibNum(2, 5, 2) = 5

要查找 rFibNum(2, 5, 1)，请注意 a = 2，b = 5，n = 1。因此，根据公式 15-3 给出的定义：

- 1.a.2. rFibNum(2, 5, 1) = 2

我们将 rFibNum(2, 5, 2) 和 rFibNum(2, 5, 1) 的值代入 (1.a) 得到：

rFibNum(2, 5, 3) = 5 + 2 = 7

接下来，我们确定 rFibNum(2, 5, 2)。如同在 (1.a.1) 中，rFibNum(2, 5, 2) = 5。我们可以将 rFibNum(2, 5, 3) 和 rFibNum(2, 5, 2) 的值代入 (1) 得到：

rFibNum(2, 5, 4) = 7 + 5 = 12

以下递归函数实现此算法：

```
int rFibNum(int a, int b, int n)
{
   if (n == 1)
      return a;
   else if (n == 2)
      return b;
   else
      return rFibNum(a, b, n - 1) + rFibNum(a, b, n - 2);
}
```

让我们跟踪以下语句的执行：

```
cout << rFibNum(2, 3, 5) << endl;
```

在此语句中，第一个数字是 2，第二个数字是 3，我们要确定序列中的第五个斐波那契数。图 15-5 跟踪表达式 rFibNum(2, 3, 5) 的执行。返回的值为 13，即第一个数字为 2、第二个数字为 3 的序列中的第五个斐波那契数。

