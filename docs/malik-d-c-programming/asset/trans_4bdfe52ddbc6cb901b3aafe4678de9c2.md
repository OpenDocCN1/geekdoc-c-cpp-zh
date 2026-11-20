

```
int secret(int x)
{
    if (x > 5)        //Line 1
        return 2 * x; //Line 2
}
```

因为这是一个返回 int 类型值的函数，它必须返回一个 int 类型的值。假设 x 的值为 10。那么第 1 行中的表达式 x > 5 的值为 true。因此，第 2 行中的 return 语句返回值 20。现在假设 x 为 3。第 1 行中的表达式 x > 5 现在的值为 false。因此 if 语句失败，第 2 行中的 return 语句不执行。但是，函数体中没有更多语句可执行。在这种情况下，函数返回一个奇怪的值。因此，如果 x 的值小于或等于 5，该函数不包含任何有效的 return 语句来返回 int 类型的值。

函数 secret 的正确定义如下：

```
int secret(int x)
{
    if (x > 5)        //Line 1
        return 2 * x; //Line 2
    return x;         //Line 3
}
```

在这里，如果 x 的值小于或等于 5，则第 3 行中的 return 语句执行，返回 x 的值。另一方面，如果 x 的值为 10 之类，则第 2 行中的 return 语句执行，返回值 20 并终止函数。

回顾一下，在返回值的函数中，return 语句返回值。请考虑以下 return 语句：

```
return x, y;    //only the value of y will be returned
```

这是一个合法的 return 语句。你可能会认为这个 return 语句返回 x 和 y 的值。然而，情况并非如此。请记住，return 语句只返回一个值，即使 return 语句包含多个表达式。如果 return 语句包含多个表达式，则只返回最后一个表达式的值。因此，在上述 return 语句的情况下，返回 y 的值。以下程序进一步说明了这一概念：

```
// This program illustrates that a value-returning function
// returns only one value, even if the return statement
// contains more than one expression. This is a legal, but not
// a recommended code.
```

```
#include <iostream>
using namespace std;
int funcRet1();
int funcRet2(int z);
```

```
int main()
{
    int num = 4;

    cout << "Line 1: The value returned by funcRet1: "
         << funcRet1() << endl;    // Line 1
    cout << "Line 2: The value returned by funcRet2: "
         << funcRet2(num) << endl; // Line 2

    return 0;
}
```

```
int funcRet1()
{
    int x = 45;

    return 23, x; //only the value of x is returned
}
```

```
int funcRet2(int z)
{
    int a = 2;
    int b = 3;

    return 2 * a + b, z + b; //only the value of z + b is returned
}
```

示例运行：
第 1 行：funcRet1 返回的值：45
第 2 行：funcRet2 返回的值：7

尽管 return 语句可以包含多个表达式，但程序中的 return 语句应只包含一个表达式。在 return 语句中包含多个表达式可能导致冗余、浪费代码以及语法混乱。

## 更多返回值函数示例

### 示例 6-3

在本示例中，我们编写函数 courseGrade 的定义。该函数以一个 int 值作为参数，指定课程的分数，并返回课程的等级，即 char 类型的值。（我们假设测试分数是 0 到 100 之间的值，包含 0 和 100。）

```
char courseGrade(int score)
{
   switch (score / 10)
   {
   case 0:
   case 1:
   case 2:
   case 3:
   case 4:
   case 5:
      return 'F';
   case 6:
      return 'D';
   case 7:
      return 'C';
   case 8:
      return 'B';
   case 9:
   case 10:
      return 'A';
   }
}
```

你也可以编写一个等价的 courseGrade 函数定义，使用 if..else 结构来确定课程等级。

### 示例 6-4（掷一对骰子）

在本示例中，我们编写一个函数，掷一对骰子直到掷出的点数之和为特定数字。我们还想知道为了得到所需的和，骰子被掷了多少次。

每个骰子上的最小数字是 1，最大数字是 6。因此，掷出的点数之和的最小值是 2，最大值是 12。假设我们有以下声明：

```
int die1;
int die2;
int sum;
int rollCount = 0;
```

我们使用第 5 章讨论过的随机数生成器，随机生成 1 到 6 之间的数字。然后，以下语句随机生成 1 到 6 之间的数字，并将该数字存储到 die1 中，该数字成为 die1 掷出的点数。

```
die1 = rand() % 6 + 1;
```

同样，以下语句随机生成 1 到 6 之间的数字，并将该数字存储到 die2 中，该数字成为 die2 掷出的点数。

```
die2 = rand() % 6 + 1;
```

两个骰子掷出的点数之和为：

```
sum = die1 + die2;
```

接下来，我们确定 sum 是否包含骰子掷出的所需点数之和。（假设 int 变量 num 包含要掷出的所需和。）如果 sum 不等于 num，则我们再次掷骰子。这可以通过以下 do...while 循环来实现。

```
do
{
    die1 = rand() % 6 + 1;
    die2 = rand() % 6 + 1;
    sum = die1 + die2;
    rollCount++;
}
while (sum != num);
```

现在我们可以编写函数 rollDice，它以要掷出的所需点数之和作为参数，并返回为了掷出所需和而掷骰子的次数。

```
int rollDice(int num)
{
    int die1;
    int die2;
    int sum;
    int rollCount = 0;

    srand(time(0));

    do
    {
        die1 = rand() % 6 + 1;
        die2 = rand() % 6 + 1;
        sum = die1 + die2;
        rollCount++;
    }
    while (sum != num);

    return rollCount;
}
```

以下程序展示了如何在程序中使用函数 rollDice：

```
//Program: Roll dice
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;
int rollDice(int num);
int main()
{
    cout << "The number of times the dice are rolled to "
         << "get the sum 10 = " << rollDice(10) << endl;
    cout << "The number of times the dice are rolled to "
         << "get the sum 6 = " << rollDice(6) << endl;

    return 0;
}
int rollDice(int num)
{
    int die1;
    int die2;
    int sum;
    int rollCount = 0;

    srand(time(0));

    do
    {
        die1 = rand() % 6 + 1;
        die2 = rand() % 6 + 1;
        sum = die1 + die2;
        rollCount++;
    }
    while (sum != num);

    return rollCount;
}
```

### 示例运行：

为了得到和为 10，骰子被掷的次数 = 11

为了得到和为 6，骰子被掷的次数 = 7

我们将修改此程序以允许用户输入要掷出的所需点数之和作为练习留给你。（参见本章末尾的编程练习 7。）

### 示例 6-5（斐波那契数）

在第 5 章的第一个编程示例中，我们设计并实现了一个算法来查找斐波那契数列中的数字。在本示例中，我们通过编写一个计算并返回斐波那契数列所需数字的函数来修改主程序。由于我们已经设计并讨论了如何确定斐波那契数列中的特定数字，接下来，我们给出实现该算法的函数描述。

给定第一个数字、第二个数字和所需斐波那契数的位置，以下函数返回斐波那契数：

```
int nthFibonacciNum(int first, int second, int nthFibNum)
{
   int current;
   int counter;

   if (nthFibNum == 1)
      current = first;
   else if (nthFibNum == 2)
      current = second;
   else
   {
      counter = 3;

      while (counter <= nthFibNum)
      {
         current = second + first;
         first = second;
         second = current;
         counter++;
      } //end while
   } //end else

   return current;
}
```

以下展示了如何在程序中使用此函数。

```
//Program: Fibonacci number
#include <iostream>
using namespace std;

int nthFibonacciNum(int first, int second, int position);

int main()
{
   int firstFibonacciNum;
   int secondFibonacciNum;
   int nthFibonacci;
```

