

```
void DoTowers(
    int circleCount,    // Number of circles to move
    int beginPeg,       // Peg containing circles to move
    int auxPeg,         // Peg holding circles temporarily
    int endPeg)         // Peg receiving circles being moved
{
    if (circleCount > 0)
    {
        // Move n - 1 circles from beginning peg to auxiliary peg
        DoTowers(circleCount - 1, beginPeg, endPeg, auxPeg);
        cout << "Move circle " << endPeg << " from peg " << beginPeg
             << " to peg " << endPeg << endl;

        // Move n - 1 circles from auxiliary peg to ending peg
        DoTowers(circleCount - 1, auxPeg, beginPeg, endPeg);
    }
}
```

很难相信如此简单的算法实际上能工作，但我们会向你证明这一点。以下是一个调用 **DoTowers** 函数的驱动程序。已添加输出语句，以便你可以看到每次递归调用时参数的值。因为函数中有两个递归调用，我们已标明是哪条递归语句发出了调用。

```
#include <iostream>
#include <iomanip>    // For setw()
using namespace std;
void DoTowers(int circleCount, int beginPeg, int auxPeg, int endPeg);
// This function moves circleCount circles from beginPeg to
// endPeg, using auxPeg as a temporary holding peg
int main()
{
   int circleCount;   // Number of circles on starting peg

   cout << "Input number of circles: ";
   cin >> circleCount;
   cout << "OUTPUT WITH " << circleCount << " CIRCLES" << endl
        << endl;
   cout << "CALLED FROM " << setw(8) << "BEGIN"
        << setw(8) << "AUXIL" << setw(5) << "END"
        << " INSTRUCTIONS" << endl
        << endl;
   cout << "Original :";
   DoTowers(circleCount, 1, 2, 3);
   return 0;
}
///////////////////////////////////////////////////////////
void DoTowers(int circleCount, int beginPeg, int auxPeg, int endPeg)
// This recursive function moves circleCount circles from beginPeg
// to endPeg. All but one of the circles are moved from beginPeg
// to auxPeg, then the last circle is moved from beginPeg to endPeg.
// and then the circles are moved from auxPeg to endPeg.
// The subgoals of moving circles to and from auxPeg are what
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
           << " from " << beginPeg << " to " << endPeg << endl;
      cout << "From second:-";
      DoTowers(circleCount - 1, auxPeg, beginPeg, endPeg);
   }
}
```

以下是三个圆盘运行的输出。“Original”表示其旁列出的参数来自非递归调用，即对 DoTowers 的第一次调用。“From first”表示列出的参数是针对从第一条递归语句发出的调用。“From second”表示列出的参数是针对从第二条递归语句发出的调用。请注意，在第一条递归语句的前一次调用完成执行之前，无法从第二条递归语句发出调用。

## 3 个圆盘的输出

| 调用来源 | 圆盘数 | 开始 | 辅助 | 结束 | 指令 |
|---|---|---|---|---|---|
| 原始： | 3 | 1 | 2 | 3 | |
| 来自第一次： | 2 | 1 | 3 | 2 | |
| 来自第一次： | 1 | 1 | 2 | 3 | |
| 来自第一次： | 0 | 1 | 3 | 2 | 将圆盘 1 从 1 移到 3 |
| 来自第二次： | 0 | 2 | 1 | 3 | 将圆盘 2 从 1 移到 2 |
| 来自第二次： | 1 | 3 | 1 | 2 | |
| 来自第一次： | 0 | 3 | 2 | 1 | 将圆盘 1 从 3 移到 2 |
| 来自第二次： | 0 | 1 | 3 | 2 | 将圆盘 3 从 1 移到 3 |
| 来自第二次： | 2 | 2 | 1 | 3 | |
| 来自第一次： | 1 | 2 | 3 | 1 | |
| 来自第一次： | 0 | 2 | 1 | 3 | 将圆盘 1 从 2 移到 1 |
| 来自第二次： | 0 | 3 | 2 | 1 | 将圆盘 2 从 2 移到 3 |
| 来自第二次： | 1 | 1 | 2 | 3 | |
| 来自第一次： | 0 | 1 | 3 | 2 | 将圆盘 1 从 1 移到 3 |
| 来自第二次： | 0 | 2 | 1 | 3 | |

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1272_0.png)

- 18.3.1 汉诺塔问题递归解中的基本情况是什么？（第 967 页）
- 18.3.2 汉诺塔问题递归解中有多少个递归调用，它们分别做什么？（第 967 页）

## 18.4 带结构化变量的递归算法

在我们对递归算法的定义中，我们说过有两种情况：递归情况（或一般情况）和基本情况，后者的答案可以非递归地表达。在迄今为止的所有算法的一般情况下，参数每次都用较小的值来表示。当使用结构化变量时，递归情况通常用较小的结构而不是较小的值来表示；基本情况发生在结构中没有剩余值可处理时。

让我们来看一个打印 n 个元素的一维数组内容的递归算法，以说明这意味着什么。

```
Print Array

IF more elements
  Print the value of the first element
  Print the array of n - 1 elements
```

递归情况是打印一个“小”一个元素的数组中的值；也就是说，每次递归调用时数组的大小减 1。基本情况是当数组的大小变为 0 时——也就是说，当没有更多元素可打印时。

我们的参数必须包括第一个元素（即要打印的元素）的索引。我们如何知道没有更多元素可打印（即要打印的数组大小为 0）？当要打印的下一个元素的索引超出数组中最后一个元素的索引时，我们知道已打印完数组中的最后一个元素。因此，必须将最后一个数组元素的索引作为参数传递。我们将这些索引称为 first 和 last。当 first 大于 last 时，我们就完成了。数组的名称为 data。

```
void Print(const int data[], int first, int last)
// This function prints the values in data from data[first]
// through data[last]
{
    if (first <= last)
    {   // Recursive case
        cout << data[first] << endl;
        Print(data, first + 1, last);
    }   // Empty else-clause is the base case
}
```

以下是使用图示数组对函数调用 **Print(data, 0, 4);** 的代码演练：

| | data |
|---|---|
| [0] | 23 |
| [1] | 44 |
| [2] | 52 |
| [3] | 61 |
| [4] | 77 |

调用 1：**first** 是 0，**last** 是 4。因为 **first** 小于 **last**，所以打印 **data[first]** 中的值（即 23）。在从 **first** + 1 到 **last** 的数组打印完之前，此调用的执行暂停。

调用 2：**first** 是 1，**last** 是 4。因为 **first** 小于 **last**，所以打印 **data[first]** 中的值（即 44）。在从 **first** + 1 到 **last** 的数组打印完之前，此调用的执行暂停。

调用 3：**first** 是 2，**last** 是 4。因为 **first** 小于 **last**，所以打印 **data[first]** 中的值（即 52）。在从 **first** + 1 到 **last** 的数组打印完之前，此调用的执行暂停。

调用 4：**first** 是 3，**last** 是 4。因为 **first** 小于 **last**，所以打印 **data[first]** 中的值（即 61）。在从 **first** + 1 到 **last** 的数组打印完之前，此调用的执行暂停。

调用 5：**first** 是 4，**last** 是 4。因为 **first** 等于 **last**，所以打印 **data[first]** 中的值（即 77）。在从 **first** + 1 到 **last** 的数组打印完之前，此调用的执行暂停。

调用 6：**first** 是 5，**last** 是 4。因为 **first** 大于 **last**，此调用的执行完成。控制返回到前一个调用。

调用 5：此调用的执行完成。控制返回到前一个调用。

调用 4、3、2 和 1：每个调用依次完成执行，控制返回到前一个调用。

请注意，一旦到达最深层的调用（编号最高的调用），之前的每个调用都在不执行任何操作的情况下返回。当从函数的递归调用返回后不再执行任何语句时，这种递归称为 **尾递归**。尾递归通常表明该问题可以使用迭代更容易地解决。我们使用数组示例是因为它使递归过程易于可视化；在实践中，数组应使用迭代来打印。

**尾递归** 从递归调用返回后不再执行任何语句的递归算法。

**图 18.3** 显示了带有每次调用参数值的 **Print** 函数的执行情况。请注意，数组随每次递归调用而变小（**data[first]** 到 **data[last]**）。如果我们想以递归方式按逆序打印数组元素，只需交换 If 语句中的两条语句即可。

