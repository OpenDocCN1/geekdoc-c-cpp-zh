

| Function(s) | Can Access Variables of Class Extern | Reason |
| :--- | :--- | :--- |
| f1_fun1 and f1_fun2 | complex_zero and months | 它们的定义在同一源文件中紧跟在 complex_zero 和 months 的顶层定义性声明之后。这些函数没有这些名称的参数或局部变量。 |
| f1_fun3 | complex_zero only | 它的定义在同一源文件中紧跟在 complex_zero 的顶层定义性声明之后，并且它没有这个名称的参数或局部变量。 |
| f2_fun1 | none | 它的定义在通知编译器 complex_zero 和 months 存在的声明之前。 |
| f2_fun2 and f2_fun3 | complex_zero and months | 它们的定义在同一源文件中紧跟在包含关键字 extern 的声明之后，这些声明通知编译器全局名称 complex_zero 和 months 的存在。这些函数没有这些名称的参数或局部变量。 |

表 12.1 显示哪些函数被允许访问全局变量 complex_zero 和 months 以及原因。我们假设任何影响对全局变量访问的局部变量声明均已显示。

## 存储类 static 和 register

static 存储类的变量仅分配一次，在程序执行之前

C 语言剩余的存储类是 static 和 register。在局部变量声明开头放置 static 关键字会改变变量的分配方式。让我们在以下函数片段中比较变量 once 和 many：

```
int
fun_frag(int n)
{
    static int once = 0;
    int       many = 0;
    ...
}
```

作为存储类 auto 的变量，many 每次调用 fun_frag 时都会在栈上分配空间；每次调用 many 都初始化为零。每次 fun_frag 返回时，many 都会被释放。相比之下，静态变量 once 在程序执行前仅分配和初始化一次。它保持分配状态直到整个程序终止。如果 fun_frag 改变了 once 的值，该值在 fun_frag 的调用之间会被保留。

使用静态局部变量来保留一个函数调用到下一个调用的数据通常是一种不良的编程实践。如果函数的行为依赖于这些数据，那么该函数就不再仅基于其输入参数执行转换，从程序读者的角度来看，其目的的复杂性会大大增加。

使用静态局部变量不会降低可读性的一种情况是在函数 `main` 中，因为从此函数返回会终止程序。在分配相对较小运行时栈的系统上，人们可能希望在函数 `main` 中将大型数组声明为 `static` 变量。这样这些数组就不会占用栈空间。

register 存储类是程序员希望存储在寄存器中的自动变量的存储类

最后一种存储类 `register` 与存储类 `auto` 密切相关，并且只能应用于局部变量和参数。事实上，C 实现不需要将 `register` 变量与 `auto` 变量区别对待。指定变量的存储类为 `register` 只是提醒编译器，这个内存单元将比大多数单元被引用更频繁。通过选择存储类 `register`，程序员表明期望如果能为变量使用 `register`（即中央处理器内部的一种特殊高速内存位置），程序运行会更快。用作大型数组下标的变量是这种存储类的良好候选者。以下是存储类 `static` 和 `register` 的变量声明：

```
static double matrix[50][40];
register int row, col;
```

## 第 12.4 节练习

### 自我检查

- 1. 识别程序中使用的以下名称的存储类：

  unit_max (`load_units` 的第一个参数)
  found（在函数 `search` 中）
  convert
  quantity（在函数 `main` 中）

- 2. 对于函数 `search` 中的哪个变量，请求存储类 `register` 是个好主意？

在基于最初为特定上下文开发的函数构建个人库时，通常建议进行一些修改。库函数应尽可能通用，因此应检查所有使用的常量，看它们是否可以替换为输入参数。对库函数参数的任何限制都应仔细定义。

在之前的工作中，我们的函数要么通过返回错误代码来处理错误，要么通过显示错误消息并返回一个应允许继续执行的值来处理错误。然而，在某些情况下，最好不允许继续处理。例如，操作大型二维数组可能非常耗时，在包含错误数据的矩阵上花费这段时间可能是徒劳的。同样，如果我们的阶乘函数被传入负数，它无法返回有效答案。因此，我们可能希望打印一条消息，然后终止发生此错误的程序的执行。

标准库 stdlib 中的 C 的 exit 函数可用于这些类型的情况以提前终止执行。以参数 1 调用 exit 表示某些失败导致了退出。在 exit 调用中使用值 0 意味着没有此类失败，就像从函数 main 返回 0 表示函数成功完成一样。exit 函数还可以使用预定义常量 EXIT_SUCCESS 或 EXIT_FAILURE 作为其返回值。这些常量也是 return 语句中可选的用法，前提是包含了标准库 stdlib。图 12.8 显示了函数 factorial 的库形式，该函数在负数输入时提前终止程序执行。以下语法显示描述了 exit 函数。

## 图 12.8 对负数数据提前退出的函数 factorial

```
/*
 * Computes n!
 * n is greater than or equal to zero -- premature exit on negative data
 */
int
factorial(int n)
{
    int i,
        product;    /* local variables */

    if (n < 0) {
        printf("\n***Function factorial reports ");
        printf("ERROR: %d! is undefined***\n", n);
        exit(1);
    } else {    /* Compute the product n x (n-1) x (n-2) x . . . x 2 x 1 */
        product = 1;
        for (i = n; i > 1; --i) {
            product = product * i;
        }
    }
    /* Return function result */
    return (product);
}
```

## exit 函数

语法：exit(return_value);

示例：/*
 * Gets next positive number from input
 * stream. Returns EOF if end of file
 * is encountered. Exits program with error
 * message if erroneous input is encountered.
 */

```
int get_positive(void)
{
    int n, status;
    char ch;

    for (status = scanf("%d", &n);
         status == 1 && n <= 0;
         status = scanf("%d", &n)) {
    if (status == 0) {
        scanf("%c", &ch);
        printf("\n***function get_positive ");
        printf("reports ERROR in data at ");
        printf(">%c<***\n", ch);
        exit(1);
    } else if (status == EOF) {
        return (status);
    } else {
        return (n);
    }
}
```

> 解释：调用 exit 的执行会导致程序从任何点终止。return_value 用于指示终止是否由某种类型的失败引起。return_value 为 0 表示正常退出。通常，应避免在 main 以外的函数中使用 exit(0)，因为在函数子程序中放置程序的“正常”终止往往会降低函数 main 的可读性。exit(1) 的使用应保留用于在无法或无用进行错误恢复的情况下终止执行。

## 第 12.5 节练习

### 自我检查

- 1. 为什么应该在库的自身实现文件中 #include 库的头文件？

## 12.6 条件编译

C 的预处理器识别允许用户选择程序哪些部分被编译、哪些部分被省略的命令。这种能力在各种情况下都很有帮助。例如，在编写函数时可以构建调试打印调用，然后仅在需要时才将这些语句包含在编译后的程序中。头文件的包含是另一项可能需要条件执行的活动。例如，我们可能有两个库 sp_one 和 sp_two，它们都使用第三个库 sp 的数据类型和运算符。头文件 sp_one.h 和 sp_two.h 都会包含指令 #include "sp.h"。但是，如果我们希望程序同时使用 sp_one 和 sp_two 的功能，包含它们的两个头文件会导致 sp.h 被包含两次，从而导致 sp.h 中定义的数据类型出现重复声明。因为 C 禁止这种重复声明，我们必须能够防止这种情况。条件编译非常有帮助的第三种情况是为各种计算机设计系统。条件编译允许仅编译适合当前计算机的代码。

图 12.9 显示了一个包含打印调用的递归函数，用于创建其执行跟踪。这些语句的编译取决于条件的值

```
defined(TRACE)
```

