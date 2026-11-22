

#define NO_OF_STUDENTS 200

这样一来，修改变得简单。完成此操作后，预处理器负责将宏的所有出现替换为 200。

- 3. 有时，宏可以用来替代函数，从而消除函数执行过程中涉及的 CPU 开销。当宏的调用次数较少时，可以使用宏来替代函数。

### 12.3.4 字符串化运算符

字符串化运算符的作用是将宏中的参数转换为字符串。

### 示例

```cpp
#define macro(a) cout << #a;
```

这里，传递给宏的参数 a 被转换为字符串 "a"。

### 程序 12.6 说明字符串化运算符

```cpp
#include <iostream.h>
#define prod(x) cout << #x "=" << x;
int main(void)
{
    int a = 8, b = 7;
    prod(a * b);
    return 0;
}
```

输入-输出：
a * b = 56

说明
在程序 12.6 中，语句 prod(a * b) 展开为 cout << "a * b" "=" << a * b；
进而转换为 cout << "a * b =" << a * b;。请注意，字符串 "a * b"
和 " =" 被连接以生成 "a * b ="。
结果，a 和 b 的值的乘积被计算并显示。

### 12.3.5 标记粘贴运算符

ANSI 标准支持的标记粘贴运算符使我们能够将两个标记合并为一个标记。

### 示例

假设 t1 和 t2 是两个标记，需要合并为单个标记 t1t2，可以使用以下预处理器指令：

```cpp
#define paste(t1, t2) t1##t2
```

现在，程序中所有 paste(t1, t2) 的出现都将由预处理器替换为 t1t2。

### 程序 12.7 说明标记粘贴运算符

```cpp
#include <iostream.h>
#define DISPLAY(i) cout << "b" #i = " << b##i

int main(void)
{
   int b1 = 10, b2 = 20;

   DISPLAY(1);
   DISPLAY(2);

   return 0;
}
```

输入-输出：
b1 = 10
b2 = 20

说明 在程序 12.7 中，宏 DISPLAY 已定义并带有一个参数。替换字符串包含一个 cout 语句，该语句分别在控制字符串和参数中包含字符串化运算符 # 和标记粘贴运算符 ##。结果，DISPLAY(1) 展开为 cout << "b1 = " << b1；同样，DISPLAY(2) 也展开为 cout << "b2 = " << b2；

### 12.3.6 #undef 指令

#undef 指令用于删除之前使用 #define 定义的宏。其用法语法如下：

```cpp
#undef MACRO_NAME
```

### 示例

```cpp
#undef COUNT
```

由于此指令，宏 COUNT 失去其存在。

## 12.4 条件编译指令

[#ifdef, #ifndef, #endif, #if, #else]

顾名思义，条件编译为我们提供了一种在源程序中仅编译所需代码段的方法。源程序的条件编译出于以下原因：

- 1. 使程序可移植，以便根据所使用的机器进行编译。

- 2. 使程序适应不同情况，而无需从头重写程序。

条件编译借助以下条件编译指令实现：

### 12.4.1 #ifdef-#endif 指令

#ifdef - #endif 指令用于检查宏的定义。其用法语法如下：

```cpp
#ifdef MACRO_NAME
statements
#endif
```

这里，只有在定义了 MACRO_NAME 时，语句才会被考虑编译。否则，编译器将忽略这些语句。

### 12.4.2 #ifdef-#else-#endif 指令

```cpp
syntax:
#ifdef MACRO_NAME
statements-1
#else
statements-2
#endif
```

这里，如果之前已定义 MACRO_NAME，则将编译语句-1。否则，将编译语句-2。

### 程序 12.8 说明条件编译：#ifdef - #else - #endif 的用法

```cpp
#include <iostream.h>
#define SUM
int main(void)
{
int a = 1, b = 5, r;
#ifdef SUM
r = a + b;
cout << " Sum = " << r << "\n";
#else
r = a - b;
cout << "Difference = " << r << "\n";
#endif
return 0;
}
```

输入-输出：

Sum = 6

### 说明

在程序 12.8 中，已使用指令 #define SUM 定义了名为 SUM 的宏。在 main() 中，由于 #ifdef SUM 求值为真，因此选择语句 r = a + b; cout << "sum = " << r; 进行编译。#else 和 #endif 之间的语句将被编译器忽略。结果，运行程序时，程序会查找变量 a 和 b 的和并显示它。

如果删除宏 SUM 的定义并编译运行程序，程序会查找 a 和 b 之间的差并显示它。这是因为，在没有宏 SUM 的情况下，#else 和 #endif 之间的语句会被编译。

### 12.4.3 #ifdef-#elif-#else-#endif 指令

```cpp
Syntax:
#ifdef macro
statements-1
#elif defined (macro2)
statements-2
#elif defined (macro3)
statements-3
#elif defined (macro4)
statements-4
#else
statements-5
#endif
```

这里，根据之前定义了什么宏，许多替代代码块中只有一个会被考虑编译。

### 程序 12.9 说明条件编译：#ifdef-#elif defined() -#else-#endif 的用法

```cpp
#include <iostream.h>
#define MULT
int main(void)
{
int a = 10, b = 5, r;
#ifdef SUM
r = a + b;
cout << " Sum = " << r << "\n";
#elif defined (DIF)
r = a - b;
cout << "Difference = " << r << "\n";
#elif defined (MULT)
r = a * b;
cout << "Product = " << r << "\n";
#elif defined (DIVIDE)
r = a / b;
cout << "Quotient = " << r << "\n";
#else
r = a % b;
cout << "Remainder = " << r << "\n";
#endif
return 0;
}
```

输入-输出：
Product = 50

### 说明

在程序 12.9 中，由于定义的宏是 MULT，语句：

```cpp
r = a % b;
cout << "Product = " << r << "\n";
```

只有这些语句会被编译，其他替代块将被编译器跳过。结果，运行程序时，它将显示变量 a 和 b 值的乘积。

### 12.4.4 #ifndef 指令

#ifndef 指令只是 #ifdef 指令的否定形式。它通常用于在确定宏之前未定义过后定义宏。为此目的，该指令的语法如下：

```cpp
#ifndef macro
#define macro
#endif
```

### 示例

```cpp
#ifndef SUM
#define SUM
#endif
```

**#if 指令**：#if 指令用于在测试表达式（而非宏）求值为真时选择一段代码进行编译。否则，忽略该代码块的编译。

```cpp
#if - #endif
#if - #else - #endif
#if - #elif defined() - #else - #endif
```

它们与各自的 #ifdef 对应项类似，只是这里用测试表达式替换了宏。

这些用于说明条件编译的示例程序，只是为了强调可以针对代码块有选择地进行编译。当我们编译和运行这些程序时，我们明白了这一事实。在实际编程环境中，我们需要以这样的方式准备程序，使程序能在不同类型的机器上运行，或程序能满足不同客户的需求。条件编译功能起着重要作用，因为同一程序通过为特定环境有条件地编译所需代码段，来适应不同的环境。

### 示例

假设正在编写的程序面向两种类型的机器：1. IBMPC 和 2. VAX 8810。

由于字长、内存大小和其他架构细节在两个系统之间有所不同，程序中依赖于这些细节的代码段应有选择地编译。以下代码实现了这一点：

```cpp
#ifdef IBMPC
 statements for IBMPC
#else
 statements for VAX 8810
#endif
```

IBMPC 是一个宏。

### 12.4.5 #error 指令

遇到 #error 指令时，它会显示一些错误消息并终止编译过程。

其用法语法如下：

```cpp
#error message
```

程序 12.10 演示了该指令的用法

```cpp
// Program 12.10 To Illustrate #error Directive

#if !defined(M)
#error M NOT DEFINED
#endif

#include <iostream.h>
int main(void)
{
    cout << "Welcome";
    return 0;
}
```

由于未定义宏 M，!defined(M) 求值为真，控制权到达 #error 指令，该指令执行时显示消息 M NOT DEFINED 并终止编译过程。

## 12.5 其他标准指令

标准 C++ 提供了以下两个指令：

### 12.5.1 #pragma 指令

#pragma 指令是特定于实现的指令，它允许我们向编译器指定各种指令。

