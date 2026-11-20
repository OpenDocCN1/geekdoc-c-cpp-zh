

注意 a2 = 1 且 a1 = 1。但是，给定任意前两个数字，使用此过程，你可以确定数列的第 n 个数 an，n >= 3。我们将再次将这样的数列称为斐波那契数列。假设 a2 = 6 且 a1 = 3。

那么：

a3 = a2 + a1 = 6 + 3 = 9; a4 = a3 + a2 = 9 + 6 = 15

接下来，我们编写一个程序，根据前两个数字确定第 n 个斐波那契数。

- 输入 前两个斐波那契数和所需的斐波那契数。
- 输出 第 n 个斐波那契数。

要查找，比如说，数列的第十个斐波那契数，你必须先找到 a3 和 a4，这需要你先找到 a2 和 a3，以此类推。因此，要找到 a10，你必须先找到 a3、a4、a5、...、a10。此讨论转化为以下算法：

- 1. 获取前两个斐波那契数。
- 2. 获取所需的斐波那契位置。即，获取数列中斐波那契数的位置 n。
- 3. 通过将斐波那契数列的前两个元素相加来计算下一个斐波那契数。
- 4. 重复步骤 3，直到找到第 n 个斐波那契数。
- 5. 输出第 n 个斐波那契数。

请注意，该程序假设斐波那契数列的第一个数小于或等于斐波那契数列的第二个数，且两个数均为非负数。此外，该程序还假设用户为斐波那契数列中所需数字的位置输入了有效值；即，它是一个正整数。（参见本章末尾的编程练习 11。）

由于要找到当前的斐波那契数必须先知道前两个数，因此你需要以下变量：两个变量——比如说 previous1 和 previous2——用于保存斐波那契数列的前两个数；以及一个变量，比如说 current，用于保存当前的斐波那契数。算法中步骤 2 重复的次数取决于你正在计算的斐波那契数的位置。例如，如果你想计算第十个斐波那契数，必须执行步骤 3 八次。（请记住——用户提供斐波那契数列的前两个数。）因此，你需要一个变量来存储步骤 3 应执行的次数。你还需要一个变量来跟踪步骤 3 已执行的次数，即循环控制变量。因此，你需要五个变量来进行数据操作。

```cpp
int previous1; // variable to store the first Fibonacci number
int previous2; // variable to store the second Fibonacci number
int current; // variable to store the current Fibonacci number
int counter; // loop control variable
int nthFibonacci; // variable to store the desired Fibonacci number
```

要计算第三个斐波那契数，将 previous1 和 previous2 的值相加并将结果存储在 current 中。要计算第四个斐波那契数，将第二个斐波那契数（即 previous2）的值和第三个斐波那契数（即 current）的值相加。因此，当计算出第四个斐波那契数时，你不再需要第一个斐波那契数。与其声明可能过多的额外变量，不如在计算一个斐波那契数以确定下一个斐波那契数后，将 previous1 设置为 previous2，将 previous2 设置为 current。因此，你可以再次使用变量 current 来存储下一个斐波那契数。此过程重复，直到计算出所需的斐波那契数。最初，previous1 和 previous2 是用户提供的数列的前两个元素。根据前面的讨论，可知你需要五个变量。

## 主算法

- 1. 提示用户输入前两个数字——即 previous1 和 previous2。
- 2. 将前两个数字读取（输入）到 previous1 和 previous2 中。
- 3. 输出前两个斐波那契数。（回显输入。）
- 4. 提示用户输入所需斐波那契数的位置。
- 5. 将所需斐波那契数的位置读取到 nthFibonacci 中。
- 6. a. 如果 (nthFibonacci == 1)
     所需的斐波那契数是第一个斐波那契数。
     将 previous1 的值复制到 current。
   - b. 否则如果 (nthFibonacci == 2)
     所需的斐波那契数是第二个斐波那契数。
     将 previous2 的值复制到 current。
   - c. 否则按以下方式计算所需的斐波那契数：
     因为你已经知道数列的前两个斐波那契数，所以先确定第三个斐波那契数。
     - c.1. 将 counter 初始化为 3 以跟踪已计算的斐波那契数。
     - c.2. 按以下方式计算下一个斐波那契数：
        current = previous2 + previous1;
     - c.3. 将 previous2 的值赋给 previous1。
     - c.4. 将 current 的值赋给 previous2。
     - c.5. 将 counter 加 1。

重复步骤 c.2 到 c.5，直到计算出你想要的斐波那契数。
以下 while 循环执行步骤 c.2 到 c.5 并确定第 n 个斐波那契数。

```cpp
while (counter <= nthFibonacci)
{
    current = previous2 + previous1;
    previous1 = previous2;
    previous2 = current;
    counter++;
}
```

- 7. 输出存储在变量 current 中的第 n 个斐波那契数。

## 完整程序清单

```cpp
//********************************************************
// Authors: D.S. Malik
//
// Program: nth Fibonacci number
// Given the first two numbers of a Fibonacci sequence, this
// program determines and outputs the desired number of the
// Fibonacci sequence.
//****************************************************************
#include <iostream>
using namespace std;
int main()
{
    //Declare variables
    int previous1;
    int previous2;
    int current;
    int counter;
    int nthFibonacci;
    cout << "Enter the first two Fibonacci "
         << "numbers: "; //Step 1
    cin >> previous1 >> previous2; //Step 2
    cout << endl;
    cout << "The first two Fibonacci numbers are "
         << previous1 << " and " << previous2
         << endl; //Step 3
    cout << "Enter the position of the desired "
         << "Fibonacci number: "; //Step 4
    cin >> nthFibonacci; //Step 5
    cout << endl;
    if (nthFibonacci == 1)
        current = previous1;
    else if (nthFibonacci == 2)
        current = previous2;
    else
    {
        counter = 3;
        //Steps 6.c.2 - 6.c.5
        while (counter <= nthFibonacci)
        {
            current = previous2 + previous1;
            previous1 = previous2;
            previous2 = current;
            counter++;
        } //end while
    } //end else
    cout << "The Fibonacci number at position "
         << nthFibonacci << " is " << current
         << endl;
    return 0;
} //end main
```

示例运行：在这些示例运行中，用户输入处有阴影。

### 示例运行 1：

输入前两个斐波那契数：12 16
前两个斐波那契数是 12 和 16
输入所需斐波那契数的位置：10
位置 10 处的斐波那契数是 796

### 示例运行 2：

输入前两个斐波那契数：1 1
前两个斐波那契数是 1 和 1
输入所需斐波那契数的位置：15
位置 15 处的斐波那契数是 610

## for 循环（重复）结构

上一节讨论的 while 循环足够通用，可以实现大多数形式的重复。此处讨论的 C++ for 循环结构是 while 循环的一种专门形式。其主要目的是简化计数器控制循环的编写。因此，for 循环通常被称为计数 for 循环或索引 for 循环。

`for` 语句的一般形式是：

```cpp
for (initial statement; loop condition; update statement)
statement
```

括号内的初始语句、循环条件和更新语句（称为 for 循环控制语句）控制 `for` 语句的主体（语句）。图 5-2 显示了 `for` 循环的执行流程。

![](img/aa84ba351d82a9d82a66bc1df372151c_346_0.png)

图 5-2 `for` 循环

`for` 循环的执行过程如下：

- 1. 执行初始语句。
- 2. 求解循环条件。如果循环条件的值为 true：
     - i. 执行 `for` 循环语句。
     - ii. 执行更新语句（括号中的第三个表达式）。
- 3. 重复步骤 2，直到循环条件的值为 `false`。

初始语句通常用于初始化一个变量（称为 `for` 循环控制变量，或 `for` 索引变量）。

在 C++ 中，`for` 是保留字。

> > 顾名思义，`for` 循环中的初始语句是第一个执行的语句；它只执行一次。

