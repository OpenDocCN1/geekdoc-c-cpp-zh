
以下程序输出什么？

```cpp
#include <iostream>
using namespace std;
void Rev();
int main()
{
    Rev();
    return 0;
}
//****************
void Rev()
{
    int number;
    cin >> number;
    if (cin)
    {
        Rev();
        cout << number << endl;
    }
}
```

- 13. 重复练习12，将Rev函数替换为以下版本。

```cpp
void Rev()
{
    int number;
    cin >> number;
    if (cin)
    {
        cout << number << endl;
        Rev();
        cout << number << endl;
    }
}
```

- 14. 以下程序输出什么？

```cpp
#include <iostream>
using namespace std;
void Rec(string word);
int main()
{
    Rec("abcde");
    return 0;
}
//****************
void Rec(string word)
{
    if (word.length() > 0)
    {
        cout << word.substr(0, 1);
        Rec(word.substr(1, word.length() - 2));
        cout << word.substr(word.length() - 1, 1) << endl;
    }
}
```

- 15. 如果main中对Rec的初始调用使用"abcdef"作为参数，练习14的程序输出什么？

## 编程热身练习

- 1. 编写一个名为DigitSum的带返回值的递归函数，计算给定正整数参数中各位数字之和。例如，如果参数是12345，则函数返回1 + 2 + 3 + 4 + 5 = 15。

- 2. 编写一个带返回值的递归函数，使用练习1中的DigitSum函数来计算int参数的各位数字最终归一的单个数字。例如，给定参数999，DigitSum将是9 + 9 + 9 = 27，但递归数字和将是2 + 7 = 9。

- 3. 编写一个对升序排列的int值数组进行二分查找的递归版本。函数的参数应为数组、查找值以及数组的最大和最小索引。函数应返回找到匹配项的索引，否则返回-1。

- 4. 编写一个递归函数，每次调用时提示用户输入一个正整数，直到输入零或负数为止。然后该函数以逆序输出输入的数字。假设I/O对话如下：

```
Enter positive number, 0 to end: 10
Enter positive number, 0 to end: 20
Enter positive number, 0 to end: 30
Enter positive number, 0 to end: 0

Then the function outputs

30
20
10
```

- 5. 扩展练习4的函数，使其在输入数字时也输出运行总数。例如，I/O对话可能如下：

```
Enter positive number, 0 to end: 10
Total: 10
Enter positive number, 0 to end: 20
Total: 30
Enter positive number, 0 to end: 30
Total: 60
Enter positive number, 0 to end: 0

The function then outputs

30
20
10
```

- 6. 扩展练习5的函数，使其在以逆序打印数字时也输出运行总数。例如，I/O对话可能如下：

```
Enter positive number, 0 to end: 10
Total: 10
Enter positive number, 0 to end: 20
Total: 30
Enter positive number, 0 to end: 30
Total: 60
Enter positive number, 0 to end: 0
```

然后该函数输出

```
30 Total: 30
20 Total: 50
10 Total: 60
```

- 7. 扩展练习4的函数，使其在输出结束时报告输入的最大值。假设I/O对话如下：

```
Enter positive number, 0 to end: 10
Enter positive number, 0 to end: 20
Enter positive number, 0 to end: 30
Enter positive number, 0 to end: 0
```

然后该函数输出

```
30
20
10
The greatest is 30
```

- 8. 修改练习7的函数，使其在用户输入数据时输出迄今输入的最大数字。例如，I/O对话可能如下：

```
Enter positive number, 0 to end: 10
Greatest: 10
Enter positive number, 0 to end: 30
Greatest: 30
Enter positive number, 0 to end: 20
Greatest: 30
Enter positive number, 0 to end: 0
```

然后该函数输出

```
20
30
10
The greatest is 30
```

- 9. 修改练习8的函数，使其在以逆序输出数字时也输出迄今的最大数字。例如，I/O对话可能如下：

```
Enter positive number, 0 to end: 10
Greatest: 10
Enter positive number, 0 to end: 30
Greatest: 30
Enter positive number, 0 to end: 20
Greatest: 30
Enter positive number, 0 to end: 0

The function then outputs

20 Greatest: 20
30 Greatest: 30
10 Greatest: 30
The greatest is 30
```

## 编程问题

- 1. 在数学中，斐波那契数是呈现以下模式的一系列数字：

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...

在数学符号中，斐波那契数的序列\(F_n\)由以下递归定义定义：

\(F_n = F_{n-1} + F_{n-2}\)

初始值为\(F_0 = 0\)和\(F_1 = 1\)。因此，系列中的下一个数是前两个数之和。编写一个程序，提示用户输入一个正整数N并生成第N个斐波那契数。你的main函数应处理用户输入，并将该数据传递给一个名为`Fib`的递归函数，该函数以整数值N作为输入并返回第N个斐波那契数。

- 2. 编写一个递归函数，显示用户提供字符串中字符的所有排列。

- 3. 两个正整数的最大公约数（GCD）是能整除这两个数的最大整数。例如，14和21的最大公因数是7；13和22的是1；45和27的是9。我们可以写出一个查找GCD的递归公式，假设这两个数称为\(a\)和\(b\)，如下：

GCD(a, b) = a, if b = 0

GCD(a, b) = GCD(b, a%b), if b > 0

将此递归公式实现为一个递归C++函数，并编写一个驱动程序，允许你交互式地测试它。

- 4. 编写一个C++程序，输出十进制整数的二进制（基数-2）表示。该转换算法是反复将十进制数除以2，直到结果为0。每次除法产生0或1的余数，这成为二进制数的一位。例如，如果我们想要十进制数13的二进制表示，我们通过以下一系列除法找到它：

13/2 = 6 remainder 1
6/2 = 3 remainder 0
3/2 = 1 remainder 1
1/2 = 0 remainder 1

因此，13的二进制表示是1101。该算法唯一的问题是，第一次除法生成低阶二进制位，下一次除法生成第二阶位，依此类推，直到最后一次除法生成高阶位。因此，如果我们按生成顺序输出这些位，它们将是逆序的。你应该使用递归来反转输出顺序。

- 5. 修改问题4的程序，使其适用于最高10的任何基数。用户应输入十进制数和基数，程序应输出给定基数中的数字。

- 6. 编写一个使用递归的C++程序，将二进制数（从1到10）转换为十进制数。该转换算法指出，数字中的每个连续位都乘以基数（2）的相应幂次，该幂次对应于该位在数字中的位置。低阶位是位置0。我们将所有这些乘积相加以得到十进制值。例如，如果我们有二进制数111001，我们将其转换为十进制如下：

```
1 * 2^0 = 1
0 * 2^1 = 0
0 * 2^2 = 0
1 * 2^3 = 8
1 * 2^4 = 16
1 * 2^5 = 32

Decimal value = 1 + 0 + 0 + 8 + 16 + 32 = 57
```

该算法的递归表述可以提取每个位并计算用于乘法的基数的相应幂次。一旦达到基本情况（提取了最后一位），函数在返回时可以对乘积求和。

在C++中，我们可以使用整数表示二进制数。然而，存在一个危险——用户可以通过输入在基数中无法表示的数字来输入无效数字。例如，10111201是一个无效的二进制数，因为2在二进制数系统中不被允许。你的程序应在提取数字时检查无效数字，以适当的方式处理错误（即，不应输出数值结果），并向用户提供信息性错误消息。

- 7. 修改问题6的结果，使其适用于1到10范围内的任何数字基数。用户应输入一个数字和一个基数，程序应输出十进制等效值。如果用户输入对基数无效的数字，程序应输出错误消息且不显示数值结果。

- 8. 一个迷宫将由一个12 x 12数组表示，由三个值组成：开放（O）、墙壁（W）或出口（E）。迷宫有一个出口。编写一个程序，确定是否可以从每个可能的起点（任何开放方块都可以是起点）退出迷宫。你可以垂直或水平移动到任何相邻的开放方块。你不能移动到包含墙壁的方块。输入由一系列12行组成，每行12个字符（O、W或E），表示迷宫中每一行的内容。你的程序应检查是否只有一个出口。在输入数据时，程序应列出所有起点坐标。然后它可以遍历此列表，为每个起点求解迷宫。
