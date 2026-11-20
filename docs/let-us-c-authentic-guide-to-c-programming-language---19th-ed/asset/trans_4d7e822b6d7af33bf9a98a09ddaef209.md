

## Program

```
 /* Generate first 25 terms of a Fibonacci sequence using recursion */
 #include<stdio.h>
 int fibo ( int ) ;
 int main()
 {
     int terms = 25, i, n = 0 ;
     for ( i = 1 ; i <= terms ; i++ )
     {
         printf ( "%d\t", fibo ( n ) ) ;
         n++ ;
     }
     return 0 ;
 }
 int fibo ( int n )
 {
     if ( n == 0 || n == 1 )
         return n ;
     else
         return ( fibo ( n - 1 ) + fibo ( n - 2 ) ) ;
 }
```

## Output

```
 0 1 1 2 3 5 8 13 21 34 55
 89 144 233 377 610 987 1597 2584 4181 6765
 10946 17711 28657 46368
```

## Exercises

### [A] 以下程序的输出将是什么？

```
 (a) # include <stdio.h>
 int main()
 {
     printf ( "I C, you C, we all C\n" );
     main() ;
 }
 return 0 ;
 }
```

```
 (b) # include <stdio.h>
 # include <stdlib.h>
 int main( )
 {
 int i = 0 ;
 i++ ;
 if ( i <= 5 )
 {
 printf ( "C adds wings to your thoughts\\n" ) ;
 exit ( 0 ) ;
 main( ) ;
 }
 return 0 ;
 }
```

### [B] 尝试回答以下问题：

(a) 通过键盘输入一个正整数，编写一个函数来求该数的二进制等效值：

- (1) 不使用递归
- (2) 使用递归

(b) 编写一个递归函数来求前 25 个自然数的和。

(c) 有三个标记为 A、B 和 C 的柱子。四个盘子放在柱子 A 上。最底部的盘子最大，盘子大小依次递减，最顶部的盘子最小。游戏的目标是将盘子从柱子 A 移动到柱子 C，使用柱子 B 作为辅助柱。游戏规则如下：

- (1) 每次只能移动一个盘子，且必须是某个柱子上的顶部盘子。
- (2) 不得将较大的盘子放在较小的盘子之上。

编写一个程序，打印出盘子应移动的顺序，使得柱子 A 上的所有盘子最终都转移到柱子 C。

## knp KanNotes

- 调用自身的函数称为递归函数
- 任何函数，包括 main() 都可以成为递归函数
- 递归调用总会导致无限循环。因此，必须设法跳出这个无限循环
- 实现方法是将递归调用放在 if 块或 else 块中
- 如果在 if 块中进行递归调用，则 else 块应包含结束条件逻辑
- 如果在 else 块中进行递归调用，则 if 块应包含结束条件逻辑
- 每次函数调用（普通调用或递归调用）时都会产生一组新的变量
- 当控制权从函数返回时，变量会消失
- 递归函数可以有 return 语句，也可以没有
- 递归是循环的一种替代方案，适用于可以用自身形式表达的逻辑
- 递归调用比等效的 while / for / do-while 循环慢
- 如果在纸上制作同一函数的几个副本，然后对程序进行干运行，就很容易理解递归函数的工作原理

## 11 再论数据类型

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_190_0.png)

> > 深入探讨...

能在程序中使用数据类型是一回事，而能理解它们的行为及其行为原因则是完全不同的事情。本章讲述的是后者...

## 内容

- 整数——short、long、long long、signed、unsigned
- 字符——signed、unsigned
- 实数——float、double、long double
- 其他一些问题...
- C 中的存储类
  - 自动存储类
  - 寄存器存储类
  - 静态存储类
  - 外部存储类
  - 何时使用哪种
  - 一些微妙的问题
- 练习
- KanNotes

如第 1 章所示，基本数据类型可分为三种——char、int 和 float。每种都有多种变体。例如，char 可以是 unsigned char 或 signed char。本章将更深入地探讨这些基本数据类型的变体。

要完全定义一个变量，不仅需要提及其类型，还需要提及其存储类。本章还将探讨不同的存储类及其在 C 编程中的重要性。

## 整数——short、long、long long、signed、unsigned

C 为整数数据类型提供了三种变体——short、long 和 long long。尽管它们的大小因编译器而异，但适用以下规则：

- (a) short 至少占 2 字节
- (b) long 至少占 4 字节
- (c) long long 至少占 8 字节
- (d) short 永远不会比 int 大
- (e) int 永远不会比 long 大
- (f) long 永远不会比 long long 大

基于大小，每种整数类型的范围各不相同。2 字节整数的取值范围是 -32768 到 +32767，4 字节整数的取值范围是 -2147483648 到 +2147483647，而 8 字节整数的取值范围是 -9223372036854775808 到 9223372036854775807。特定编译器的范围在随编译器提供的文件 "limits.h" 中定义。

这些整数各有两种进一步的变体——signed 和 unsigned。在 signed 类型中，最高位（最左侧位）存储数字的符号——如果数字为正则为 0，如果为负则为 1。另一方面，在 unsigned 类型中，所有位都用于存储数字的值。这些变量可以如下声明。

```
 short signed int a;
 short unsigned int b;
 signed int i;
 unsigned int j;
 signed long int x;
 unsigned long int y ;
 signed long long int m ;
 unsigned long long int n ;
```

在这些声明中，**signed** 和 **int** 可以省略。因此，以下声明可以起到与上述相同的作用：

```
 short a ;
 short unsigned b ;
 int i ;
 unsigned j ;
 long x ;
 unsigned long y ;
 long long m ;
 unsigned long long n ;
```

根据编程情况，我们应使用适当的整数类型。例如，如果一个变量仅用于计数，则可以将其声明为，

```
 unsigned int num_students ;
```

这样一来，可取整数值的范围（针对 32 位编译器）将从 –2147483648 到 +2147483647 变为 0 到 4294967295。这使其可取的最大值翻了一番，因为在 **unsigned int** 中，最左侧位不用于存储数字的符号，而是可用于存储数字的值。

## 字符——signed、unsigned

与整数类似，**字符**也可以是 **signed** 或 **unsigned**。两者各占 1 字节，但范围不同。起初，一个 **char** 如何能有符号可能看起来很奇怪。请考虑以下语句

```
 signed char ch = 'A' ;
```

这里，'A' 的 ASCII/Unicode 值（即 65 的二进制）的二进制等效值存储在 **ch** 中。如果可以存储 65 的二进制，那么 -54 的二进制也可以存储。

与整数一样，signed 是默认值。因此 signed char 与 char 相同，范围是 -128 到 +127。同样，unsigned char 的范围是 0 到 255。

注意，在为整数或字符赋值时，如果超过上限，则会分配范围负侧的相应值。同样，如果超过下限，则会分配范围正侧的值。以下程序说明了这一点：

```
 # include <stdio.h>
 int main( )
 {
     char ch = 128 ;
     char dh = -132 ;
     printf( "%hd %hd\n", ch, ch ) ;
     return 0 ;
 }
```

执行时，程序输出 -128 124。由于 ch 被定义为 char，它不能取大于 +127 的值。当我们尝试为其赋值 128 时，它超过了 +127 1。因此，负侧的第一个值，即 -128，被赋给 ch。同样，-132 超过了 -128 4，因此正侧的第 4 个数，即 124，被赋给 dh。请注意，要打印 signed char 中存储的数字，应使用格式说明符 %hd。同样，要获取 unsigned char 的数值输出，应使用 %hhu。

## 实数——float、double、long double

float 在内存中占 4 字节，范围可达 -3.4e38 到 +3.4e38。如果这不够，C 提供了 double 数据类型，占 8 字节内存，范围为 -1.7e308 到 +1.7e308。double 类型的变量可以声明为，

```
 double population ;
```

如果情况要求使用超出 double 数据类型范围的实数，则存在 long double，其范围可达 -1.7e4932 到 +1.7e4932。long double 在内存中占 10 字节。

