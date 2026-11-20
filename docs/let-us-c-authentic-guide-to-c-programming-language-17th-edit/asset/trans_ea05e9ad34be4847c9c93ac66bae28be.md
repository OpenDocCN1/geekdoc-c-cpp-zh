

int main()
{
    int i = 1 ;
    while ( i <= 10 )
    {
        printf ( "%d\n", i ) ;
        i += 1 ;
    }
    return 0 ;
}

注意，+= 是复合赋值运算符。它将 i 的值递增 1。同样，j = j + 10 也可以写成 j += 10。其他复合赋值运算符有 -=、*=、/= 和 %=。

```
#include <stdio.h>
int main()
{
    int i = 0 ;
    while ( i++ < 10 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在语句 while ( i++ < 10 ) 中，首先执行 i 与 10 的比较，然后进行 i 的递增。由于 i 的递增发生在比较之后，这里的 ++ 运算符称为后递增运算符。当控制到达 printf( ) 时，i 已经被递增，因此 i 必须初始化为 0，而不是 1。

```
#include <stdio.h>
int main()
{
    int i = 0 ;
    while ( ++i <= 10 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在语句 while ( ++i <= 10 ) 中，首先进行 i 的递增，然后执行 i 与 10 的比较。由于 i 的递增发生在比较之前，这里的 ++ 运算符称为前递增运算符。

## 问题 5.1

编写一个程序，计算 10 名员工的加班费。加班费按每小时 12.00 卢比的费率支付，适用于超过 40 小时的每一小时工作时间。假设员工不会工作不足一小时的部分。

### 程序

```
/* Determine overtime pay of 10 employees. */
#include <stdio.h>
int main()
{
    float otpay ;
    int hour, i = 1 ;
    while ( i <= 10 ) /* Loop for 10 employees */
    {
        printf ( "\nEnter no. of hours worked: " ) ;
        scanf ( "%d", &hour ) ;
        if ( hour > 40 )
            otpay = ( hour - 40 ) * 12 ;
        else
            otpay = 0 ;
        printf ( "Hours = %d Overtime pay = Rs.%f\n", hour, otpay ) ;
        i++ ;
    }
    return 0 ;
}
```

### 输出

输入工作小时数：45
小时数 = 45 加班费 = Rs.60.000000

输入工作小时数：50
小时数 = 50 加班费 = Rs.120.000000

输入工作小时数：20
小时数 = 20 加班费 = Rs.0.000000

## 问题 5.2

编写一个程序，求从键盘输入的任意数字的阶乘值。

### 程序

```
/* Calculation of factorial value of a number */
#include <stdio.h>
int main( )
{
   int num, i, fact ;
   printf ( "Enter a number: " ) ;
   scanf ( "%d", &num ) ;
   fact = i = 1 ;
   while ( i <= num )
   {
      fact = fact * i ;
      i++ ;
   }
   printf ( "Factorial value of %d = %d\n", num, fact ) ;
   return 0 ;
}
```

### 输出

输入一个数字：14
14 的阶乘值 = 1278945280

## 问题 5.3

通过键盘输入两个数字。编写一个程序，求一个数字的另一个数字次方的值。

### 程序

```
/* Compute value of one number raised to another */
#include <stdio.h>
int main()
{
    float x, power ;
    int i, y ;
    printf( "\nEnter two numbers: " ) ;
    scanf( "%f %d", &x, &y ) ;
    power = i = 1 ;
    while ( i <= y )
    {
        power = power * x ;
        i++ ;
    }
    printf( "%f to the power %d is %f\n", x, y, power ) ;
    return 0 ;
}
```

### 输出

输入两个数字：2.5 3
2.500000 的 3 次方是 15.625000

## [A] 以下程序的输出将是什么：

```
#include <stdio.h>
int main()
{
    int i = 1 ;
    while ( i <= 10 ) ;
    {
        printf( "%d\n", i ) ;
        i++ ;
    }
    return 0 ;
}
```

```
#include <stdio.h>
int main()
{
    int x = 4, y, z ;
    y = -x ;
    z = x-- ;
    printf ( "%d %d %d\n", x, y, z ) ;
    return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
int x = 4, y = 3, z ;
z = x -= - y ;
printf ( "%d %d %d\n", x, y, z ) ;
return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
while ( 'a' < 'b' )
printf ( "malayalam is a palindrome\n" ) ;
return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
int i ;
while ( i = 10 )
{
printf ( "%d\n", i ) ;
i = i + 1 ;
}
return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
float x = 1.1 ;
while ( x == 1.1 )
{
printf ( "%f\n", x ) ;
x = x - 0.1 ;
}
return 0 ;
}
```

## [B] 尝试回答以下问题：

- (a) 编写一个程序，使用 while 循环打印所有 ASCII 值及其对应的字符。ASCII 值范围从 0 到 255。

- (b) 编写一个程序，打印 1 到 500 之间的所有阿姆斯特朗数。如果一个数的各位数字立方和等于该数本身，则该数称为阿姆斯特朗数。例如，153 = ( 1 * 1 * 1 ) + ( 5 * 5 * 5 ) + ( 3 * 3 * 3 )。

- (c) 编写一个计算机与用户之间进行的火柴棋游戏程序。你的程序应确保计算机总是获胜。游戏规则如下：

  - 共有 21 根火柴。

  - 计算机要求玩家拿 1、2、3 或 4 根火柴。

  - 人拿完后，计算机进行拿取。

  - 谁被迫拿走最后一根火柴，谁就输掉游戏。

- (d) 编写一个程序，一直输入数字直到用户不想输入为止。最后应显示输入的正数、负数和零的个数。

- (e) 编写一个程序，接收一个整数并求其八进制等价数。（提示：要获得整数的八进制等价数，不断将其除以 8，直到被除数不再为零，然后将得到的余数按逆序写出。）

- (f) 编写一个程序，求通过键盘输入的一组数字的极差。极差是列表中最小数和最大数之差。

![](img/b89c7894022dcee44acd869c71d258b6_103_0.png)

- 重复控制指令用于在程序中重复执行一组语句。

- 它使用以下方式实现：i) while 循环

- 2) for 循环

- 3) do-while 循环

- while 的一般形式：

```
i = 1; /* initialization of loop counter */
while ( i <= 10 ) /* testing of loop counter */
{
    statement1 ;
    statement2 ;
    i++ ; /* incrementation of loop counter */
}
```

- i++ 使值递增 1

- i-- 使 i 的值递减 1

- 不存在 **、// 和 %% 运算符

- 表达式 i = i + 1、i++ 和 ++i 完全相同

- j = ++i ; 先递增 i，然后将递增后的值赋给 j

- j = i++ ; 先将 i 的当前值赋给 j，然后递增 i

- while ( ++i < 10 ) 先递增 i，然后检查条件

- while ( i++ < 10 ) 先检查条件，然后递增 i

- i = i + 5 与 i += 5 相同

- 复合赋值运算符：+=、-=、*=、/= 和 %=

- 运行和与积使用以下方式实现：

```
s = 0 ;
p = 1 ;
while ( condition )
{
    /* calculate term */
    s = s + term ;
    p = p * term ;
}
```

## 6 更复杂的重复

> "穿过重重障碍..."

x 的取值范围是 1 到 10。对于每个 x，y 以 0.5 为步长从 0.5 取到 2.25，对于每个 y，z 以 0.5 为递减量从 100 取到 55，对于每个 z，m 从 4 开始以 4 的倍数递增。迷失在重重循环中了吗？好吧，本章将向你展示如何在 C 语言中实现这种复杂的重复...

## C 目录

- for 循环
  - 循环嵌套
  - for 循环中的多重初始化
- break 语句
- continue 语句
- do-while 循环
- 奇特循环
- 程序
- 练习
- 要点笔记

上一章的程序展示了如何使用 **while** 循环重复执行程序中的指令。本章探讨另外两种循环——**for** 和 **do-while**。循环不仅仅是重复指令。例如，如果我们希望突然终止循环，或在循环执行时跳过某些指令，或无限次重复某事，或重复未知次数，或仅重复一次，这些情况在本章中都有涉及。

## for 循环

**for** 循环允许我们在一行中指定循环的三个方面：

- (a) 将循环计数器设置为初始值。

- (b) 测试循环计数器，以确定其值是否已达到所需的重复次数。

- (c) 每次执行循环体后增加循环计数器的值。

**for** 循环的一般形式如下：

```
for ( initialise counter ; test counter ; increment counter )
{
    do this ;
    and this ;
}
```

现在让我们使用 **for** 编写单利程序。将此程序与我们使用 **while** 编写的程序进行比较。

```
/* Calculation of simple interest for 3 sets of p, n and r */
#include <stdio.h>
int main( )
{
    int p, n, count ;
    float r, si ;

    for ( count = 1 ; count <= 3 ; count = count + 1 )
    {
        printf ( "Enter values of p, n, and r" ) ;
        scanf ( "%d %d %f", &p, &n, &r ) ;
        si = p * n * r / 100 ;
        printf ( "Simple Interest = Rs.%f", si ) ;
    }
}

