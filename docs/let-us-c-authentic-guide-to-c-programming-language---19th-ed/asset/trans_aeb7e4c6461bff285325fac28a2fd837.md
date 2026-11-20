

可能会选择不同的位置来存储值 3。重要的是，i 在内存中的地址是一个数字。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_165_0.png)

图 9.1 变量的内存映射。

可以通过以下程序打印这个地址数字：

```c
#include <stdio.h>
int main()
{
    int i = 3;
    printf("Address of i = %u\n", &i);
    printf("Value of i = %d\n", i);
    printf("Value of i = %d\n", *(&i));
    return 0;
}
```

上述程序的输出如下：

```
Address of i = 65524
Value of i = 3
Value of i = 3
```

第一个 printf() 中使用的 '&' 是“地址”运算符。表达式 &i 返回变量 i 的地址，在此例中恰好是 65524。由于 65524 表示一个地址，因此与其关联符号一说不成立。因此使用 %u 打印它，%u 是用于打印无符号整数的格式说明符。

65524 是一个 16 位地址。如果在 32 位机器或 64 位机器上执行此程序，我们将分别得到 32 位地址或 64 位地址。32 位地址可以使用 %lu 打印，64 位地址可以使用 %llu 打印。如果使用 %u、%lu 或 %llu 打印地址，某些编译器会发出警告/错误，称我们试图将地址视为无符号整数。为避免此类情况，我们可以使用说明符 %p，它以十六进制格式打印地址。

我们一直在 **scanf()** 函数中使用 '&' 运算符。C 中可用的另一个指针运算符是 '*'，称为“取地址处的值”运算符。它在第三个 **printf()** 中被使用。它给出存储在地址 65524 处的值，即 3。“取地址处的值”运算符也称为“间接”运算符。

请注意，打印 * (&i) 的值与打印 i 的值相同。

表达式 &i 给出变量 i 的地址。这个地址可以通过以下语句收集到一个变量中：

```c
j = &i;
```

图 9.2 显示了 i 和 j 的内存映射。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_166_0.png)

图 9.2 变量和指针变量的内存映射。

如您所见，i 的值是 3，j 的值是 i 的地址。由于 j 是包含 i 地址的变量，它声明为：

```c
int * j;
```

此声明告诉编译器，j 将用于存储整数值的地址。换句话说，j 指向一个整数。我们如何证明在此声明中使用 *？为此，让我们根据 * 的含义来理解。它代表“取地址处的值”。因此，int * j 意味着，j 中存储的地址处的值是一个 int。以下是一个演示这些关系的程序。

```c
#include <stdio.h>
int main()
{
 int i = 3 ;
 int *j;
 j = &i;
 printf ( "Address of i = %u\n", &i ) ;
 printf ( "Address of i = %u\n", j ) ;
 printf ( "Address of i = %u\n",&j ) ;
 printf ( "Value of j = %u\n", j ) ;
 printf ( "Value of i = %d\n", i ) ;
 printf ( "Value of i = %d\n", *( &i ) ) ;
 printf ( "Value of i = %d\n", *j ) ;
 return 0 ;
}
```

上述程序的输出如下：

```
Address of i = 65524
Address of i = 65524
Address of i = 65524
Address of j = 65522
Value of j = 65524
Value of i = 3
Value of i = 3
Value of i = 3
```

请注意，以下三个声明是相同的。每个都将 j 声明为整数指针。

```
int* j;      int * j;      int *j;
```

请仔细分析上述程序，借助图 9.2 中显示的 i 和 j 的内存位置。此程序总结了我们迄今讨论的所有内容。如果您不理解程序的输出，或 &i、&j、*j 和 * (&i) 的含义，请重读最后几页。从现在开始，我们关于指针的所有论述都将取决于您对这些表达式的彻底理解。

指针概念在以下程序中得到了进一步扩展。

```c
#include <stdio.h>
int main()
{
    int i = 3, *j, **k ;
    j = &i ;
    k = &j ;
    printf ( "\nAddress of i = %u\n", &i ) ;
    printf ( "\nAddress of i = %u\n", j ) ;
    printf ( "\nAddress of i = %u\n", *k ) ;
    printf ( "Address of j = %u\n", &j ) ;
    printf ( "Address of j = %u\n", k ) ;
    printf ( "Address of k = %u\n", &k ) ;
    printf ( "Value of j = %d\n", j ) ;
    printf ( "Value of k = %d\n", k ) ;
    printf ( "Value of i = %d\n", i ) ;
    printf ( "Value of i = %d\n", * ( &i ) ) ;
    printf ( "Value of i = %d\n", *j ) ;
    printf ( "Value of i = %d\n", **k ) ;
    return 0 ;
}
```

上述程序的输出如下：

```
Address of i = 65524
Address of i = 65524
Address of i = 65524
Address of j = 65522
Address of j = 65522
Address of k = 65520
Value of j = 65524
Value of k = 65522
Value of i = 3
Value of i = 3
Value of i = 3
Value of i = 3
```

图 9.3 将帮助您追踪程序如何打印上述输出。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_168_0.png)

图 9.3 变量和指针变量的内存映射。

请记住，运行此程序时，打印出的地址可能与图 9.3 中显示的不同。但是，对于任何地址，i、j 和 k 之间的关系都将保持不变。

观察变量 j 和 k 是如何声明的，

```c
int i, *j, **k;
```

在这里，i 是一个普通的 int，j 是指向 int 的指针（通常称为整数指针），而 k 是指向整数指针的指针。

我们可以通过创建指向整数指针的指针的指针来进一步扩展上述程序。同样，可以有指向指向指向整数指针的指针的指针。扩展此定义没有限制。可能，直到我们能理解它的那一点。而那个理解的点通常是指向指针的指针。超过这一点，很少需要扩展指针的定义。但以防万一...

## 指针类型及其大小

查看以下声明：

```c
int *alpha ;
char *ch ;
float *s ;
```

在这里，alpha、ch 和 s 被声明为指针变量，即保存地址的变量。声明 float *s 意味着 s 将包含浮点值的地址。同样，char *ch 意味着 ch 将包含 char 值的地址。

尽管 alpha、ch 和 s 是不同类型的指针，但它们都保存地址。因此，它们的大小相同。这些大小可以使用 sizeof 运算符获取，如下所示。

```c
printf ( "%d %d %d", sizeof ( alpha ), sizeof ( ch ), sizeof ( s ) );
```

此 printf() 将根据在 16 位、32 位或 64 位机器上执行，报告每个指针的大小为 2 字节、4 字节或 8 字节。

尽管 alpha、ch 和 s 是不同类型的指针，但它们都包含地址（位置号）。由于地址始终是整数，因此它们包含整数。

## 回到函数调用

在初步接触指针后，让我们现在回到我们最初要学习的内容——两种函数调用类型：按值调用和按引用调用。

在“按值调用”中，调用中每个实际参数的“值”会被复制到被调用函数的相应形式参数中。使用此方法，对被调用函数中的形式参数所做的更改不会影响调用函数中实际参数的值。以下程序演示了“按值调用”：

```c
#include <stdio.h>
void swapv ( int x, int y ) ;
int main( )
{
    int a = 10, b = 20 ;
    swapv ( a, b ) ;
    printf ( "a = %d b = %d\n", a, b ) ;
    return 0 ;
}
void swapv ( int x, int y )
{
    int t ;
    t = x ;
    x = y ;
    y = t ;
    printf ( "x = %d y = %d\n", x, y ) ;
}
```

上述程序的输出如下：

```
x = 20 y = 10
a = 10 b = 20
```

请注意，即使交换了 x 和 y 的值，a 和 b 的值也保持不变。

在“按引用调用”中，调用中实际参数的地址被复制到被调用函数的形式参数中。这意味着，使用这些地址，我们可以访问实际参数并因此操纵它们。以下程序说明了这一事实：

```c
#include <stdio.h>
```

