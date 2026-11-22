
fact = factorial(3); 的跟踪如图 9.11 所示。原始调用 factorial(3) 返回的值为 6，该值被赋给 fact。使用 factorial 函数时要小心，因为其值增长非常快，可能导致整数溢出错误（例如，8! 为 40,320）。

虽然函数 factorial 的递归实现自然地源于其定义，但我们在第 5 章中看到，该函数也可以使用迭代轻松实现。我们在该章中开发的迭代版本如图 9.12 所示。

请注意，迭代版本以循环为主要控制结构，而递归版本包含一个 if 语句。在迭代版本中，变量 product 是重复赋值的目标，每次赋值都使其值更接近结果值。将 product 的这种用法与递归版本中局部变量 ans 的用途进行比较。变量 ans 保存当前函数调用所针对的子问题的答案。

图 9.12 迭代函数 Factorial

![](img/944e01ebbdc28f505e9d5f582696b394_557_0.png)

```c
/*
 * Computes n!
 * Pre: n is greater than or equal to zero
 */
int
factorial(int n)
{
    int i,
        product = 1;   /* local variables */

    /* Compute the product n x (n-1) x (n-2) x . . . x 2 x 1 */
    for (i = n; i > 1; --i) {
        product = product * i;
    }

    /* Return function result */
    return (product);
}
```

示例 9.5

斐波那契数是一组具有多种用途的数字序列。它们最初旨在模拟兔子群落的增长。虽然我们不会在此深入探讨该模型的细节，但斐波那契序列 1, 1, 2, 3, 5, 8, 13, 21, 34, ... 确实似乎增长得足够快。序列中的第十五个数字是 610（那可是很多兔子！）。斐波那契序列定义如下

- Fibonacci₁ 为 1
- Fibonacci₂ 为 1
- Fibonacciₙ 为 Fibonacciₙ₋₂ + Fibonacciₙ₋₁，其中 n > 2

请自行验证上面显示的数字序列是否正确。

图 9.13 显示了一个计算第 n 个斐波那契数的递归函数。虽然易于编写，但此版本的 fibonacci 效率不高，因为每个递归步骤都会生成两次对函数 fibonacci 的调用，而这些调用会重复许多计算。本节末尾的编程练习 2 描述了一种用于计算斐波那契数的高效（尽管更复杂）递归算法。

图 9.13 递归函数 fibonacci

```c
/*
 * Computes the nth Fibonacci number
 * Pre: n > 0
 */
int
fibonacci( int n )
{
   int ans;

   if ( n == 1 || n == 2 )
      ans = 1;
   else
      ans = fibonacci( n - 2 ) + fibonacci( n - 1 );

   return ( ans );
}
```

示例 9.6

在第 6.5 节的编程练习中，我们介绍了一种查找两个整数最大公约数的迭代算法。查找 gcd 的欧几里得算法可以如图所示递归定义。你记得，两个整数的*最大公约数*是能同时整除它们的最大整数。

- 如果 n 能整除 m，则 gcd(m,n) 为 n
- 否则，gcd(m,n) 为 gcd(n, m 除以 n 的余数)

该算法指出，如果 n 能整除 m，则 gcd 为 n。如果 n 除以 m 的余数不为零，则答案是通过查找 n 与 m 除以 n 的余数的 gcd 得到的。该定义的一个优雅特点是，无论 m 或 n 哪个是较大的数字都无关紧要。如果 m 大于 n，计算似乎更直接地得出解；如果不是，递归步骤的首次应用会交换 m 和 n。这种交换是因为当 m 小于 n 时，m 除以 n 的余数是 m。递归 gcd 函数的声明和使用如图 9.14 所示。

图 9.14 使用递归函数 gcd 的程序

```c
1. /*
2. * Displays the greatest common divisor of two integers
3. */
4. 
5. #include <stdio.h>
6. 
7. /*
8. * Finds the greatest common divisor of m and n
9. * Pre: m and n are both > 0
10. */
11. int gcd(int m, int n)
12. {
13. int ans;
14. if (m % n == 0)
15. ans = n;
16. else
17. ans = gcd(n, m % n);
18. return (ans);
19. }
20. int main(void)
21. {
22. int n1, n2;
23. printf("Enter two positive integers separated by a space> ");
24. scanf("%d%d", &n1, &n2);
25. printf("Their greatest common divisor is %d\n", gcd(n1, n2));
26. return (0);
27. }
28. Enter two positive integers separated by a space> 24 84
29. Their greatest common divisor is 12
```

## 9.3 节练习

### 自测

- 1. 完成以下计算数值（底数）的幂的递归函数。假设 power 是非负整数。

```cpp
int power_raiser(int base, int power)
{
   int ans;
   if (power == ______)
      ans = ______;
   else
      ans = ______ * ______;
   return (ans);
}
```

- 2. 以下程序的输出是什么？当用正整数调用函数 string 时，它计算什么？

```cpp
#include <stdio.h>
int string(int n);
int main(void)
{
   printf("%d\n", string(7));
}
int string(int n)
{
   int ans;
   if (n == 1)
      ans = 0;
   else
      ans = 1 + string(n / 2);
   return (ans);
}
```

- 3. 解释如果函数 fibonacci 的终止条件仅为 (n == 1) 会发生什么。

### 编程

- 1. 编写一个递归函数 find_sum，计算从 1 开始到 n 结束的连续整数之和（即 find_sum(n) = (1 + 2 + ... + (n - 1) + n）。

- 2. 编写一个递归函数 `fast_fib` 来计算一对斐波那契数 F(n + 1) 和 F(n)。函数 `fast_fib` 应仅进行一次递归调用。

```
Algorithm
if n is 1
    The pair to send back is 1, 1.
else
    Use fast_fib to compute F(n) and F(n - 1).
    The pair to send back is [F(n) + F(n - 1)], F(n).
```

## 9.4 带数组和字符串参数的递归函数

在本节中，我们将探讨两个问题，并实现递归函数来解决它们。这两个问题都涉及某种类型数组的处理。

### 案例研究 在字符串中查找大写字母

### 问题

形成一个包含在另一个字符串中找到的所有大写字母的字符串。

### 分析

与在字符串中计算特定字母出现次数的问题一样，递归将允许我们通过简单地确定如何处理字符串的第一个字母，然后将此处理与处理字符串其余部分的递归调用相结合来解决此问题。例如，如果所讨论的字符串是 "Franklin Delano Roosevelt"，那么在 "ranklin Delano Roosevelt" 中查找大写字母将得到字符串 "DR"。将此字符串与大写 'F' 组合起来形成完整结果是一件简单的事情。当然，查找*任何东西*最简单的字符串是空字符串，因此检查这种简单情况为我们提供了必要的终止条件。

### 数据要求

问题输入
char *str    /* 从中提取大写字母的字符串 */

问题输出
char *caps   /* str 中的大写字母 */

图 9.15 从字符串中提取大写字母的递归函数

```c
/*
 * Forms a string containing all the capital letters found in the input
 * parameter str.
 * Pre: caps has sufficient space to store all caps in str plus the null
 * char
 */
/* find_caps(char *caps,       output - string of all caps found in str     */
/*         const char *str)    input - string from which to extract caps   */
{
   char restcaps[STRSIZE]; /* caps from reststr */

   if (str[0] == '\0')
      caps[0] = '\0'; /* no letters in str => no caps in str         */
   else
      if (isupper(str[0]))
         sprintf(caps, "%c%s", str[0], find_caps(restcaps, &str[1]));
      else
         find_caps(caps, &str[1]);

      return (caps);
}
```

### 设计

### 算法

- 1. 如果 str 是空字符串
  - 2. 将空字符串存储在 caps 中（没有字母的字符串没有大写字母）。
  - 否则
  - 3. 如果 str 的首字母是大写字母
  - 4. 将此字母和 str 其余部分中的大写字母存储在 caps 中。
  - 否则
  - 5. 将 str 其余部分中的大写字母存储在 caps 中。

图 9.15 中的函数 find_caps 实现了递归算法。

### 测试

给定以下 #define 指令和声明，

```c
#define STRSIZ 50
...
char caps[STRSIZ];
```
