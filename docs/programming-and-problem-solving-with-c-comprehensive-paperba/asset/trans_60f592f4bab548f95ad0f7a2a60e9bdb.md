

/* ****Towers program
// Test program, a test driver for the DoTowers function, reads in
// a value from standard input and passes this value to DoTowers
//====================================================================
#include <iostream>
#include <iomanip> // For setw()
using namespace std;
void DoTowers(int circleCount, int beginPeg, int auxPeg, int endPeg);
// This function moves circleCount circles from beginPeg to
// endPeg, using auxPeg as a temporary holding peg
int main()
{
   int circleCount; // Number of circles on starting peg
   cout << "Input number of circles: ";
   cin >> circleCount;
   cout << "OUTPUT WITH " << circleCount << " CIRCLES" << endl
        << endl;
   cout << "BEGINNING FROM CIRCLES" << setw(8) << "BEGIN"
        << setw(8) << "AUXIL." << setw(5) << "END"
        << "INSTRUCTIONS" << endl
        << endl;
   cout << "Original :- ";
   DoTowers(circleCount, 1, 2, 3);
   return 0;
}
//====================================================================
```

```
void DoTowers(int circleCount, int beginPeg, int auxPeg, int endPeg)
// This recursive function moves circleCount circles from beginPeg
// to endPeg. All but one of the circles are moved from beginPeg
// to auxPeg, then the last circle is moved from beginPeg to endPeg,
// and then the circles are moved from auxPeg to endPeg.
// The goals of moving circles to and from auxPeg are what
// involve recursion
// Pre: circleCount > 0
{
   cout << setw(6) << circleCount << setw(9) << beginPeg
        << setw(7) << auxPeg << setw(7) << endPeg << endl;
   if (circleCount > 0)
   {
      cout << "From first:-";
      DoTowers(circleCount - 1, beginPeg, endPeg, auxPeg);
      cout << setw(58) << "Move circle " << circleCount
           << " from beginPeg to " << endPeg << endl;
      cout << "From second:-";
      DoTowers(circleCount - 1, auxPeg, beginPeg, endPeg);
   }
}
```

三圆运行的输出如下。“Original”表示其旁列出的参数来自非递归调用，即对 DoTowers 的第一次调用。“From first”表示列出的参数是针对从第一个递归语句发出的调用。“From second”表示列出的参数是针对从第二个递归语句发出的调用。请注意，在来自第一个递归语句的前一个调用完成执行之前，不能从第二个递归语句发出调用。

## 3 个圆圈的输出

| 被调用自 | 圆圈数 | 开始 | 辅助 | 结束 | 指令 |
|---|---|---|---|---|---|
| 原始调用： | 3 | 1 | 2 | 3 | |
| 来自第一个递归： | 2 | 1 | 3 | 2 | |
| 来自第一个递归： | 1 | 1 | 2 | 3 | |
| 来自第一个递归： | 0 | 1 | 3 | 2 | |
| 来自第二个递归： | 0 | 2 | 1 | 3 | 将圆圈 1 从 1 移动到 3 |
| 来自第二个递归： | 1 | 3 | 1 | 2 | 将圆圈 2 从 1 移动到 2 |
| 来自第一个递归： | 0 | 3 | 2 | 1 | |
| 来自第二个递归： | 0 | 1 | 3 | 2 | 将圆圈 1 从 3 移动到 2 |
| 来自第二个递归： | 0 | 1 | 3 | 2 | 将圆圈 3 从 1 移动到 3 |
| 来自第二个递归： | 2 | 2 | 1 | 3 | |
| 来自第一个递归： | 1 | 2 | 3 | 1 | |
| 来自第一个递归： | 0 | 2 | 1 | 3 | |
| 来自第二个递归： | 0 | 3 | 2 | 1 | 将圆圈 1 从 2 移动到 1 |
| 来自第二个递归： | 1 | 3 | 2 | 3 | 将圆圈 2 从 2 移动到 3 |
| 来自第二个递归： | 1 | 1 | 2 | 3 | |
| 来自第一个递归： | 0 | 1 | 3 | 2 | |
| 来自第二个递归： | 0 | 2 | 1 | 3 | 将圆圈 1 从 1 移动到 3 |

> 快速检查
> 18.3.1 汉诺塔问题递归解中的基例是什么？（第 967 页）
> 18.3.2 汉诺塔问题递归解中有多少个递归调用，它们分别做什么？（第 967 页）

## 18.4 结构化变量的递归算法

在我们对递归算法的定义中，我们说过有两种情况：递归情况（或一般情况）和可以非递归地表达答案的基例。在我们迄今为止的所有算法的一般情况中，每次都用一个更小的值来表示参数。当使用结构化变量时，递归情况通常是用一个更小的结构而不是更小的值来给出的；基例发生在结构中没有更多值可供处理时。

让我们来看看打印包含 n 个元素的一维数组内容的递归算法，以说明这意味着什么。

```
Print Array
IF more elements
    Print the value of the first element
    Print the array of n-1 elements
```

递归情况是打印一个“更小”一个元素的数组中的值；也就是说，每次递归调用时数组的大小减少 1。基例是数组的大小变为 0 时——也就是说，当没有更多元素可供打印时。

我们的参数必须包括第一个元素（即要打印的元素）的索引。我们如何知道没有更多元素可供打印（即要打印的数组大小为 0）？当要打印的下一个元素的索引超过数组中最后一个元素的索引时，我们知道已经打印了数组中的最后一个元素。因此，必须将最后一个数组元素的索引作为参数传递。我们将这些索引称为 first 和 last。当 first 大于 last 时，我们就完成了。数组的名字是 data。

```
void Print(const int data[], int first, int last)
// This function prints the values in data from data[first]
// through data[last]
{
    if (first <= last)
    {
        cout << data[first] << endl;    // Recursive case
        Print(data, first + 1, last);
    } // Empty else-clause is the base case
}
```

以下是对函数调用

Print(data, 0, 4);

的代码演练，使用如图所示的数组：

| | data |
|---|---|
| [0] | 23 |
| [1] | 44 |
| [2] | 52 |
| [3] | 61 |
| [4] | 77 |

调用 1：first 为 0，last 为 4。因为 first 小于 last，所以打印 data[first] 中的值（即 23）。此次调用的执行暂停，而打印从 first + 1 到 last 的数组。

调用 2：first 为 1，last 为 4。因为 first 小于 last，所以打印 data[first] 中的值（即 44）。此次调用的执行暂停，而打印从 first + 1 到 last 的数组。

调用 3：first 为 2，last 为 4。因为 first 小于 last，所以打印 data[first] 中的值（即 52）。此次调用的执行暂停，而打印从 first + 1 到 last 的数组。

调用 4：first 为 3，last 为 4。因为 first 小于 last，所以打印 data[first] 中的值（即 61）。此次调用的执行暂停，而打印从 first + 1 到 last 的数组。

调用 5：first 为 4，last 为 4。因为 first 等于 last，所以打印 data[first] 中的值（即 77）。此次调用的执行暂停，而打印从 first + 1 到 last 的数组。

调用 6：first 为 5，last 为 4。因为 first 大于 last，此次调用的执行完成。控制权返回到前一个调用。

调用 5：此次调用的执行完成。控制权返回到前一个调用。

调用 4、3、2 和 1：每次执行依次完成，控制权返回到前一个调用。

> 尾递归 递归算法的一种，在从递归调用返回后不执行任何语句。
>
> 注意，一旦到达最深层的调用（即编号最高的调用），其前的每个调用在返回时都不执行任何操作。当从对函数的递归调用返回后不执行任何语句时，该递归称为尾递归。尾递归通常表明该问题可以使用迭代更容易地求解。我们使用数组示例是因为它使递归过程易于可视化；在实践中，应使用迭代打印数组。

图 18.3 显示了 Print 函数的执行过程，以及每次调用的参数值。请注意，随着每次递归调用，数组都会变小 [data[first] 到 data[last]]。如果我们想要递归地按逆序打印数组元素，只需交换 If 语句中的两条语句即可。

![](img/072322c3be4443731901ac3fb2a79d1a_998_0.png)

图 18.3 Print(data, 0, 4) 的执行过程

