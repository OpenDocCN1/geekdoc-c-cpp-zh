

## 14.4 编译器控制指令

在开发大型程序时，您可能会遇到以下一种或多种情况：

- 1. 您已包含一个含有某些宏定义的文件。不知道某个特定宏（例如 TEST）是否已在该头文件中定义。不过，您希望确定 TEST 已定义（或未定义）。
- 2. 假设客户有两种不同类型的计算机，您需要编写一个可在两种系统上运行的程序。您希望使用同一个程序，但希望为每种系统分别编译。
- 3. 您正在开发一个程序（例如，针对不同基础）用于在公开市场销售。有些客户可能坚持要求某些附加功能。不过，您希望有一个能同时满足两类客户的单一程序。
- 4. 假设您正在测试一个相当大的程序。您希望在某些位置插入打印调用，以显示中间结果和消息，从而跟踪执行流程和错误（如有）。此类语句称为调试语句。您希望这些语句成为程序的一部分，并且仅在您决定时才“激活”。

解决这些问题的一个方法是针对不同情况开发不同的程序。另一种方法是开发一个单一的综合程序，包含所有可选代码，然后指示编译器在不需要时跳过源代码的某些部分。幸运的是，C 预处理器提供了一种称为条件编译的功能，可用于打开或关闭程序中的特定行或一组行。

### 情况 1

此情况涉及宏的条件定义。我们希望确保宏 TEST 始终已定义，无论它是否已在头文件中定义。可以按以下方式实现：

```
#include "DEFINE.H"
#ifndef TEST
#define TEST 1
#endif
```

DEFINE.H 是应包含 TEST 宏定义的头文件。该指令。

```
#ifndef TEST
```

搜索头文件中 TEST 的定义，如果未定义，则 #ifndef 和相应的 #endif 指令之间的所有行在程序中保持“活动”状态。也就是说，预处理器指令

```
# define TEST
```

将被处理。
如果 TEST 已在头文件中定义，则 #ifndef 条件为假，因此指令 #define TEST 将被忽略。请记住，您不能简单地写

```
# define TEST 1
```

因为如果 TEST 已定义，将发生错误。

当我们希望宏 TEST 永远不被定义时，情况类似。查看以下代码：

```
#ifdef TEST
#undef TEST
#endif
.....
```

这确保了即使 TEST 在头文件中已定义，其定义也会被删除。同样，我们不能简单地说

```
#undef TEST
```

因为，如果 TEST 未定义，该指令是错误的。

### 情况 2

这里的主要关注点是使程序可移植。可以按以下方式实现：

```
.....
main()
{
.....
#ifdef IBM_PC
{
..... code for IBM_PC
.....
}
#else
{
..... code for HP machine
.....
}
#endif
.....
```

如果我们希望程序在 IBM PC 上运行，我们在程序中包含指令

```
#define IBM_PC
```

在程序中；否则不包含。请注意，编译器控制指令位于函数内部。必须小心将 # 字符放在第 1 列。
如果定义了 IBM-PC，编译器将编译 IBM PC 的代码；如果未定义，则编译 HP 机器的代码。

### 情况 3

这与上述情况类似，因此控制指令采用以下形式：

```
#ifdef   ABC
        group-A lines
#else
        group-B lines
#endif
```

如果定义了客户 ABC，则包含 A 组行。否则，包含 B 组行。

### 情况 4

调试和测试用于检测程序中的错误。虽然编译器可以检测语法和语义错误，但它无法检测有故障的算法，即程序执行但产生错误结果的情况。

错误检测和隔离过程始于使用已知测试数据对程序进行测试。程序被分解，并在不同部分放置打印语句以查看中间结果。此类语句称为调试语句，一旦错误被隔离和纠正，就不再需要它们。我们可以删除所有这些语句，或者，使用控制指令使它们失效，如下所示：

```
--
--
#ifdef   TEST
{
        printf("Array elements\n");
        for (i = 0; i < n; i++)
                printf("%d = %d\n", i, x[i]);
}
#endif
--
--
#ifdef   TEST
        printf(...);
#endif
--
```

指令 #ifdef 和 #endif 之间的语句仅在宏 TEST 已定义时才包含。一切正常后，删除或取消定义 TEST。这会使 #ifdef TEST 条件为假，因此所有调试语句都被排除。

C 预处理器还支持一种更通用的测试条件形式 - #if 指令。其形式如下：

```
#if   constant expression
{
        statement-1;
        statement-2;
        --
        --
}
#endif
```

常量表达式可以是任何逻辑表达式，例如：

- TEST <= 3
- (LEVEL == 1) | LEVEL == 2)
- MACHINE == 'A'

如果常量表达式的结果非零（真），则 #if 和 #endif 之间的所有语句都包含进行处理；否则将被跳过。TEST、LEVEL 等名称可以定义为宏。

## 14.5 ANSI 扩展

ANSI 委员会已将一些更多预处理器指令添加到表 14.1 给出的现有列表中。它们是：

| 指令 | 说明 |
|---|---|
| #elif | 提供替代测试功能 |
| #pragma | 指定某些指令 |
| #error | 发生错误时停止编译 |

ANSI 标准还包括两个新的预处理器运算符：

- # 字符串化运算符
- ## 标记粘贴运算符

### #elif 指令

#elif 使我们能够建立一个“if..else..if.”序列来测试多个条件。#elif 的一般用法形式为：

```
#if   expression 1
        statement sequence 1
#elif expression 2
        statement sequence 2
......
......
#elif expression N
        statement sequence N
#endif
```

例如：

```
#if   MACHINE == HCL
#define FILE "hdc.h"
#elif MACHINE == WIPRO
#define FILE "wipro.h"
#elif MACHINE == DCM
#define FILE "dcm.h"
#endif
#include FILE
```

### #pragma 指令

#pragma 是面向实现的指令，允许我们向编译器指定各种指令。其形式如下：

```
#pragma name
```

其中，name 是我们想要的 pragma 的名称。例如，在 Microsoft C 下，

```
#pragma loop_opt(on)
```

会执行循环优化。如果编译器不认识它，则将被忽略。

### #error 指令

#error 指令用于在调试期间生成诊断消息。其一般形式为

```
#error error message
```

当遇到 #error 指令时，它会显示错误消息并终止处理。示例，

```
#if !defined(FILE_G)
#error NO GRAPHICS FACILITY
#endif
```

请注意，我们使用了与 #if 一起定义的特殊处理器运算符。defined 是一个新增内容，并带有括号括起来的名称。如果编译器不支持此功能，我们可以按以下方式替换它：

```
#if defined by #ifndef
#if defined by #ifdef
```

### 字符串化运算符 #

ANSI C 提供了一种称为字符串化运算符的运算符，用于宏函数的定义。此运算符允许将宏定义中的形式参数转换为字符串。请参阅以下示例：

```
#define sum(xy) printf(#xy " = %f\n", xy)
main()
```

```
{
- -
- -
sum(a+b);
- -
}
```

预处理器将把行

```
sum(a+b);
```

转换为

```
printf("%a*b", "%f\n", a+b);
```

这等同于

```
printf("%a*b +%f\n", a+b);
```

请注意，ANSI 标准还规定相邻字符串将被连接。

### 标记粘贴运算符 ##

ANSI 标准定义的标记粘贴运算符 ## 使我们能够在宏定义中组合两个标记以形成一个单一标记。例如：

```
#define combine(s1,s2) s1 ## s2
```

```
main()
{
... ...
... ...
printf("%s", combine(total, sales));
... ...
}
```

预处理器将语句 printf("%s", combine(total, sales)); 转换为语句 printf("%s", totalsales);

考虑另一个宏定义：#define print(i) printf("a# i = %d", a##i)

此宏将把语句 print(5); 转换为语句

```
printf("a5 = %f", a5)
```

