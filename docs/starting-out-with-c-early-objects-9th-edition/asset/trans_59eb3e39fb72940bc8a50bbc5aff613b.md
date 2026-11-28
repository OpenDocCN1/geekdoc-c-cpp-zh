

### 程序 14-3（续）

```
19 //********************************************************
20 // Function frequency. This recursive function *
21 // counts the number of times the character *
22 // ch appears in inputString. The search begins *
23 // at index position in the string. *
24 //********************************************************
25 int frequency(char ch, string inputString, int position)
26 {
27 if (position == inputString.length()) //base case
28 return 0;
29 if (inputString[position] == ch)
30 return 1 + frequency(ch, inputString, position+1);
31 else
32 return frequency(ch, inputString, position+1);
33 }
```

### 程序输出

字母 d 出现了 4 次。

## 直接递归和间接递归

迄今为止我们讨论的示例展示了直接调用自身的递归函数。这被称为 *直接递归*。程序中也有可能创建 *间接递归*。这种情况发生在函数 A 调用函数 B，而函数 B 又调用函数 A 时。甚至可能有多个函数参与递归。例如，函数 A 可能调用函数 B，函数 B 可能调用函数 C，而函数 C 调用函数 A。

### 检查点

- 14.1 什么是递归函数的基本情况？
- 14.2 如果递归函数未正确处理基本情况，会发生什么？
- 14.3 以下程序将显示什么？

```
#include <iostream>
using namespace std;
// Function prototype
void showMe(int arg);
int main()
{
 int num = 0;
 showMe(num);
 return 0;
}
void showMe(int arg)
{
    if (arg < 10)
        showMe(++arg);
    else
        cout << arg << endl;
}
```

- 14.4 直接递归和间接递归有什么区别？

## 14.2 递归阶乘函数

概念：递归阶乘函数接受一个参数并计算其阶乘。其基本情况是参数为 0 时。

让我们使用数学中的一个例子来考察递归的应用。在数学中，符号 n! 表示数字 n 的阶乘。整数 n 的阶乘定义为

n! = 1 x 2 x 3 x ... x n; 如果 n > 0
   = 1; 如果 n = 0

该规则指出，当 n 大于 0 时，其阶乘是从 1 到 n 的所有正整数的乘积。例如，6! 可以计算为 1 x 2 x 3 x 4 x 5 x 6。该规则还指定了基本情况：0 的阶乘是 1。

我们可以使用递归定义数字的阶乘，如下所示：

factorial(n) = n x factorial(n - 1) 如果 n > 0
   = 1; 如果 n = 0

这个递归定义的 C++ 实现是

```
int factorial(int num)
{
    if (num == 0) // base case
        return 1;
    else
        return num * factorial(num - 1);
}
```

考虑一个使用以下语句显示 3! 值的程序：

```
cout << factorial(3) << endl;
```

第一次调用函数时，num 设置为 3。if 语句将执行以下行：

```
return num * factorial(num - 1);
```

虽然这是一条 return 语句，但它不会立即返回。在确定返回值之前，必须先确定 factorial(num - 1) 的值。函数会递归调用，直到第四次调用，此时 num 参数将被设置为零。图 14-3 中的图示说明了函数每次调用期间 num 和返回值的值。

### 图 14-3

![](img/b0fd593dc94af7459b788a558d2ae110_957_0.png)

程序 14-4 演示了阶乘函数。

### 程序 14-4

```
1 // This program demonstrates a recursive function
2 // to calculate the factorial of a number.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototype
7 int factorial(int);
8
9 int main()
10 {
11    int number;
12
13   cout << "Enter an integer value and I will display\n";
14   cout << "its factorial: ";
15   cin >> number;
16   cout << "The factorial of " << number << " is ";
17   cout << factorial(number) << endl;
18   return 0;
19 }
21 //********************************************************
22 // Definition of factorial. A recursive function to *
23 // calculate the factorial of the parameter, num. *
24 //********************************************************
25 int factorial(int num)
26 {
27 if (num == 0) //base case
28 return 1;
29 else
30 return num * factorial(num - 1);
31 }
```

### 带示例输入的程序输出

输入一个整数值，我将显示
其阶乘：4
4 的阶乘是 24

## 14.3 递归 gcd 函数

概念：存在一种用于查找两个数最大公约数（gcd）的递归方法。

我们下一个递归示例是计算两个数的最大公约数，即 gcd。使用欧几里得算法，两个正整数 x 和 y 的 gcd 为

```
gcd(x, y) = y if x divides y with no remainder
= gcd(y, remainder of x/y); otherwise
```

该定义指出，如果 x/y 没有余数，则 x 和 y 的 gcd 是 y。否则，答案是 y 和 x/y 余数的 gcd。程序 14-5 显示了递归 C++ 实现：

### 程序 14-5

```
1 // This program demonstrates a recursive function to
2 // calculate the greatest common divisor (gcd) of two
3 // numbers.
4 #include <iostream>
5 using namespace std;
6
7 // Function prototype
8 int gcd(int, int);
9
10 int main()
11 {
12 int num1, num2;
13
14 cout << "Enter two integers: ";
15 cin >> num1 >> num2;
16 cout << "The greatest common divisor of " << num1;
17 cout << " and " << num2 << " is ";
18 cout << gcd(num1, num2) << endl;
19 return 0;
20 }
21
22 /**********************************************************************
23 // Definition of gcd. This function uses recursion to
24 // calculate the greatest common divisor of two integers,
25 // passed into the parameters x and y.
26 ***********************************************************************/
27 int gcd(int x, int y)
28 {
29 if (x % y == 0) //base case
30 return y;
31 else
32 return gcd(y, x % y);
33 }
```

### 带示例输入的程序输出（示例输入以粗体显示）

输入两个整数：**49 28**
49 和 28 的最大公约数是 7

## 14.4 求解递归定义的问题

> 概念：有些问题天然适合采用递归解法。

天然适合采用递归解法的问题的一个著名示例是斐波那契数的计算。斐波那契数以意大利数学家列奥纳多·斐波那契（约 1170–约 1250）命名，形成以下序列：

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, ...

请注意，在第二个数字之后，序列中的每个数字都是前两个数字之和。斐波那契序列可以定义为：

```
F₀ = 0,
F₁ = 1,
F_N = F_{N-1} + F_{N-2} for all N ≥ 2.
```

很明显，计算除前两个数字以外的斐波那契数的问题可以归约为计算前两个斐波那契数的问题。因此，这个问题非常适合采用递归解法。计算前两个斐波那契数的问题是基本情况。以下是计算斐波那契序列中第 n 个数字的递归 C++ 函数：

```
int fib(int n)
{
   if (n <= 0)       // base case
      return 0;
   else if (n == 1)  // base case
      return 1;
   else
      return fib(n - 1) + fib(n - 2);
}
```

该函数在程序 14-6 中演示，该程序显示斐波那契序列的前 10 个数字。

### 程序 14-6

```
// This program demonstrates a recursive function
// that calculates Fibonacci numbers.
#include <iostream>
using namespace std;

// Function prototype
int fib(int);

int main()
{
   cout << "The first 10 Fibonacci numbers are:\n";
   for (int x = 0; x < 10; x++)
      cout << fib(x) << "  ";
   cout << endl;
   return 0;
}

//************************************************
// Function fib. Accepts an int argument         *
// in n. This function returns the nth           *
// Fibonacci number.                             *
//************************************************

int fib(int n)
{
   if (n <= 0)        //base case
      return 0;
   else if (n == 1)   //base case
      return 1;
   else
      return fib(n - 1) + fib(n - 2);
}
```

### 程序输出

前 10 个斐波那契数是：
0 1 1 2 3 5 8 13 21 34

另一个这样的示例是阿克曼函数。本章末尾的编程挑战要求你编写一个计算阿克曼函数的递归函数。

