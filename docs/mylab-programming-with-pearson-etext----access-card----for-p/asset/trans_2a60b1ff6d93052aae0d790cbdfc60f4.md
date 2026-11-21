

## 14.1 用于任务的递归函数

> 我也记得那一夜，正是《一千零一夜》中间的那一夜，当舍赫拉查兹（由于抄写员的神奇疏忽）开始逐字复述《一千零一夜》的故事时，她冒着再次到达必须重复讲述那一夜的风险，从而走向无穷。
> 何尔赫·路易斯·博尔赫斯，《岔路花园》

当你编写函数来解决任务时，一种基本的设计技巧是将任务分解为子任务。有时会发现，至少有一个子任务是同一任务的更小示例。例如，如果任务是在数组中搜索特定值，你可以将其分为搜索数组前半部分的子任务和搜索数组后半部分的子任务。搜索数组两半部分的子任务是原任务的“更小”版本。每当一个子任务是要完成的原任务的更小版本时，你就可以使用递归函数来解决原任务。要轻松地以这种方式分解问题，需要一点训练，但一旦你掌握了这项技术，它就可以是设计算法，最终设计C++函数的最快方法之一。我们从一个简单的案例研究开始来说明这项技术。

### 递归

在C++中，函数定义可以包含对正在定义的函数的调用。在这种情况下，该函数被称为递归函数。

### 案例研究 垂直数字

在这个案例研究中，我们设计一个递归void函数，将数字垂直写入屏幕，数字也垂直书写，例如，1984将写成

![](img/5a11fc34633840a56950175c34ea4b9c_821_0.png)

### 问题定义

我们的函数声明和头注释如下：

```
void write_vertical(int n);
//Precondition: n > 0.
//Postcondition: The number n is written to the screen
//vertically with each digit on a separate line.
```

### 算法设计

一种情况非常简单。如果要写出的数字n只有一位，那么就直接写出该数字。尽管简单，但这种情况仍然很重要，所以让我们记住它。

简单情况：如果n < 10，则将数字n写入屏幕。

现在让我们考虑更典型的情况，即要写出的数字包含多于一位。假设你想将数字1234垂直写入，结果如下

![](img/5a11fc34633840a56950175c34ea4b9c_822_0.png)

将此任务分解为两个子任务的一种方法如下：

1. 输出除最后一位以外的所有数字，如下所示：

![](img/5a11fc34633840a56950175c34ea4b9c_822_1.png)

2. 输出最后一位数字，在本例中是4。

子任务1是原任务的更小版本，因此我们可以使用递归调用来实现这个子任务。子任务2就是我们之前列出的简单情况。因此，带有参数n的函数write_vertical的算法大纲由以下伪代码给出：

```
if (n < 10)
{
    cout << n << endl;
}
else // n is two or more digits long:
{
    write_vertical(the number n with the last digit removed);
    cout << the last digit of n << endl;
}
```

要将此伪代码转换为C++函数的代码，我们只需要将以下两段伪代码翻译成C++表达式：

the number n with the last digit removed

and

the last digit of n

这些表达式可以使用整数除法运算符/和%轻松翻译成C++表达式，如下所示：

- n / 10 / 删除最后一位后的数字n
- n % 10 / 数字n的最后一位

例如，1234 / 10的结果是123，而1234 % 10的结果是4。

几个因素影响了我们在此算法中选择的两个子任务。其中一个是，我们可以轻松计算伪代码中使用的递归调用write_vertical的参数（以颜色显示）。删除最后一位后的数字n可以轻松计算为n/10。作为替代方案，你可能会想将子任务划分如下：

1. 输出数字n的第一位。
2. 输出移除第一位后的数字n。

这是将任务分解为子任务的一种完全有效的方法，并且可以递归实现。然而，计算从数字中移除第一位的结果很困难，而计算从数字中移除最后一位的结果却很容易。

选择此类分解的另一个原因是，其中一种子情况不涉及递归调用。递归函数的成功定义始终包括至少一种不涉及递归调用的情况（以及一种或多种涉及至少一个递归调用的情况）。递归算法的这一方面将在本案例研究之后的小节中讨论。

### 编码

我们现在可以将所有部分组合起来，生成显示14.1中所示的递归函数write_vertical。在下一小节中，我们将解释本例中递归工作的更多细节。

### 显示14.1 递归输出函数（第1部分，共2部分）

```
1 //Program to demonstrate the recursive function write_vertical.
2 #include <iostream>
3 using namespace std;
4 
5 void write_vertical(int n);
6 //Precondition: n >= 0.
7 //Postcondition: The number n is written to the screen vertically
8 //with each digit on a separate line.
9 
10 int main()
11 {
12 cout << "write_vertical(3):" << endl;
13 write_vertical(3);
14
```

### 显示14.1 递归输出函数（第2部分，共2部分）

```
15 cout << "write_vertical(12):" << endl;
16 write_vertical(12);
17
18 cout << "write_vertical(123):" << endl;
19 write_vertical(123);
20
21 return 0;
22 }
23
24 //uses iostream:
25 void write_vertical(int n)
26 {
27     if (n < 10)
28     {
29         cout << n << endl;
30     }
31     else //n is two or more digits long:
32     {
33         write_vertical(n / 10);
34         cout << (n % 10) << endl;
35     }
36 }
```

### 示例对话

```
write_vertical(3):
3
write_vertical(12):
1
2
write_vertical(123):
1
2
3
```

### 跟踪递归调用

让我们看看进行以下函数调用时究竟发生了什么：
write_vertical(123);

执行此函数调用时，计算机的处理方式与任何其他函数调用相同。参数123在函数定义中替换参数n，并执行函数体。在将123替换为n后，要执行的代码如下。

```
if (123 < 10)
{
    cout << 123 << endl;
}
else // n is two or more digits long:
{
    write_vertical(123 / 10);
    cout << (123 % 10) << endl;
}
```
// Computation will stop here until the recursive call returns.

由于123不小于10，`if-else`语句中的逻辑表达式为`false`，因此执行`else`部分。然而，`else`部分以以下函数调用开始：

`write_vertical(n / 10);`

which（因为n等于123）是调用

`write_vertical(123 / 10);`

which 等效于

`write_vertical(12);`

当执行到达此递归调用时，当前函数计算被挂起，并执行此递归调用。当此递归调用完成后，挂起计算的执行将返回到此点，并从此点继续。

递归调用

`write_vertical(12);`

处理方式与任何其他函数调用相同。参数12替换参数n，并执行函数体。在将12替换为n后，存在两个计算，一个挂起，一个活跃，如下所示：

![](img/5a11fc34633840a56950175c34ea4b9c_825_0.png)

由于12不小于10，`if-else`语句中的布尔表达式为`false`，因此执行`else`部分。然而，如你已经看到的那样，`else`部分以一个递归调用开始。递归调用的参数是n / 10，which

