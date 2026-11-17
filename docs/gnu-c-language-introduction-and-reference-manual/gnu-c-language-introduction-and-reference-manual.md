# GNU C 语言入门与参考手册






## 前言

本手册解释了在 GNU/Linux 系统及其他系统上配合 GNU 编译器集合（GCC）使用的 C 语言。我们将这种方言称为 GNU C。如果您已经了解 C，可以将本手册用作参考手册。

如果您了解编程的基本概念但对 C 一无所知，可以从头开始按顺序阅读本手册以学习 C 语言。

如果您是编程初学者，我们建议您先学习一种具有自动垃圾回收且无显式指针的语言，而不是从 C 开始。良好的选择包括 Lisp、Scheme、Python 和 Java。C 的显式指针意味着程序员必须小心避免某些类型的错误。

C 是一门历史悠久的语言，最早使用于 1973 年。随后扩展为 GNU 编译器集合的 GNU C 编译器，最初发布于 1987 年。其他重要语言均基于 C 设计；一旦您了解 C，就为学习 C++、C#、Java、Scala、D、Go 等语言提供了有用的基础。

C 的特殊优势在于它相当简单，同时允许对计算机硬件进行密切访问，而这以前需要使用汇编语言来描述单个机器指令。有人由于其显式指针和缺乏自动存储管理，将 C 称为“高级汇编语言”。如一位幽默家所说，“C 结合了汇编语言的威力与汇编语言的便利性。”然而，C 比汇编语言可移植性强得多，也更易于阅读和编写。

本手册描述了 GNU 编译器集合支持的 GNU C 语言（大约 2017 年的版本）。如需进行任何更改以匹配当前版本的 GNU C，请告知我们。

当某个结构在其他 C 编译器中可能不存在或工作方式不同时，我们会说明。当它不是 ISO 标准 C 的一部分时，我们会称其为“GNU C 扩展”，因为了解这一点很有用。然而，标准和其他方言是本手册的次要主题。为求简单，我们将这些注释保持简短，除非有必要详细说明。

同样，我们几乎不提及 GNU 编译器集合支持的 C++ 或其他语言。我们希望本手册能作为编写那些语言手册的基础，但差异如此之大的语言无法共用一本通用手册。

C 程序含义的某些方面取决于目标平台：编译后的代码将在哪台计算机和哪个操作系统上运行。在这种情况下，我们会说明。

C 语言未提供执行输入/输出、内存管理、字符串操作等常见操作的内置设施。相反，这些设施由标准库中定义的函数提供，标准库在每个 C 程序中自动可用。请参阅《GNU C 库参考手册》。

GNU/Linux 系统使用 GNU C 库来完成这项工作。它本身就是一个 C 程序，因此一旦您了解 C，就可以阅读其源代码并了解其库函数如何工作。部分函数实现为系统调用，这意味着它们包含一条特殊指令，用于请求系统内核（Linux）执行特定任务。要了解这些函数的实现方式，您需要改为阅读 Linux 源代码。

库函数是否为系统调用是内部实现细节，对如何调用该函数没有任何影响。

本手册包含了早先的 GNU C 预处理器手册，该手册是最早的 GNU 手册之一。它还使用了 Trevis Rothwell 和 James Youngman 编写的早期 GNU C 手册中的一些文本。

GNU C 具有许多晦涩的特性，每个特性要么是出于历史兼容性考虑，要么是为非常特殊的情况而设。我们将它们留给配套手册《GNU C 晦涩特性手册》，该手册将稍后以数字形式出版。

请将错误和建议报告至 c-manual@gnu.org。




## 1 第一个示例

本章介绍了一个非常简单的 C 程序的源代码，并用它来说明语言的几个特性。如果你已经了解本章中介绍的 C 的基本知识，可以浏览或跳过本章。

我们使用等宽字体展示 C 源代码示例（注释除外），因为这与你在 GNU Emacs 等编辑器中编辑时的显示方式一致。

### 1.1 示例：递归斐波那契

为了介绍 C 的最基本特性，让我们来看一段针对整数进行计算的简单数学函数代码。该函数计算斐波那契数列中的第 n 个数，该数列中每个数都是前两个数之和：1, 1, 2, 3, 5, 8, 13, 21, 34, 55, ...。

```c
int
fib (int n)
{
  if (n <= 2) /* This avoids infinite recursion. */
    return 1;
  else
    return fib (n - 1) + fib (n - 2);
}
```

这个非常简单的程序说明了 C 的几个特性：

- 函数定义，其前两行构成函数头。参见第 22.1 节 [函数定义]，第 131 页。
- 函数参数 n，在函数体内称为变量 n。参见第 22.1.1 节 [函数参数变量]，第 131 页。函数定义使用参数来引用调用该函数时提供的参数值。
- 算术。C 程序使用 '+' 进行加法，使用 '-' 进行减法。参见第 6 章 [算术]，第 22 页。
- 数值比较。运算符 '<=' 用于测试“小于或等于”。参见第 6.6 节 [数值比较]，第 26 页。
- 以十进制编写的整数常量。参见第 12.1 节 [整数常量]，第 52 页。
- 函数调用。函数调用 fib (n - 1) 调用函数 fib，并将 n - 1 的值作为参数传递。参见第 22.3 节 [函数调用]，第 138 页。
- 注释，以 '/*' 开头，以 '*/' 结尾。注释对程序的执行没有影响。其目的是为阅读源代码的人提供解释。在代码中包含注释非常重要——它们提供背景信息，以便他人能更快地理解代码。参见第 5.4 节 [注释]，第 18 页。

在本手册中，我们使用章节正文所用的比例字体来呈现注释文本，而非代码其余部分所用的等宽字体。这样做是为了让注释更易于阅读。这种字体区分在实际的 C 源代码文件中并不存在。

- 两种语句，`return` 语句和 `if...else` 语句。参见第 19 章 [语句]，第 102 页。
- 递归。函数 `fib` 调用自身；这称为*递归调用*。在 C 中这是有效的，而且非常常见。
- 如果 `fib` 函数不返回，则无用。因此，递归定义要有任何用处，必须避免*无限递归*。
- 此函数定义通过特别处理 n 小于或等于 2 的情况来防止无限递归。因此，递归调用的最大深度小于 n。

#### 1.1.1 函数头

在我们的示例中，函数定义的前两行是*头部*。其目的是说明函数的名称以及如何调用它：

```c
int
fib (int n)
```

这表示该函数返回一个整数（类型 `int`），其名称为 `fib`，并且接受一个名为 `n` 的参数，该参数也是整数。（数据类型将在后面解释，在第 11 章 [原始类型]，第 46 页。）

#### 1.1.2 函数体

函数定义的其余部分称为*函数体*。与每个函数体一样，这个函数体以 '{' 开头，以 '}' 结尾，并包含零个或多个*语句*和*声明*。语句指定要执行的操作，而声明定义变量、函数等的名称。每个语句和声明都以分号 (';') 结尾。

语句和声明通常包含*表达式*；表达式是一种结构，其执行会产生某种数据类型的*值*，但也可能通过“副作用”采取改变后续执行的操作。相比之下，语句没有值；它仅通过其采取的操作影响程序的后续执行。

此函数体不包含声明，只包含一个语句，但该语句是复杂语句，因为它包含嵌套语句。此函数使用两种语句：

- `return` `return` 语句使函数立即返回。它如下所示：
  `return value;`

  其含义是计算表达式 *value* 并退出函数，使其返回该表达式产生的任何值。例如，
  `return 1;`
  从函数返回整数 1，而
  `return fib (n - 1) + fib (n - 2);`
  返回通过执行指定的两个函数调用并将结果相加而计算出的值。

- `if...else` if...else 语句是一个*条件语句*。每次执行时，它会选择执行其两个子语句中的一个，并忽略另一个。它如下所示：

```
if (condition)
if-true-statement
else
if-false-statement
```

其含义是计算表达式 condition，如果它为“真”，则执行 if-true-statement。否则，执行 if-false-statement。参见第 19.3 节 [if-else 语句]，第 103 页。

在 if...else 语句中，condition 只是一个表达式。如果其值非零，则被视为“真”。（比较操作，例如 n <= 2，如果为“真”则产生值 1，如果为“假”则产生值 0。参见第 6.6 节 [数值比较]，第 26 页。）因此，

```
if (n <= 2)
  return 1;
else
  return fib (n - 1) + fib (n - 2);
```

首先测试 n 的值是否小于或等于 2。如果是，表达式 n <= 2 的值为 1。因此执行继续执行语句

```
return 1;
```

否则，执行继续执行此语句：

```
return fib (n - 1) + fib (n - 2);
```

这些语句中的每一个都结束函数的执行并为其提供返回值。参见第 19.5 节 [return 语句]，第 104 页。

在 C 中使用普通整数计算 fib 仅适用于 n < 47，因为 fib (47) 的值太大，无法容纳在类型 int 中。尝试将 fib (46) 和 fib (45) 相加的加法运算无法提供正确结果。这种情况称为整数溢出。

溢出可能以各种方式表现出来，但不可能发生的一件事是产生正确值，因为该值无法容纳在值的空间中。参见第 6.3 节 [整数溢出]，第 23 页。

有关函数的完整说明，请参见第 22 章 [函数]，第 131 页。

### 1.2 栈与栈溢出

递归有一个缺点：程序可以进行的嵌套函数调用层级是有限的。在 C 中，每个函数调用都会分配一块内存，并在调用返回前使用该内存。C 在称为栈的大块内存区域内连续分配这些块，因此我们将这些块称为栈帧。

栈的大小是有限的；如果程序试图使用过多内存，会导致程序失败，因为栈已满。这称为栈溢出。

在 GNU/Linux 上，栈溢出通常表现为名为 SIGSEGV 的信号，也称为“段错误”。默认情况下，此信号会立即终止程序，而不是让程序尝试恢复或到达预期的结束点。（在这种情况下，我们通常说程序“崩溃”了）。参见附录 E [信号]，第 223 页。

通过向递归斐波那契传递过大的参数来观察崩溃是不方便的，因为程序在崩溃前会运行很长时间。这个算法简单但荒谬地慢：在计算 `fib (n)` 时，它进行的（递归）调用 `fib (1) 或 fib (2)` 的数量等于最终结果。

但是，如果你使用这个函数，可以非常快速地观察到栈溢出：

```c
int
fill_stack (int n)
{
  if (n <= 1) /* This limits the depth of recursion. */
    return 1;
  else
    return fill_stack (n - 1);
}
```

在 Lemote Yeeloong 上的 gNewSense GNU/Linux 下，未启用优化并使用默认配置，一项实验表明有足够的栈空间对该函数进行 261906 次嵌套调用。再多一次，栈就会溢出且程序崩溃。在另一个平台、不同配置或不同函数下，限制可能更大或更小。

### 1.3 示例：迭代斐波那契

这是一个计算相同斐波那契数列的更快算法。它更快有两个原因。首先，它使用迭代（即重复或循环）而不是递归，因此不需要为大量函数调用花费时间。但主要是，它更快是因为重复次数很少——仅 n 次。

```c
int
fib (int n)
{
  int last = 1; /* Initial value is fib (1). */
  int prev = 0; /* Initial value controls fib (2). */
  int i;

  for (i = 1; i < n; ++i)
    /* If n is 1 or less, the loop runs zero times, */
    /* since i < n is false the first time. */
    {
      /* Now last is fib (i)
         and prev is fib (i - 1). */
      /* Compute fib (i + 1). */
      int next = prev + last;
      /* Shift the values down. */
      prev = last;
      last = next;
      /* Now last is fib (i + 1)
         and prev is fib (i).
         But that won't stay true for long,
         because we are about to increment i. */
    }
}





```
return last;
}
```

此定义计算 fib (n) 的时间与 n 成正比。定义中的注释解释了其工作原理：它遍历该序列，始终将最后两个值保存在 last 和 prev 中，并将它们相加以得到下一个值。

Here are the additional C features that this definition uses:

此定义使用的其他 C 功能如下：

### Internal blocks

### 内部块

Within a function, wherever a statement is called for, you can write a block. It looks like { ... } and contains zero or more statements and declarations. (You can also use additional blocks as statements in a block.) The function body also counts as a block, which is why it can contain statements and declarations. See Section 19.4 [Blocks], page 103.

在函数中，只要需要语句的地方，你都可以编写一个块。它看起来像 { ... }，包含零个或多个语句和声明。（你也可以在块中使用其他块作为语句。）函数体也算作一个块，这就是为什么它可以包含语句和声明。参见第 19.4 节 [块]，第 103 页。

### Declarations of local variables

### 局部变量声明

This function body contains function declarations as well as statements. There are three declarations directly in the function body, as well as a fourth declaration in an internal block. Each starts with int because it declares a variable whose type is integer. One declaration can declare several variables, but each of these declarations is simple and declares just one variable.

此函数体包含函数声明以及语句。函数体中直接有三个声明，另外在一个内部块中还有第四个声明。每个声明都以 int 开头，因为它声明的变量类型为整数。一个声明可以声明多个变量，但这些声明中的每一个都很简单，只声明一个变量。

Variables declared inside a block (either a function body or an internal block) are local variables. These variables exist only within that block; their names are not defined outside the block, and exiting the block deallocates their storage. This example declares four local variables: last, prev, i, and next.

在块内部（无论是函数体还是内部块）声明的变量是局部变量。这些变量仅在该块内存在；它们的名称在块外未定义，退出块会释放其存储空间。此示例声明了四个局部变量：last、prev、i 和 next。

The most basic local variable declaration looks like this:

最基本的局部变量声明如下：

```
type variablename;
```

For instance, int i; declares the local variable i as an integer. See Section 20.1 [Variable Declarations], page 119.

例如，int i; 将局部变量 i 声明为整数。参见第 20.1 节 [变量声明]，第 119 页。

### Initializers

### 初始化器

When you declare a variable, you can also specify its initial value, like this:

声明变量时，还可以指定其初始值，如下所示：

```
type variablename = value;
```

For instance, int last = 1; declares the local variable last as an integer (type int) and starts it off with the value 1. See Section 20.2 [Initializers], page 120.

例如，int last = 1; 将局部变量 last 声明为整数（类型 int），并将其初始值设为 1。参见第 20.2 节 [初始化器]，第 120 页。

### Assignment

### 赋值

Assignment: a specific kind of expression, written with the ‘=’ operator, that stores a new value in a variable or other place. Thus,

赋值：一种特定的表达式，使用 ‘=’ 运算符编写，用于在变量或其他位置存储新值。因此，

```
variable = value
```

is an expression that computes value and stores the value in variable. See Chapter 7 [Assignment Expressions], page 30.

这是一个计算 value 并将值存储在 variable 中的表达式。参见第 7 章 [赋值表达式]，第 30 页。

### Expression statements

### 表达式语句

An expression statement is an expression followed by a semicolon. That computes the value of the expression, then ignores the value.

表达式语句是后跟分号的表达式。它计算表达式的值，然后忽略该值。

An expression statement is useful when the expression changes some data or has other side effects—for instance, with function calls, or with assignments as in this example. See Section 19.1 [Expression Statement], page 102.

当表达式更改某些数据或具有其他副作用时，表达式语句很有用——例如，在函数调用中，或像本示例中的赋值语句。参见第 19.1 节 [表达式语句]，第 102 页。

Using an expression with no side effects in an expression statement is pointless except in very special cases. For instance, the expression statement x; would examine the value of x and ignore it. That is not useful.

在表达式语句中使用没有副作用的表达式是没有意义的，除非在非常特殊的情况下。例如，表达式语句 x; 会检查 x 的值并忽略它。这没有用。

### Increment operator

### 自增运算符

The increment operator is ‘++’. ++i is an expression that is short for i = i + 1. See Section 7.4 [Increment/Decrement], page 32.

自增运算符是 ‘++’。++i 是一个表达式，是 i = i + 1 的简写。参见第 7.4 节 [自增/自减]，第 32 页。

### for statements

### for 语句

A for statement is a clean way of executing a statement repeatedly—a loop (see Section 19.6 [Loop Statements], page 104). Specifically,

for 语句是重复执行语句的一种简洁方式——即循环（参见第 19.6 节 [循环语句]，第 104 页）。具体来说，

```
for (i = 1; i < n; ++i)
```

means to start by doing i = 1 (set i to one) to prepare for the loop. The loop itself consists of

意味着首先执行 i = 1（将 i 设为 1）以准备循环。循环本身包括

- Testing i < n and exiting the loop if that’s false.
- Executing body.
- Advancing the loop (executing ++i, which increments i).

- 测试 i < n，如果为假则退出循环。
- 执行循环体。
- 推进循环（执行 ++i，即递增 i）。

The net result is to execute body with 1 in i, then with 2 in i, and so on, stopping just before the repetition where i would equal n. If n is less than 1, the loop will execute the body zero times.

净结果是当 i 为 1 时执行循环体，然后当 i 为 2 时执行，依此类推，在 i 即将等于 n 之前停止。如果 n 小于 1，循环将执行零次循环体。

The body of the for statement must be one and only one statement. You can’t write two statements in a row there; if you try to, only the first of them will be treated as part of the loop.

for 语句的循环体必须且只能是一条语句。你不能在那里连续写两条语句；如果尝试这样做，只有第一条会被视为循环的一部分。

The way to put multiple statements in such a place is to group them with a block, and that’s what we do in this example.

在这样的地方放置多条语句的方法是使用块将它们分组，而这正是本示例所做的。

## 2 A Complete Program

## 2 完整程序

It's all very well to write a Fibonacci function, but you cannot run it by itself. It is a useful program, but it is not a complete program.

编写斐波那契函数固然很好，但你无法单独运行它。这是一个有用的程序，但不是一个完整的程序。

In this chapter we present a complete program that contains the `fib` function. This example shows how to make the program start, how to make it finish, how to do computation, and how to print a result.

在本章中，我们将展示一个包含 `fib` 函数的完整程序。此示例展示了如何启动程序、如何结束程序、如何进行计算以及如何打印结果。

### 2.1 Complete Program Example

### 2.1 完整程序示例

Here is the complete program that uses the simple, recursive version of the `fib` function (see Section 1.1 [Recursive Fibonacci], page 3):

下面是使用 `fib` 函数的简单递归版本的完整程序（参见第 1.1 节 [递归斐波那契]，第 3 页）：

```c
#include <stdio.h>

int
fib (int n)
{
  if (n <= 2) /* This avoids infinite recursion.  */
    return 1;
  else
    return fib (n - 1) + fib (n - 2);
}

int
main (void)
{
  printf ("Fibonacci series item %d is %d\n",
          20, fib (20));
  return 0;
}
```

This program prints a message that shows the value of `fib (20)`.

此程序打印一条消息，显示 `fib (20)` 的值。

Now for an explanation of what that code means.

现在来解释这段代码的含义。

### 2.2 Complete Program Explanation

### 2.2 完整程序解释

This sample program prints a message that shows the value of `fib (20)`, and exits with code 0 (which stands for successful execution).

此示例程序打印一条消息，显示 `fib (20)` 的值，并以代码 0 退出（表示执行成功）。

Every C program is started by running the function named `main`. Therefore, the example program defines a function named `main` to provide a way to start it. Whatever that function does is what the program does. See Section 22.6 [The Main Function], page 141.

每个 C 程序都是通过运行名为 `main` 的函数来启动的。因此，示例程序定义了一个名为 `main` 的函数以提供启动方式。该函数做什么，程序就做什么。参见第 22.6 节 [主函数]，第 141 页。

The `main` function is the first one called when the program runs, but it doesn't come first in the example code. The order of the function definitions in the source code makes no difference to the program's meaning.

`main` 函数是程序运行时首先被调用的函数，但它在示例代码中并不排在第一位。源代码中函数定义的顺序不影响程序的含义。

The initial call to `main` always passes certain arguments, but `main` does not have to pay attention to them. To ignore those arguments, define `main` with `void` as the parameter list (void as a function’s parameter list normally means “call with no arguments,” but main is a special case.)

对 `main` 的初始调用始终会传递某些参数，但 `main` 不必关注它们。要忽略这些参数，请使用 `void` 作为参数列表定义 `main`（作为函数参数列表的 void 通常意味着“不带参数调用”，但 main 是一个特例。）

The function main returns 0 because that is the conventional way for main to indicate successful execution. It could instead return a positive integer to indicate failure, and some utility programs have specific conventions for the meaning of certain numeric failure codes. See Section 22.6.1 [Values from main], page 141.

main 函数返回 0，因为这是 main 指示成功执行的惯用方式。它也可以返回正整数以指示失败，某些实用程序对特定数字失败代码的含义有特定约定。参见第 22.6.1 节 [来自 main 的值]，第 141 页。

The simplest way to print text in C is by calling the printf function, so here we explain very briefly what that function does. For a full explanation of printf and the other standard I/O functions, see Section “I/O on Streams” in The GNU C Library Reference Manual.

在 C 中打印文本的最简单方法是调用 printf 函数，因此这里我们非常简要地说明该函数的作用。有关 printf 和其他标准 I/O 函数的完整说明，请参阅《GNU C 库参考手册》中的“流上的 I/O”部分。

The first argument to printf is a string constant (see Section 12.7 [String Constants], page 56) that is a template for output. The function printf copies most of that string directly as output, including the newline character at the end of the string, which is written as ‘\n’. The output goes to the program’s standard output destination, which in the usual case is the terminal.

printf 的第一个参数是一个字符串常量（参见第 12.7 节 [字符串常量]，第 56 页），它是输出的模板。printf 函数将该字符串的大部分直接作为输出复制，包括字符串末尾的换行符，它写作 ‘\n’。输出发送到程序的标准输出目标，通常情况下是终端。

‘%’ in the template introduces a code that substitutes other text into the output. Specifically, “%d” means to take the next argument to printf and substitute it into the output as a decimal number. (The argument for “%d” must be of type int; if it isn’t, printf will malfunction.) So the output is a line that looks like this:

模板中的 ‘%’ 引入一个代码，用于将其他文本替换到输出中。具体来说，“%d” 表示获取 printf 的下一个参数，并将其作为十进制数替换到输出中。（“%d” 的参数必须是 int 类型；如果不是，printf 将出现故障。）因此，输出是一行，如下所示：

```
Fibonacci series item 20 is 6765
```

This program does not contain a definition for printf because it is defined by the C library, which makes it available in all C programs. However, each program does need to declare printf so it will be called correctly. The #include line takes care of that; it includes a header file called stdio.h into the program’s code. That file is provided by the operating system and it contains declarations for the many standard input/output functions in the C library, one of which is printf.

此程序不包含 printf 的定义，因为它由 C 库定义，从而可在所有 C 程序中使用。但是，每个程序都需要声明 printf 以便正确调用。#include 行负责此事；它将名为 stdio.h 的头文件包含到程序代码中。该文件由操作系统提供，包含 C 库中许多标准输入/输出函数的声明，其中之一是 printf。

Don’t worry about header files for now; we’ll explain them later in Section 26.4 [Header Files], page 161.

暂时不必担心头文件；我们将在稍后的第 26.4 节 [头文件]，第 161 页中解释它们。

The first argument of printf does not have to be a string constant; it can be any string (see Section 16.3 [Strings], page 92). However, using a constant is the most common case.

printf 的第一个参数不必是字符串常量；它可以是任何字符串（参见第 16.3 节 [字符串]，第 92 页）。但是，使用常量是最常见的情况。

### 2.3 Complete Program, Line by Line

### 2.3 完整程序，逐行解释

Here’s the same example, explained line by line. Beginners, do you find this helpful or not? Would you prefer a different layout for the example? Please tell rms@gnu.org.

下面是同一个示例，逐行解释。初学者，您觉得这有帮助吗？您更喜欢示例的不同布局吗？请告诉 rms@gnu.org。

```c
#include <stdio.h>    /* Include declaration of usual */
                              /*  I/O functions such as printf. */
                              /* Most programs need this.  */
int                   /* This function returns an int.  */
fib (int n)           /* Its name is fib;  */
                              /*  Its argument is called n.  */
{                     /* Start of function body.  */
  /* This stops the recursion from being infinite.  */
  if (n <= 2)         /* If n is 1 or 2,  */
    return 1;         /*  make fib return 1.  */
```



else     /* otherwise, add the two previous */
/* Fibonacci numbers. */
return fib (n - 1) + fib (n - 2);
}
int
main (void)     /* This function returns an int. */
/* Start here; ignore arguments. */
{
/* Print message with numbers in it. */
printf ("Fibonacci series item %d is %d\n",
       20, fib (20));
return 0; /* Terminate program, report success. */
}

### 2.4 编译示例程序

运行 C 程序需要将源代码转换为可执行文件。这称为编译程序，使用 GNU C 执行此操作的命令是 gcc。

该示例程序由单个源文件组成。如果我们将该文件命名为 fib1.c，则编译它的完整命令如下：

```
gcc -g -O -o fib1 fib1.c
```

在这里，-g 表示生成调试信息，-O 表示在基本级别进行优化，-o fib1 表示将可执行程序放在文件 fib1 中。

要运行程序，请使用其文件名作为 shell 命令。例如，

```
./fib1
```

但是，除非您确定程序正确，否则应预计需要对其进行调试。因此，请使用此命令，

```
gdb fib1
```

这将启动 GDB 调试器（请参阅《使用 GDB 调试》中的“示例 GDB 会话”章节），以便您可以运行和调试可执行程序 fib1。

理查德·斯托尔曼根据个人经验建议，一旦能够重现问题，就立即转而使用调试器。不要试图通过使用其他方法来避免它——偶尔它们是捷径，但通常会浪费无限的时间。使用调试器，您肯定能在合理的时间内找到错误；总体而言，您会更快地完成工作。您越早认真对待并启动调试器，就越有可能尽快找到错误。

有关编译由多个源文件组成的更复杂程序的介绍，请参见第 29 章 [编译]，第 210 页。

## 3 存储与数据

C 程序中的存储由称为 *字节* 的单元组成。字节是可以以一流方式使用的最小存储单元。

在几乎所有计算机上，一个字节由 8 位组成。有一些特殊的计算机（主要是用于非常小系统的“嵌入式控制器”）中的字节比这更长，但本手册不试图解释这些计算机的特殊性；我们假设一个字节是 8 位。

每个 C 数据类型由一定数量的字节组成；该数字即为数据类型的大小。有关详细信息，请参见第 13 章 [类型大小]，第 60 页。类型 `signed char` 和 `unsigned char` 长度为一个字节；使用这些类型按字节操作数据。请参见第 11.1.2 节 [有符号和无符号类型]，第 46 页。您可以将一系列连续字节称为 `char` 元素数组；字符串在内存中的形式就是这样。请参见第 12.7 节 [字符串常量]，第 56 页。

## 4 超越整数

迄今为止，我们介绍了操作整数的程序。在本章中，我们将介绍处理非整数和数字数组的示例。

### 4.1 非整数示例

这是一个操作并返回不必是整数的浮点数的函数。浮点数将一个数表示为一个分数与 2 的幂的乘积。（有关详细信息，请参见第 11.2 节 [浮点数据类型]，第 48 页。）此示例计算作为参数传递给它的三个浮点数的平均值：

```
double
average_of_three (double a, double b, double c)
{
  return (a + b + c) / 3;
}
```

参数 a、b 和 c 的值不必是整数，即使它们碰巧是整数，其平均值很可能也不是整数。

double 是 C 中用于浮点数计算的常用数据类型。

使用 printf 打印 double 时，必须使用 '%f' 而不是 '%d'：

```
printf ("Average is %f\n",
        average_of_three (1.1, 9.8, 3.62));
```

调用 printf 的代码必须传递一个 double 以供使用 '%f' 打印，以及一个 int 以供使用 '%d' 打印。如果参数类型错误，printf 将产生无意义的输出。

下面是一个计算三个特定数字平均值并打印结果的完整程序：

```
double
average_of_three (double a, double b, double c)
{
  return (a + b + c) / 3;
}

int
main (void)
{
  printf ("Average is %f\n",
          average_of_three (1.1, 9.8, 3.62));
  return 0;
}
```

从现在起，我们将不再展示 main 的调用示例。相反，当您想要测试执行某些代码时，我们鼓励您自己编写它们。

### 4.2 数组示例

计算三个数字平均值的函数非常具体且有限。一个更通用的函数将计算任意数量数字的平均值。这需要将数字作为数组传递。数组是内存中包含一系列相同数据类型值的对象。本章通过一个示例介绍数组的基本概念和用法；有关完整说明，请参见第 16 章 [数组]，第 91 页。

下面是一个函数定义，用于计算若干个作为 double 类型传递的浮点数的平均值。第一个参数 length 指定传递了多少个数字。第二个参数 input_data 是一个存储这些数字的数组。

```
double
avg_of_double (int length, double input_data[])
{
  double sum = 0;
  int i;

  for (i = 0; i < length; i++)
    sum = sum + input_data[i];

  return sum / length;
}
```

这引入了引用数组元素的表达式：input_data[i] 表示 input_data 中索引为 i 的元素。元素的索引可以是任何具有整数值的表达式；在此示例中，该表达式是 i。请参见第 16.1 节 [访问数组元素]，第 91 页。

数组中最低的有效索引是 0 而不是 1，最高有效索引比元素数量少 1。（这称为基于零的索引。）

此示例还介绍了声明函数参数为数组的方式。此类声明是根据数组元素的语法建模的。正如 double foo 声明 foo 的类型为 double 一样，double input_data[] 声明 input_data 的每个元素的类型为 double。因此，input_data 本身的类型为“double 数组”。

声明数组参数时，无需说明数组的长度。在此示例中，参数 input_data 没有长度信息。这就是为什么该函数需要另一个参数 length，以便调用者将该信息提供给函数 avg_of_double。

### 4.3 调用数组示例

要调用函数 avg_of_double，需要先创建一个数组，然后将其作为参数传递。下面是一个示例。

```
{ /* The array of values to average. */
  double nums_to_average[5];
  /* The average, once we compute it. */
  double average;
/* Fill in elements of nums_to_average. */

nums_to_average[0] = 58.7;
nums_to_average[1] = 5.1;
nums_to_average[2] = 7.7;
nums_to_average[3] = 105.2;
nums_to_average[4] = -3.14159;

average = avg_of_double (5, nums_to_average);

/* ... now make use of average ... */
}
```

这再次展示了数组下标表达式，这次位于赋值语句的左侧，将值存储到数组元素中。

它还展示了如何声明一个数组类型的局部变量：`double nums_to_average[5];` 由于此声明为数组分配空间，它需要知道数组的长度。您可以使用任何值为整数的表达式来指定长度，但在此声明中，长度是一个常量，即整数 5。

当数组名本身作为表达式使用时，它代表数组数据的地址，这就是传递给函数 `avg_of_double` 的内容，如在 `avg_of_double (5, nums_to_average)` 中。

我们可以通过在调用 `avg_of_double` 时避免编写数组长度 5，来使代码更易于维护。这样，如果我们更改数组以包含更多元素，就不必更改该调用。实现此目的的一种方法是使用 `sizeof` 运算符：

```
average = avg_of_double ((sizeof (nums_to_average)
/ sizeof (nums_to_average[0])),
nums_to_average);
```

这通过将 `nums_to_average` 的总大小除以一个元素的大小来计算其中的元素数量。有关使用 `sizeof` 的更多详细信息，请参见第 13 章 [类型大小]，第 60 页。

本示例未展示将 `avg_of_double` 的结果存储在变量 `average` 之后会发生什么。推测之后会跟进更多代码以某种方式使用该结果。（为什么要计算平均值却不使用它？）但这不属于本主题范围。

### 4.4 数组示例的变体

调用 `avg_of_double` 的代码有两个以相同数据类型开头的声明：

```
/* The array of values to average. */
double nums_to_average[5];
/* The average, once we compute it. */
double average;
```

在 C 中，您可以将两者合并，如下所示：

```
double nums_to_average[5], average;
```

此声明使 `nums_to_average` 的每个元素都是 `double`，并使 `average` 简单地是一个 `double`。





然而，虽然你可以将它们合并，但这并不意味着你应该这样做。如果为变量编写注释很有用（通常确实如此），那么将声明分开会更清晰，这样你可以为每个变量添加注释。这也有助于使用文本工具在源文件中查找变量的出现位置。

我们使用赋值语句设置数组 `nums_to_average` 的所有元素，但在声明中使用初始化器更方便：

```
{
    /* The array of values to average.  */
    double nums_to_average[]
      = { 58.7, 5.1, 7.7, 105.2, -3.14159 };

    /* The average, once we compute it.  */
    average = avg_of_double ((sizeof nums_to_average)
                               / sizeof (nums_to_average[0]),
                              nums_to_average);

    /* ...now make use of average...  */
}
```

数组初始化器是由大括号分隔的逗号分隔值列表。参见第 20.2 节 [初始化器]，第 120 页。

请注意，声明未为 `nums_to_average` 指定大小，因此大小由初始化器确定。初始化器中有五个值，因此 `nums_to_average` 的长度为 5。如果向初始化器添加另一个元素，`nums_to_average` 将有六个元素。

因为代码使用 `sizeof` 从数组大小计算元素个数，程序将对初始化器中的所有元素进行操作，无论有多少个。

## 5 词法语法

要开始完整描述 C 语言，我们先解释 C 代码的词法语法和词法单元。编程语言的词法单元称为 *标记*。本章涵盖 C 语言的所有标记，除了常量（常量将在后面的章节中介绍，参见第 12 章 [常量]，第 52 页）。一种重要的标记是 *标识符*（参见第 5.5 节 [标识符]，第 19 页），用于各种名称。

### 5.1 用英语编写程序！

原则上，你可以用任何人类语言编写程序中的函数和变量名以及注释。C 允许注释中使用任何 Unicode 字符，并且可以使用特殊前缀将它们放入标识符中（参见第 12.9 节 [Unicode 字符代码]，第 57 页）。然而，为了让各国程序员都能理解和开发程序，在当前情况下，最好将所有标识符和注释都用英语编写。

英语是程序员的通用语言；在所有国家，程序员通常都会学习英语。如果程序中的名称和注释用英语编写，孟加拉国、比利时、玻利维亚、巴西、保加利亚和布隆迪的大多数程序员都能理解它们。在这些国家中，大多数程序员都能说英语，或者至少能读英语，但他们根本不阅读对方的语言。在印度，由于有那么多种语言，两个程序员可能除了英语之外没有共同语言。

如果你不确定自己的英语写作能力，请尽力而为，并在每条英语注释后附上一种你写得更好的语言的版本；添加一条注释，请其他人将其翻译成英语。总会有人这样做的。

程序的用户界面是另一回事。我们不需要为其选择一种语言；支持多种语言并让每个用户选择显示语言很容易。这需要编写程序以支持界面本地化。（`gettext` 软件包用于支持此功能；参见《GNU C 库参考手册》中的“消息翻译”一节。）然后，基于社区的翻译工作可以为用户想要使用的所有语言提供支持。

### 5.2 字符

GNU C 源文件通常使用 ASCII 字符集编写，该字符集在 1960 年代为英语定义。但是，它们也可以包含以 UTF-8 多字节编码表示的 Unicode 字符。这使得可以表示带重音字母，如 ‘á’，以及阿拉伯语、中文、西里尔文、希伯来语、日语和韩语等其他文字。¹

¹ 在一些冷门系统上，GNU C 使用 UTF-EBCDIC 而不是 UTF-8，但本手册不值得对此进行描述。

在 C 源代码中，非 ASCII 字符在注释、宽字符常量（参见第 12.10 节 [宽字符常量]，第 58 页）和字符串常量（参见第 12.7 节 [字符串常量]，第 56 页）中是有效的。

在常量（字符或字符串）和标识符中指定非 ASCII 字符的另一种方法是使用以反斜杠开头的转义序列，指定所需的 Unicode 字符。（参见第 12.9 节 [Unicode 字符代码]，第 57 页。）这在不将真正的非 ASCII 字符放入源文件本身的情况下指定非 ASCII 字符。

C 接受称为 *双字符* 的两字符别名，用于某些字符。参见附录 C [双字符]，第 220 页。

### 5.3 空白字符

空白字符是指存在于文件中但在打印的文件列表中显示为空白的字符（或者几十年前传统上显示为空白）。C 语言需要空白字符来分隔两个连续的标识符，或者将标识符与数值常量分开。除此之外，以及稍后描述的少数特殊情况，空白字符是可选的：你可以在需要时添加它，以使代码更易于阅读。

在 C 代码中，空格和制表符被视为空白字符。换行符也是。你可以使用换行符（也称为 *换行* 或 LF）、CR（回车）或 CRLF 序列（两个字符：回车后跟换行符）来表示换行。

*换页* 字符（Control-L）传统上用于将文件分页。它在源代码中仍以这种方式使用，生成漂亮源代码打印输出的工具在每个“换页”字符后仍会开始新页面。将代码分成由换页字符分隔的页面，是将其分解为易于理解的片段并向其他程序员显示其起止位置的好方法。

垂直 *制表符* 字符（Control-K）传统上用于使打印机前进到页面的下一节。我们不知道在源代码中使用它有什么特殊原因，但 C 语言仍将其接受为空白字符。

注释在语法上也等同于空白字符。

### 5.4 注释

注释封装了对程序执行或含义没有任何影响的文本。

注释的目的是向阅读代码的人解释代码。为代码编写好的注释非常重要——它们应提供背景信息，帮助程序员理解代码之所以这样编写的原因。当你六个月后回到这段代码时，会需要这些注释的帮助来回忆当初为何这样编写。

过时且变得不正确的注释会适得其反，因此软件开发人员的部分职责是根据需要更新注释，以与程序代码的更改相对应。

C 允许两种注释语法，传统风格和 C++ 风格。传统的 C 注释以 ‘/*’ 开头，以 ‘*/’ 结尾。例如，

```
/* This is a comment in C syntax. */
```

传统注释可以包含 ‘/*’，但这些分隔符不会成对嵌套。第一个 ‘/*’ 结束注释，无论它是否包含 ‘/*’ 序列。

```
/* This /* is a comment */ But this is not! */
```

行注释以 ‘//’ 开头，并在行尾结束。例如，

```
// This is a comment in C++ style.
```

行注释实际上会嵌套，因为行注释中的 `//` 是该注释的一部分：

```
// this whole line is // one comment
This is code, not comment.
```

将行注释放在块注释中，或者反过来，都是安全的。

```
/* traditional comment
   // contains line comment
   more traditional comment
*/ text here is not a comment
```

```
// line comment /* contains traditional comment */
```

但要小心，不要用行注释注释掉传统注释的一端。分隔符 `/*` 如果出现在已经开始的注释中，则不会开始注释。

```
// line comment /* That would ordinarily begin a block comment.
Oops! The line comment has ended;
this isn't a comment any more. */
```

字符串常量中不识别注释。`"/ blah */"` 是字符串常量 `/* blah */`，而不是空字符串。

在本手册中，我们使用可变宽度字体显示注释中的文本，以提高可读性，但这种字体区别在源文件中不存在。

注释在语法上等同于空白字符，因此它始终分隔标记。因此，

```
int/* comment */foo;
```

等同于

```
int foo;
```

但干净的代码始终使用真正的空白字符将注释与周围代码在视觉上分开。

### 5.5 标识符

C 中的 `identifier`（名称）是由字母、数字以及 `_` 组成的序列，且不能以数字开头。大多数编译器也允许 `$`。标识符可以任意长；例如，

```
int anti_dis_establishment_arian_ism;
```

在 C 中，标识符中的字母区分大小写；因此，`a` 和 `A` 是两个不同的标识符。

在 C 中，标识符用作变量名、函数名、typedef 名、枚举常量、类型标记、字段名和标签。C 中的某些标识符是 `keywords`，这意味着它们有特定的语法含义。C 中的关键字是 `reserved words`，这意味着你不能以任何其他方式使用它们。例如，你不能定义名为 `return` 或 `if` 的变量或函数。

你还可以通过在标识符名称中写入以 `\u` 或 `\U` 开头的 Unicode 字符名，在标识符中包含其他字符，甚至非 ASCII 字符。参见第 12.9 节 [Unicode 字符代码]，第 57 页。但是，在标识符中使用非 ASCII 字符通常不是个好主意，当名称用英语编写时，它们永远不需要非 ASCII 字符。参见第 5.1 节 [英语]，第 17 页。





如上所述，空白字符用于分隔两个连续的标识符，或分隔标识符与其前后的数值常量。

### 5.6 运算符和标点

这里我们描述 C 中运算符和标点的词法语法。C 的特定运算符及其含义将在后续章节中介绍。

C 中的大多数运算符由一个或两个字符组成，这些字符不能用于标识符。C 中用于运算符的字符是 `’~!^&|*/%+-=<>,.?;`'。

有些运算符是单个字符。例如，`’-’` 是一元运算符（一个操作数）的求负运算符，也是二元运算符（两个操作数）的减法运算符。

有些运算符是两个字符。例如，`’++’` 是自增运算符。多字符运算符的识别通过将尽可能多的连续字符组合成一个运算符来实现。

例如，字符序列 `’++’` 始终被解释为自增运算符；因此，如果我们想写两个连续的 `’+’` 运算符实例，必须用空格将它们分开，以免它们合并为一个标记。应用相同的规则，`a+++++b` 始终被标记为 `a++ ++ + b`，而不是 `a++ + ++b`，尽管后者可能是一个有效的 C 程序而前者不是（因为 `a++` 不是左值，因此不能作为 `++` 的操作数）。

少数 C 运算符是关键字而不是特殊字符。它们包括 `sizeof`（参见第 13 章 [类型大小]，第 60 页）和 `__Alignof`（参见附录 A [类型对齐]，第 216 页）。

字符 `’;{}[]()’` 用于标点和分组。分号（`’;’`）结束一条语句。花括号（`’{’` 和 `’}’`）在语句级别开始和结束一个块（参见第 19.4 节 [块]，第 103 页），并为具有多个元素或字段（如数组或结构体）的变量包围初始化器（参见第 20.2 节 [初始化器]，第 120 页）。

方括号（`’[’` 和 `’]’`）用于数组索引，如 `array[5]`。

圆括号用于表达式中的显式嵌套（参见第 6.1 节 [基本算术]，第 22 页）、函数声明或定义中的参数声明周围，以及函数调用中的参数周围，如 `printf (`

当操作数是数据类型而非值时，运算符关键字 `sizeof` 和 `__Alignof` 的操作数周围也需要圆括号。参见第 13 章 [类型大小]，第 60 页。

### 5.7 行延续

反斜杠和换行符的序列在 C 程序中的任何位置都会被绝对忽略。这使得可以将单个源行拆分为源文件中的多行。GNU C 容忍并忽略反斜杠和换行符之间的其他空白字符。特别是，它始终会忽略那里的 CR（回车）字符，以防某些文本编辑器决定用 CRLF 序列结束行。

C 中行延续的主要用途是单行过长不便的宏定义（参见第 26.5 节 [宏]，第 166 页）。

可以使用反斜杠-换行符将行注释延续到下一行。你可以将反斜杠-换行符放在标识符（甚至关键字或运算符）的中间。你甚至可以使用反斜杠-换行符将 '/*'、'*/' 和 '//' 拆分为多行。下面是一个丑陋的例子：

```
/\
*\
*/ fo\
o +\
= 1\
0;
```

这等同于 '/* */ foo += 10;'。

在实际程序中不要这样做，因为这会使代码难以阅读。

**注意：** 为了在源代码上使用某些工具，明智的做法是让每个源文件以不被反斜杠前置的换行符结尾，以便它真正结束最后一行。

## 6 算术

C 中的算术运算符力求尽可能与抽象算术运算相似，但无法做到完美。计算机中的数字有有限的可能值范围，非整数值的可能精度也有限度。尽管如此，除非结果超出范围，否则使用 ‘+’ 进行加法、使用 ‘-’ 进行减法和使用 ‘*’ 进行乘法时，你不会遇到任何意外。

每个 C 运算符都有一个优先级，即它在各种运算符的语法顺序中的等级。优先级最高的运算符首先获取相邻的操作数；这些表达式随后成为较低优先级运算符的操作数。我们在本章描述运算符时提供了一些关于运算符优先级的信息；有关完整说明，参见第 9 章 [二元运算符语法]，第 41 页。

算术运算符在对操作数进行操作之前总是会先提升它们。这意味着将窄整数数据类型转换为更宽的数据类型（参见第 24.4 节 [操作数提升]，第 156 页）。如果你刚开始学习 C，暂时不必担心这个问题。

给定两个类型不同的操作数，大多数算术运算会将它们都转换为它们的公共类型。例如，如果一个是 int，另一个是 double，则公共类型是 double。（这是因为 double 可以表示 int 能容纳的所有值，但反之则不行。）有关完整详情，参见第 24.5 节 [公共类型]，第 156 页。

### 6.1 基本算术

C 中的基本算术使用通常的代数二元运算符：加法（‘+’）、减法（‘-’）、乘法（‘*’）和除法（‘/’）。一元运算符 ‘-’ 用于改变数字的符号。一元 + 运算符也存在；它原样返回其操作数。

'/' 是除法运算符，但整数除法可能不会给出你期望的结果。其值是一个整数，当数学商是分数时，它不等于数学商。必要时，使用 '%' 获取相应的整数余数。参见第 6.5 节 [除法和余数]，第 25 页。浮点除法产生尽可能接近数学商的值。

这些运算符使用带有通常代数优先级规则（参见第 9 章 [二元运算符语法]，第 41 页）的代数语法，即乘法和除法在加法和减法之前执行，但你可以使用圆括号显式指定运算符的嵌套方式。它们是左结合的（参见第 10.2 节 [结合性和顺序]，第 43 页）。因此，

```
-a + b - c + d * e / f
```

等同于

```
(((-a) + b) - c) + ((d * e) / f)
```

### 6.2 整数算术

C 中的每个基本算术运算都有两个整数变体：有符号和无符号。选择由其操作数的数据类型决定。

C 中的每个整数数据类型要么是 *有符号*，要么是 *无符号*。有符号类型可以容纳一系列正数和负数，零在范围的中间附近。无符号类型只能容纳非负数；其范围从零开始向上。

最基本的整数类型是 *int*，通常可以容纳 -2,147,483,648 到 2,147,483,647 之间的数字，以及 **unsigned int**，通常可以容纳 0 到 4,294,967,295 之间的数字。（这假设 *int* 宽 32 位，在真实计算机上的 GNU C 中总是成立，但在嵌入式控制器上不一定成立。）有关整数类型的完整信息，参见第 11.1 节 [整数类型]，第 46 页。

当基本算术运算给定两个有符号操作数时，它执行有符号算术。给定两个无符号操作数时，它执行无符号算术。

如果一个操作数是 *unsigned int*，另一个是 *int*，则运算符将它们都视为无符号。更一般地说，操作数的公共类型决定操作是否为有符号。参见第 24.5 节 [公共类型]，第 156 页。

使用 *printf* 和 '%d' 打印无符号算术的结果，对于远离零的值可能会产生令人惊讶的结果！尽管上述规则表明计算是使用无符号算术完成的，但打印结果可能看起来是有符号的！

解释是，加法、减法或乘法产生的位模式对于有符号和无符号操作实际上是相同的。区别仅在于结果的数据类型，这会影响结果位模式的 *解释*，以及算术运算是否可能溢出（参见下一节）。

但是 '%d' 不知道其参数的数据类型。它只看到值的位模式，并且被定义为将其解释为 *signed int*。要将其打印为无符号，需要使用 '%u' 而不是 '%d'。参见 *The GNU C Library Reference Manual* 中的“格式化输出”部分。

C 中的算术从不直接对窄整数类型（位数少于 *int* 的类型；第 11.1.3 节 [窄整数]，第 47 页）进行操作。相反，它将它们“提升”到 *int*。参见第 24.4 节 [操作数提升]，第 156 页。

### 6.3 整数溢出

当算术运算的数学值不适合正在使用的数据类型的范围时，这称为 *溢出*。当它发生在整数算术中时，它是 *整数溢出*。

整数溢出仅发生在算术运算中。按定义，类型转换操作不会导致溢出，即使结果无法适应其新类型也不例外。参见第 11.1.4 节 [整数转换]，第 47 页。

有符号整数使用补码表示法，其中最小的负数没有正数对应物（参见第 27 章 [深入理解整数]，第 190 页）。因此，有符号整数上的一元 ‘-’ 运算符可能会溢出。

#### 6.3.1 无符号整数溢出

C 中的无符号算术忽略溢出；它产生真实结果对 2 的 *n* 次方取模的结果，其中 *n* 是数据类型的位数。我们说它将真实结果“截断”到最低 *n* 位。

当取模 2 的 *n* 次方时，负的真实结果会产生一个正数。例如，



unsigned int x = 1;
unsigned int y;
```

```
y = -x;
```

会导致溢出，因为负数 -1 无法存储在无符号类型中。实际结果（即 -1 对 2 的 n 次方取模）比 2 的 n 次方小 1。这就是无符号数据类型能存储的最大值。对于 32 位的 `unsigned int`，该值为 4,294,967,295。参见第 27.2 节 [最大值和最小值]，第 191 页。

将该数字加它自己，如下所示，

```
unsigned int z;
```

```
z = y + y;
```

本应得到 8,589,934,590；然而，这再次太大而无法容纳，因此溢出将值截断为 4,294,967,294。如果这是一个有符号整数，它将表示 -2，（并非巧合）等于 -1 + -1。

#### 6.3.2 有符号整数溢出

对于有符号整数，C 中溢出的结果在原则上是 *未定义* 的，这意味着可能发生任何事情。因此，C 编译器可以进行将溢出情况完全置之不理的优化。（由于溢出结果在原则上是未定义的，不能声称这些优化是错误的。）

注意：这些优化可能会做出令人惊讶的事情。例如，

```
int i;
...
if (i < i + 1)
    x = 5;
```

可能会被优化为无条件执行赋值，因为如果 i + 1 不溢出，if 条件始终为真。

GCC 提供编译器选项来控制有符号整数溢出的处理。这些选项按模块操作；也就是说，每个模块根据其编译时使用的选项行为。

以下两个选项指定了处理有符号整数溢出的特定方式，不同于默认方式：

- -fwrapv 使有符号整数操作定义明确，如同无符号整数操作一样：它们生成真实结果的 n 个低位。这些 n 位中的最高位是结果的符号位。使用 -fwrapv 时，这些超出范围的操作不被视为溢出，因此（严格来说）整数溢出永远不会发生。选项 -ftrapv 启用基于超出范围结果的定义值的一些优化。在 GCC 8 中，它禁用基于假设有符号整数操作不会溢出的优化。

- -ftrapv 当发生有符号整数溢出时生成信号 SIGFPE。除非程序处理该信号，否则这将终止程序。参见附录 E [信号]，第 223 页。

另一个有助于查找溢出位置的选项是：
`-fsanitize=signed-integer-overflow`

当发生有符号整数溢出时，在运行时输出警告消息。这检查 `+`、`*` 和 `-` 运算符。这优先于 `-ftrapv`。

### 6.4 混合模式算术

在基本算术运算中混合整数和浮点数会自动将整数转换为浮点数。在大多数情况下，这会给出完全期望的结果。但有时转换发生的位置很重要。

如果 `i` 和 `j` 是整数，`(i + j) * 2.0` 会先将它们作为整数相加，然后将和转换为浮点数进行乘法。如果加法导致溢出，那与将每个整数转换为浮点数然后再将两个浮点数相加不等价。你可以通过显式转换整数来获得后者的结果，如 `((double) i * (double) j) * 2.0`。参见第 2.4.1 节 [显式类型转换]，第 154 页。

添加或乘以多个值（包括一些整数和一些浮点数）会从左到右执行操作。因此，`3.0 + i + j` 将 `i` 转换为浮点数，然后加上 3.0，然后将 `j` 转换为浮点数并加上该值。你可以使用括号指定不同的顺序：`3.0 + (i + j)` 先将 `i` 和 `j` 相加，然后将该和（转换为浮点数）加到 3.0。在这方面，C 与其他语言（如 Fortran）不同。

### 6.5 除法和余数

C 中整数除法将结果舍入为整数。结果总是向零舍入。

- 16 / 3 => 5
- -16 / 3 => -5
- 16 / -3 => -5
- -16 / -3 => 5

要获取相应的余数，请使用 `%` 运算符：

- 16 % 3 => 1
- -16 % 3 => -1
- 16 % -3 => 1
- -16 % -3 => -1

`%` 的运算符优先级与 `/` 和 `*` 相同。

从舍入后的商和余数，你可以这样重构被除数：

```
int
original_dividend (int divisor, int quotient, int remainder)
{
  return divisor * quotient + remainder;
}
```

要进行未舍入的除法，请使用浮点数。如果只有一个操作数是浮点数，`/` 会将另一个操作数转换为浮点数。

- 16.0 / 3 => 5.333333333333333

```
16 / 3.0 => 5.3333333333333333
16.0 / 3.0 => 5.3333333333333333
16 / 3 => 5
```

余数运算符 "%" 不允许用于浮点操作数，因为它不是必需的。余数的概念对整数有意义，因为整数除法的结果必须是整数。对于浮点数，除法的结果是一个浮点数，换句话说是一个分数，它与精确结果仅相差极小量。

标准 C 库中有函数可用于计算浮点数整数值除法的余数。参见 GNU C 库参考手册中的“余数函数”章节。

整数除法在一种特定情况下会溢出：将数据类型的最小负值（参见第 27.2 节 [最大值和最小值]，第 191 页）除以 -1。这是因为正确结果（即相应的正数）无法在相同的位数中容纳（参见第 6.3 节 [整数溢出]，第 23 页）。在当前使用的一些计算机上，这总是会导致信号 SIGFPE（参见附录 E [信号]，第 223 页），与选项 -ftrapv 指定的行为相同（参见第 6.3.2 节 [有符号溢出]，第 24 页）。

除以零会导致不可预测的结果——取决于计算机类型，它可能导致信号 SIGFPE，也可能产生数值结果。

注意：确保程序不会除以零。如果你无法证明除数不为零，请测试它是否为零，如果是，则跳过除法。

### 6.6 数值比较

有两种比较运算符：相等和顺序。相等比较测试两个表达式是否具有相同的值。结果是一个真值：一个数，1 表示“真”，0 表示“假”。

```
a == b /* Test for equal. */
a != b /* Test for not equal. */
```

相等比较写作 == 是因为普通 = 是赋值运算符。

顺序比较测试哪个操作数更大或更小。它们的结果是真值。以下是 C 的顺序比较：

```
a < b /* Test for less-than. */
a > b /* Test for greater-than. */
a <= b /* Test for less-than-or-equal. */
a >= b /* Test for greater-than-or-equal. */
```

对于任何整数 a 和 b，比较 a < b、a == b 和 a > b 中恰好有一个为真，这与数学中一样。但是，如果 a 和 b 是特殊的浮点值（不是普通数字），则三者都可能为假。参见第 28.3 节 [特殊浮点值]，第 193 页，和第 28.4 节 [无效优化]，第 194 页。

### 6.7 移位操作

移位整数意味着在数据类型的位内将位值向左或向右移动。移位仅定义于整数。以下是编写方式：

```
/* Left shift. */
```

```
5 << 2 => 20
```

```
/* Right shift. */
```

```
5 >> 2 => 1
```

左操作数是要移位的值，右操作数说明要移动多少位（*移位计数*）。左操作数会被提升（参见第 24.4 节 [操作数提升]，第 156 页），因此移位永远不会作用于窄整数类型；它总是 `int` 或更宽。移位操作的结果与提升后的左操作数具有相同的类型。

#### 6.7.1 移位生成新位

移位操作向数的一端移位，并必须在另一端生成新位。

向左移一位必须生成一个新的最低有效位。它总是在那里引入零。这相当于乘以适当的 2 的幂。例如，

```
5 << 3   is equivalent to   5 * 2*2*2
-10 << 4   is equivalent to   -10 * 2*2*2*2
```

向右移位的含义取决于数据类型是有符号还是无符号（参见第 11.1.2 节 [有符号和无符号类型]，第 46 页）。对于有符号数据类型，它执行“算术移位”，通过复制符号位来保持数字的符号不变。对于无符号数据类型，它执行“逻辑移位”，总是在最高有效位移入零。

在这两种情况下，向右移一位都是除以二，向负无穷舍入。例如，

```
(unsigned) 19 >> 2 => 4
(unsigned) 20 >> 2 => 5
(unsigned) 21 >> 2 => 5
```

对于负左操作数 `a`，`a >> 1` 不等于 `a / 2`。它们都除以 2，但 ‘`/`’ 向零舍入。

移位计数必须为零或更大。按负数位移位会给出与机器相关的结果。

#### 6.7.2 移位操作的注意事项

**警告：** 如果移位计数大于或等于提升后的第一个操作数的位宽，结果与机器相关。从逻辑上讲，“正确”的值要么是 -1（负数右移的情况），要么是 0（所有其他情况），但实际结果是机器的移位指令在这种情况下所做的任何事情。因此，除非你能证明第二个操作数不太大，否则请编写代码在运行时检查它。

**警告：** 切勿依赖移位运算符与其他算术二元运算符的优先级关系。程序员不记得这些优先级，也不会理解代码。始终使用括号显式指定嵌套，如下所示：

```
a + (b << 5)   /* Shift first, then add.   */
(a + b) << 5   /* Add first, then shift.   */
```

**注意：** 根据 C 标准，当要移位的值为负数，或在操作过程中变为负数时，移位有符号值不能保证正常工作


向左移位。不过，只有吹毛求疵的人才有理由担心这一点；只有具有奇怪移位指令的计算机才可能会这样做错。在 GNU C 中，该操作始终按预期工作，

#### 6.7.3 移位技巧

你可以使用移位运算符实现各种有用的技巧。例如，给定由日期 d、月份 m 和年份 y 指定的日期，你可以将整个日期存储在一个整数 date 中：

```
unsigned int d = 12;
unsigned int m = 6;
unsigned int y = 1983;
unsigned int date = (((y << 4) + m) << 5) + d;
```

要从 date 中提取原始的日期、月份和年份，请使用移位和取余的组合。

```
d = date % 32;
m = (date >> 5) % 16;
y = date >> 9;
```

-1 << LOWBITS 是一种巧妙的方法，用于创建一个整数，其 LOWBITS 个最低位全部为 0，其余位全部为 1。~(1 << LOWBITS) 与之等价，这是由于乘法的结合性，因为对一个值取负等同于将其乘以 -1。

### 6.8 位运算

位运算符作用于整数，独立处理每个位。它们不允许用于浮点类型。

本节中的示例使用二进制常量，以 ‘0b’ 开头（参见第 12.1 节 [整数常量]，第 52 页）。它们代表类型 int 的 32 位整数。

- ~a 一元运算符，用于按位取反；这会将 a 的每个位从 1 变为 0 或从 0 变为 1。

```
~0b10101010 => 0b111111111111111111111111111101010111
~0 => 0b11111111111111111111111111111111
~0b11111111111111111111111111111111 => 0
~(-1) => 0
```

有用的是要记住，对于整数，‘~x + 1 等于 -x，而 ‘~x 等于 -x - 1。上面的最后一个示例以 -1 为 x 说明了这一点。

- a & b 用于按位“与”或“合取”的二元运算符。如果该位在 a 和 b 中都是 1，则结果中的该位为 1。

```
0b10101010 & 0b11001100 => 0b10001000
```

- a | b 用于按位“或”（“包含或”或“析取”）的二元运算符。如果该位在 a 或 b 中任一为 1，则结果中的该位为 1。

```
0b10101010 | 0b11001100 => 0b11101110
```

- a ^ b 用于按位“异或”（“排他或”）的二元运算符。如果该位在 a 和 b 中恰好有一个为 1，则结果中的该位为 1。

```
0b10101010 ^ 0b11001100 => 0b01100110
```

要理解这些运算符对有符号整数的影响，请记住，所有现代计算机都对负整数使用补码表示法（参见第 27.1 节 [整数表示]，第 190 页）。这意味着数字的最高位表示符号；负数为 1，正数为 0。在负数中，随着数字接近零，其他位中的值 *增加*，因此 0b111...111 是 -1，而 0b100...000 是可能的最小整数。

警告：C 为位运算二元运算符定义了优先级顺序，但你绝不应依赖它。你绝不应依赖位运算二元运算符与算术和移位二元运算符之间的优先级关系。其他程序员不记得这个优先级顺序，因此请始终使用括号来显式指定嵌套。

例如，假设 offset 是一个整数，用于指定表在共享内存中的偏移量，但其最低几位（LOWBITS 说明有多少位）是特殊标志。以下是如何仅获取该偏移量并将其添加到基地址的方法。

```
shared_mem_base + (offset & (-1 << LOWBITS))
```

得益于外层括号，我们不需要知道 ‘&’ 是否比 ‘+’ 优先级更高。得益于内层括号，我们不需要知道 ‘&’ 是否比 ‘<<’ 优先级更高。但我们可以依赖所有一元运算符的优先级都高于任何二元运算符，因此不需要在 ‘<<’ 的左操作数周围加括号。

## 7 赋值表达式

作为编程中的一般概念，*赋值* 是一种将新值存储到可存储值的位置的结构——例如，存储在变量中。这样的位置称为 *左值*（参见第 7.2 节 [左值]，第 31 页），因为它们是持有值的位置。

在 C 中，赋值是一个表达式，因为它有一个值；我们称其为 *赋值表达式*。简单的赋值如下所示

```
lvalue = value-to-store
```

我们说它将表达式 *要存储的值* 的值赋给位置 *左值*，或者说它将 *要存储的值* 存储在那里。你可以将 “lvalue” 中的 “=” 视为代表 “left”，因为这是你放在赋值运算符左侧的内容。

然而，这不是使用左值的唯一方式，也不是所有左值都可以被赋值。要在赋值的左侧使用左值，它必须是 *可修改的*。在 C 中，这意味着它未用类型限定符 `const` 声明（参见第 21.1 节 [const]，第 127 页）。

赋值表达式的值是存储新值后的 *左值* 的值。这意味着你可以在其他表达式中使用赋值。赋值运算符是右结合的，因此

```
x = y = z = 0;
```

等价于

```
x = (y = (z = 0));
```

这是它们结合的唯一有用方式；另一种方式，

```
(x = y) = z = 0;
```

将是无效的，因为像 `x = y` 这样的赋值表达式不有效作为左值。

> **警告：** 如果将赋值嵌套在另一个表达式中，请在其周围加上括号，除非它是条件表达式、逗号分隔的系列或另一个赋值。

### 7.1 简单赋值

一个 *简单赋值表达式* 计算右操作数的值并将其存储到左侧的左值中。以下是将 5 存储在 `i` 中的简单赋值表达式示例：

```
i = 5
```

我们说这是对变量 `i` 的 *赋值*，并且它 *将 5 赋给* `i`。它没有分号，因为它是一个表达式（因此有一个值）。在末尾添加分号会使其成为一个语句（参见第 19.1 节 [表达式语句]，第 102 页）。

以下是简单赋值表达式的另一个示例。其操作数并不简单，但此处进行的赋值类型是简单赋值。

```
x[foo()] = y + 6
```

涉及两种不同数值数据类型的简单赋值会（如果可能）将右操作数的值转换为左值的类型。它可以将任何数值类型转换为任何其他数值类型。

简单赋值也允许用于某些非数值类型：指针（参见第 14 章 [指针]，第 62 页）、结构体（参见第 15.13 节 [结构体赋值]，第 82 页）和联合体（参见第 15.14 节 [联合体]，第 83 页）。

警告：不允许对数组进行赋值，因为 C 中没有数组值；C 变量可以是数组，但这些数组不能作为整体操作。参见第 16.6 节 [C 数组的局限性]，第 94 页。有关赋值中使用的数据类型的完整规则，请参见第 24.2 节 [赋值类型转换]，第 154 页。

### 7.2 左值

标识持有值的内存空间的表达式称为 *左值*，因为它是可以持有值的位置。

标准的左值类型有：

- 一个变量。
- 使用一元 `*` 的指针解引用表达式（参见第 14.5 节 [指针解引用]，第 63 页）。
- 使用 `.` 的结构体字段引用（参见第 15 章 [结构体]，第 74 页），前提是结构体值是一个左值。
- 使用 `->` 的结构体字段引用。由于 `->` 隐含指针解引用，这始终是一个左值。
- 联合体备选引用（参见第 15.14 节 [联合体]，第 83 页），条件与结构体字段相同。
- 使用 `[` ... `]` 的数组元素引用，前提是数组是一个左值。

如果表达式的最外层操作是任何其他运算符，则该表达式不是左值。因此，变量 `x` 是左值，但 `x + 0` 不是，尽管这两个表达式计算出的值相同（假设 `x` 是一个数字）。

数组可以是左值（上述规则决定它是否为左值），但在表达式中使用数组会自动将其转换为指向第零个元素的指针。此转换的结果不是左值。因此，如果变量 `a` 是一个数组，你不能单独使用 `a` 作为赋值的左操作数。但你可以给 `a` 的一个元素赋值，例如 `a[0]`。由于 `a` 是左值，这也是一个左值。

### 7.3 修改赋值

你可以缩写常见的结构

```
lvalue = lvalue + expression
```

为

```
lvalue += expression
```

这称为 *修改赋值*。例如，

```
i = i + 5;
```

```
i += 5;
```

显示两个等价的语句。第一个使用简单赋值；第二个使用修改赋值。

修改赋值适用于任何二元算术运算符。例如，你可以这样从左值中减去某个值，

```
lvalue -= expression
```

或将其乘以某个量，如下所示，

```c
lvalue *= expression
```

或将其移位某个量，如下所示。

```c
lvalue <<= expression
lvalue >>= expression
```

在大多数情况下，此特性并未为语言增加新能力，但提供了实质性的便利。另外，当 `lvalue` 包含具有副作用的代码时，简单赋值会执行两次这些副作用，而修改性赋值仅执行一次。例如，

```c
x[foo ()] = x[foo ()] + 5;
```

会调用 `foo` 两次，并且每次可能返回不同的值。如果 `foo ()` 第一次返回 1，第二次返回 3，那么效果可能是将 `x[3]` 和 5 相加并将结果存储在 `x[1]` 中，或者将 `x[1]` 和 5 相加并将结果存储在 `x[3]` 中。我们不知道它会执行哪一种，因为 C 未指定哪次对 `foo` 的调用会先被计算。

这样的语句未定义良好，不应使用。

相比之下，

```c
x[foo ()] += 5;
```

定义良好：它仅调用 `foo` 一次以确定要调整的 `x` 中的哪个元素，并通过向该元素加 5 来对其进行调整。

### 7.4 自增和自减运算符

运算符 `++` 和 `--` 是 *自增* 和 *自减* 运算符。当用于数值时，它们加 1 或减 1。我们不将它们视为赋值，但它们等价于赋值。

将 `++` 或 `--` 用作前缀，置于 lvalue 之前，称为 *预自增* 或 *预自减*。这会加 1 或减 1，结果成为表达式的值。例如，

```c
#include <stdio.h> /* Declares printf. */

int
main (void)
{
  int i = 5;
  printf ("%d\n", i);
  printf ("%d\n", ++i);
  printf ("%d\n", i);
  return 0;
}
```

打印包含 5、6 和再次 6 的行。表达式 `++i` 将 `i` 从 5 递增到 6，值为 6，因此该行 `printf` 的输出显示 '6'。

或者使用 `--` 进行预自减，

```c
#include <stdio.h> /* Declares printf. */

int
main (void)
{
    int i = 5;
    printf ("%d\n", i);
    printf ("%d\n", --i);
    printf ("%d\n", i);
    return 0;
}
```

打印三行，分别包含 '5'、'4' 和再次 '4'。

### 7.5 后自增和后自减

将 `++` 或 `--` 放在 lvalue *之后* 会做一些奇特的事情：它直接从 lvalue 中取出值，然后对其递增或递减。因此，`i++` 的值与 `i` 的值相同，但 `i++` 也会*稍后*递增 `i`。这称为 *后自增* 或 *后自减*。

例如，

```c
#include <stdio.h> /* Declares printf. */

int
main (void)
{
    int i = 5;
    printf ("%d\n", i);
    printf ("%d\n", i++);
    printf ("%d\n", i);
    return 0;
}
```

打印包含 5、再次 5 和 6 的行。表达式 `i++` 的值为 5，即当时 `i` 的值，但它会*稍后*将 `i` 从 5 递增到 6。

“稍后”到底有多晚？编译器在决定这一点时有一定灵活性。规则是递增必须在下一个 *序列点* 之前发生；在简单情况下，这意味着在语句结束之前。参见第 10.3 节 [序列点]，第 44 页。

无论编译后的代码在哪里精确地递增 `i` 的值，关键在于 `i++` 的值是 `i` 在递增 *之前* 的值。

如果一元运算符位于后自增或后自减表达式之前，递增嵌套在内部：

```
-a++ is equivalent to -(a++)
```

这是唯一合理的顺序；`-a` 不是 lvalue，因此不能递增。

后自增最常见的用途是与数组一起使用。以下是使用后自增来访问数组的一个元素并为下一次访问推进索引的示例。将此与示例 `avg_of_double`（参见第 4.2 节 [数组示例]，第 14 页）进行比较，它几乎相同但不使用后自增。

```c
double
avg_of_double_alt (int length, double input_data[])
{
double sum = 0;
int i;

/* Fetch each element and add it into sum. */
for (i = 0; i < length;)
    /* Use the index i, then increment it. */
    sum += input_data[i++];

return sum / length;
}
```

### 7.6 陷阱：子表达式中的赋值

在 C 中，计算表达式各部分的顺序不是固定的。除少数特殊情况外，操作可以按任何顺序计算。如果表达式的一部分对 x 进行赋值，而另一部分使用 x，则结果是不可预测的，因为该使用可能在赋值之前或之后计算。

以下是歧义代码的示例：

```c
x = 20;
printf ("%d %d\n", x, x = 4);
```

如果第二个参数 x 在第三个参数 x = 4 之前计算，则第二个参数的值将是 20。如果按相反顺序计算，则第二个参数的值将是 4。

消除该代码歧义的一种方法是：

```c
y = 20;
printf ("%d %d\n", y, x = 4);
```

另一种方法，含义相反：

```c
x = 4;
printf ("%d %d\n", x, x);
```

此问题适用于所有类型的赋值，以及自增和自减运算符（它们等价于赋值）。有关此问题的更多信息，请参见第 10 章 [执行顺序]，第 43 页。

然而，在 if 条件或 while 测试中与逻辑运算符一起编写赋值可能很有用。请参见第 8.3 节 [逻辑与赋值]，第 37 页。

### 7.7 在单独语句中编写赋值

在 if 条件中编写赋值通常很方便，但这可能会降低程序的可读性。以下是应避免的示例：

```c
if (x = advance (x))
    ...
```

这里的想法是推进 x 并测试值是否非零。但是，读者可能会忽略它使用的是 '=' 而不是 '=='。事实上，在条件中本意是写 '==' 时却写成了 '=' 是一个常见错误，因此当 '=' 出现于暗示错误的方式时，GNU C 可以发出警告。

将赋值作为单独语句编写要清晰得多，如下所示：

```c
x = advance (x);
if (x != 0)
  ...
```

这明确表明 `x` 被赋予了一个新值。

另一种方法是使用逗号运算符（参见第 8.5 节 [逗号运算符]，第 38 页），如下所示：

```c
if (x = advance (x), x != 0)
  ...
```

然而，除非赋值非常短，否则将赋值放在单独语句中通常更清晰，因为它减少了嵌套。

## 8 执行控制表达式

本章描述了用于组合表达式以控制哪些表达式执行或其执行顺序的 C 运算符。

### 8.1 逻辑运算符

逻辑运算符组合真值，在 C 中通常表示为数字。任何具有数值的表达式都是有效的真值：零表示假，任何其他值表示真。指针类型作为真值也有意义；空指针（即零）表示假，非空指针表示真（参见第 14.2 节 [指针类型]，第 62 页）。逻辑运算符的值始终是 1 或 0，类型为 `int`（参见第 11.1 节 [整数类型]，第 46 页）。

逻辑运算符主要用于 `if` 语句的条件，或用于 `for` 语句或 `while` 语句的结束测试（参见第 19 章 [语句]，第 102 页）。但是，它们在允许整数值表达式的任何上下文中都是有效的。

```
'! exp'
```

用于逻辑“非”的一元运算符。如果 `exp` 为 0（假），则值为 1（真）；如果 `exp` 为非零（真），则值为 0（假）。

警告：如果 `exp` 不是 lvalue 或函数调用，则应在其周围加上括号。

```
'left && right'
```

逻辑“与”二元运算符计算 `left`，并在必要时计算 `right`。如果两个操作数都为真，则 `&&` 表达式的值为 1（即真）。否则，`&&` 表达式的值为 0（假）。如果 `left` 产生假值，则这决定了整体结果，因此不会计算 `right`。

```
'left || right'
```

逻辑“或”二元运算符计算 `left`，并在必要时计算 `right`。如果至少一个操作数为真，则 `||` 表达式的值为 1（即真）。否则，`||` 表达式的值为 0（假）。如果 `left` 产生真值，则这决定了整体结果，因此不会计算 `right`。

警告：切勿依赖 `&&` 和 `||` 的相对优先级。当一起使用它们时，始终使用括号明确指定它们的嵌套方式，如下所示：

```
if ((r != 0 && x % r == 0)
||
(s != 0 && x % s == 0))
```

### 8.2 逻辑运算符与比较

在逻辑运算符内部最常用的是比较。方便的是，`&&` 和 `||` 的优先级低于比较运算符和算术运算符，因此我们可以编写如下表达式而无需括号，并获得自然的嵌套：两个都必须为真的比较操作。

`if (r != 0 && x % r == 0)`

此示例还表明，如果左操作数为假，`&&` 保证跳过右操作数是有用的。因此，此代码永远不会尝试除以零。




这等价于：

```
if (r && x % r == 0)
```

布尔值本质上只是一个数字，因此将 r 用作布尔值是在测试它是否非零。但 r 作为表达式的含义并不是布尔值——它是一个用于除法的数字。因此，更好的风格是写出显式的 !r == 0。

这里还有另一种等价的写法：

```
if (! (r == 0) && x % r == 0)
```

这说明了一元 '!' 运算符，以及需要在其操作数周围加上括号。

### 8.3 逻辑运算符与赋值

在某些情况下，将赋值嵌套在条件中反而能让程序更易读。下面是一个使用假想类型 list（表示列表）的示例；它测试列表是否至少有两个链接，使用了假想函数：nonempty（如果参数是非空列表则为真），以及 list_next（从一个列表链接推进到下一个）。我们假设列表永远不是空指针，因此赋值表达式始终为“真。”

```
if (nonempty (list)
    && (temp1 = list_next (list))
    && nonempty (temp1)
    && (temp2 = list_next (temp1)))
    ... /* use temp1 and temp2 */
```

这里我们利用 '&&' 运算符，在 nonempty 返回“假”时避免执行其余代码。放置赋值的唯一自然位置是在这些调用之间。

可以将其重写为多条语句，但这可能会让代码变得更加臃肿。另一方面，当测试比这更复杂时，将其拆分为多条语句可能是为了清晰起见所必需的。

如果空列表是空指针，我们可以省略调用 nonempty：

```
if ((temp1 = list_next (list))
    && (temp2 = list_next (temp1)))
    ...
```

### 8.4 条件表达式

C 语言有一种条件表达式，用于从两个表达式中选择一个进行计算并获取其值。它的形式如下：

```
condition ? iftrue : iffalse
```

#### 8.4.1 条件运算符规则

第一个操作数 condition 应该是一个可以与零进行比较的值——一个数字或指针。如果它为真（非零），则条件表达式计算 iftrue，其值成为条件表达式的值。否则，条件表达式计算 iffalse，其值成为条件表达式的值。条件表达式始终只计算 iftrue 和 iffalse 中的一个，绝不会两者都计算。

例如：一个数字 `x` 的绝对值可以写成 `(x >= 0 ? x : -x)`。

**警告：** 条件表达式运算符的语法优先级相当低。除非条件表达式用作函数调用的参数，否则请在其周围加上括号。为了清晰起见，如果它跨越多行，请始终在其周围加上括号。

赋值运算符和逗号运算符（参见第 8.5 节 [逗号运算符]，第 38 页）的优先级低于条件表达式运算符，因此当它们出现在条件表达式内部时，请在其周围加上括号。参见第 10 章 [执行顺序]，第 43 页。

#### 8.4.2 条件运算符分支

我们称 `iftrue` 和 `iffalse` 为条件的 *分支*。

两个分支通常应具有相同的类型，但允许少数例外。如果它们都是数值类型，则条件表达式将两者都转换为它们的公共类型（参见第 24.5 节 [公共类型]，第 156 页）。

对于指针（参见第 14 章 [指针]，第 62 页），两个值可以是指向近乎兼容类型的指针（参见第 23 节 [兼容类型]，第 153 页）。在这种情况下，结果类型是一个类似的指针，其目标类型结合了两个分支的所有类型限定符（参见第 21 章 [类型限定符]，第 127 页）。

如果一个分支的类型是 `void *`，而另一个是指向对象（而非函数）的指针，则条件表达式将 `void *` 分支转换为另一个的类型。

如果一个分支是值为零的整数常量，而另一个是指针，则条件表达式将零转换为指针的类型。

在 GNU C 中，你可以在条件表达式中省略 `iftrue`。在这种情况下，如果 `condition` 非零，则其值在转换为公共类型后成为条件表达式的值。因此，

```
x ? : y
```

如果 `x` 非零，则其值为 `x`；否则，值为 `y`。

当 `condition` 有副作用时，省略 `iftrue` 很有用。在这种情况下，两次编写该表达式会执行两次副作用，但只编写一次则只执行一次。例如，假设函数 `next_element` 将指针变量推进到列表中的下一个元素并返回新指针，

```
next_element () ? : default_pointer
```

这是一种推进指针并在其非空时使用其新值，否则使用 `default_pointer` 的方法。我们不能这样做，

```
next_element () ? next_element () : default_pointer
```

因为这会将指针第二次推进。

### 8.5 逗号运算符

逗号运算符表示表达式的顺序执行。逗号表达式的值来自序列中的最后一个表达式；前面的表达式仅为了其副作用而计算。它的形式如下：

```
exp1, exp2 ...
```

你可以通过在表达式之间插入逗号，以这种方式将任意数量的表达式组合在一起。

#### 8.5.1 逗号运算符的用途

使用逗号，你可以将多个表达式放入只需要一个表达式的位置——例如，在 `for` 语句的头部。这条语句

```
for (i = 0, j = 10, k = 20; i < n; i++)
```

包含三个赋值表达式，用于初始化 i、j 和 k。`for` 的语法要求初始化只有一个表达式；要包含三个赋值，我们使用逗号将它们捆绑成一个更大的表达式 `i = 0, j = 10, k = 20`。这种技术在循环推进表达式中也很有用，即 `for` 括号内的最后一个表达式。

在 `for` 语句和 `while` 语句（参见第 19.6 节 [循环语句]，第 104 页）中，逗号提供了一种在循环退出测试之前执行某些副作用的方法。例如，

```
while (printf ("At the test, x = %d\n", x), x != 0)
```

#### 8.5.2 逗号运算符的规范使用

始终在一系列逗号运算符周围加上括号，除非它位于表达式语句的顶层，或位于 `if`、`for`、`while` 或 `switch` 语句的括号内（参见第 19 章 [语句]，第 102 页）。例如，在

```
for (i = 0, j = 10, k = 20; i < n; i++)
```

赋值之间的逗号很清晰，因为它们位于括号和分号之间。

函数调用中的参数也用逗号分隔，但这不是逗号运算符的一个实例。请注意下面两者的区别：

```
foo (4, 5, 6)
```

它向 foo 传递三个参数，而

```
foo ((4, 5, 6))
```

它使用逗号运算符并只传递一个参数（值为 6）。

警告：除非能让代码更易读，否则不要在函数参数周围使用逗号运算符。如果这样做，请不要将另一个参数的一部分放在同一行上。相反，请添加换行，以便更容易看到逗号运算符周围的括号，如下所示，

```
foo ((mumble (x, y), frob (z)), *p)
```

#### 8.5.3 不应使用逗号运算符的情况

你可以在任何子表达式中使用逗号，但在大多数情况下，这只会让代码变得令人困惑，将逗号分隔表达式中除最后一个以外的所有表达式提升到更高层级会更清晰。因此，不要这样写：

```
x = (y += 4, 8);
```

写成这样会清晰得多：

```
y += 4, x = 8;
```

或者这样：

```
y += 4;
x = 8;
```

只有在没有涉及多条语句的更清晰替代方案的情况下才使用逗号。

相比之下，在宏定义的展开中使用逗号请毫不犹豫。在这种情况下，代码清晰度的权衡有所不同，因为宏的 *使用* 可能会极大地提高整体清晰度，以至于宏 *定义* 的丑陋是付出的微小代价。参见第 26.5 节 [宏]，第 166 页。





## 9 二元运算符语法

二元运算符是指接受两个操作数的运算符，一个在左边，一个在右边。

C 中的所有二元运算符在语法上都是左结合的。这意味着 `a op b op c` 表示 `(a op b) op c`。但是，你不应在没有括号的情况下以这种方式重复的唯一运算符是 `'+'`、`'-'`、`'*'` 和 `'/'`，因为代数中这些情况是明确的。因此，编写 `a + b + c` 或 `a - b - c` 是可以的，但绝不要编写 `a == b == c` 或 `a % b % c`。对于那些运算符，请使用显式括号来显示操作如何嵌套。

每个 C 运算符都有一个 *优先级*，即它在各种运算符的语法顺序中的等级。优先级最高的运算符首先获取相邻的操作数；这些表达式随后成为较低优先级运算符的操作数。

C 中运算符的优先级顺序已完全指定，因此任何操作组合都会导致明确定义的嵌套。我们在此仅陈述完整优先级顺序的一部分，因为 C 代码依赖于其他情况是不良实践。对于本章未指定的情况，请始终使用括号使嵌套显式化。¹

¹ 理查德·斯托曼的个人备注：我编写 GCC 时，除了这里陈述的内容外，不记得任何关于 C 优先级顺序的信息。我研究了完整的优先级表来编写解析器，并立即又忘记了。如果你需要查找完整的优先级顺序来理解某些 C 代码，请添加足够的括号，以便其他人不需要这样做。

你可以依赖优先级顺序的这个子序列（从最高优先级到最低优先级）：

- 1. 后缀操作：访问字段或备选（`'.'` 和 `'->'`）、数组下标、函数调用和一元后缀运算符。
- 2. 一元前缀运算符。
- 3. 乘法、除法和取余（它们具有相同的优先级）。
- 4. 加法和减法（它们具有相同的优先级）。
- 5. 比较——但要小心！
- 6. 逻辑运算符 `'&&'` 和 `'||'`——但要小心！
- 7. 带有 `'?'` 和 `':'` 的条件表达式。
- 8. 赋值。
- 9. 顺序执行（逗号运算符，`','`）。

上述列表中的两行说了“但要小心！”这意味着该行涵盖优先级有细微差别的运算符。永远不要依赖 C 的语法来决定两个比较如何嵌套；相反，请始终使用括号来指定它们的嵌套。

你可以让多个 `'&&'` 运算符结合，或多个 `'||'` 运算符结合，但请始终使用括号来显示 `'&&'` 和 `'||'` 如何相互嵌套。参见第 8.1 节 [逻辑运算符]，第 36 页。

代码可以依赖的另一个优先级顺序如下：

- 1. 一元后缀运算符。
- 2. 位运算和移位运算符——但要小心！
- 3. 带有 `'?'` 和 `':'` 的条件表达式。

位运算和移位运算符的注意事项与逻辑运算符类似：你可以让同一位运算符的多次使用结合，但请始终使用括号来控制不同运算符的嵌套。

这些列表未指定第二列表中的位运算和移位运算符与第一列表中条件表达式之上的二元运算符之间的任何优先级顺序。当它们一起出现时，请对它们加括号。参见第 6.8 节 [位运算]，第 28 页。

## 10 执行顺序

C 程序的执行顺序并不总是显而易见，也不一定可预测。本章描述了你可以依赖的内容。

### 10.1 操作数重排

C 语言不一定按照操作在代码中出现的顺序执行表达式中的操作。例如，在这个表达式中，

```
foo () + bar ()
```

foo 可能先被调用，或者 bar 可能先被调用。如果 foo 更新了一个数据而 bar 使用该数据，结果可能不可预测。

子表达式不可预测的计算顺序也会产生影响，当其中一个包含赋值时。我们已经看到了这个糟糕代码的示例，

```
x = 20;
printf ("%d %d\n", x, x = 4);
```

其中第二个参数 x 的值取决于它是在第三个参数中的赋值之前还是之后计算，会有不同的值。

### 10.2 结合性和顺序

结合性二元运算符（例如 +）在重复使用时可以组合任意数量的操作数。操作数的值可以按任何顺序计算。

如果值是整数且可以忽略溢出，则可以按任何顺序组合它们。因此，给定四个返回 unsigned int 的函数，像这里这样调用它们并将结果相加，

```
(foo () + bar ()) + (baz () + quux ())
```

可以按任何顺序相加结果。

相比之下，有符号整数的算术（溢出有意义）并不总是具有结合性（参见第 6.3 节 [整数溢出]，第 23 页）。因此，加法必须按照指定的顺序执行，遵守括号和左结合性。这意味着先计算 (foo () + bar ()) 和 (baz () + quux ())（任一顺序），然后将两者相加。

同样的情况也适用于浮点值的算术，因为它也不是真正具有结合性的。但是，GCC 选项 -funsafe-math-optimizations 允许编译器在结合性操作（在精确数学中具有结合性）组合多个操作数时更改计算顺序。该选项在编译模块时生效（参见第 29 章 [编译]，第 210 页）。更改结合顺序可以使程序对浮点操作进行流水线处理。

在所有这些情况下，四个函数调用可以按任何顺序执行。这没有对错之分。

### 10.3 序列点

代码中有一些点，C 对操作顺序做出了有限的保证。这些点称为序列点。它们出现在以下位置：

- 在完整表达式的末尾；也就是说，不是较大表达式一部分的表达式。该表达式指定的所有副作用在执行移至后续代码之前都会执行。

- 在某些运算符的第一个操作数末尾：‘,’、‘&&’、‘||’ 和 ‘?:’。该表达式指定的所有副作用在执行下一个操作数之前都会执行。

函数调用中分隔参数的逗号不是逗号运算符，并且不会创建序列点。函数参数的规则与操作数的规则不同（参见第 10.5 节 [操作数顺序]，第 45 页）。

- 在调用函数之前。参数表达式指定的所有副作用在调用函数之前都会执行。

如果要调用的函数不是常量——也就是说，如果它是由表达式计算的——该表达式中的所有副作用在调用函数之前都会执行。

序列点强加的顺序局部适用于有限范围的代码，如上述每种情况所述。例如，逗号运算符强加的顺序不适用于该逗号运算符操作数之外的代码。因此，在这个代码中，

```
(x = 5, foo(x)) + x * x
```

逗号运算符的序列点将 x = 5 排在 foo(x) 之前，但 x * x 可能在它们之前或之后计算。

### 10.4 后自增和顺序

后自增和后自减操作（参见第 7.5 节 [后自增/后自减]，第 33 页）的顺序要求比较宽松：这些副作用必须“稍后”发生，即在下一个序列点之前。这仍然留下了各种产生不同结果的顺序的空间。在这个表达式中，

```
z = x++ - foo()
```

无法预测 x 是在调用函数 foo 之前还是之后递增。如果 foo 引用 x，它可能会看到旧值，也可能会看到递增后的值。

在这个奇怪的表达式中，

```
x = x++
```

x 肯定会被递增，但递增后的值可能会被旧值替换。这是因为递增和赋值可以按任何顺序发生。如果 x 的递增发生在对 x 的赋值之后，递增后的值将保持原位。但如果递增先发生，赋值会将尚未递增的值放回 x 中，因此整个表达式将使 x 保持不变。

结论：避免此类表达式。使用后自增和后自减时，要小心，确保你使用的特定表达式在执行顺序上不是歧义的。





### 10.5 操作数的顺序

操作数和参数可以按任何顺序计算，但在 GNU C 中这种混合计算是有限制的：

- 二元算术运算符的操作数可以按任一顺序计算，但不能混合：其中一个必须先计算，然后再计算另一个。在先计算的操作数中的任何副作用都会在另一个操作数被计算之前执行。

- 这也适用于赋值运算符，但在简单赋值中，左操作数的先前值未被使用。

- 函数调用中的参数可以按任何顺序计算，但不能混合。因此，一个参数被完全计算，然后是另一个，依此类推，直到全部完成。一个参数中的任何副作用都会在另一个参数的计算开始之前执行。

这些规则不涵盖由后自增和后自减运算符引起的副作用——那些可以推迟到下一个序列点。

如果你想吹毛求疵，事实是 GCC 可以以许多其他方式重新排序计算，只要它不改变程序运行的结果。然而，由于它不改变程序运行的结果，这可以忽略不计，除非你关心其他进程在不同时间看到的某些变量的值。在这些情况下，你应该使用 `volatile` 来防止会导致它们行为奇怪的优化。参见第 21.2 节 [volatile]，第 128 页。

### 10.6 优化与顺序

序列点限制了编译器任意重新排序操作的自由，但如果编译器得出结论认为这不会改变结果，优化仍然可以重新排序它们。因此，在这段代码中，

```
x++;
y = z;
x++;
```

每条语句后都有一个序列点，因此代码应该在赋值给 `y` 之前和之后各递增一次 `x`。然而，递增 `x` 对 `y` 或 `z` 没有影响，设置 `y` 也不能影响 `x`，因此代码可以优化为：

```
y = z;
x += 2;
```

通常这除了让程序运行得更快之外没有其他影响。但存在特殊情况，由于编译器无法得知的事情（例如共享内存），这可能会引起麻烦。为了在这些地方限制优化，请使用 `volatile` 类型限定符（参见第 21.2 节 [volatile]，第 128 页）。

## 11 原始数据类型

本章描述了 C 的所有原始数据类型——即所有不是由其他类型构建的数据类型。它们包括我们已经介绍过的 int 和 double 类型。

这些类型都由字节组成（参见第 3 章 [存储]，第 12 页）。

### 11.1 整数数据类型

这里我们描述所有整数类型及其基本特征。有关位级整数数据表示和算术的更多信息，请参见第 27 章 [深入整数]，第 190 页。

#### 11.1.1 基本整数

C 中的整数数据类型可以是有符号或无符号。无符号类型只能表示正数和零。有符号类型可以表示正数和负数，范围在零的两侧几乎均匀分布。

除了有符号性之外，整数数据类型在大小上也有所不同：它们有多长（多少字节）。大小决定了该类型可以容纳的整数值范围。

以下是有符号整数数据类型列表，以及它们在大多数计算机上的大小。每个类型都有对应的无符号类型；请参见第 11.1.2 节 [有符号和无符号类型]，第 46 页。

- **signed char** 一个字节（8 位）。这种整数类型主要用于表示字符的整数，通常作为数组元素或其他数据结构的字段。
- **short int** 两个字节（16 位）。
- **int** 四个字节（32 位）。
- **long int** 四个字节（32 位）或八个字节（64 位），取决于平台。通常在 32 位计算机上为 32 位，在 64 位计算机上为 64 位，但也有例外。
- **long long int** 八个字节（64 位）。在 1980 年代 GNU C 中受支持，并作为 ISO C99 的一部分纳入标准 C。

使用 long 或 short 时可以省略 int。这无害且符合惯例。

#### 11.1.2 有符号和无符号类型

无符号整数类型只能表示正数和零。有符号类型可以表示正数和负数，范围在零的两侧几乎均匀分布。例如，unsigned char 保存 0 到 255 之间的数字（在大多数计算机上），而 signed char 保存 -128 到 127 之间的数字。这些类型各保存 256 个不同的可能值，因为它们都是 8 位宽。

在类型关键字前写 signed 或 unsigned 以指定有符号或无符号类型。但是，除了 `char` 之外的整数类型默认是有符号的；对它们来说，`signed` 是无操作。

普通 `char` 可能是有符号或无符号的；这取决于编译器、所使用的机器及其操作系统。

在许多程序中，`char` 是否有符号并无区别。当这很重要时，不要碰运气；请写 `signed char` 或 `unsigned char`。

#### 11.1.3 窄整数

比 `int` 窄的类型很少用于普通变量——我们改为将它们声明为 `int`。这是因为 C 会将这些窄类型转换为 `int` 以进行任何算术运算。例如，没有理由将局部变量声明为 `char`。

特别是，如果值确实是一个字符，你应该将变量声明为 `int`。而不是 `char`。使用这种窄类型可能会强制编译器截断值以进行转换，这是一种浪费。此外，有些函数返回字符值或 -1 表示“没有字符”。使用 `int` 可以通过符号将 -1 与字符区分开来。

```
signed char ac[1000]; /* 1000 bytes */
short as[1000]; /* 2000 bytes */
int ai[1000]; /* 4000 bytes */
long long all[1000]; /* 8000 bytes */
```

此外，字符串必须由 `char` 组成，因为所有标准库字符串函数都期望这样。因此，数组 `ac` 可以用作字符串，但其他数组不能。

#### 11.1.4 整数类型之间的转换

C 在许多情况下会隐式转换整数类型。每当窄整数类型 `char` 和 `short` 用于算术运算时，它们都会被转换为 `int`。将新值赋给整数变量（或其他左值）会将值转换为变量的类型。

你也可以使用 `cast` 运算符显式地将一种整数类型转换为另一种。请参见第 24.1 节 [显式类型转换]，第 154 页。

转换为更宽类型的过程很简单：值保持不变。唯一的例外是将负值（显然是在有符号类型中）转换为更宽的无符号类型。在这种情况下，结果是一个具有相同位的正值（参见第 27 章 [深入整数]，第 190 页）。

转换为更窄类型，也称为 _截断_，涉及丢弃值的一些位。这不被视为溢出（参见第 6.3 节 [整数溢出]，第 23 页），因为丢失有效位是截断的正常结果。同样适用于相同宽度的有符号和无符号类型之间的转换。

¹ 理查德·斯托曼的个人笔记：和黑客们在一家鱼餐厅吃饭，我点了北极红点鲑。当我的餐点送到时，我注意到厨师没有在上面签名。于是我抱怨道：“这个 char 是无符号的——我要的是有符号的 char！”或者，如果我想得足够快，我本会这么说。

有关赋值转换的更多信息，请参见第 24.2 节 [赋值类型转换]，第 154 页。有关算术转换，请参见第 24.3 节 [参数提升]，第 155 页。

#### 11.1.5 布尔类型

无符号整数类型 `bool` 保存真值：其可能值为 0 和 1。将任何非零值转换为 `bool` 会得到 1。例如：

```
bool a = 0;
bool b = 1;
bool c = 4; /* Stores the value 1 in c. */
```

与 `int` 不同，`bool` 不是关键字。它在头文件 `stdbool.h` 中定义。

#### 11.1.6 整数变体

C 的整数类型有标准的 _名称_，但它们 _意味着_ 什么取决于所使用的平台类型：哪种计算机、哪种操作系统和哪种编译器。它甚至可能取决于所使用的编译器选项。

普通 `char` 可能是有符号或无符号的；这也取决于平台。即使对于 GNU C，也没有一般规则。

理论上，所有整数类型的大小都可能不同。`char` 在 C 中始终被视为一个“字节”，但不一定是 8 位字节；在某些平台上它可能超过 8 位。ISO C 仅规定这些类型中没有一个比第 11.1.1 节 [基本整数] 列表中位于其上方的类型更窄，并且 `short` 至少有 16 位。

将来 GNU C 可能会支持 `int` 长度为 64 位的平台。然而，在实践中，在当今的真实计算机上，变化很小；你可以依赖之前给出的表格（参见第 11.1.1 节 [基本整数]，第 46 页）。

要完全确定整数类型的大小，请使用类型 `int16_t`、`int32_t` 和 `int64_t`。它们对应的无符号类型在前面加 'u'：`uint16_t`、`uint32_t` 和 `uint64_t`。要定义所有这些类型，请包含头文件 `stdint.h`。

GNU C 编译器可以为某些使用两个字节作为 `int` 的嵌入式控制器进行编译。在某些控制器上，`int` 只是一个“字节”，`short int` 也是——但那个“字节”可能包含 16 位甚至 32 位。这些处理器无法支持普通操作系统（它们可能有自己的专用操作系统），大多数 C 程序也不试图支持它们。

### 11.2 浮点数据类型

浮点数是科学计数法的二进制类比：在内部，它将一个数表示为一个分数和一个二进制指数；该值是该分数乘以指定的 2 的幂。（C 标准名义上允许其他基数，但在 GNU C 中基数始终是 2。）

例如，要表示 6，分数将是 0.75，指数将是 3；它们共同代表值 0.75 * 2^3，即 0.75 * 8。值 1.5 将使用 0.75 作为分数和 1 作为指数。值 0.75 将使用 0.75 作为分数和 0 作为指数。值 0.375 将使用 0.75 作为分数和 -1 作为指数。





这些二进制指数被机器指令使用。如果你愿意，可以用十六进制这样写浮点常量；但通常我们用十进制（基数10）写浮点数。参见第12.3节 [浮点常量]，第53页。

C 有三种浮点数据类型：

`double` “双精度”浮点，使用64位。这是常规浮点类型，现代计算机通常使用此类型或某些更宽的类型进行浮点运算。除非有特殊理由不这样做，否则这是浮点值应使用的类型。

`float` “单精度”浮点，使用32位。当不需要 `double` 的完整精度时，它可用于存储在结构体和数组中的浮点值，以节省空间。此外，单精度算术在某些计算机上更快，偶尔这很有用。但并不常见——大多数程序不使用类型 `float`。

如果 `float` 是我们用于大多数浮点值的类型名称，C 会更简洁；但出于历史原因，情况并非如此。

`long double` “扩展精度”浮点是80位或128位精度，取决于所使用的机器。在某些没有比 `double` 更宽的浮点格式的机器上，这等同于 `double`。

浮点算术涉及许多微妙的问题。更多信息请参见第28节 [深入理解浮点]，第192页。

### 11.3 复数数据类型

复数可以同时包含实部和虚部。上面介绍的数值常量具有实数值。虚数值常量是一个普通的实数值常量，后跟 ‘`i`’。

要将数值变量声明为复数，请使用 `_Complex` 关键字。2 标准 C 复数数据类型是浮点类型，

```
_Complex float foo;
_Complex double bar;
_Complex long double quux;
```

但 GNU C 也支持整数复数类型。

由于 `_Complex` 与 `float`、`double` 和 `long` 一样是关键字，关键字可以按任何顺序出现，但上面所示的顺序似乎最合理。

GNU C 支持复数常量；例如，`4.0 + 3.0i` 的值为 4 + 3i，类型为 `_Complex double`。参见第12.4节 [虚数常量]，第54页。

要提取数字的实部和虚部，GNU C 提供了 `__real__` 和 `__imag__`。

```
_Complex double foo = 4.0 + 3.0i;
double a = __real__ foo; /* a is now 4.0. */
double b = __imag__ foo; /* b is now 3.0. */
```

标准 C 不包含关键字，而是依赖 complex.h 中定义的函数来访问复数的实部和虚部：crealf、creal 和 creall 分别提取 float、double 或 long double 复数的实部；cimagf、cimag 和 cimagl 提取虚部。

GNU C 还将 “~” 定义为复数共轭运算符，即对复数的虚部取反：

```
_Complex double foo = 4.0 + 3.0i;
_Complex double bar = ~foo; /* bar is now 4 - 3i. */
```

为了与标准 C 兼容，可以使用相应的库函数：conjf、conj 或 conjl。

### 11.4 void 类型

数据类型 void 是一个伪类型——它不允许任何操作。它实际上意味着“没有任何值”。当函数不打算返回值时，我们将其返回类型写为 void。然后该函数中的 return 语句不应指定值（参见第19.5节 [return 语句]，第104页）。以下是一个示例：

```
void
print_if_positive (double x, double y)
{
 if (x <= 0)
 return;
 if (y <= 0)
 return;
 printf ("Next point is (%f,%f)\\n", x, y);
}
```

返回 void 的函数可比作某些其他语言（例如 Fortran 和 Pascal）所称的“过程”而非“函数”。

### 11.5 其他数据类型

除了原始类型之外，C 提供了多种构造新数据类型的方法。例如，你可以定义指针，即表示其他数据地址的值（参见第14章 [指针]，第62页）。你可以像许多其他语言一样定义结构体（参见第15章 [结构体]，第74页），以及联合体，它们定义了解释同一内存空间内容的多种方式（参见第15.14节 [联合体]，第83页）。枚举是命名整数代码的集合（参见第17章 [枚举类型]，第98页）。

C 中的数组类型用于为对象分配空间，但 C 不允许将数组值作为整体进行操作。参见第16章 [数组]，第91页。

### 11.6 类型说明符

某些 C 构造需要一种方式来指定特定数据类型，而不依赖于任何具有该类型的特定变量或表达式。实现此目的的方式是使用类型说明符。需要类型说明符的构造包括强制类型转换（参见第24.1节 [显式类型转换]，第154页）和 sizeof（参见第13章 [类型大小]，第60页）。

我们还使用类型说明符来讨论 C 中值的类型，因此你将在本手册中看到许多类型说明符。当我们说“该值具有类型 int”时，int 是一个类型说明符。

要为任何类型创建说明符，请想象该类型的变量声明，然后删除变量名和最后的分号。

例如，要说明全字整数的类型，我们从具有该类型的变量 foo 的声明开始，即：

```
int foo;
```

然后我们删除变量名 foo 和分号，剩下 int——即此类声明中使用的关键字。因此，此类型的类型说明符是 int。

长无符号整数呢？从声明

```
unsigned long int foo;
```

我们确定说明符是 unsigned long int。

按照此过程，任何原始类型的说明符只是在声明中指定该类型的关键字集合。结构体、联合体和枚举等复合类型也是如此。

指针类型的说明符确实遵循删除变量名和分号的规则，但结果并不那么简单。参见第14.4节 [指针类型说明符]，第63页，作为指针章节的一部分。参见第16.4节 [数组类型说明符]，第93页，了解数组类型的说明符。

要理解说明符代表什么类型，请想象将变量名插入说明符的适当位置以形成有效声明。该变量会被声明为什么类型？这就是说明符所指定的类型。

## 12 常量

一个 *常量* 是通过显式表示所需值来代表特定值的表达式。C 允许数字、字符和字符串常量。我们在示例中已经见过数值和字符串常量。

### 12.1 整数常量

整数常量由一个指定值的数字组成，后面可选地跟有用于指定数据类型的后缀字母。

最简单的整数常量是用基数10（十进制）写的数字，例如 5、77 和 403。十进制常量不能以字符 '0'（零）开头，因为这会使常量成为八进制。

你可以通过在开头加上减号来获得负整数常量的效果。从语法上讲，这是一个算术表达式而非常量，但它的行为就像真正的常量一样。

整数常量也可以用八进制（基数8）、十六进制（基数16）或二进制（基数2）写成。八进制常量以字符 '0'（零）开头，后跟任意数量的八进制数字（'0' 到 '7'）：

```
0     // zero
077   // 63
0403  // 259
```

严格来说，常量 0 是一个八进制常量，但我们可以将其视为十进制；无论哪种方式，其值都相同。

十六进制常量以 '0x'（大写或小写）开头，后跟十六进制数字（'0' 到 '9'，以及大写或小写的 'a' 到 'f'）：

```
0xff     // 255
0XA0     // 160
0xffFF   // 65535
```

二进制常量以 '0b'（大写或小写）开头，后跟位（每个由字符 '0' 或 '1' 表示）：

```
0b101   // 5
```

二进制常量是 GNU C 扩展，不是 C 标准的一部分。

有时在整数常量后需要一个空格，以避免与后续标记产生词法混淆。参见第12.5节 [无效数字]，第55页。

### 12.2 整数常量数据类型

整数常量的类型通常是 int，如果值适合该类型，但以下是完整规则。整数常量的类型是该序列中第一个能够正确表示该值的类型，

- 1. int
- 2. unsigned int
- 3. long int





- 4. unsigned long int
- 5. long long int
- 6. unsigned long long int

并且不被以下规则排除。

如果常数的后缀为 'l' 或 'L'，则排除前两种类型（非长整型）。

如果常数的后缀为 'll' 或 'LL'，则排除前四种类型（非长长整型）。

如果常数的后缀为 'u' 或 'U'，则排除有符号类型。

否则，如果常数是十进制（不是二进制、八进制或十六进制），则排除无符号类型。

以下是一些后缀示例。

```
3000000000u // three billion as unsigned int.
0LL // zero as a long long int.
04031 // 259 as a long int.
```

整数常数中的后缀很少使用。当精确类型很重要时，显式转换更清晰（参见第24.1节 [显式类型转换]，第154页）。

参见第11.1节 [整数类型]，第46页。

### 12.3 浮点常数

浮点常数必须包含小数点、十的指数或两者兼有；这使其区别于整数常数。

要指示指数，请写 'e' 或 'E'。指数值紧随其后。它始终写作十进制数；可以选择以符号开头。指数 n 表示将常数的值乘以十的 n 次方。

因此，'1500.0'、'15e2'、'15e+2'、'15.0e2'、'1.5e+3'、'.15e4' 和 '15000e-1' 是写值为 1500 的浮点常数的六种方式。原则上它们都等价。

以下是带小数点的更多示例：

```
1.0
1000.
3.14159
.05
.0005
```

对于每个示例，以下是用指数写出的一些等价常数：

```
1e0, 1.0000e0
100e1, 100e+1, 100E+1, 1e3, 10000e-1
3.14159e0
5e-2, .0005e+2, 5E-2, .005E2
.05e-2
```

浮点常数通常具有 double 类型。可以通过在末尾添加 'f' 或 'F' 强制其为 float 类型。例如，

```
3.14159f
3.14159E0f
1000.f
100E1F
.0005f
.05e-2f
```

同样，末尾的 'l' 或 'L' 强制常数为 `long double` 类型。

可以在十六进制浮点常数中使用指数，但由于 'e' 会被解释为十六进制数字，字符 'p' 或 'P'（表示 'power'）用于指示指数。

十六进制浮点常数中的指数是一个可选带符号的十进制整数，指定要乘到该数中的 2 的幂（*不是* 10 或 16)。

以下是一些示例：

```
0xAp2 // 40 in decimal
0xAp-1 // 5 in decimal
0x2.0Bp4 // 32.6875 decimal
0xE.2p3 // 113 decimal
0x123.ABCp0 // 291.6708984375 in decimal
0x123.ABCp4 // 4666.734375 in decimal
0x100p-8 // 1
0x10p-4 // 1
0x1p+4 // 16
0x1p+8 // 256
```

参见第11.2节 [浮点数据类型]，第48页。

### 12.4 虚数常数

复数由实部加虚部组成。（如果某部分为零，可以省略。）本节解释如何编写带有虚值的数值常数。通过将这些与普通实值数值常数相加，我们可以创建具有复值的常数。

编写虚数常数的简单方法是将后缀 'i' 或 'I'，或 'j' 或 'J' 附加到整数或浮点常数上。例如，`2.5fi` 具有类型 `_Complex float`，而 `3i` 具有类型 `_Complex int`。这四种可选的后缀字母都等价。

编写虚数常数的另一种方法是将实常数乘以 `_Complex_I`，它表示虚数 i。标准 C 不支持使用 'i' 或 'j' 作为后缀，因此需要这种笨拙的方法。

要编写具有非零实部和非零虚部的复常数，请分别写出两者并将它们相加，如下所示：

```
4.0 + 3.0i
```

这将得到值 4 + 3i，类型为 `_Complex double`。

这样的求和可以包含多个实常数，也可以不包含。同样，它可以包含多个虚常数，也可以不包含。例如：

```
_Complex double foo, bar, quux;
```

```
foo = 2.0i + 4.0 + 3.0i; /* Imaginary part is 5.0. */
bar = 4.0 + 12.0; /* Imaginary part is 0.0. */
quux = 3.0i + 15.0i; /* Real part is 0.0. */
```

参见第11.3节 [复数数据类型]，第49页。

### 12.5 无效数字

一些看似数字但并非真正有效的数值常数的结构，在预处理指令中被视为数字。如果这些结构出现在预处理之外，则是错误的。参见第26.3节 [预处理标记]，第160页。

有时我们需要插入空格来分隔标记，以免它们被合并为单个类数字结构。例如，0xE+12 是一个不是有效数值常数的预处理数字，因此是语法错误。如果我们想要的三个标记是 0xE + 12，则必须插入两个空格作为分隔符。

### 12.6 字符常数

字符常数用单引号编写，如 'c'。在最简单的情况下，c 是常数应表示的单个 ASCII 字符。该常数的类型为 int，其值是该字符的字符码。例如，'a' 表示字母 'a' 的字符码：97。

要在字符常数中放入 ' 字符（单引号），请用反斜杠 ('\') 对其进行转义。这个字符常数看起来如 '\''. 这里的反斜杠字符充当转义字符，以 '\' 开头的这样的序列称为转义序列。

要在字符常数中放入 '\' 字符（反斜杠），请用 '\'（另一个反斜杠）对其进行转义。这个字符常数看起来如 '\\'。

以下是字符常数中表示特定字符的所有转义序列。显示的数值是相应的 ASCII 字符码，以十进制数表示。

| 转义序列 | 值 | 描述 |
| :--- | :--- | :--- |
| `\a` | 7 | /* 警报, CTRL-g */ |
| `\b` | 8 | /* 退格, BS, CTRL-h */ |
| `\t` | 9 | /* 制表符, TAB, CTRL-i */ |
| `\n` | 10 | /* 换行, CTRL-j */ |
| `\v` | 11 | /* 垂直制表符, CTRL-k */ |
| `\f` | 12 | /* 换页, CTRL-l */ |
| `\r` | 13 | /* 回车, RET, CTRL-m */ |
| `\e` | 27 | /* 转义字符, ESC, CTRL-[ */ |
| `\\` | 92 | /* 反斜杠字符, \ */ |
| `\'` | 39 | /* 单引号字符, ' */ |
| `\"` | 34 | /* 双引号字符, " */ |
| `\?` | 63 | /* 问号, ? */ |

'\e' 是 GNU C 扩展；要坚持使用标准 C，请写 '\33'。（'反斜杠' 后面的数字是八进制。）要使用十进制指定字符常数，请使用强制转换；例如，(unsigned char) 27。

你也可以将八进制和十六进制字符码写为 '\octalcode' 或 '\xhexcode'。这里不支持十进制，因此八进制代码不需要以 '0' 开头。

字符常数的值具有 int 类型。但是，字符码最初被视为 char 值，然后转换为 int。如果字符码大于 127（八进制中的 0177），在 char 类型为 8 位且有符号的平台上，生成的 int 可能为负。

### 12.7 字符串常数

字符串常数表示一系列字符。用 "" 开头和结尾引用它；中间是字符串的内容，特殊字符如 "\n"、"\"" 以及内容中的换行符在字符串常数中的作用与字符常数相同。在字符串常数中，"" 不需要加引号。

字符串常数定义一个字符数组，包含指定字符后跟空字符（代码 0）。使用字符串常数等同于使用带有这些内容的数组名。在简单情况下，即没有反斜杠转义序列时，字符串常数的字节长度比其中写入的字符数多 1。

与 C 中任何数组一样，在表达式中使用字符串常数会将数组转换为指向数组第零个元素（参见第16.1节 [访问数组元素]，第91页）的指针（参见第14章 [指针]，第62页）。该指针的类型为 char *，因为它指向类型为 char 数组的元素。char * 是指针类型的类型指示符示例（参见第14.4节 [指针类型指示符]，第63页）。该类型通常用于字符串，而不仅仅是程序中表达为常数的字符串。

因此，字符串常数 "Foo!" 几乎等同于声明如下数组

```
char string_array_1[] = {'F', 'o', 'o', '!', '\0' };
```

然后在程序中使用 string_array_1。然而，有两个区别：

- 字符串常数不为数组定义名称。
- 字符串常数可能存储在内存的只读区域。

字符串常数的文本中不允许换行。此禁令的动机是捕获遗漏结束 "" 的错误。要在常量字符串中放入换行，请在字符串常数中将其写为 \n。

字符串常数内源代码中的真正空字符会导致警告。要在字符串常数中间放入空字符，请写 \0 或 \000。

连续的字符串常数实际上会被连接。因此，

```
"Foo" "o!" is equivalent to "Foo!"
```

这对于编写包含多行的字符串很有用，如下所示：

```
"This message is so long that it needs more than\n"
"a single line of text. C does not allow a newline\n"
"to represent itself in a string constant, so we have to\n"
"write \n to put it in the string. For readability of\n"
"the source code, it is advisable to put line breaks in\n"
"the source where they occur in the contents of the\n"
"constant.\n"
```

反斜杠和换行的序列在 C 程序的任何地方都会被忽略，这包括字符串常数内部。因此，你可以这样编写多行字符串常数：

```
"This is another way to put newlines in a string constant\nand break the line after them in the source code."
```

但是，连接是推荐的做法。

你也可以这样编写古怪的字符串常数，

```
"Fo\


o!"

但不要这样做——请改用如下写法：

"Foo!"

小心避免将字符串常量传递给会修改所接收字符串的函数。存储字符串常量的内存可能是只读的，这会导致致命的 SIGSEGV 信号，通常会终止该函数（参见附录 E [信号]，第 223 页）。更糟的是，该内存可能不是只读的。那么函数可能会修改字符串常量，从而损坏其他本应包含相同值且被编译器统一的字符串常量的内容。

### 12.8 UTF-8 字符串常量

在字符串常量前紧跟写入 `u8`，中间不得有空格，表示以字节序列的形式用 UTF-8 编码表示该字符串。UTF-8 用一个字节表示 ASCII 字符，并用多字节序列表示非 ASCII Unicode 字符（代码 128 及以上）。以下是一个 UTF-8 常量的示例：

```
u8"Å konstånt"
```

该常量占用 13 个字节加上终止空字符，因为每个带重音符号的字母都是一个两字节序列。

在概念上，将普通字符串与 UTF-8 字符串连接会产生另一个 UTF-8 字符串。但是，如果普通字符串包含代码 128 及以上的字符，则结果不可靠。

### 12.9 Unicode 字符代码

您可以为单个字符常量或字符串常量的一部分（参见第 12.7 节 [字符串常量]，第 56 页）指定 Unicode 字符，使用转义序列；甚至可以在 C 标识符中使用。对 16 位十六进制 Unicode 字符代码使用 `\u` 转义序列。如果代码值太大，无法用 16 位表示，则对 32 位十六进制 Unicode 字符代码使用 `\U` 转义序列。（这些代码称为 _通用字符名_。）例如，

```
\u6C34    /* 16-bit code (UTF-16) */
\U0010ABCD /* 32-bit code (UTF-32) */
```

使用这些代码的一种方式是在 UTF-8 字符串常量中（参见第 12.8 节 [UTF-8 字符串常量]，第 57 页）。例如，

```
u8"f66 \u6C34 \U0010ABCD"
```

您也可以在宽字符常量中使用它们（参见第 12.10 节 [宽字符常量]，第 58 页），如下所示：

```
u'\u6C34'    /* 16-bit code */
U'\U0010ABCD' /* 32-bit code */
```

以及在宽字符串常量中（参见第 12.11 节 [宽字符串常量]，第 58 页），如下所示：

```
u"\u6C34\u6C33" /* 16-bit code */
U"\U0010ABCD" /* 32-bit code */
```

以及在标识符中：

```
int foo\u6C34bar = 0;
```

D800 到 DFFF 范围内的代码在 Unicode 中无效。小于 00A0 的代码也被禁止，但 0024、0040 和 0060 除外；这些字符实际上是 ASCII 控制字符，您可以使用其他转义序列来指定它们（参见第 12.6 节 [字符常量]，第 55 页）。

### 12.10 宽字符常量

宽字符常量表示具有超过 8 位字符代码的字符。这是一个晦涩的功能，我们需要记录它，但您可能永远不会用到。如果您刚开始学习 C，可以跳过本节。

原始的 C 宽字符常量看起来像是 `L`（必须是大写！）后面紧跟一个普通字符常量（中间不得有空格）。其数据类型是 `wchar_t`，这是在 `stddef.h` 中为标准整数类型之一定义的别名。根据平台不同，它可能是 16 位或 32 位。如果是 16 位，这些字符常量使用 Unicode 的 UTF-16 形式；如果是 32 位，则使用 UTF-32。

还有明确指定宽度的 Unicode 宽字符常量。这些常量以 `u` 或 `U` 开头，而不是 `L`。`u` 指定 16 位 Unicode 宽字符常量，`U` 指定 32 位 Unicode 宽字符常量。它们的类型分别是 `char16_t` 和 `char32_t`；它们在头文件 `uchar.h` 中声明。即使不包含 `uchar.h`，这些字符常量也是有效的，但如果不包含它来声明这些类型名称，则某些用法可能不方便。

宽字符常量中表示的字符可以是普通 ASCII 字符。`L'a'`、`u'a'` 和 `U'a'` 都是有效的，并且都等于 `'a'`。

在所有三种宽字符常量中，您可以在常量本身中写入非 ASCII Unicode 字符；常量的值是该字符的 Unicode 字符代码。或者，您可以使用转义序列来指定 Unicode 字符（参见第 12.9 节 [Unicode 字符代码]，第 57 页）。

### 12.11 宽字符串常量

宽字符串常量代表一个由 16 位或 32 位字符组成的数组。它们很少使用；如果您刚开始学习 C，可以跳过本节。

有三种宽字符串常量，它们在字符串中每个字符所使用的数据类型上有所不同。每个宽字符串常量都等效于一个整数数组，但这些整数的数据类型取决于宽字符串的种类。在表达式中使用该常量会将数组转换为指向其第零个元素的指针，这与 C 中数组的通常情况相同（参见第 16.1 节 [访问数组元素]，第 91 页）。对于每种宽字符串常量，我们在此说明该指针的类型是什么。

**char16_t** 这是一个 16 位 Unicode 宽字符串常量：每个元素都是类型为 `char16_t` 的 16 位 Unicode 字符代码，因此该字符串的指针类型为 `char16_t *`。（这是一个类型指示符；参见第 14.4 节 [指针类型指示符]，第 63 页。）该常量写作 `u`（必须是小写），后面（中间不得有空格）紧跟一个具有通常语法的字符串常量。

**char32_t** 这是一个 32 位 Unicode 宽字符串常量：每个元素都是 32 位 Unicode 字符代码，该字符串的类型为 `char32_t *`。它写作 `U`（必须是大写），后面（中间不得有空格）紧跟一个具有通常语法的字符串常量。

**wchar_t** 这是原始的宽字符串常量。它写作 `L`（必须是大写），后面（中间不得有空格）紧跟一个具有通常语法的字符串常量，该字符串的类型为 `wchar_t *`。数据类型 `wchar_t` 的宽度取决于目标平台，这使得这种宽字符串比较新的种类稍微不那么有用。

**char16_t** 和 **char32_t** 在头文件 `uchar.h` 中声明。`wchar_t` 在 `stddef.h` 中声明。

同种类型的连续宽字符串常量会连接，就像普通字符串常量一样。将宽字符串常量与普通字符串常量连接会产生一个宽字符串常量。您不能连接两种不同类型的宽字符串常量。此外，您不能将宽字符串常量（任何类型）与 UTF-8 字符串常量连接。

## 13 类型大小

每种数据类型都有一个大小，即它在内存中占用的字节数（参见第 3 章 [存储]，第 12 页）。要在 C 程序中引用大小，请使用 `sizeof`。有两种使用方法：

### sizeof 表达式

这给出了 *表达式* 的大小，基于其数据类型。它不计算 *表达式* 的值，只计算其大小，因此如果 *表达式* 包含副作用或函数调用，它们不会发生。因此，`sizeof` 始终是一个编译时操作，零运行时开销。

位字段（参见第 15.7 节 [位字段]，第 79 页）的值不允许作为 `sizeof` 的操作数。

例如，

```
double a;

i = sizeof a + 10;
```

在大多数计算机上将 `i` 设置为 18，因为 `a` 占用 8 个字节。

以下是确定数组 `array` 中元素数量的方法：

```
(sizeof array / sizeof array[0])
```

`sizeof array` 给出数组的大小，而不是指向元素的指针的大小。但是，如果 *表达式* 是声明为数组的函数参数，则该变量实际上具有指针类型（参见第 22.14.1 节 [数组参数指针]，第 133 页），因此结果是该指针的大小。

### sizeof (类型)

这给出了 *类型* 的大小。例如，

```
i = sizeof (double) + 10;
```

与前一个示例等效。

您不能对不完整类型（参见第 15.19 节 [不完整类型]，第 87 页）或 `void` 应用 `sizeof`。在函数类型上使用它在 GNU C 中给出 1，这使得将整数添加到函数指针按预期工作（参见第 14.10 节 [指针算术]，第 66 页）。

**警告：** 当您将 `sizeof` 与类型而不是表达式一起使用时，必须在类型周围写上括号。

**警告：** 当将 `sizeof` 应用于强制转换的结果时（参见第 24.1 节 [显式类型转换]，第 154 页），您必须在强制转换表达式周围写上括号，以避免 C 语法中的歧义。具体来说，

```
sizeof (int) -x
```

解析为

```
(sizeof (int)) - x
```

如果您想要的是

```
sizeof ((int)-x)
```

您必须这样写，加上括号。





`sizeof` 运算符的值的数据类型始终是无符号整数类型之一；具体是哪一种取决于机器。头文件 `stddef.h` 将 typedef 名称 `size_t` 定义为此类型的别名。参见第 18 章 [定义 typedef 名称]，第 100 页。

## 14 指针

在高级语言中，C 语言相当低级，贴近机器。这主要是因为它具有显式指针。指针值是内存中数据的数值地址。该地址处数据的类型由指针本身的数据类型指定。C 语言中没有任何东西能确定内存中数据的“正确”类型；它只能盲目遵循你用来访问该数据的指针的数据类型。

一元运算符 `*` 获取指针所指向的数据——这称为解引用指针。其值始终具有指针所指向的类型。

C 语言也允许函数指针，但由于它们的工作方式有一些差异，我们将在后面介绍。参见第 22.5 节 [函数指针]，第 139 页。

### 14.1 数据地址

创建指针最基本的方法是使用“取地址”运算符 `&`。假设我们有以下变量可用：

```
int i;
double a[5];
```

现在，`&i` 给出变量 `i` 的地址——一个指向 `i` 位置的指针值——而 `&a[3]` 给出 `a` 的第 3 个元素的地址。（按照普通英语惯常的从 1 开始编号的惯例，它实际上是数组中的第四个元素，因为起始元素的索引为 0。）

取地址运算符很不寻常，因为它作用于存储值的位置（即左值，参见第 7.2 节 [左值]，第 31 页），而不是作用于当前存储在那里的值。（简单赋值的左操作数也以同样的方式不寻常。）你可以对任何左值使用它，但位字段（参见第 15.7 节 [位字段]，第 79 页）或构造函数（参见第 15.17 节 [结构构造函数]，第 86 页）除外。

### 14.2 指针类型

对于每种数据类型 `t`，都有一种指向类型 `t` 的指针类型。对于以下变量，

```
int i;
double a[5];
```

- `i` 的类型为 `int`；我们说 `&i` 是“指向 `int` 的指针。”
- `a` 的类型为 `double[5]`；我们说 `&a` 是“指向包含五个 double 的数组的指针。”
- `a[3]` 的类型为 `double`；我们说 `&a[3]` 是“指向 `double` 的指针。”

### 14.3 指针变量声明

声明指向类型 `t` 的变量 `foo` 的方式是

```
t *foo;
```

要记住此语法，请思考：“如果你使用 `*` 运算符解引用 `foo`，你得到的是类型 `t`。因此，`foo` 指向类型 `t`。”

因此，我们可以像这样声明持有指向这三种类型指针的变量：

```
int *ptri; /* Pointer to int. */
double *ptrd;        /* Pointer to double. */
double (*ptrda)[5];  /* Pointer to double[5]. */
```

`int *ptri;` 意思是，“如果你解引用 ptri，你得到一个 int。” `double (*ptrda)[5];` 意思是，“如果你解引用 ptrda，然后用小于 5 的整数对其下标，你得到一个 double。” 括号表达的意思是你会先解引用它，然后再对其下标。

与最后一个形成对比的是：

```
double *aptrd[5];    /* Array of five pointers to double. */
```

因为 `*` 的语法优先级低于下标运算，`double *aptrd[5]` 意思是，“如果你用小于 5 的整数对 aptrd 下标，然后解引用它，你得到一个 `double`。” 因此，`*aptrd[5]` 声明的是指针数组，而不是指向数组的指针。

### 14.4 指针类型说明符

C 中的每种类型都有一个说明符；你可以从声明中删除变量名和分号来生成它（参见第 11.6 节 [类型说明符]，第 50 页）。以下是上一节示例声明的指针类型的说明符：

```
int *        /* Pointer to int. */
double *     /* Pointer to double. */
double (*)[5] /* Pointer to double[5]. */
```

要理解说明符代表什么类型，请想象带有变量名的相应变量声明，并弄清楚该变量将具有什么类型。因此，类型说明符 `double (*)[5]` 对应于变量声明 `double (*variable)[5]`。它声明了一个指针变量，解引用后得到包含 5 个 double 的数组。因此，类型说明符的意思是，“指向包含 5 个 double 的数组的指针。”

### 14.5 解引用指针

指针值的主要用途是使用一元 `*` 运算符对其进行*解引用*（访问它所指向的数据）。例如，`*i` 是 i 地址处的值——也就是 i 本身。只要 `&i` 有效，这两个表达式就是等价的。

类型为数据（而非函数）的指针解引用表达式是一个左值。

当我们将指针存储在某处并稍后使用时，指针才变得非常有用。下面是一个简单示例来说明这种做法：

```
{
    int i;
    int *ptr;

    ptr = &i;

    i = 5;

    ...

    return *ptr; /* Returns 5, fetched from i. */
}
```

这展示了如何将变量 `ptr` 声明为类型 `int *`（指向 `int` 的指针），将指针值存储到其中（指向 `i`），并稍后使用它来获取它所指向对象的值（`i` 中的值）。

如果有人能提供一个如此基础的有用示例，我将不胜感激。

### 14.6 空指针

指针值可以是 `null`，这意味着它不指向任何对象。获取空指针最简洁的方法是编写 `NULL`，这是在 `stddef.h` 中定义的标准宏。你也可以通过将 0 强制转换为所需的指针类型来实现，例如 `(char *) 0`。（强制转换运算符执行显式类型转换；参见第 24.1 节 [显式类型转换]，第 154 页。）

你可以将空指针存储在任何数据类型为指针类型的左值中：

```
char *foo;
foo = NULL;
```

如果这两行是连续的，可以合并为带初始化器的声明，

```
char *foo = NULL;
```

你也可以显式地将 `NULL` 强制转换为你想要的特定指针类型——这没有区别。

```
char *foo;
foo = (char *) NULL;
```

要测试指针是否为空，请将其与零或 `NULL` 进行比较，如下所示：

```
if (p != NULL)
    /* p is not null. */
    operate (p);
```

由于测试指针是否不为空是基本且频繁的操作，除了 C 语言初学者之外，所有人都会理解条件语句，而无需 `!= NULL`：

```
if (p)
    /* p is not null. */
    operate (p);
```

### 14.7 解引用空指针或无效指针

尝试解引用空指针是一个错误。在大多数平台上，这通常会导致一个信号，通常是 `SIGSEGV`（参见附录 E [信号]，第 223 页）。

```
char *foo = NULL;
c = *foo;    /* This causes a signal and terminates. */
```

同样，如果指针对目标数据类型的对齐方式不正确（在大多数类型的计算机上），或者指向进程地址空间中未分配的内存部分。

该信号会终止程序，除非程序已安排处理该信号（参见 _《GNU C 库参考手册》_ 中的“信号处理”部分）。

但是，如果解引用被优化掉，信号可能不会发生。在上面的示例中，如果你随后不使用 `c` 的值，GCC 可能会优化掉 *foo 的代码。你可以使用 volatile 限定符来防止此类优化，如下所示：

```
volatile char *p;
volatile char c;
c = *p;
```

你可以使用此方法来测试 p 是否指向未分配的内存。首先设置信号处理程序，以便信号不会终止程序。

### 14.8 void 指针

特殊类型 void *（其目标类型为 void 的指针）在 C 语言中经常使用。它表示一个指向“我们不说是什么”的指针。因此，

```
void *numbered_slot_pointer (int);
```

它声明了一个名为 numbered_slot_pointer 的函数，该函数接受一个整数参数并返回一个指针，但我们不说明它指向什么类型的数据。

用于动态内存分配的函数（参见第 15.3 节 [动态内存分配]，第 76 页）使用类型 void * 来引用内存块，无论程序在这些块中存储什么类型的数据。

使用类型 void *，你可以传递指针并测试它是否为空。但是，解引用它会得到一个无法使用的 void 值（参见第 11.4 节 [void 类型]，第 50 页）。要解引用指针，请先将其转换为其他指针类型。

如果左操作数具有指针类型，赋值会自动将 void * 转换为任何其他指针类型；例如，

```
{
int *p;
/* Converts return value to int *. */
p = numbered_slot_pointer (5);
...
}
```

将类型为 void * 的参数传递给具有指针类型的参数时也会进行转换。例如，假设函数 hack 被声明为要求其参数为类型 float *，这将把空指针转换为该类型。

```
/* Declare hack that way.
We assume it is defined somewhere else. */
void hack (float *);
...
/* Now call hack. */
{
/* Converts return value of numbered_slot_pointer
to float * to pass it to hack. */
hack (numbered_slot_pointer (5));
...
}
```

你也可以使用显式强制转换（参见第 24.1 节 [显式类型转换]，第 154 页）将其转换为另一种指针类型，如下所示：



(int *) numbered_slot_pointer (5)

这里是一个示例，它在运行时决定将指针转换为哪种类型：

```
void
extract_int_or_double (void *ptr, bool its_an_int)
{
  if (its_an_int)
    handle_an_int (*(int *)ptr);
  else
    handle_a_double (*(double *)ptr);
}
```

表达式 `*(int *)ptr` 的意思是将 `ptr` 转换为类型 `int *`，然后对其解引用。

### 14.9 指针比较

如果两个指针值指向同一位置，或者它们都为空，则它们相等。可以使用 `==` 和 `!=` 来测试这一点。下面是一个简单的示例：

```
{
  int i;
  int *p, *q;

  p = &i;
  q = &i;
  if (p == q)
    printf ("This will be printed.\n");
  if (p != q)
    printf ("This won't be printed.\n");
}
```

诸如 `>` 和 `>=` 之类的排序比较通过将指针转换为无符号整数来对指针进行操作。C 标准规定两个指针必须指向内存中的同一对象，但在 GNU/Linux 系统上，这些操作只是比较指针的数值。

原则上，要比较的指针值应具有相同的类型，但在有限情况下允许类型不同。首先，如果两个指针的目标类型近乎兼容（参见第 23 节 [兼容类型]，第 153 页），则允许进行比较。

如果一个操作数是 `void *`（参见第 14.8 节 [空指针]，第 65 页），而另一个是另一种指针类型，则比较运算符将 `void *` 指针转换为另一种类型以便进行比较。（在标准 C 中，如果另一种类型是函数指针类型，则不允许这样做，但在 GNU C 中可以。）

比较运算符还允许将整数 0 与指针值进行比较。其原理是将 0 转换为与另一操作数相同类型的空指针。

### 14.10 指针运算

在 C 中，将整数（正或负）加到指针上是有效的。它假设指针指向数组中的一个元素，并根据整数指定的数量向前或向后移动指针跨越的数组元素。下面是一个示例，其中添加正整数会将指针推进到同一数组中的后一个元素。

```
void
incrementing_pointers ()
{
    int array[5] = { 45, 29, 104, -3, 123456 };
    int elt0, elt1, elt4;

    int *p = &array[0];
    /* Now p points at element 0. Fetch it. */
    elt0 = *p;

    ++p;
    /* Now p points at element 1. Fetch it. */
    elt1 = *p;

    p += 3;
    /* Now p points at element 4 (the last). Fetch it. */
    elt4 = *p;

    printf ("elt0 %d elt1 %d elt4 %d.\n",
            elt0, elt1, elt4);
    /* Prints elt0 45 elt1 29 elt4 123456. */
}
```

下面是一个示例，其中添加负整数会将指针回退到同一数组中的较早元素。

```
void
decrementing_pointers ()
{
    int array[5] = { 45, 29, 104, -3, 123456 };
    int elt0, elt3, elt4;

    int *p = &array[4];
    /* Now p points at element 4 (the last). Fetch it. */
    elt4 = *p;

    --p;
    /* Now p points at element 3. Fetch it. */
    elt3 = *p;

    p -= 3;
    /* Now p points at element 0. Fetch it. */
    elt0 = *p;

    printf ("elt0 %d elt3 %d elt4 %d.\n",
            elt0, elt3, elt4);
    /* Prints elt0 45 elt3 -3 elt4 123456. */
}
```

如果一个指针值是通过将整数加到另一个指针值得到的，那么应该可以减去指针值并恢复该整数。在 C 中这也可行。

```
void
subtract_pointers ()
{
 int array[5] = { 45, 29, 104, -3, 123456 };
 int *p0, *p3, *p4;

 int *p = &array[4];
 /* Now p points at element 4 (the last). Save the value. */
 p4 = p;

 --p;
 /* Now p points at element 3. Save the value. */
 p3 = p;

 p -= 3;
 /* Now p points at element 0. Save the value. */
 p0 = p;

 printf ("%d, %d, %d, %d\n",
 p4 - p0, p0 - p0, p3 - p0, p0 - p3);
 /* Prints 4, 0, 3, -3. */
}
```

加法运算不知道数组在内存中的起始和结束位置。它所做的只是将整数（乘以目标对象大小）加到指针的数值上。当初始指针和结果都指向同一数组时，结果是明确定义的。

> 警告：只有专家才应该执行涉及不同内存对象中指针的指针运算。

两个指针之差的类型为 `int`，如果需要则为 `long`（参见第 11.1 节 [整数类型]，第 46 页）。声明它的整洁方法是使用在文件 `stddef.h` 中定义的 typedef 名称 `ptrdiff_t`。

C 定义指针减法以使其与指针-整数加法保持一致，因此 `(p3 - p1) + p1` 等于 `p3`，这与普通代数一样。指针减法通过从 `p3` 的数值中减去 `p1` 的数值，然后除以目标对象大小来工作。两个指针参数应指向同一数组。

在标准 C 中，不允许对 `void *` 进行加法和减法，因为在这种情况下目标类型的大小未定义。同样，不允许对函数类型的指针进行这些操作。但是，这些操作在 GNU C 中可用，并且“目标类型的大小”被视为 1 字节。

### 14.11 指针和数组

引用数组元素的整洁方式是 `array[index]`。完成同一工作的另一种复杂方式是获取该元素的地址作为指针，然后对其解引用：`*(&array[0] + index)`（或等价地 `*(array + index)`）。这首先获取元素零的指针，然后使用 `+` 将其递增以指向所需的元素，然后从那里获取值。

该指针运算构造是 C 中方括号的 _定义_。按定义，`a[b]` 意味着 `*(a + b)`。该定义对 `a` 和 `b` 使用对称方式，因此一个必须是指针，另一个必须是整数；谁在前面无关紧要。

由于使用方括号的索引是根据加法和解引用定义的，因此这也是对称的。因此，你可以写 `3[array]`，它等价于 `array[3]`。但是，编写 `3[array]` 是愚蠢的，因为它没有任何优势，并且可能会混淆阅读代码的人。

这可能看起来像是一个不一致之处：定义 `*(a + b)` 要求一个指针，而 `array[3]` 使用的是数组值。为什么这是有效的？当数组名称本身作为表达式使用时（在 `sizeof` 中除外），它代表指向数组第零个元素的指针。因此，`array + 3` 会将 `array` 隐式转换为 `&array[0]`，结果是指向元素 3 的指针，等价于 `&array[3]`。

由于方括号是根据这种加法定义的，`array[3]` 首先将 `array` 转换为指针。这就是为什么可以直接在该构造中使用数组的原因。

### 14.12 低级别指针运算

指针运算的行为仅在理论上定义为所有指针值都指向内存中分配的同一对象时。但是加法和减法运算符无法判断指针值是否都在同一对象内。它们不知道对象在哪里开始和结束。那么它们到底做什么呢？

将指针 `p` 加到整数 `i` 时，会将 `p` 视为内存地址（实际上是一个整数，称其为 _pint_）。它将 `i` 视为 `p` 所指向类型的元素数量。这些元素的大小总和为 `i * sizeof (*p)`。因此，作为整数的和为 `pint + i * sizeof (*p)`。此值被重新解释为与 `p` 相同类型的指针。

如果起始指针值 `p` 和结果不指向同一对象的部分，则该操作在官方上不合法，C 代码不“应该”这样做。但你仍然可以这样做，并且它会给出上述过程描述的精确结果。在某些特殊情况下它可以做一些有用的事情，但非专家应避免使用。

下面是一个函数，用于偏移指针值，_仿佛_ 它指向任何给定大小的对象，通过显式执行该计算：

```
#include <stdint.h>

void *
ptr_add (void *p, int i, int objsize)
{
  intptr_t p_address = (long) p;
  intptr_t totalsize = i * objsize;
  intptr_t new_address = p_address + totalsize;
  return (void *) new_address;
}
```

这与为 `p` 使用适当指针类型的 `p + i` 完成相同的工作。它使用在头文件 `stdint.h` 中定义的类型 `intptr_t`。（在实践中，`long long` 总是可行的，但使用 `intptr_t` 更整洁。）

### 14.13 指针递增和递减

‘++’ 运算符向变量添加 1。我们之前见过它用于整数（参见第 7.4 节 [递增/递减]，第 32 页），但它也适用于指针。例如，假设我们有一系列正整数，以零结束，并且我们想将它们相加。下面是通过推进指针来逐步遍历数组的一种简单方法。

```
int
sum_array_till_0 (int *p)
{
  int sum = 0;

  for (;;)
    {
      /* Fetch the next integer.  */
      int next = *p++;

      /* Exit the loop if it's 0.  */
      if (next == 0)
        break;

      /* Add it into running total.  */
      sum += next;
    }

  return sum;
}
```

语句 ‘break;’ 将在后面进一步解释（参见第 19.6.3 节 [break 语句]，第 105 页）。以这种方式使用时，它会立即退出周围的 `for` 语句。

`*p++` 在指针 `p` 上使用后递增（++；参见第 7.5 节 [后递增/后递减]，第 33 页）。该表达式解析为 `*(p++)`，因为后缀运算符始终优先于前缀运算符。因此，它先解引用 `p` 的进入值，然后随后递增 `p`。

递增变量意味着向其添加 1，如 `p = p + 1`。由于 `p` 是指针，向其添加 1 会使其前进所指向数据的宽度——在此例中为 `sizeof (int)`。因此，循环的每次迭代都会从系列中获取下一个整数并将其放入 `next`。

这个 `for` 循环没有初始化表达式，因为 `p` 和 `sum` 已经初始化；没有结束测试，因为 ‘break;’ 语句会退出它；也不需要推进表达式，因为这是在循环内通过递增 `p` 和 `sum` 完成的。因此，`for` 后面的三个表达式都留空。

编写此函数的另一种方法是保持参数值不变，并使用索引来访问表中的整数。





int
sum_array_till_0_indexing (int *p)
{
  int i;
  int sum = 0;

  for (i = 0 ; ; i++)
    {
      /* Fetch the next integer.  */
      int next = p[i];
      /* Exit the loop if it's 0.  */
      if (next == 0)
	break;
      /* Add it into running total.  */
      sum += next;
    }

  return sum;
}

在这个程序中，我们不是推进 p，而是推进 i 并将其加到 p。（回顾 p[i] 表示 *(p + i)。）无论哪种方式，它都使用相同的地址来获取下一个整数。

在这个程序中，无论我们写 i++ 还是 ++i 都没有区别，因为表达式的值没有被使用。我们使用它是为了其副作用，即递增 i。

"--" 运算符也适用于指针；它可以用于向后遍历数组，如下所示：

```c
int
after_last_nonzero (int *p, int len)
{
  /* Set up q to point just after the last array element.  */
  int *q = p + len;

  while (q != p)
    /* Step q back until it reaches a nonzero element.  */
    if (*--q != 0)
      /* Return the index of the element after that nonzero.  */
      return q - p + 1;

  return 0;
}
```

该函数返回其参数所指定数组中非零部分的长度；也就是说，末尾连续零运行中第一个零的索引。

### 14.14 指针运算的缺点

指针运算简洁优雅，但它也是 C 语言中一个主要安全缺陷的根源。理论上，仅在内存中作为单元分配的一个对象内部调整指针才是有效的。但是，如果你无意中将指针调整到对象边界之外并进入另一个对象，系统无法检测到此错误。

引起这种情况的 bug 很容易导致覆盖（overwriting）另一个对象的一部分。例如，使用 array[-1] 你可以读取或写入数组开头之前不存在的元素——可能是其他数据的一部分。

将指针运算与指针类型之间的强制转换相结合，你可以创建一个针对其类型未正确对齐的指针。例如，

```c
int a[2];
char *pa = (char *)a;
int *pp = (int *)(pa + 1);
```

这会给 pp 一个指向“整数”的值，该整数包含 a[0] 的一部分和 a[1] 的一部分。使用 *pp 解引用它可能会导致致命的 SIGSEGV 信号，或者返回该错位 int 的内容（参见附录 E [信号]，第 223 页）。如果它“工作”，可能会相当慢。它还可能引起别名混淆（参见附录 B [别名]，第 217 页）。

**警告：** 使用未正确对齐的指针有风险——除非真有必要，否则不要这样做。

### 14.15 指针-整数转换

在现代计算机上，地址只是一个数字。它占用与某个大小的整数相同的空间。在 C 语言中，你可以将指针转换为适当的整数类型，反之亦然，而不会丢失信息。适当的整数类型是 uintptr_t（无符号类型）和 intptr_t（有符号类型）。两者都在 stdint.h 中定义。

例如，

```c
#include <stdint.h>
#include <stdio.h>

void
print_pointer (void *ptr)
{
  uintptr_t converted = (uintptr_t) ptr;
  printf ("Pointer value is 0x%x\n",
          (unsigned int) converted);
}
```

printf 模板（第一个参数）中的说明“%x”表示使用十六进制表示法来表示该参数。使用 uintptr_t 更简洁，因为十六进制打印将数字视为无符号数，但实际上这无关紧要：printf 看到的只是数字中的一系列位。

**警告：** 将指针转换为整数有风险——除非真有必要，否则不要这样做。

### 14.16 打印指针

要打印指针的数值，请使用“%p”说明符。例如：

```c
void
print_pointer (void *ptr)
{
    printf ("Pointer value is %p\n", ptr);
}
```

说明符“%p”适用于任何指针类型。它打印‘0x’，后跟以十六进制表示的地址，以适当的无符号整数类型打印。

## 15 结构体

结构体是一种用户定义的数据类型，用于保存各种数据字段。每个字段都有一个名称和在结构体定义中指定的数据类型。

这里我们定义一个适合存储整数链表的结构体。列表中的每个项目将保存一个整数，加上一个指向下一个项目的指针。

```c
struct intlistlink
{
    int datum;
    struct intlistlink *next;
};
```

结构体定义有一个类型标签，以便代码可以引用此结构体。这里的类型标签是 intlistlink。该定义通过该标签递归地引用同一结构体。

你可以定义一个没有类型标签的结构体，但之后就无法再引用它。这仅在某些特殊上下文中有用，例如在 typedef 或 union 内部。

结构体的内容由花括号内的字段声明指定。结构体中的每个字段都需要在那里声明。一个结构体定义中的字段必须具有不同的名称，但这些名称与程序中的任何其他名称都不冲突。

字段声明看起来就像变量声明。你可以合并开头相同的字段声明，就像合并变量声明一样。

这个结构体有两个字段。一个名为 datum，类型为 int，将保存列表中的一个整数。另一个名为 next，是指向另一个 struct intlistlink 的指针，它将是列表的其余部分。在最后一个列表项中，它将是 NULL。

这个结构体定义是递归的，因为 next 字段的类型引用了结构体类型。这种递归不是问题；事实上，你可以在 struct intlistlink 类型定义之前使用类型 struct intlistlink *。之所以有效，是因为在机器级别，所有种类结构体的指针看起来都一样。

定义结构体后，你可以像这样声明 struct intlistlink 类型的变量：

```c
struct intlistlink foo;
```

结构体定义本身可以作为变量声明的开头，因此你可以在之后立即声明变量，如下所示：

```c
struct intlistlink
{
    int datum;
    struct intlistlink *next;
} foo;
```

但这很丑陋。几乎总是将结构体定义与其使用分开更清晰。

在块内声明结构体类型（参见第 19.4 节 [块]，第 103 页）将结构体类型名称的范围限制在该块内。这意味着该结构体类型仅在该块内被识别。像在这里一样在函数参数列表中声明它，

```c
int f (struct foo {int a, b} parm);
```

（假设 `struct foo` 尚未定义）将结构体类型 `struct foo` 的范围限制在该参数列表中；这基本上是无用的，因此会触发警告。

标准 C 要求结构体中至少有一个字段。GNU C 不要求这一点。

### 15.1 引用结构体字段

要使结构体有用，必须有一种方法来检查和存储其字段。'.'（点）运算符可以做到这一点；它的用法类似于 `object.field`。

给定这个结构体和变量，

```c
struct intlistlink
{
 int datum;
 struct intlistlink *next;
};
```

```c
struct intlistlink foo;
```

你可以写 `foo.datum` 和 `foo.next` 来引用 `foo` 值中的两个字段。这些字段是左值，因此你可以向其中存储值，并再次读取值。

大多数情况下，结构体是动态分配的（参见下一节），我们通过指针引用对象。`(*ptr).field` 有些麻烦，因此有一个缩写：`p->field`。例如，假设程序包含此声明：

```c
struct intlistlink *ptr;
```

你可以写 `ptr->datum` 和 `ptr->next` 来引用 `ptr` 指向的对象中的两个字段。

如果一元运算符位于使用 '->' 的表达式之前，则 '->' 嵌套在内部：

-ptr->datum 等同于 -(ptr->datum)

你可以混合使用 '->' 和 '.'，无需括号，如下所示：

```c
struct { double d; struct intlistlink l; } foo;
```

```c
...foo.l.next->next->datum...
```

### 15.2 作为字段的数组

当你在结构体中将字段声明为数组时，如下所示：

```c
struct record
{
 char *name;
 int data[4];
};
```

每个 `struct record` 对象保存一个字符串（当然是一个指针）和四个整数，它们都是名为 data 的字段的一部分。如果 `recptr` 是类型 `struct record *` 的指针，那么它指向一个包含这些内容的 `struct record`；你可以使用 `recptr->data[1]` 访问该记录中的第二个整数。




如果你有两个类型为 `struct record` 的对象，每个对象都包含一个数组。使用此声明，
`struct record r1, r2;`
r1.data 为 4 个 int 提供空间，r2.data 为另外 4 个 int 提供空间。

### 15.3 动态内存分配

要动态分配对象，请调用库函数 `malloc`（参见 _The GNU C Library Reference Manual_ 中的“Basic Allocation”章节）。以下是分配类型为 `struct intlistlink` 的对象的方法。要使此代码正常工作，请包含文件 `stdlib.h`，如下所示：

```
#include <stdio.h> /* Defines NULL. */
#include <stdlib.h> /* Declares malloc. */
...
```

```
struct intlistlink *
alloc_intlistlink ()
{
  struct intlistlink *p;

  p = malloc (sizeof (struct intlistlink));

  if (p == NULL)
    fatal ("Ran out of storage");

  /* Initialize the contents. */
  p->datum = 0;
  p->next = NULL;

  return p;
}
```

malloc 返回 void *，因此对 p 的赋值会自动将其转换为类型 struct intlistlink *。malloc 的返回值始终有足够的对齐方式（参见附录 A [Type Alignment]，第 216 页），因此对任何数据类型都有效。

检查 p == NULL 是必要的，因为如果 malloc 无法获得任何存储空间，它将返回空指针。我们假设程序定义了函数 fatal 以向用户报告致命错误。

以下是如何在这样的列表前面添加一个整数的方法：

```
struct intlistlink *my_list = NULL;

void
add_to_mylist (int my_int)
{
  struct intlistlink *p = alloc_intlistlink ();

  p->datum = my_int;
  p->next = my_list;
  my_list = p;
}
```

释放对象的方法是调用 free。以下是释放这些列表中所有链接的函数：

```
void
free_intlist (struct intlistlink *p)
{
  while (p)
  {
    struct intlistlink *q = p;
    p = p->next;
    free (q);
  }
}
```

在释放对象之前，必须先从对象中提取下一个指针，因为 free 可能会破坏对象中原有的数据。出于同样的原因，程序在释放列表元素后不得再使用该列表。为确保不会使用，最好清除存储列表的变量，如下所示：

```
free_intlist (my_list);

my_list = NULL;
```

### 15.4 字段偏移量

要确定结构类型中给定字段的偏移量，请使用宏 offsetof，该宏定义在文件 stddef.h 中。用法如下：

```
offsetof (type, field)
```

示例如下：

```
struct foo
{
  int element;
  struct foo *next;
};
```

```
offsetof (struct foo, next)
 /* On most machines that is 4. It may be 8. */
```

### 15.5 结构体布局

本章剩余部分介绍关于结构体的高级主题。如果你刚开始学习 C，可以跳过此部分。

结构体类型的精确布局在用于覆盖硬件寄存器、访问共享内存中的数据结构，或组装和拆解网络通信数据包时至关重要。当程序创建大量该类型对象时，它对于避免内存浪费也很重要。但是，布局取决于目标平台。每个平台都有结构体布局的约定，编译器需要遵循这些约定。

以下是大多数平台使用的约定。

结构体的字段按声明顺序出现在结构体布局中。在可能的情况下，连续字段在结构体内占据连续字节。但是，如果字段的类型要求的对齐方式比这样排列所获得的更高，C 会在前一个字段后留出空隙，以给予该字段所需的对齐方式。

一旦所有字段都已布局，就可以确定结构体的对齐方式和大小。结构体的对齐方式是其中任何字段的最大对齐方式。然后，结构体的大小向上取整为其对齐方式的倍数。这可能需要在结构体末尾留出空隙。

以下是一些示例，我们假设 char 的大小和对齐方式均为 1（始终成立），int 的大小和对齐方式均为 4（在大多数计算机上成立）：

```
struct foo
{
  char a, b;
  int c;
};
```

该结构体占用 8 字节，对齐方式为 4。a 在偏移量 0 处，b 在偏移量 1 处，c 在偏移量 4 处。c 之前有 2 字节的空隙。

与此结构体形成对比：

```
struct foo
{
  char a;
  int c;
  char b;
};
```

该结构体大小为 12 字节，对齐方式为 4。a 在偏移量 0 处，c 在偏移量 4 处，b 在偏移量 8 处。有两个空隙：c 之前三个字节，以及末尾三个字节。

这两个结构体在 C 级别具有相同的内容，但由于字段顺序不同，一个占用 8 字节，另一个占用 12 字节。避免这种浪费的可靠方法是按大小排序字段，最大的字段放在前面。

### 15.6 压缩结构体

在 GNU C 中，可以通过在 struct 之后（或在结构体类型声明末尾）添加 `__attribute__((packed))` 来强制结构体不留空隙地布局。示例如下：

```
struct __attribute__((packed)) foo
{
  char a;
  int c;
  char b;
};
```

如果没有 `__attribute__((packed))`，该结构体占用 12 字节（如前一节所述），假设 `int` 为 4 字节对齐。使用 `__attribute__((packed))` 后，它仅长 6 字节——即其字段长度之和。

使用 `__attribute__((packed))` 通常会导致字段没有其类型的正常对齐方式。获取此类字段的地址可能会因为其不正确的对齐方式而导致无效指针。在一般不允许非对齐指针的机器上，解引用此类指针可能会导致 `SIGSEGV` 信号。

参见附录 D [Attributes]，第 221 页。

### 15.7 位字段

带有整数类型的结构体字段声明可以指定字段应占用的位数。我们称其为 *位字段*。这些很有用，因为连续的位字段被打包到较大的存储单元中。例如，

```
unsigned char opcode: 4;
```

指定该字段仅占用 4 位。由于它是无符号的，其可能值范围为 0 到 15。带有 4 位的有符号字段，例如，

```
signed char small: 4;
```

可以保存 -8 到 7 的值。

可以通过在结构体中编写以下内容将一个字节细分为这两部分：

```
unsigned char opcode: 4;
signed char small: 4;
```

在结构体中。使用位字段，这两个数字可以装入一个 `char` 中。

声明一个可以保存 0 或 1 的一位字段的方法如下：

```
unsigned char special_flag: 1;
```

也可以对位字段使用 `bool` 类型：

```
bool special_flag: 1;
```

除非使用 `bool`（它始终是无符号的，参见第 11.1.5 节 [Boolean Type]，第 48 页），否则请始终为位字段指定 `signed` 或 `unsigned`。如果未指定，则有一个默认值：如果普通 `char` 是有符号的，则位字段是有符号的，但选项 `-funsigned-bitfields` 强制将无符号作为默认值。但最好不要依赖此默认值。

位字段的特殊之处在于，你不能使用 `&` 获取它们的地址。它们不是以指定类型适当的大小和对齐方式存储的，因此不能通过指向该类型的指针来寻址。

### 15.8 位字段打包

与低级硬件接口通信的程序需要定义与硬件数据匹配的位字段布局。本节解释了如何实现这一点。

连续的位字段被打包在一起，但每个位字段必须适合其指定类型的单个对象。在此示例中，

```
unsigned short a : 3, b : 3, c : 3, d : 3, e : 3;
```

所有五个字段都连续地装入一个两字节的 short 中。它们需要 15 位，而一个 short 提供 16 位。相比之下，

```
unsigned char a : 3, b : 3, c : 3, d : 3, e : 3;
```

需要三个字节。它将 a 和 b 装入一个 char 中，但 c 不能装入该 char（它们加起来会有 9 位）。因此 c 和 d 进入第二个 char，在 b 和 c 之间留下两位的空隙。然后 e 需要第三个 char。相比之下，

```
unsigned char a : 3, b : 3;
unsigned int c : 3;
unsigned char d : 3, e : 3;
```

只需要两个字节：unsigned int 类型允许 c 跨越同一字中的字节。

可以通过定义无名位字段来留下指定数量位的空隙。这类似于 `type : nbits:`。它在结构体中分配空间，就像命名位字段一样。

可以使用 `type : 0;` 强制下一个位字段前进到下一个对齐内存对象。

这两种结构在语法上都可以与普通位字段共享类型。此示例同时说明了两者：

```
unsigned int a : 5, b : 5, : 0, c : 5, : 3, d : 5;
```

它将 a 和 b 放入一个 int 中，两者之间有 3 位的空隙。然后 `: 0` 前进到下一个 int，因此 c 和 d 可以装入该 int 中。

这些位字段打包规则适用于大多数目标平台，包括所有常见的真实计算机。少数嵌入式控制器有特殊的布局规则。

### 15.9 const 字段

声明为 const 的结构体字段不能被赋值（参见第 21.1 节 [const]，第 127 页）。例如，让我们定义 struct intlistlink 的这个修改版本：

```
struct intlistlink_ro /* "ro" for read-only. */
{
  const int datum;
  struct intlistlink *next;
};
```

该结构体可用于防止部分代码修改 datum 字段：

```
/* p has type struct intlistlink *. */
/* Convert it to struct intlistlink_ro *. */
struct intlistlink_ro *q
= (struct intlistlink_ro *) p;

q->datum = 5;    /* Error! */
p->datum = 5;    /* Valid since *p is
                  not a struct intlistlink_ro. */
```

const 字段可以通过两种方式获得值：通过整个结构体的初始化，以及通过使指向结构体的指针指向该字段已具有值的对象。



结构类型中任何 `const` 字段都会使该类型的结构无法进行赋值（参见第 15.13 节 [结构赋值]，第 82 页）。这是因为结构赋值是通过逐个赋值结构的字段来实现的。

### 15.10 长度为零的数组

GNU C 允许长度为零的数组。它们在作为真正用于可变长度对象的头部的结构的最后一个字段时非常有用。下面是一个示例，我们构建一个可变大小的结构来存储长度为 `this_length` 字符的行：

```c
struct line {
  int length;
  char contents[0];
};
```

```c
struct line *thisline
  = (struct line *)
    malloc (sizeof (struct line)
            + this_length);
thisline->length = this_length;
```

在 ISO C90 中，我们必须给 `contents` 一个长度为 1，这意味着要么浪费空间，要么使 `malloc` 的参数变得复杂。

### 15.11 灵活数组字段

C99 标准采用了零长度数组字段的一个更复杂的等价物。它被称为 *灵活数组*，通过省略长度来指示，如下所示：

```c
struct line
{
  int length;
  char contents[];
};
```

灵活数组必须是结构中的最后一个字段，并且它前面必须有其他字段。

根据 C 标准，带有灵活数组的结构不能作为另一个结构的一部分，也不能作为数组的元素。

GNU C 允许对灵活数组字段进行静态初始化。其效果是“使数组足够长”以供初始化使用。

```c
struct f1 { int x; int y[]; } f1
  = { 1, { 2, 3, 4 } };
```

这定义了一个名为 `f1` 的结构变量，其类型为 `struct f1`。在 C 中，变量名或函数名永远不会与结构类型标签冲突。

省略灵活数组字段的大小可以让初始化器确定它。这仅在灵活数组定义在最外层结构中且你声明该结构类型的变量时才允许。例如：

```c
struct foo { int x; int y[]; };
```

```c
struct bar { struct foo z; };

struct foo a = { 1, { 2, 3, 4 } }; // Valid.
struct bar b = { { 1, { 2, 3, 4 } } }; // Invalid.
struct bar c = { 1, { } }; // Valid.
struct foo d[1] = { { 1 { 2, 3, 4 } } }; // Invalid.
```

### 15.12 叠加不同的结构

要小心在一个函数中使用不同的结构类型来引用同一内存，因为 GNU C 可以假设永远不会发生这种情况来优化代码。参见附录 B [别名]，第 217 页。下面是可能导致此问题的别名示例：

```c
struct a { int size; char *data; };
struct b { int size; char *data; };
struct a foo;
struct a *p = &foo;
struct b *q = (struct b *) &foo;
```

这里 q 指向变量 foo 所占用的同一内存，但它们有两种不同的类型。两种类型 struct a 和 struct b 定义相似，但它们不是同一种类型。交替使用这两种类型的引用，例如，

```c
p->size = 0;
q->size = 1;
x = p->size;
```

这允许 GNU C 假设当 p->size 被复制到 x 时它仍然是零。GNU C 编译器“知道” q 指向一个 struct b，并且这不应该与 struct a 重叠。其他编译器也可能执行此优化。

ISO C 标准认为此类代码是错误的，正是为了确保此优化不会不正确。

### 15.13 结构赋值

对结构类型进行赋值操作会复制结构。左操作数和右操作数必须具有相同的类型。下面是一个示例：

```c
#include <stddef.h> /* Defines NULL. */
#include <stdlib.h> /* Declares malloc. */
...
struct point { double x, y; };
struct point *
copy_point (struct point point)
{
  struct point *p
    = (struct point *) malloc (sizeof (struct point));
  if (p == NULL)
    fatal ("Out of memory");
  *p = point;
  return p;
}
```

从概念上讲，结构类型的赋值通过复制每个字段来工作。因此，如果任何字段具有 const 限定符，则该结构类型不允许赋值：

```c
struct point { const double x, y };
```

```c
struct point a, b;
```

```c
a = b; /* Error! */
```

参见第 7 章 [赋值表达式]，第 30 页。

当结构类型有一个数组字段时，如下所示，

```c
struct record
{
 char *name;
 int data[4];
 };
```

```c
struct record r1, r2;
```

结构赋值（如 r1 = r2）会复制数组字段的内容，就像复制所有其他字段一样。

这是在 C 中一次操作处理整个数组内容的唯一方式：当数组包含在结构体中时。你不能将 data 字段的内容作为数组复制，因为

```c
r1.data = r2.data;
```

这会将数组对象（一如既往地）转换为指向数组第零个元素的指针（类型为 struct record *），赋值无效，因为左操作数不是左值。

### 15.14 联合体

联合体类型定义了查看同一内存块的替代方式。每个替代视图都用数据类型定义，并由名称标识。联合体定义如下：

```c
union name
{
 alternative declarations...
 };
```

每个替代声明看起来像结构体字段声明，但不能是位字段。例如，

```c
union number
{
 long int integer;
 double float;
 }
```

这允许你在同一内存位置存储整数（类型 `long int`）或浮点数（类型 `double`）。联合体类型的长度和对齐方式是所有替代项中的最大值——它们不必相同。在这个联合体示例中，`double` 可能比 `long int` 占用更多空间，但这在以正常方式使用联合体的程序中不会造成问题。

成员不必在数据类型上有所不同。有时每个成员都涉及数据的一种用途。例如，

```c
union datum
{
    double latitude;
    double longitude;
    double height;
    double weight;
    int continent;
}
```

这个联合体保存几种数据中的一种；大多数是浮点数，但值也可以是表示大陆的整数代码。你 *可以* 使用一个类型为 `double` 的成员来访问所有具有该类型的值，但不同的成员名称会使程序更清晰。

联合体类型的对齐方式是所有替代项对齐方式的最大值。联合体类型的大小是所有替代项大小的最大值，向上取整为对齐方式的倍数（因为每种类型的大小必须是其对齐方式的倍数）。

所有联合体替代项都从联合体本身的地址开始。如果某个替代项比整个联合体短，它占据联合体存储的第一部分，留下最后部分未被使用 *针对该替代项*。

> 警告：如果代码使用一个联合体替代项存储数据，然后用另一个替代项访问它，结果取决于所使用的计算机类型。只有巫师才应该尝试这样做。但是，当你需要这样做时，联合体是一种干净的做法。

赋值适用于任何联合体类型，通过复制整个值来实现。

### 15.15 使用联合体进行打包

有时我们设计联合体的目的是将各种对象打包到一定的内存空间中。例如。

```c
union bytes8
{
    long long big_int_elt;
    double double_elt;
    struct { int first, second; } two_ints;
    struct { void *first, *second; } two_ptrs;
};
```

```c
union bytes8 *p;
```

这个联合体使得可以将 `p` 指向的 8 字节数据视为单个 8 字节整数（`p->big_int_elt`）、单个浮点数（`p->double_elt`）、一对整数（`p->two_ints.first` 和 `p->two_ints.second`）或一对指针（`p->two_ptrs.first` 和 `p->two_ptrs.second`）。

使用这样的联合体打包存储会对所有涉及的类型的大小做出假设。这个特定的联合体是期望指针与 `int` 具有相同大小而编写的。在指针占用 8 字节的机器上，使用此联合体的代码可能无法按预期工作。联合体本身将正常工作——如果你通过 `two_ints` 存储两个值并通过 `two_ints` 提取它们，你会得到相同的整数——但程序中期望联合体长度为 8 字节的部分可能会出现故障，或者至少占用过多空间。

上面的示例展示了一个无标签的 `struct` 类型有用的情况。另一种获得相同效果的方法是使用数组作为联合体的成员：

```c
union eight_bytes
{
  long long big_int_elt;
  double double_elt;
  int two_ints[2];
  void *two_ptrs[2];
};
```

### 15.16 强制转换为联合体类型

在 GNU C 中，你可以显式地将任何替代类型强制转换为联合体类型；例如，

```c
(union eight_bytes) (long long) 5
```

这会创建一个类型为 `union eight_bytes` 的值，其内容通过名为 `big_int_elt` 的替代项获取。

被强制转换的值必须与替代项的类型完全匹配，因此以下无效：

```c
(union eight_bytes) 5 /* Error! 5 is int. */
```

强制转换为联合体类型看起来像任何其他强制转换，只是指定的类型是联合体类型。你可以使用 `union tag` 或 typedef 名称来指定类型（参见第 18 章 [定义 Typedef 名称]，第 100 页）。

将强制转换作为赋值给联合体类型变量的右侧，等同于在联合体的替代项中存储：

```c
union foo u;
```

```c
u = (union foo) x means u.i = x
```

```c
u = (union foo) y means u.d = y
```

你也可以将联合体强制转换用作函数参数：

```c
void hack (union foo);
```

```c
...
```

```c
hack ((union foo) x);
```




### 15.17 结构构造式

你可以通过在括号中写出类型，后跟在该类型的声明中有效的初始化器来构造结构值。例如，给定此声明，

```
struct foo {int a; char b[2];} structure;
```

你可以按如下方式创建 struct foo 值：

```
((struct foo) {x + y, 'a', 0})
```

这指定字段 a 的 x + y，字段 b 的元素 0 的字符 'a'，以及字段 b 的元素 1 的空字符。

构造式周围的括号不是必需的，但我们建议编写它们以使包含表达式的嵌套更清晰。

你也可以通过以下方式显示两者的嵌套：

```
((struct foo) {x + y, {'a', 0} })
```

这些都等同于编写以下语句表达式（参见第 19.15 节 [语句表达式]，第 117 页）：

```
({
  struct foo temp = {x + y, 'a', 0};
  temp;
})
```

你也可以在结构构造式中使用字段标签来指示你正在为哪些字段指定值，而不是使用字段的顺序来指定：

```
(struct foo) {.a = x + y, .b = {'a', 0}}
```

你也可以用这种方式创建联合值，但这并不特别有用，因为这等同于进行强制转换：

```
((union whois) {value})
```

等同于

```
((union whois) (value))
```

### 15.18 作为字段的未命名类型

结构或联合可以包含未命名的结构和联合作为字段。这是一个示例：

```
struct
{
  int a;
  union
  {
    int b;
    float c;
  };
  int d;
} foo;
```

你可以像访问与联合定义处于同一级别的独立字段一样访问 `foo` 中未命名联合的字段：

```
foo.a = 42;
foo.b = 47;
foo.c = 5.25; // Overwrites the value in foo.b.
foo.d = 314;
```

避免使用可能引起歧义的字段名。例如，使用此定义：

```
struct
{
    int a;
    struct
    {
        int a;
        float b;
    };
} foo;
```

无法判断 `foo.a` 指的是什么。当定义以这种方式存在歧义时，GNU C 会报告错误。

### 15.19 不完整类型

尚未完全定义的类型称为 _不完整类型_。当代码在定义类型之前进行前向引用（例如 `struct foo`）时，结构和联合类型是不完整的。当数组长度未指定时，数组类型是不完整的。

你不能使用不完整类型来声明变量或字段，也不能将其用作函数参数或返回类型。在不完整类型上使用 `sizeof` 和 `_Alignof` 运算符会报错。

但是，你可以定义指向不完整类型的指针，并使用这种指针类型声明变量或字段。通常，你可以对这种指针做任何事情，除了解引用它们。例如：

```
extern void bar (struct mysterious_value *);

void
foo (struct mysterious_value *arg)
{
  bar (arg);
}

...

{
  struct mysterious_value *p, **q;

  p = *q;
  foo (p);
}
```

这些示例是有效的，因为代码不试图理解 p 指向什么；它只是传递指针。（推测 bar 在某个其他文件中定义，该文件确实有 struct mysterious_value 的定义。）但是，解引用指针会报错；这需要结构类型的定义。

### 15.20 交织的不完整类型

当多个结构类型互相包含指向对方的指针时，你可以按任何顺序定义类型，因为指向稍后出现的类型的指针是不完整类型。因此，这是一个示例。

```
/* An employee record points to a group. */
struct employee
{
    char *name;
    ...
    struct group *group; /* incomplete type. */
    ...
};
```

```
/* An employee list points to employees. */
struct employee_list
{
    struct employee *this_one;
    struct employee_list *next; /* incomplete type. */
    ...
};
```

```
/* A group points to one employee_list. */
struct group
{
    char *name;
    ...
    struct employee_list *employees;
    ...
};
```

### 15.21 类型标签

struct（参见第 15 章 [结构]，第 74 页）、union（参见第 15.14 节 [联合]，第 83 页）或 enum（参见第 17 章 [枚举类型]，第 98 页）后面的名称称为类型标签。在 C 中，类型标签永远不会与变量名或函数名冲突；类型标签有独立的名称空间。因此，此代码中不存在名称冲突：

```
struct pair { int a, b; };
int pair = 1;
```

此代码中也不存在：

```
struct pair { int a, b; } pair;
```

其中 pair 既是结构类型标签又是变量名。

但是，struct、union 和 enum 共享同一标签名称空间，因此这是冲突：

```
struct pair { int a, b; };
enum pair { c, d };
```

这也是冲突：

```
struct pair { int a, b; };
struct pair { int c, d; };
```

当代码在块内定义类型标签时，标签的作用域仅限于该块（如同局部变量）。如果两个同一类型标签的定义位于不同的作用域中，它们不会冲突；相反，每个定义在其作用域内有效。例如，

```
struct pair { int a, b; };

void
pair_up_doubles (int len, double array[])
{
  struct pair { double a, b; };
  ...
}
```

有两个 struct pair 定义，它们不冲突。函数内部的定义仅适用于 pair_up_doubles 的定义内。在其作用域内，该定义会遮蔽外部定义。

如果 struct pair 出现在函数体内，在内部定义之前，它指的是外部定义——即此时唯一已见的定义。因此，在此代码中，

```
struct pair { int a, b; };

void
pair_up_doubles (int len, double array[])
{
  struct two_pairs { struct pair *p, *q; };
  struct pair { double a, b; };
  ...
}
```

结构 two_pairs 拥有指向外部 struct pair 定义的指针，这可能不是理想的。

为防止这种情况，你可以在函数体内编写 struct pair；作为没有变量的变量声明。这是类型标签 pair 的前向声明：它使类型标签局部于当前块，类型的详细信息将稍后给出。这是一个示例：

```
void
pair_up_doubles (int len, double array[])
{
  /* Forward declaration for pair. */
  struct pair;
  struct two_pairs { struct pair *p, *q; };
}
```

```
/* Give the details. */
struct pair { double a, b; };
...
}
```

但是，最佳实践是避免遮蔽类型标签。

## 16 数组

一个 *数组* 是一个保存一系列 *元素* 的数据对象，所有元素都具有相同的数据类型。每个元素由其在数组中的数值 *索引* 标识。

我们在本手册早期的示例程序中介绍了数字数组（参见第 4.2 节 [数组示例]，第 14 页）。但是，数组可以具有任何数据类型的元素，包括指针、结构、联合和其他数组。

如果你了解另一种编程语言，你可能会以为你对数组了如指掌，但 C 数组有特殊的特性，因此在本章中，我们收集了关于 C 中数组的所有信息。

C 数组的元素在内存中连续分配，中间没有间隙。每个元素都按其数据类型要求进行对齐（参见附录 A [类型对齐]，第 216 页）。

### 16.1 访问数组元素

如果变量 `a` 是数组，`a` 的 *第 n 个* 元素是 `a[n]`。你可以使用该表达式来访问元素的值或为其赋值：

```
x = a[5];
a[6] = 1;
```

由于变量 `a` 是左值，`a[n]` 也是左值。

数组中最低有效索引是 0，*不是* 1，最高有效索引比元素数量少 1。

C 语言不检查数组索引是否越界，因此如果代码使用超出范围的索引，它将访问数组外部的内存。

> 警告：在 C 中仅使用有效索引值是程序员的责任。

C 中的数组索引不是原始操作：它是通过指针算术和解引用定义的。现在我们知道 *什么* `a[i]` 做，我们可以问 *如何* `a[i]` 完成其工作。

在 C 中，`x[y]` 是 `*(x+y)` 的缩写。因此，`a[i]` 实际上意味着 `*(a+i)`。参见第 14.11 节 [指针和数组]，第 69 页。

当带有数组类型的表达式（如 `a`）作为较大 C 表达式的一部分出现时，它会自动转换为指向该数组第 0 个元素的指针。例如，表达式中的 `a` 等同于 `&a[0]`。因此，`*(a+i)` 计算为 `*(&a[0]+i)`。

现在我们可以分析该表达式如何为我们提供数组所需的元素。它创建指向 `a` 第 0 个元素的指针，按 `i` 的值推进，并解引用该指针。

编写该表达式的另一种等效方式是 `(&a[0])[i]`。

### 16.2 声明数组

要进行数组声明，请在被声明的名称后写入 `[*长度*]`。此结构在变量、函数参数、函数值类型（值不能是数组，但可以是指向数组的指针）、结构字段或联合替代的声明中均有效。





包围的声明指定了数组的元素类型；该类型可以是任何数据类型，但不能是 void 或函数类型。例如，

```
double a[5];
```

将 `a` 声明为包含 5 个 double 的数组。

```
struct foo bstruct[length];
```

将 `bstruct` 声明为包含 `length` 个 `struct foo` 类型对象的数组。当数组不是文件作用域时，允许使用这种可变数组大小。

其他声明构造可以嵌套在数组声明构造中。例如：

```
struct foo *b[length];
```

将 `b` 声明为包含 `length` 个指向 `struct foo` 的指针的数组。这表明长度不必是常量（参见第 16.9 节 [可变长度数组]，第 96 页）。

```
double (*c)[5];
```

将 `c` 声明为指向包含 5 个 double 的数组的指针，并且

```
char *(*f (int))[5];
```

将 `f` 声明为接受 `int` 参数并返回指向包含 5 个字符串（指向 `char` 的指针）的数组的指针的函数。

```
double aa[5][10];
```

将 `aa` 声明为包含 5 个元素的数组，每个元素都是包含 10 个 `double` 的数组。这展示了如何在 C 中声明多维数组（参见第 16.7 节 [多维数组]，第 95 页）。

所有这些声明都指定了数组的长度，在这些情况下需要长度来为数组分配存储空间。

### 16.3 字符串

C 中的字符串是一系列 `char` 类型的元素，以空字符（即代码为零的字符）结尾。

程序通常需要使用具有特定固定内容的字符串。要在 C 程序中编写一个字符串，请使用 `string constant`，例如 "Take me to your leader!"。字符串常量的数据类型是 `char *`。有关编写字符串常量的完整语法细节，请参见第 12.7 节 [字符串常量]，第 56 页。

要声明一个用于存储非常量字符串的位置，请声明一个 `char` 数组。请记住，它必须包含一个额外的 `char` 用于存放终止空字符。例如，

```
char text[] = { 'H', 'e', 'l', 'l', 'o', 0 };
```

声明一个名为 `text`、包含六个元素的数组——五个字母和终止空字符。获得相同结果的等效方式是，

```
char text[] = "Hello";
```

它会复制字符串常量的元素，包括 *其* 终止空字符。

```
char message[200];
```

声明一个足够长的数组，可容纳 199 个 ASCII 字符加上终止空字符的字符串。

当将字符串存储到 `message` 时，请务必检查或证明其长度不超过其大小。例如，

```c
void
set_message (char *text)
{
  int i;
  for (i = 0; i < sizeof (message); i++)
    {
      message[i] = text[i];
      if (text[i] == 0)
        return;
    }
  fatal_error ("Message is too long for ‘message’");
}
```

使用标准库函数 `strncpy` 可以轻松做到这一点，它会用空字符填充整个目标数组（直到指定长度）。因此，如果目标的最后一个字符不是空字符，则说明字符串未能放入。许多系统库（包括 GNU C 库）都会手动优化 `strncpy`，使其运行速度快于显式 for 循环。

代码如下：

```c
void
set_message (char *text)
{
  strncpy (message, text, sizeof (message));
  if (message[sizeof (message) - 1] != 0)
    fatal_error ("Message is too long for ‘message’");
}
```

有关操作字符串的标准库函数的更多信息，请参见《GNU C 库参考手册》中的“字符串和数组实用程序”一节。

您可以通过动态分配字符串空间，避免对构造或操作的字符串施加固定长度限制。请参见第 15.3 节 [动态内存分配]，第 76 页。

### 16.4 数组类型说明符

每种 C 类型都有一个类型说明符，它是通过从声明中删除变量名和分号来构建的（参见第 11.6 节 [类型说明符]，第 50 页）。数组类型的说明符遵循此规则，但可能看起来令人惊讶。

| 类型 | int a[5]; | 说明符 | int [5] |
| --- | --- | --- | --- |
| 类型 | double a[5][3]; | 说明符 | double [5][3] |
| 类型 | struct foo *a[5]; | 说明符 | struct foo *[5] |

### 16.5 不完整数组类型

就大多数目的而言，数组等同于指向其第零个元素的指针。在这种情况下，数组的长度无关紧要。只有在为数组分配空间，或用于 `sizeof` 和 `typeof` 时才需要知道长度（参见第 20.4 节 [自动类型]，第 123 页）。因此，在某些上下文中，C 允许

- extern 声明说明如何引用在其他地方分配的变量。它不需要为变量分配空间，因此如果是数组，可以省略长度。例如，

```
extern int foo[];
```

- 当将函数参数声明为数组时，传递给函数的参数值实际上是指向数组第零个元素的指针。该值不说明数组的实际长度，因此无需声明它。例如，

```
int
func (int foo[])
```

这些声明是 _不完整_ 数组类型的示例，即未完全指定的类型。不完整性对访问数组元素没有影响，但对其他一些事情很重要。例如，不允许对不完整类型使用 `sizeof`。

对于多维数组，只能省略第一个维度：

```
extern struct chesspiece *funnyboard[][8];
```

换句话说，代码不必说明有多少行，但必须说明每行的大小。

### 16.6 C 数组的局限性

数组在 C 中有一些特性，因为它们不是“一等对象”：在 C 中无法将数组作为一个整体进行操作。

C 中的其他复合对象（结构体和联合体）是一等对象：C 程序可以在赋值中复制结构体或联合体值，将其作为参数传递给函数，或使函数返回一个。你不能在 C 中对数组做这些事情。这是因为可操作的值永远不会具有数组类型。

C 中的表达式可以具有数组类型，但这不会将数组作为值产生。相反，它会自动转换为指向数组索引为零的元素的指针。代码可以对指针进行操作，并通过它对数组的单个元素进行操作，但无法将数组作为一个整体获取和操作。

此转换规则有三个例外，但它们都没有提供将数组作为整体操作的方法。

首先，对具有数组类型的表达式应用 ‘&’ 会以数组类型给出数组的地址。但是，你不能以这种方式对整个数组进行操作——如果应用 ‘*’ 来获取数组，该表达式会像往常一样转换为指向其第零个元素的指针。

其次，运算符 `sizeof`、`_Alignof` 和 `typeof` 不会将数组转换为指针；它们将其保留为数组。但它们不操作数组的数据——它们只提供有关其类型的信息。

第三，用作数组初始化器的字符串常量不会转换为指针——相反，在该特殊情况下，声明会复制该字符串的内容。

你可以复制数组的内容，但不能使用赋值运算符。你可以通过调用库函数 `memcpy` 或 `memmove` 来实现（请参见《GNU C 库参考手册》中的“复制和连接”一节）。此外，当结构体仅包含一个数组时，你可以复制该结构体。

如果数组本身是一个声明的变量，或者是作为左值的结构体或联合体的一部分，那么数组本身就是一个左值。当你从元素构造数组时（参见第 16.8 节 [构造数组值]，第 96 页），该数组不是左值。

### 16.7 多维数组

严格来说，C 中的所有数组都是一维的。但是，你可以创建一个数组的数组，这或多或少等同于多维数组。例如，

```c
struct chesspiece *board[8][8];
```

声明一个包含 8 个数组的数组，每个数组包含 8 个指向 `struct chesspiece` 的指针。这种数据类型可以表示棋盘游戏的状态。访问一个方格的内容需要两个数组索引操作，每个维度一个。例如，你可以写 `board[row][column]`，假设 `row` 和 `column` 是具有适当范围内整数值的变量。

C 如何理解 `board[row][column]`？首先，`board` 会自动转换为指向 `board` 第零个元素（索引为零）的指针。向其添加 `row` 会使其指向所需的元素。因此，`board[row]` 的值是 `board` 的一个元素——一个包含 8 个指针的数组。

但是，作为具有数组类型的表达式，它会自动转换为指向该数组第零个元素的指针。第二个数组索引操作 `[column]` 从该数组中访问所选元素。

如上所示，指向数组的指针类型在 C 中是有意义的。你可以这样声明一个指向棋盘数组某一行的变量：

```c
struct chesspiece *(*rowptr)[8];
```

它指向一个包含 8 个指向 `struct chesspiece` 的指针的数组。你可以这样为其赋值：

```c
rowptr = &board[5];
```

维度不必长度相等。这里我们将 `statepop` 声明为一个数组，用于存储美国每个州自 1900 年以来每年的人口：

```
#define NSTATES 50
{
  int nyears = current_year - 1900 + 1;
  int statepop[NSTATES][nyears];
  ...
}
```

变量 `statepop` 是一个包含 `NSTATES` 个子数组的数组，每个子数组按年份（从 1900 年开始计算）索引。因此，要获取特定州和年份的元素，我们必须首先按表示州的数字下标，其次按年份的索引下标：

```
statepop[state][year - 1900]
```

多维数组中的子数组在内存中连续分配，在每个子数组内，其元素也在内存中连续分配。处理数组中所有元素的最高效方式是扫描最后一个下标，在


最内层循环。这意味着连续访问会访问连续的内存位置，从而优化处理器内存缓存的使用。例如：

```
int total = 0;
float average;

for (int state = 0; state < NSTATES; ++state)
{
  for (int year = 0; year < nyears; ++year)
  {
    total += statepop[state][year];
  }
}
average = total / nyears;
```

C 对多维数组的布局与 Fortran 的布局不同。在 Fortran 中，多维数组不是数组的数组；相反，多维数组是一种原始特性，且第一个索引在连续内存位置之间变化最快。因此，C 中 50x114 数组的内存布局与 Fortran 中 114x50 数组的内存布局相匹配。

### 16.8 构造数组值

你可以通过将元素写在花括号内，并在其前加上带括号的数组类型说明符来构造数组。无需指定数组长度，因为元素数量决定了长度。构造函数如下所示：

```
(eltype[]) { elements };
```

下面是一个示例，它构造一个字符串指针数组：

```
(char *[]) { "x", "y", "z" };
```

其效果等同于使用相同的初始化器声明一个数组，如下所示：

```
char array[] = { "x", "y", "z" };
```

然后使用该数组。

如果所有元素都是简单常量表达式，或由其组成，则复合字面量可以强制转换为指向其第零个元素的指针，并用于初始化文件作用域变量（参见第 20.6 节 [文件作用域变量]，第 124 页），如下所示：

```
char ***foo = (char **) { "x", "y", "z" };
```

foo 的数据类型是 char **，这是一种指针类型，而不是数组类型。该声明等同于定义然后使用数组类型变量：

```
char *nameless_array[] = { "x", "y", "z" };
```

```
char **foo = &nameless_array[0];
```

### 16.9 可变长度数组

在 GNU C 中，你可以像声明其他数组一样声明可变长度数组，但其长度不是常量表达式。存储在声明点分配，并在包含声明的块作用域退出时释放。例如：

```
#include <stdio.h> /* Defines FILE. */
#include <string.h> /* Declares str. */

FILE *
concat_fopen (char *s1, char *s2, char *mode)
{
  char str[strlen (s1) + strlen (s2) + 1];
  strcpy (str, s1);
  strcat (str, s2);
  return fopen (str, mode);
}
```

（这使用了一些标准库函数；请参见《GNU C 库参考手册》中的“字符串和数组实用程序”章节。）

数组长度在存储分配时只计算一次，并为数组的作用域记住，以防它在 `sizeof` 中使用。

**警告**：如果大小可能非常大（超过 100,000），或在递归函数中，请不要分配可变长度数组，因为这可能导致栈溢出。请改为动态分配数组（参见第 15.3 节 [动态内存分配]，第 76 页）。

跳出或跳出数组名称的作用域会释放存储。不允许跳入作用域；这会给出错误消息。

你也可以将可变长度数组用作函数参数：

```
struct entry
tester (int len, char data[len][len])
{
  ...
}
```

通常，使用数组类型声明的函数参数实际上是指向已存在数组的指针。调用函数不会分配数组，因此使用此结构没有特别的栈溢出危险。

要先传递数组再传递长度，请在函数参数列表中使用前置声明（另一种 GNU 扩展）。例如，

```
struct entry
tester (int len; char data[len][len], int len)
{
  ...
}
```

分号前的 `int len` 是一个 _参数前置声明_，其目的是在解析 `data` 的声明时使名称 `len` 已知。

你可以在参数列表中编写任意数量的此类参数前置声明。它们可以用逗号或分号分隔，但最后一个必须以分号结尾，后面跟着“真实”的参数声明。每个前置声明必须在参数名和数据类型上与“真实”声明匹配。ISO C11 不支持参数前置声明。

## 17 枚举类型

一个 *枚举类型* 表示一组有限的整数值，每个值都有一个名称。它实际上等效于原始整数类型。

假设我们有一个要存储在整数变量中的可能情绪状态列表。我们可以使用枚举为这些备选值命名：

```
enum emotion_state { neutral, happy, sad, worried,
  calm, nervous };
```

（别管这是一种对情绪状态进行分类的简单方法；这只是一个代码示例。）

枚举内部的名称称为 *枚举常量*。枚举类型将它们定义为常量，其值为连续整数；*neutral* 是 0，*happy* 是 1，*sad* 是 2，依此类推。或者，你可以像这样显式指定枚举常量的值：

```
enum emotion_state { neutral = 2, happy = 5,
  sad = 20, worried = 10,
  calm = -5, nervous = -300 };
```

每个未指定值的枚举常量将获得值零（如果它在开头）或下一个连续整数。

```
/* neutral is 0 by default,
   and worried is 21 by default. */
enum emotion_state { neutral,
    happy = 5, sad = 20, worried,
    calm = -5, nervous = -300 };
```

如果枚举常量已过时，你可以通过在枚举常量的声明中包含属性来指定使用它应产生警告。带有此属性的 *happy* 如下所示：

```
happy __attribute__ ((deprecated ("Impossible under plutocratic rule"))) = 5,
```

请参见附录 D [属性]，第 221 页。

你可以使用枚举类型声明变量：

```
enum emotion_state feelings_now;
```

在 C 代码本身中，这等同于声明变量 *int*。（如果所有枚举值都是正数，则等效于 *unsigned int*。）但是，使用枚举类型声明在调试方面有优势，因为 GDB 知道应使用相应名称显示变量的当前值。如果变量的类型是 *int*，GDB 只能将值显示为数字。

跟在 *enum* 后面的标识符称为 *类型标签*，因为它区分不同的枚举类型。类型标签在单独的名称空间中，并且像 C 中大多数其他名称一样属于作用域。有关说明，请参见第 15.21 节 [类型标签]，第 88 页。

你可以像结构体或联合体类型标签一样预声明 *enum* 类型标签，如下所示：

```
enum foo;
```

在完成定义之前，枚举类型是不完整的。

你可以选择在枚举值列表末尾包含一个尾随逗号：

```
enum emotion_state { neutral, happy, sad, worried,
 calm, nervous };
```

这在某些宏定义中很有用，因为它使你能够在不知道哪个是最后一个的情况下组装枚举常量列表。额外的逗号绝不会改变枚举的含义。

## 18 定义 typedef 名称

你可以将数据类型关键字定义为任何类型的别名，然后在语法上像使用内置类型关键字（如 `int`）一样使用该别名。你使用 `typedef` 来完成此操作，因此这些别名也称为 *typedef 名称*。

`typedef` 后面跟着看起来就像变量声明的文本，但它不是声明变量，而是定义数据类型关键字。

下面是如何将 `fooptr` 定义为类型 `struct foo *` 的 typedef 别名，然后声明 `x` 和 `y` 为该类型的变量：

```
typedef struct foo *fooptr;
```

```
fooptr x, y;
```

该声明等同于以下声明：

```
struct foo *x, *y;
```

你可以为任何类型定义 typedef 别名。例如，这使 `frobcount` 成为类型 `int` 的别名：

```
typedef int frobcount;
```

这并不定义与 `int` 不同的新类型。相反，`frobcount` 是类型 `int` 的另一个名称。一旦变量被声明，声明使用哪个名称就无关紧要了。

但是，`frobcount` 和 `int` 之间存在语法差异：typedef 名称不能与 `signed`、`unsigned`、`long` 或 `short` 一起使用。它必须独自指定类型。因此你不能这样写：

```
unsigned frobcount f1; /* Error! */
```

但你可以这样写：

```
typedef unsigned int unsigned_frobcount;
```

```
unsigned_frobcount f1;
```

换句话说，typedef 名称不是 *关键字*（如 `int`）的别名。它代表一个 *类型*，该类型可以是 `int` 类型。

typedef 名称与函数和变量在同一名称空间中，因此你不能为 typedef 和函数，或 typedef 和变量使用相同的名称。当 typedef 在代码块内声明时，它仅在该块内有效。

**警告**：避免定义以 `'_t'` 结尾的 typedef 名称，因为其中许多都有标准含义。

你可以将 typedef 名称重新定义为与其首次定义完全相同的类型，但不能将 typedef 名称重新定义为不同的类型，即使两种类型兼容。例如，这是有效的：

```
typedef int frobcount;
typedef int frobzcount;
typedef frobcount frozcount;
typedef frozcount frobcount;
```


因为每个 typedef 名称总是使用相同的类型 (int) 定义，但这无效：

```
enum foo {f1, f2, f3};
typedef enum foo frobcount;
typedef int frobcount;
```

尽管类型 enum foo 与 int 兼容，但它们不是同一种类型。

## 19 语句

语句指定要执行的计算以产生效果；它不产生值，如表达式那样。一般来说，语句以分号（';'）结尾，但块（或多或少是语句）是这条规则的例外。

使用语句的地方是在块内部和复合语句内部。复合语句包含一个或两个嵌套语句的组件。每个这样的组件必须由且仅由一条语句组成。在这样的组件中放置多条语句的方法是将它们分组为一个块（参见第 19.4 节 [Blocks]，第 103 页），这算作一条语句。

以下各节描述各种语句。

### 19.1 表达式语句

在 C 中最常见的语句类型是表达式语句。它由一个表达式和一个分号组成。表达式的值会被丢弃，因此有用的表达式是那些具有副作用的表达式：赋值表达式、自增和自减表达式以及函数调用。以下是表达式语句的示例：

```
x = 5;        /* Assignment expression. */
p++;          /* Increment expression. */
printf ("Done\n");  /* Function call expression. */
*p;           /* Cause SIGSEGV signal if p is null. */
x + y;        /* Useless statement without effect. */
```

在非常不寻常的情况下，我们使用表达式语句，其目的是在地址无效时产生故障：

```
volatile char *p;
...
*p;           /* Cause signal if p is null. */
```

如果 p 的目标未声明为 volatile，编译器可能会优化掉内存访问，因为它知道该值并未真正使用。参见第 21.2 节 [volatile]，第 128 页。

### 19.2 if 语句

if 语句计算一个表达式以决定是否执行以下语句。它的形式如下：

```
if (condition)
execute-if-true
```

它首先计算 condition 的值。如果该值为真（非零），则执行语句 execute-if-true。如果 condition 的值为假（零），则不执行 execute-if-true；而是什么也不做。

这是一个复合语句，因为它包含一个嵌套语句的组件 if-true-substatement。它必须且只能是一条语句。在那里放置多条语句的方法是将它们分组为一个块（参见第 19.4 节 [Blocks]，第 103 页）。

### 19.3 if-else 语句

if-else 语句计算一个表达式以决定执行两个嵌套语句中的哪一个。它的形式如下：

```
if (condition)
    if-true-substatement
else
    if-false-substatement
```

它首先计算 condition 的值。如果该值为真（非零），则执行语句 if-true-substatement。如果 condition 的值为假（零），则改为执行语句 if-false-substatement。

这是一个复合语句，因为它包含嵌套语句的组件 if-true-substatement 和 if-false-substatement。每个组件必须且只能是一条语句。在这样的组件中放置多条语句的方法是将它们分组为一个块（参见第 19.4 节 [Blocks]，第 103 页）。

### 19.4 块

块是一种包含多种语句的结构。它以 '{' 开始，以 '}' 结束，中间包含一系列语句和声明。块的另一个名称是复合语句。

块是语句吗？是的，也不是。它看起来不像普通语句——它不以分号结尾。但你可以像使用语句一样使用它；在任何需要或允许语句的地方，你都可以写一个块，并将该块视为语句。

到目前为止，块似乎是一种语法不寻常的语句。但这并不完全正确：函数体也是一个块，而那个块绝对不是语句。函数头后面的文本不被视为语句；那里只允许函数体，其他任何东西都没有意义。

在形式语法中，我们必须做出选择——块要么是一种语句，要么不是。但本手册是为人类编写的，而不是为解析器生成器编写的。对人类来说，最清晰的答案是：“块在某种意义上是一种语句。”

不是函数体的块称为内部块或嵌套块。你可以将嵌套块直接放在另一个块内部，但更常见的是，嵌套块位于某个复合语句内部，例如 for 语句或 if 语句。

在 C 中，嵌套块有两种用途：

- 为局部声明指定作用域。例如，局部变量的作用域是最内层包含块的其余部分。
- 在语法上要求一条语句的地方编写一系列语句。例如，if 语句的 execute-if-true 是一条语句。要在那里放置多条语句，必须将它们包装在一个块中，如下所示：

```
if (x < 0)
{
    printf ("x was negative\n");
    x = -x;
}
```

这个示例（从上面重复）展示了一个同时服务于两种目的的嵌套块：它在 while 语句的主体中包含两条语句（加上一个声明），并为 q 的声明提供作用域。

```
void
free_intlist (struct intlistlink *p)
{
  while (p)
  {
    struct intlistlink *q = p;
    p = p->next;
    free (q);
  }
}
```

### 19.5 return 语句

return 语句使包含的函数立即返回。它有两种形式。这种形式不指定返回值：

```
return;
```

这种形式用于返回类型为 void 的函数（参见第 11.4 节 [The Void Type]，第 50 页）。你也可以在返回非 void 数据的函数中使用它，但这是个坏主意，因为它会导致函数返回垃圾值。

指定值的形式如下：

```
return value;
```

它计算表达式值并使函数返回该值。如果需要，该值会进行类型转换以匹配函数声明的返回值类型，其工作方式类似于将值赋给该类型的变量。

### 19.6 循环语句

当你需要反复执行一系列语句进行迭代时，可以使用循环语句。C 提供了几种不同的循环语句，将在以下小节中描述。

每种循环语句都是复合语句，因为它包含一个称为 body 的组件，该组件是嵌套语句。大多数情况下，body 是一个块。

#### 19.6.1 while 语句

while 语句是最简单的循环结构。它的形式如下：

```
while (test)
  body
```

在这里，body 是要重复的语句（通常是嵌套块），test 是控制是否再次重复的测试表达式。循环的每次迭代首先计算 test，如果它为真（非零），则表示循环应再次执行 body 然后重新开始。

以下是通过 next 字段链接的结构链中推进到最后一个结构的示例：

```c
#include <stddef.h> /* Defines NULL. */
...
while (chain->next != NULL)
    chain = chain->next;
```

这段代码假设链一开始不是空的；如果链是空的（即 chain 是空指针），代码在尝试解引用该空指针时会收到 SIGSEGV 信号（参见附录 E [Signals]，第 223 页）。

#### 19.6.2 do-while 语句

do-while 语句是一种在迭代结束时执行测试的简单循环结构。

```c
do
  body
while (test);
```

在这里，body 是要重复的语句（可能是块），test 是控制是否再次重复的表达式。

循环的每次迭代首先执行 body。然后计算 test，如果它为真（非零），则表示返回并重新从 body 开始。如果 test 为假（零），则循环停止重复，执行继续往后进行。

#### 19.6.3 break 语句

break 语句的形式为 `break;`。其效果是立即退出最内层的循环结构或 switch 语句（参见第 19.7 节 [switch Statement]，第 109 页）。

例如，这个循环会推进 p，直到遇到下一个空字符或换行符。

```c
while (*p)
  {
    /* End loop if we have reached a newline.  */
    if (*p == '\n')
      break;
    p++;
  }
```

当存在嵌套循环时，break 语句会退出包含它的最内层循环。

```c
struct list_if_tuples
  {
    struct list_if_tuples next;
    int length;
    data *contents;
  };
```

```c
void
process_all_elements (struct list_if_tuples *list)
  {
```





```c
while (list)
{
    /* Process all the elements in this node's vector,
       stopping when we reach one that is null.  */
    for (i = 0; i < list->length; i++)
    {
        /* Null element terminates this node's vector.  */
        if (list->contents[i] == NULL)
            /* Exit the for loop.  */
            break;
        /* Operate on the next element.  */
        process_element (list->contents[i]);
    }

    list = list->next;
}
```

在 C 中，退出外层循环的唯一方法是使用 goto（参见第 19.12 节 [goto 语句]，第 113 页）。

#### 19.6.4 for 语句

for 语句使用写在圆括号组内的三个表达式来定义循环的重复。第一个表达式说明如何准备开始循环。第二个表达式说明在每次迭代之前如何测试是否继续循环。第三个表达式说明在一次迭代结束时如何推进，以进行下一次迭代。全部合起来，它是这样的：

```c
for (start; continue-test; advance)
    body
```

for 语句首先要做的事情是计算 start。接下来要做的事情是计算表达式 continue-test。如果该表达式为假（零），for 语句会立即结束，因此循环体会被执行零次。

但是，如果 continue-test 为真（非零），for 语句会执行循环体，然后执行 advance。然后它会循环回到几乎顶部的位置，再次测试 continue-test。但是它不会再次计算 start。

#### 19.6.5 for 语句示例

以下是迭代斐波那契函数中的 for 语句：

```c
int i;
for (i = 1; i < n; ++i)
    /* If n is 1 or less, the loop runs zero times,  */
    /* since i < n is false the first time.  */
    {
    /* Now last is fib (i)
       and prev is fib (i - 1).  */
    /* Compute fib (i + 1).  */
int next = prev + last;
/* Shift the values down. */
prev = last;
last = next;
/* Now last is fib (i + 1)
   and prev is fib (i).
   But that won't stay true for long,
   because we are about to increment i. */
}
```

在这个示例中，start 是 i = 1，意思是将 i 设置为 1。continue-test 是 i < n，意思是只要 i 小于 n 就继续重复循环。advance 是 i++，意思是将 i 增加 1。循环体是一个包含一个声明和两条语句的块。

#### 19.6.6 省略的 for 表达式

一个完整的 for 语句包含所有这些部分，

```c
for (start; continue-test; advance)
body
```

但是，你可以省略括号内的三个表达式中的任何一个。圆括号和两个分号在语法上是必需的，但它们之间的表达式可能缺失。缺失的表达式意味着该循环不使用 for 语句的那个特定功能。

与其使用 start，不如在 for 语句之前进行循环准备：效果是一样的。因此，我们可以这样写前一个示例的开头：

```c
int i = 0;
for ( ; i < n; ++i)
```

而不是这样：

```c
int i;
for (i = 0; i < n; ++i)
```

省略 continue-test 意味着循环会永远运行（或直到其他东西导致退出它）。循环内部的语句可以测试终止条件并使用 'break;' 退出。这更灵活，因为你可以将这些测试放在循环中的任何位置，而不仅仅是在开头。

将表达式放在 advance 中几乎等同于将其写在循环体末尾；它几乎做同样的事情。唯一的区别是针对 continue 语句（参见第 19.6.8 节 [continue 语句]，第 108 页）。因此，我们可以这样写：

```c
for (i = 0; i < n;)
{
...
++i;
}
```

而不是这样：

```c
for (i = 0; i < n; ++i)
{
} ...
```

选择主要取决于对程序员来说什么更易读。但是，还有一个语法上的区别：`advance` 是一个表达式，而不是语句。它不能包含循环、块、声明等。

#### 19.6.7 for 索引声明

你可以直接在 `for` 循环的 _起始_ 部分声明循环索引变量，如下所示：

```c
for (int i = 0; i < n; ++i)
{
... 
}
```

这种 _起始_ 仅限于单个声明；它可以声明一个或多个变量，用逗号分隔，所有变量都具有相同的 _基类型_（本示例中为 `int`）：

```c
for (int i = 0, j = 1, *p = NULL; i < n; ++i, ++j, ++p)
{
... 
}
```

这些变量的作用域是整个 `for` 语句。有关 _基类型_ 的说明，请参见第 20.1 节 [变量声明]，第 119 页。

在 `for` 语句中声明的变量应该有初始化器。省略初始化会使变量具有不可预测的初始值，因此此代码是错误的。

```c
for (int i; i < n; ++i)
{
... 
}
```

#### 19.6.8 continue 语句

`continue` 语句形式为 `continue;`，其效果是立即跳转到最内层循环结构的末尾。如果是 `for` 循环，接下来发生的事情是执行循环的 _推进_ 表达式。

例如，这个循环会递增 `p`，直到遇到下一个空字符或换行符，并以（未显示的某种方式）对行中的所有字符进行操作，但空格除外。它对空格所做的只是跳过它们。

```c
for (; *p; ++p)
{
/* End loop if we have reached a newline. */
if (*p == '\n')
break;
/* Pay no attention to spaces. */
if (*p == ' ')
continue;
/* Operate on the next character. */
... 
}
```

执行 `continue;` 会跳过循环体，但不会跳过推进表达式，p++。

我们也可以这样写：

```c
for (;; ++p)
{
    /* Exit if we have reached a newline. */
    if (*p == '\n')
        break;
    /* Pay no attention to spaces. */
    if (*p == ' ')
    {
        /* Operate on the next character. */
        ...
    }
}
```

使用 continue 的优点是减少了嵌套深度。

将 continue 与 break 语句进行对比。参见第 19.6.3 节 [break 语句]，第 105 页。

### 19.7 switch 语句

switch 语句根据表达式的值选择要运行的代码。圆括号中的表达式跟在关键字 switch 之后。之后是所有要在其中选择的情况，位于花括号内。它是这样的：

```c
switch (selector)
{
    cases...
}
```

一个 case 可以是这样的：

```c
case value:
    statements
    break;
```

意思是“如果 selector 碰巧具有值 value，则来这里”，或者是这样的（GNU C 扩展）：

```c
case rangestart ... rangeend:
    statements
    break;
```

意思是“如果 selector 碰巧具有介于 rangestart 和 rangeend 之间（包含两端）的值，则来这里”。参见第 19.10 节 [案例范围]，第 112 页。

case 标签中的值必须归约为整数常量。它们可以使用算术运算和枚举常量，但不能引用内存中的数据，因为它们必须在编译时计算。如果两个 case 标签指定相同的值，或重叠的范围，或一个是范围而另一个是该范围内的值，则是错误。

你还可以定义一个 default case 来处理“任何其他值”，如下所示：

```c
default:
    statements
    break;
```

如果 switch 语句没有 default: 标签，那么当值与任何 case 都不匹配时，它什么也不做。

switch 语句内部的花括号组是一个块，你可以像在任何其他块中一样声明具有该作用域的变量（参见第 19.4 节 [块]，第 103 页）。但是，这些声明中的初始化器不一定在每次运行 switch 语句时都会执行，因此最好避免为它们提供初始化器。

switch 语句内部的 break; 会立即退出 switch 语句。参见第 19.6.3 节 [break 语句]，第 105 页。

如果一个 case 的代码末尾没有 break;，执行将继续进入下一个 case 的代码。这种情况更多是出于错误而非故意，但由于此功能在实际代码中被使用，我们无法消除它。

**警告：** 当一个 case 有意落入下一个 case 时，请写一个类似 'falls through' 的注释来说明这是故意的。这样，其他程序员就不会假设这是错误并错误地“修复”它。

连续的 case 语句，吹毛求疵地说，可以被视为贯穿的一个实例，但我们不这样考虑或对待它们，因为它们不会让任何人困惑。

### 19.8 switch 语句示例

以下是使用 switch 语句区分字符的示例：

```c
struct vp { int vowels, punct; };

struct vp
count_vowels_and_punct (char *string)
{
  int c;
  int vowels = 0;
  int punct = 0;
  /* Don't change the parameter itself.  */
  /* That helps in debugging.  */
  char *p = string;
  struct vp value;

  while (c = *p++)
    switch (c)
      {
      case 'y':
      case 'Y':
        /* We assume y_is_consonant will check surrounding
           letters to determine whether this y is a vowel.  */
        if (y_is_consonant (p - 1))
          break;

      /* Falls through  */
```





```
case 'a':
case 'e':
case 'i':
case 'o':
case 'u':
case 'A':
case 'E':
case 'I':
case 'O':
case 'U':
vowels++;
break;
case ',':
case '.':
case '?':
case '!':
case ';':
case ':':
case '\'':
case '\\':
punct++;
break;
}
```

```
value.vowels = vowels;
value.punct = punct;
return value;
}
```

### 19.9 Duff's Device

switch 语句中的 case 可以位于其他控制结构内部。例如，我们可以使用一种称为 Duff's device 的技术来优化这个简单的函数，

```
void
copy (char *to, char *from, int count)
{
while (count > 0)
*to++ = *from++, count--;
}
```

该函数将从 from 开始的内存复制到以 to 开始的内存。

Duff's device 涉及展开循环，以便每次循环复制多个字符，并使用 switch 语句在适当的点进入循环体：

```
void
copy (char *to, char *from, int count)
{
    if (count <= 0)
        return;
    int n = (count + 7) / 8;
    switch (count % 8)
    {
        do {
        case 0: *to++ = *from++;
        case 7: *to++ = *from++;
        case 6: *to++ = *from++;
        case 5: *to++ = *from++;
        case 4: *to++ = *from++;
        case 3: *to++ = *from++;
        case 2: *to++ = *from++;
        case 1: *to++ = *from++;
        } while (--n > 0);
    }
}
```

### 19.10 Case Ranges

您可以在单个 case 标签中指定一系列连续的值，如下所示：

```
case low ... high:
```

这与为 low 到 high（包含两端）之间的每个整数值编写相应数量的单独 case 标签的效果相同。

此功能对于 ASCII 字符代码的范围尤其有用：

```
case 'A' ... 'Z':
```

小心！对于整数，请在 ... 两侧写空格，以防止解析错误。例如，请这样写：

```
case 1 ... 5:
```

而不是这样：

```
case 1...5:
```

### 19.11 Null Statement

空语句只是一个分号。它什么也不做。

空语句是一种占位符，用于语法上需要语句但无需执行任何操作的情况。例如，有时 for 循环的所有工作都在 for 头部本身完成，循环体无事可做。下面是一个在数组中查找第一个换行符的示例：

```
for (p = array; *p != '\n'; p++)
    ;
```

### 19.12 goto Statement and Labels

goto 语句如下所示：

```
goto label;
```

其效果是立即将控制权转移到当前函数的另一部分——即名为 label 的标签定义处。

普通标签定义如下所示：

```
label:
```

它可以出现在任何语句之前。不能将 default 用作标签，因为它在 switch 语句中有特殊含义。

普通标签不需要单独声明；定义它就足够了。

下面是使用 goto 实现等效于 do-while 循环的示例：

```
{
  loop_restart:
    body
    if (condition)
      goto loop_restart;
}
```

标签的名称空间与变量和函数的名称空间分开。因此，以这两种方式使用单个名称不会出错：

```
{
  int foo;   // Variable foo.
  foo:       // Label foo.
    body
    if (foo > 0)   // Variable foo.
      goto foo;   // Label foo.
}
```

块对普通标签没有影响；每个标签名称在其出现的整个函数范围内都有定义。使用 goto 跳入块看起来很奇怪，但它是有效的。例如，

```
if (x < 0)
  goto negative;
if (y < 0)
{
  negative:
    printf ("Negative\n");
    return;
}
```

如果 goto 跳入变量的作用域，它不会初始化该变量。例如，如果 x 为负，

```
if (x < 0)
  goto negative;
if (y < 0)
{
  int i = 5;
  negative:
      printf("Negative, and i is %d\n", i);
      return;
}
```

会打印乱码，因为 i 未初始化。

如果块声明了变长自动数组，跳入它会导致编译错误。但是，跳出变长数组的作用域工作正常，并会释放其存储。

标签不能直接出现在声明之前，因此代码不能直接跳转到它。例如，这不被允许：

```
{
    goto foo;
foo:
    int x = 5;
    bar(&x);
}
```

解决方法是在标签后直接添加一条语句，甚至是一条空语句。例如：

```
{
    goto foo;
foo:
    ;
    int x = 5;
    bar(&x);
}
```

同样，标签不能是块中的最后一项。解决方法相同：在标签后添加一个分号。

这些对标签的不必要限制毫无意义，原则上应予以删除；但由于标签和 goto 很少是编写程序的最佳方式，因此它们只造成很小的危害。

这些示例都是人为的；用其他方式编写它们而不使用 goto 会更自然。例如，打印 'Negative' 的示例的干净写法是这样的：

```
if (x < 0 || y < 0)
{
    printf("Negative\n");
    return;
}
```

很难构建简单的示例，其中 goto 实际上是编写程序的最佳方式。它很少有好的用途往往出现在复杂代码中，因此不适合用于解释 goto 的含义。

使用 goto 的唯一好时机是当它使代码比任何替代方案都更简单时。向后跳转很少可取，因为通常其他循环和控制结构会给出更简单的代码。使用 goto 向前跳转更常可取，例如当函数需要在错误情况下进行一些处理，并且错误可能发生在函数内的各种不同位置时。

### 19.13 Locally Declared Labels

在 GNU C 中，您可以在任何嵌套块作用域中声明局部标签。局部标签在 goto 语句中的用法与普通标签相同，但只能在声明它的块内引用。

局部标签声明如下所示：

```
__label__ label;
```

或

```
__label__ label1, label2, ...;
```

局部标签声明必须位于块的开头，在任何普通声明或语句之前。

标签声明声明标签名称，但不定义标签本身。这通常通过 label1: 完成，放在块中的某个语句之前。

局部标签功能对于复杂宏很有用。如果宏包含嵌套循环，goto 可用于跳出循环。但是，不能使用作用域为整个函数的普通标签：如果宏在一个函数中被多次展开，该标签将在该函数中被多次定义。局部标签避免了这个问题。例如：

```
#define SEARCH(value, array, target) \
do { \
__label__ found; \
__auto_type __SEARCH_target = (target); \
__auto_type __SEARCH_array = (array); \
int i, j; \
int value; \
for (i = 0; i < max; i++) \
for (j = 0; j < max; j++) \
if (__SEARCH_array[i][j] == __SEARCH_target) \
{ (value) = i; goto found; } \
(value) = -1; \
found: \
} while (0)
```

这也可以使用语句表达式编写（参见第 19.15 节 [Statement Exprs]，第 117 页）：

```
#define SEARCH(array, target) \
({ \
__label__ found; \
__auto_type __SEARCH_target = (target); \
__auto_type __SEARCH_array = (array); \
int i, j; \
int value; \
for (i = 0; i < max; i++) \
for (j = 0; j < max; j++) \
if (__SEARCH_array[i][j] == __SEARCH_target) \
{ (value) = i; goto found; } \
(value) = -1; \
found: \
value; \
})
```

普通标签在其定义的函数范围内可见，且仅在该函数内可见。但是，块中显式声明的局部标签在该块内的嵌套函数定义中可见。详情请参见第 22.7.3 节 [Nested Functions]，第 146 页。

参见第 19.12 节 [goto Statement]，第 113 页。

### 19.14 Labels as Values

在 GNU C 中，您可以使用一元运算符 `&&` 获取当前函数中定义的标签（或包含函数中定义的局部标签）的地址。该值的类型为 `void *`。该值是一个常量，可以在该类型常量有效的任何地方使用。例如：

```
void *ptr;
...
ptr = &&foo;
```

要使用这些值，需要一种跳转到其中一个标签的方法。这是通过计算 goto 语句^1，`goto *exp;` 完成的。例如，

```
goto *ptr;
```

允许任何类型为 `void *` 的表达式。

参见第 19.12 节 [goto Statement]，第 113 页。

#### 19.14.1 Label Value Uses

标签值常量的一个用途是初始化静态数组以充当跳转表：

```
static void *array[] = { &&foo, &&bar, &&hack };
```

然后您可以通过索引选择标签，如下所示：

```
goto *array[i];
```

请注意，这不会检查下标是否越界——C 中的数组索引从不检查这一点。

您可以通过将一个标签减去其他标签，使表项成为偏移量而不是地址。下面是一个示例：

```
static const int array[] = { &&foo - &&foo, &&bar - &&foo,
&&hack - &&foo };
```

```
goto *(&&foo + array[i]);
```

在共享库中，使用偏移量更可取，因为它避免了对数组元素进行动态重定位的需要；因此，数组可以是只读的。

1 Fortran 中类似的功能称为 assigned goto，但这个名称在 C 中似乎不合适，因为您可以用标签地址做的事情不仅仅是将其存储在特殊标签变量中。




An array of label values or offsets serves a purpose much like that of the `switch` statement. The `switch` statement is cleaner, so we use `switch` by preference when feasible.

标签值或偏移量的数组的作用与 `switch` 语句类似。`switch` 语句更简洁，因此在可行时我们优先使用 `switch`。

Another use of label values is in an interpreter for threaded code. The labels within the interpreter function can be stored in the threaded code for super-fast dispatching.

标签值的另一种用途是在线程代码的解释器中。解释器函数中的标签可以存储在线程代码中，以实现超快速分发。

#### 19.14.2 Label Value Caveats

#### 19.14.2 标签值注意事项

Jumping to a label defined in another function does not work. It can cause unpredictable results.

跳转到另一个函数中定义的标签不起作用。这可能导致不可预测的结果。

The best way to avoid this is to store label values only in automatic variables, or static variables whose names are declared within the function. Never pass them as arguments.

避免这种情况的最佳方法是仅将标签值存储在自动变量中，或存储在名称在函数内声明的静态变量中。绝不要将它们作为参数传递。

An optimization known as cloning generates multiple simplified variants of a function's code, for use with specific fixed arguments. Using label values in certain ways, such as saving the address in one call to the function and using it again in another call, would make cloning give incorrect results. These functions must disable cloning.

一种称为克隆的优化会生成函数代码的多个简化变体，用于特定的固定参数。以特定方式使用标签值，例如在一次函数调用中保存地址并在另一次调用中再次使用，会导致克隆产生错误结果。这些函数必须禁用克隆。

Inlining calls to the function would also result in multiple copies of the code, each with its own value of the same label. Using the label in a computed goto is no problem, because the computed goto inhibits inlining. However, using the label value in some other way, such as an indication of where an error occurred, would be optimized wrong. These functions must disable inlining.

内联函数调用也会导致代码的多个副本，每个副本都有相同标签的自己的值。在计算 goto 中使用标签没有问题，因为计算 goto 会阻止内联。但是，以其他方式使用标签值，例如作为错误发生位置的指示，会被错误优化。这些函数必须禁用内联。

To prevent inlining or cloning of a function, specify `__attribute__((__noinline__, __noclone__))` in its definition. See Appendix D [Attributes], page 221.

要防止函数的内联或克隆，请在其定义中指定 `__attribute__((__noinline__, __noclone__))`。参见附录 D [属性]，第 221 页。

When a function uses a label value in a static variable initializer, that automatically prevents inlining or cloning the function.

当函数在静态变量初始化器中使用标签值时，这会自动防止内联或克隆该函数。

### 19.15 Statements and Declarations in Expressions

### 19.15 表达式中的语句和声明

A block enclosed in parentheses can be used as an expression in GNU C. This provides a way to use local variables, loops and switches within an expression. We call it a _statement expression_.

在 GNU C 中，用括号括起来的块可以用作表达式。这提供了一种在表达式中使用局部变量、循环和开关的方法。我们称之为 _语句表达式_。

Recall that a block is a sequence of statements surrounded by braces. In this construct, parentheses go around the braces. For example:

请记住，块是由大括号括起来的一系列语句。在此结构中，括号括在大括号外面。例如：

```
({
 int y = foo (); int z;
 if (y > 0) z = y;
 else z = - y;
 z;
})
```

is a valid (though slightly more complex than necessary) expression for the absolute value of `foo ()`.

这是一个有效的（虽然比必要的稍微复杂一点）表达式，用于 `foo ()` 的绝对值。

The last statement in the block should be an expression statement; an expression followed by a semicolon, that is. The value of this expression serves as the value of statement expression. If the last statement is anything else, the statement expression's value is `void`.

块中的最后一条语句应该是一个表达式语句；也就是说，一个后跟分号的表达式。这个表达式的值作为语句表达式的值。如果最后一条语句是其他任何内容，语句表达式的值是 `void`。

This feature is mainly useful in making macro definitions compute each operand exactly once. See Section 26.5.10.5 [Macros and Auto Type], page 181.

此功能主要用于使宏定义每个操作数只计算一次。参见第 26.5.10.5 节 [宏和自动类型]，第 181 页。

Statement expressions are not allowed in expressions that must be constant, such as the value for an enumerator, the width of a bit-field, or the initial value of a static variable.

语句表达式不允许出现在必须是常量的表达式中，例如枚举值、位字段的宽度或静态变量的初始值。

Jumping into a statement expression—with goto, or using a switch statement outside the statement expression—is an error. With a computed goto (see Section 19.14 [Labels as Values], page 116), the compiler can't detect the error, but it still won't work.

跳转到语句表达式内部——使用 goto，或在语句表达式外部使用 switch 语句——是错误的。使用计算 goto（参见第 19.14 节 [标签作为值]，第 116 页），编译器无法检测到错误，但它仍然无法工作。

Jumping out of a statement expression is permitted, but since subexpressions in C are not computed in a strict order, it is unpredictable which other subexpressions will have been computed by then. For example,

跳出语句表达式是允许的，但由于 C 中的子表达式不是按严格顺序计算的，到那时哪些其他子表达式已经被计算是不可预测的。例如，

```
foo (), (({ bar1 (); goto a; 0; }) + bar2 ()), baz();
```

calls foo and bar1 before it jumps, and never calls baz, but may or may not call bar2. If bar2 does get called, that occurs after foo and before bar1.

在跳转前调用 foo 和 bar1，永远不会调用 baz，但可能会也可能不会调用 bar2。如果 bar2 确实被调用，则发生在 foo 之后、bar1 之前。

## 20 Variables

## 20 变量

Every variable used in a C program needs to be made known by a _declaration_. It can be used only after it has been declared. It is an error to declare a variable name more than once in the same scope; an exception is that `extern` declarations and tentative definitions can coexist with another declaration of the same variable.

C 程序中使用的每个变量都需要通过 _声明_ 来声明。只有在声明后才能使用它。在同一作用域中多次声明同一个变量名是错误的；例外是 `extern` 声明和推定定义可以与同一变量的另一个声明共存。

Variables can be declared anywhere within a block or file. (Older versions of C required that all variable declarations within a block occur before any assignments.)

变量可以在块或文件中的任何位置声明。（旧版 C 要求块中的所有变量声明必须出现在任何赋值之前。）

Variables declared within a function or block are _local_ to it. This means that the variable name is visible only until the end of that function or block, and the memory space is allocated only while control is within it.

在函数或块中声明的变量是其 _局部_ 的。这意味着变量名仅在该函数或块结束之前可见，并且仅在控制在其中时才分配内存空间。

Variables declared at the top level in a file are called _file-scope_. They are assigned fixed, distinct memory locations, so they retain their values for the whole execution of the program.

在文件顶层声明的变量称为 _文件作用域_。它们被分配固定且不同的内存位置，因此在整个程序执行期间保留其值。

### 20.1 Variable Declarations

### 20.1 变量声明

Here's what a variable declaration looks like:

变量声明的形式如下：

```
keywords basetype decorated-variable [= init];
```

The keywords specify how to handle the scope of the variable name and the allocation of its storage. Most declarations have no keywords because the defaults are right for them.

关键字指定如何处理变量名的作用域及其存储的分配。大多数声明没有关键字，因为默认值对它们是正确的。

C allows these keywords to come before or after _basetype_, or even in the middle of it as in `unsigned static int`, but don't do that—it would surprise other programmers. Always write the keywords first.

C 允许这些关键字出现在 _基类型_ 之前或之后，甚至出现在中间，如 `unsigned static int`，但不要这样做——这会让其他程序员感到惊讶。始终先写关键字。

The _basetype_ can be any of the predefined types of C, or a type keyword defined with `typedef`. It can be `struct tag`, `union tag`, or `enum tag`. In addition, it can include type qualifiers such as `const` and `volatile` (see Chapter 21 [Type Qualifiers], page 127).

_基类型_ 可以是 C 的任何预定义类型，或用 `typedef` 定义的类型关键字。它可以是 `struct tag`、`union tag` 或 `enum tag`。此外，它可以包含 `const` 和 `volatile` 等类型限定符（参见第 21 章 [类型限定符]，第 127 页）。

In the simplest case, _decorated-variable_ is just the variable name. That declares the variable with the type specified by _basetype_. For instance,

在最简单的情况下，_装饰变量_ 只是变量名。这会用 _基类型_ 指定的类型声明该变量。例如，

```
int foo;
```

uses `int` as the basetype and `foo` as the _decorated-variable_. It declares `foo` with type `int`.

使用 `int` 作为基类型，`foo` 作为 _装饰变量_。它声明 `foo` 的类型为 `int`。

```
struct tree_node foo;
```

declares `foo` with type `struct tree_node`.

声明 `foo` 的类型为 `struct tree_node`。

#### 20.1.1 Declaring Arrays and Pointers

#### 20.1.1 声明数组和指针

To declare a variable that is an array, write _variable_[_length_] for _decorated-variable_:

要声明一个数组变量，请为 _装饰变量_ 写入 _变量_[_长度_]：

```
int foo[5];
```

To declare a variable that has a pointer type, write `*`_variable_ for _decorated-variable_:

要声明一个指针类型的变量，请为 _装饰变量_ 写入 `*`_变量_：

```
struct list_elt *foo;
```

These constructs nest. For instance,

这些结构可以嵌套。例如，

```
int foo[3][5];
```

declares `foo` as an array of 3 arrays of 5 integers each,

将 `foo` 声明为 3 个数组的数组，每个数组包含 5 个整数，

```
struct list_elt *foo[5];
```

declares foo as an array of 5 pointers to structures, and

将 foo 声明为 5 个指向结构的指针的数组，以及

```
struct list_elt **foo;
```

declares foo as a pointer to a structure.

将 foo 声明为指向结构的指针。

```
int **(*foo[30])(int, double);
```

declares foo as an array of 30 pointers to functions (see Section 22.5 [Function Pointers], page 139), each of which must accept two arguments (one `int` and one `double`) and return type `int **`.

将 foo 声明为 30 个指向函数的指针的数组（参见第 22.5 节 [函数指针]，第 139 页），每个函数必须接受两个参数（一个 `int` 和一个 `double`）并返回类型 `int **`。

```
void
bar (int size)
{
    int foo[size];
    ...
}
```

declares foo as an array of integers with a size specified at run time when the function bar is called.

将 foo 声明为整数数组，其大小在调用函数 bar 时在运行时指定。

#### 20.1.2 Combining Variable Declarations

#### 20.1.2 合并变量声明

When multiple declarations have the same `keywords` and `basetype`, you can combine them using keywords. Thus,

当多个声明具有相同的 `keywords` 和 `basetype` 时，可以使用关键字将它们合并。因此，

```
keywords basetype
    decorated-variable-1 [= init1],
    decorated-variable-2 [= init2];
```

is equivalent to

等价于

```
keywords basetype
    decorated-variable-1 [= init1];
keywords basetype
    decorated-variable-2 [= init2];
```

Here are some simple examples:

以下是一些简单示例：

```
int a, b;
int a = 1, b = 2;
int a, *p, array[5];
int a = 0, *p = &a, array[5] = {1, 2};
```

In the last two examples, `a` is an `int`, `p` is a pointer to `int`, and `array` is an array of 5 ints. Since the initializer for `array` specifies only two elements, the other three elements are initialized to zero.

在最后两个示例中，`a` 是一个 `int`，`p` 是指向 `int` 的指针，`array` 是一个包含 5 个 int 的数组。由于 `array` 的初始化器仅指定两个元素，其余三个元素初始化为零。

### 20.2 Initializers

### 20.2 初始化器

A variable's declaration, unless it is `extern`, should also specify its initial value. For numeric and pointer-type variables, the initializer is an expression for the value. If necessary, it is converted to the variable's type, just as in an assignment.

除非变量是 `extern`，否则其声明还应指定其初始值。对于数值和指针类型变量，初始化器是值的表达式。如果需要，它会转换为变量的类型，就像在赋值中一样。

You can also initialize a local structure-type (see Chapter 15 [Structures], page 74) or local union-type (see Section 15.14 [Unions], page 83) variable this way, from an expression whose value has the same type. But you can't initialize an array this way (see Chapter 16 [Arrays], page 91), since arrays are not first-class objects in C (see Section 16.6 [Limitations of C Arrays], page 94) and there is no array assignment.

您也可以用这种方式初始化局部结构类型（参见第 15 章 [结构]，第 74 页）或局部联合类型（参见第 15.14 节 [联合]，第 83 页）变量，使用值具有相同类型的表达式。但您不能用这种方式初始化数组（参见第 16 章 [数组]，第 91 页），因为数组在 C 中不是一等对象（参见第 16.6 节 [C 数组的局限性]，第 94 页）并且没有数组赋值。

You can initialize arrays and structures componentwise, with a list of the elements or components. You can initialize a union with any one of its alternatives.

您可以按组件初始化数组和结构，使用元素或组件列表。您可以用联合的任何一个替代项初始化联合。

- A component-wise initializer for an array consists of element values surrounded by '{...}'. If the values in the initializer don't cover all the elements in the array, the remaining elements are initialized to zero.

- 数组的按组件初始化器由用 '{...}' 括起来的元素值组成。如果初始化器中的值未覆盖数组中的所有元素，则其余元素初始化为零。

You can omit the size of the array when you declare it, and let the initializer specify the size:

声明数组时可以省略数组大小，并让初始化器指定大小：

```
int array[] = { 3, 9, 12 };
```

- A component-wise initializer for a structure consists of field values surrounded by '{...}'. Write the field values in the same order as the fields are declared in the structure. If the values in the initializer don't cover all the fields in the structure, the remaining fields are initialized to zero.

- 结构的按组件初始化器由用 '{...}' 括起来的字段值组成。按结构中声明字段的相同顺序写入字段值。如果初始化器中的值未覆盖结构中的所有字段，则其余字段初始化为零。

- The initializer for a union-type variable has the form { value }, where value initializes the first alternative in the union definition.

- 联合类型变量的初始化器形式为 { value }，其中 value 初始化联合定义中的第一个替代项。

For an array of arrays, a structure containing arrays, an array of structures, etc., you can nest these constructs. For example,

对于数组的数组、包含数组的结构、结构的数组等，您可以嵌套这些结构。例如，

```
struct point { double x, y; };
```

```
struct point series[]
= { {0, 0}, {1.5, 2.8}, {99, 100.0004} };
```

You can omit a pair of inner braces if they contain the right number of elements for the sub-value they initialize, so that no elements or fields need to be filled in with zeros. But don't do that very much, as it gets confusing.

如果内部大括号包含为其初始化的子值所需的正确数量的元素，则可以省略一对内部大括号，因此无需用零填充任何元素或字段。但不要经常这样做，因为这会令人困惑。

An array of char can be initialized using a string constant. Recall that the string constant includes an implicit null character at the end (see Section 12.7 [String Constants], page 56). Using a string constant as initializer means to use its contents as the initial values of the array elements. Here are examples:

可以使用字符串常量初始化 char 数组。请记住，字符串常量末尾包含一个隐式空字符（参见第 12.7 节 [字符串常量]，第 56 页）。将字符串常量用作初始化器意味着使用其内容作为数组元素的初始值。以下是示例：

```
char text[6] = "text!"; /* Includes the null. */
char text[5] = "text!"; /* Excludes the null. */
char text[] = "text!"; /* Gets length 6. */
char text[] = { 't', 'e', 'x', 't', '!', '\0' }; /* same as above. */
char text[] = { "text!" }; /* Braces are optional. */
```

and this kind of initializer can be nested inside braces to initialize structures or arrays that contain a char-array.

这种初始化器可以嵌套在大括号内，以初始化包含 char 数组的结构或数组。

In like manner, you can use a wide string constant to initialize an array of wchar_t.

同样，您可以使用宽字符串常量初始化 wchar_t 数组。

### 20.3 Designated Initializers

### 20.3 指定初始化器

In a complex structure or long array, it's useful to indicate which field or element we are initializing.

在复杂结构或长数组中，指示我们正在初始化哪个字段或元素很有用。




在初始化期间指定特定数组元素时，请为每个元素在括号中包含数组索引和赋值运算符：

```
int foo[10] = { [3] = 42, [7] = 58 };
```

这与以下代码相同：

```
int foo[10] = { 0, 0, 0, 42, 0, 0, 0, 58, 0, 0 };
```

数组初始化可以在指定索引的同时包含非指定元素值；这些值遵循数组初始化的预期顺序，因此

```
int foo[10] = { [3] = 42, 43, 44, [7] = 58 };
```

与以下代码相同：

```
int foo[10] = { 0, 0, 0, 42, 43, 44, 0, 58, 0, 0 };
```

请注意，只能使用常量表达式作为数组索引值，不能使用变量。

如果需要将一组连续数组元素初始化为相同的值，可以指定一个范围：

```
int foo[100] = { [0 ... 19] = 42, [20 ... 99] = 43 };
```

以这种方式使用范围是 GNU C 扩展。

当子序列范围重叠时，每个元素由最后适用的规范初始化。因此，此初始化与前一个等效。

```
int foo[100] = { [0 ... 99] = 43, [0 ... 19] = 42 };
```

因为第二个规范对 0 到 19 的元素覆盖了第一个。

用于初始化一组元素的值仅计算一次，即针对范围中的第一个元素。例如，此代码

```
int random_values[100]
= { [0 ... 99] = get_random_number() };
```

将把数组 `random_values` 的所有 100 个元素初始化为相同的值——这可能不是预期的结果。

同样，您可以通过指定带点前缀的字段名来初始化结构体变量的特定字段：

```
struct point { int x; int y; };
```

```
struct point foo = { .y = 42 };
```

相同的语法也适用于联合体变量：

```
union int_double { int i; double d; };
```

```
union int_double foo = { .d = 34 };
```

这将整数值 34 转换为 double 并将其存储在联合体变量 `foo` 中。

您可以在同一初始化中指定数组元素和结构体元素；例如，这是一个点结构体数组：

```
struct point point_array[10] = { [4].y = 32, [6].y = 39 };
```

除了能够指定要初始化的特定数组和结构体元素外，还存在多次初始化同一元素的可能性：

```
int foo[10] = { [4] = 42, [4] = 98 };
```

在这种情况下，保留最后一个初始化值。

### 20.4 使用 __auto_type 引用类型

您可以使用 `__auto_type` 而不是特定类型来声明从初始值复制类型的变量。示例如下：

```
#define max(a,b) \
({
  __auto_type _a = (a); \
  __auto_type _b = (b); \
  _a > _b ? _a : _b })
```

这将 `_a` 定义为与 `a` 相同的类型，将 `_b` 定义为与 `b` 相同的类型。在需要能够处理任何类型数据的宏中，这样做很有用（参见第 26.10.5 节 [宏和自动类型]，第 181 页）。

获取值类型的原始 GNU C 方法是使用 `typeof`，它将值或类型名称作为参数。前面的示例也可以写成：

```
#define max(a,b) \
({
  typeof(a) _a = (a); \
  typeof(b) _b = (b); \
  _a > _b ? _a : _b })
```

`typeof` 比 `__auto_type` 更灵活；然而，`typeof` 的主要用例是在带初始化的变量声明中，这正是 `__auto_type` 所处理的。

### 20.5 局部变量

在函数定义内部声明变量（参见第 22.1 节 [函数定义]，第 131 页）会使变量名在包含块中为 `local`——即包含的一对花括号。更准确地说，变量名从声明中出现的位置之后立即可见，其可见性持续到块结束。

C 中的局部变量通常是自动变量：每个变量的存储仅从声明到块结束存在。声明的执行分配存储，计算初始值，并将其存储在变量中。块结束时释放存储。1

**警告：** 在同一作用域中对同一局部变量的两个声明是错误的。

**警告：** 自动变量存储在运行时堆栈中。程序堆栈的总空间可能有限；因此，在使用非常大的数组时，可能需要以其他方式分配它们，以防止程序崩溃。

**警告：** 如果自动变量的声明未指定初始值，则变量开始时包含垃圾值。在此示例中，打印的值可能是任何值：

```
{
  int i;
  printf ("Print junk %d\n", i);
}
```

1 由于编译器优化，分配和释放不一定真的发生在那些时候。

在简单的测试程序中，该语句可能会打印 0，仅仅是因为每个进程都从内存清零开始。但不要依赖它为零——那是错误的。

**注意：** 请确保在引用每个局部变量的值之前（通过赋值或初始化）将值存储到其中。

### 20.6 文件作用域变量

在文件顶层（不在函数定义内部）的变量声明声明了一个文件作用域变量。加载程序会为其中的所有文件作用域变量分配存储，并对其进行初始化。

每个文件作用域变量要么是 static（仅限于一个编译模块），要么是 global（与程序中的所有编译模块共享）。要使变量为 static，请在声明开头写入关键字 static。省略 static 会使变量成为 global。

文件作用域变量的初始值不能依赖于存储的内容，也不能调用任何函数。

```
int foo = 5;      /* Valid. */
int bar = foo;    /* Invalid! */
int bar = sin (1.0); /* Invalid! */
```

但它可以使用另一个文件作用域变量的地址：

```
int foo;
int *bar = &foo;      /* Valid. */
int arr[5];
int *bar5 = &arr[3];  /* Valid. */
int *bar4 = arr + 4;  /* Valid. */
```

模块可以对文件作用域变量有多个声明，只要它们都是 global 或都是 static，但最多只有一个声明可以为其指定初始值。

### 20.7 静态局部变量

局部变量声明中的关键字 static 表示为变量永久分配存储，就像文件作用域变量一样，即使声明在函数内部。

示例如下：

```
int
increment_counter ()
{
  static int counter = 0;
  return ++counter;
}
```

名称 counter 的作用域从声明到包含块结束，就像自动局部变量一样，但其存储是永久的，因此值在一次调用到下一次调用之间保持不变。结果是，每次调用 increment_counter 都会返回一个不同的唯一值。

静态局部变量的初始值与文件作用域变量有相同的限制：它不能依赖于存储的内容或调用任何函数。它可以使用文件作用域变量或静态局部变量的地址，因为这些地址在程序运行前确定。

### 20.8 extern 声明

extern 声明用于引用主声明在其他地方的全局变量——在同一模块中或在另一个编译模块中。它是这样的：

```
extern basetype decorated-variable;
```

其含义是，在当前作用域中，变量名引用同名的文件作用域变量——该变量需要在其他地方以非 extern、非 static 的方式声明。

例如，如果一个编译模块有这个全局变量声明

```
int error_count = 0;
```

那么其他编译模块可以指定这个

```
extern int error_count;
```

以允许引用同一变量。

编写 extern 声明的通常位置是在源文件顶层，但您可以在块内部编写 extern 声明，以使全局或静态文件作用域变量在该块中可访问。

由于 extern 声明不为变量分配空间，它可以省略数组的大小：

```
extern int array[];
```

您可以在自动转换为指针的所有上下文中正常使用 array。但是，将其用作 sizeof 的操作数是错误的，因为大小未知。

为同一变量拥有多个 extern 声明是有效的，即使在同一作用域中，只要它们给出相同的类型。它们不冲突——它们是一致的。对于数组，某些 extern 声明指定大小而其他省略大小是合法的。但是，如果两个声明给出不同的大小，则是错误。

同样，您可以在文件作用域中使用 extern 声明（参见第 20.6 节 [文件作用域变量]，第 124 页），后跟同一变量的普通全局（非 static）声明。它们不冲突，因为它们对变量的相同含义说了兼容的内容。

### 20.9 分配文件作用域变量

有些文件作用域声明为变量分配空间，有些则不分配。

带有初始值的文件作用域声明必须为变量分配空间；如果同一变量有两个这样的声明，即使在不同的编译模块中，它们也会冲突。

extern 声明永远不会为变量分配空间。如果某个变量的所有顶层声明都是 extern，则该变量永远不会获得内存空间。如果该



如果变量在程序中任何地方被使用，该使用将被报告为错误，指出该变量未定义。

文件作用域且没有初始值的声明称为 *暂定定义*。这是一种奇怪的混合体：它 *可以* 为变量分配空间，但并不强制。因此，如果变量有另一个为其分配空间的声明（可能在另一个编译模块中），则不会造成冲突或错误。但如果没有其他内容为变量分配空间，则暂定定义会执行分配。任意数量的编译模块都可以以这种方式声明同一个变量，这足以让它们都使用该变量。

在非常大的程序或有许多贡献者的程序中，采用从不使用暂定定义的约定可能是明智的。你可以使用编译选项 `-fno-common` 将其设为错误，或使用 `-Wwarn-common` 来对其发出警告。

如果文件作用域变量通过暂定定义获得其空间，则它初始时全为零。

### 20.10 auto 和 register

出于历史原因，你可以在局部变量声明前写 `auto` 或 `register`。`auto` 仅强调该变量不是静态的；它不会改变任何东西。

`register` 建议编译器将此变量存储在寄存器中。但是，GNU C 忽略此建议，因为它可以在没有任何提示的情况下选择最佳变量存储在寄存器中。

对声明为 `register` 的变量取地址是错误的，因此不能对其使用一元 `&` 运算符。如果该变量是数组，则根本无法使用它（除了作为 `sizeof` 的操作数），这使得它几乎没什么用。

### 20.11 声明中省略类型

C 语法传统上允许在声明中省略数据类型，前提是该声明指定了存储类、类型限定符（参见下一章）或 `auto` 或 `register`。此时类型默认为 `int`。例如：

```
auto foo = 42;
```

这是不良做法；如果你看到它，请修复它。

## 21 类型限定符

声明可以包含类型限定符，以向编译器说明变量将如何使用。有三种不同的限定符：`const`、`volatile` 和 `restrict`。它们涉及不同的问题，因此可以一起使用多个。例如，`const volatile` 描述的是程序不允许更改的值，但程序每次检查它时，其值可能不同。（这可能是一个特殊的硬件寄存器，或共享内存的一部分。）

如果你刚开始学习 C，可以跳过本章。

### 21.1 const 变量和字段

你可以在声明前写 `const` 来将变量标记为“常量”。这表示对该变量的任何赋值都将被视为错误。它还可能允许某些编译器优化——例如，只获取一次值以满足对它的多次引用。该结构如下：

```
const double pi = 3.14159;
```

在此定义之后，代码可以使用变量 `pi`，但不能为其赋予不同的值。

```
pi = 3.0; /* Error! */
```

常量简单变量可以用于与枚举常量相同的目的，并且不仅限于整数。变量的常量性也会传播到指针中。

指针类型可以指定其 *目标* 是常量。例如，指针类型 `const double *` 表示指向常量 `double` 的指针。这是对 `pi` 取地址所得到的类型。这样的指针不能在赋值的左侧被解引用。

```
*(&pi) = 3.0; /* Error! */
```

非常量指针可以自动转换为常量指针，但反之不行。例如：

```
const double *cptr;
double *ptr;
```

```
cptr = &pi; /* Valid. */
cptr = ptr; /* Valid. */
ptr = cptr; /* Error! */
ptr = &pi; /* Error! */
```

这并非防止修改值的绝对保护。你始终可以将常量指针强制转换为非常量指针类型：

```
ptr = (double *)cptr; /* Valid. */
ptr = (double *)&pi; /* Valid. */
```

但是，`const` 提供了一种方式来表明某个函数不会修改传递给它的地址的数据结构。这是一个示例：

```
int
string_length (const char *string)
{
  int count = 0;
  while (*string++)
    count++;
  return count;
}
```

为参数使用 `const char *` 是一种表示此函数从不修改字符串本身内存的方式。

在调用 `string_length` 时，你可以指定普通的 `char *`，因为它可以自动转换为 `const char *`。

### 21.2 volatile 变量和字段

GNU C 编译器经常执行消除写入或读取变量需求的优化。例如，

```
int foo;
foo = 1;
foo++;
```

可能只是将值 2 存储到 `foo` 中，而从不存储 1。在某些情况下，这些优化也可以应用于结构体字段。

如果包含 `foo` 的内存与另一个程序共享，或者由硬件异步检查，这些优化可能会混淆通信。使用 `volatile` 是防止它们的一种方法。

在变量或字段声明中将 `volatile` 与类型一起编写，表示该值可能随时因程序控制之外的原因而被检查或更改。因此，程序必须以谨慎的方式执行，以确保与这些访问的正确交互，无论它们何时发生。

最简单的用法如下：

```
volatile int lock;
```

这指示编译器不要对变量 `lock` 的使用执行某些常见优化。对易变变量或字段的所有读取和写入都会真正执行，并且按照源代码指定的顺序执行。因此，这段代码：

```
lock = 1;
list = list->next;
if (lock)
  lock_broken (&lock);
lock = 0;
```

确实将值 1 存储在 `lock` 中，尽管没有迹象表明它真的被使用，而且 `if` 语句读取并检查 `lock` 的值，而不是假设它仍然是 1。

原则上，可以对 `volatile` 变量和字段进行有限量的优化：两个序列点之间的多次引用（参见第 10.3 节 [序列点]，第 44 页）可以一起简化。

使用 `volatile` 并不会消除大多数运算符操作数计算顺序的灵活性。例如，在 `lock + foo` 中，访问 `lock` 和调用 `foo` 的顺序未指定，因此可以按任意顺序执行；`lock` 是易变的这一事实对此没有影响。

### 21.3 带 restrict 限定符的指针

你可以使用 restrict 类型限定符将指针声明为“受限”，如下所示：

```
int *restrict p = x;
```

这使得使用该指针的代码能够进行更好的优化。

如果 p 用 restrict 声明，然后代码引用 p 指向的对象（使用 *p 或 p[i]），则 restrict 声明承诺代码不会以任何其他方式访问该对象——仅通过 p。

例如，这意味着代码不得使用另一个指针来访问相同的空间，如下所示：

```
int *restrict p = whatever;
int *q = p;
foo (*p, *q);
```

这违反了 restrict 承诺，因为它使用 q 访问 p 指向的对象，从而绕过了 p。同样，它不得这样做：

```
int *restrict p = whatever;
struct { int *a, *b; } s;
s.a = p;
foo (*p, *s.a);
```

此示例使用结构体字段而不是变量 q 来保存另一个指针，这同样违反了承诺。

关键字 restrict 还承诺 p 不会指向任何自动变量或静态变量的分配空间。因此，代码不得这样做：

```
int a;
int *restrict p = &a;
foo (*p, a);
```

因为这会直接访问 p 指向的对象 (a)，从而绕过 p。

如果代码使用 restrict 做出此类承诺然后违反它们，执行结果是不可预测的。

### 21.4 restrict 指针示例

以下是 restrict 能够实现真正优化的示例。

在此示例中，restrict 向 GCC 保证 out 指向的数组与 in 指向的数组不重叠。

```
void
process_data (const char *in,
              char * restrict out,
              size_t size)
{
  for (i = 0; i < size; i++)


    out[i] = in[i] + in[i + 1];
}

下面是一个简单的树结构，其中每个树节点保存类型为 PAYLOAD 的数据加上两个子树。

```
struct foo
{
    PAYLOAD payload;
    struct foo *left;
    struct foo *right;
};
```

下面是一个用于将左子树中两个指针置空的函数。

```
void
null_left (struct foo *a)
{
    a->left->left = NULL;
    a->left->right = NULL;
}
```

由于 *a 和 a->left 具有相同的数据类型，它们可能合法地别名（参见附录 B [别名]，第 217 页）。因此，null_left 的编译代码在执行第二个赋值语句时必须从内存中重新读取 a->left。

我们可以通过以不太明显的方式编写 null_left 来启用优化，从而无需再次读取 a->left。

```
void
null_left (struct foo *a)
{
    struct foo *b = a->left;
    b->left = NULL;
    b->right = NULL;
}
```

修复此问题的更优雅方法是使用 restrict。

```
void
null_left (struct foo *restrict a)
{
    a->left->left = NULL;
    a->left->right = NULL;
}
```

将 a 声明为 restrict 断言，其他指针（如 a->left）不会指向与 a 相同的内存空间。因此，内存位置 a->left->left 不能与 a->left 是同一内存。知晓这一点后，编译代码可以避免为第二个语句重新加载 a->left。

## 22 函数

我们已经展示了许多函数示例，所以如果你读到这里，基本上理解了函数的概念。尽管如此，在手册中有一个收集所有关于函数信息的章节至关重要。

### 22.1 函数定义

我们已经展示了许多函数定义示例。为总结规则，函数定义如下所示：

```
returntype
functionname (param_declarations...)
{
body
}
```

左花括号之前的部分称为函数头。

如果函数不返回值，请将 returntype 写为 void。

#### 22.1.1 函数参数变量

函数参数变量是一个局部变量（参见第 20.5 节 [局部变量]，第 123 页），在函数内部用于存储作为函数调用参数传递的值。通常我们简称为“函数参数”或“参数”，不提及它是变量这一事实。

我们在函数定义的开头，即参数列表中声明这些变量。例如，

```
fib (int n)
```

具有一个函数参数 n 的参数列表，其类型为 int。

函数参数声明与普通变量声明在多个方面有所不同：

- 在函数定义头中，逗号分隔参数声明，每个参数都需要包含类型的完整声明。例如，如果函数 foo 有两个 int 参数，请这样写：

```
foo (int a, int b)
```

你可以在两个声明之间共享公共 int：

```
foo (int a, b) /* Invalid! */
```

- 函数参数变量初始化为函数调用中传递的任何值，因此其声明不能指定初始值。

- 在函数参数声明中写入数组类型的效果是将其声明为指针。为数组指定的大小完全没有影响，我们通常省略大小。因此，

```
foo (int a[5])
foo (int a[])
foo (int *a)
```

是等价的。

- 参数变量的作用域是整个函数体，尽管它们写在函数头中（函数头位于函数体外部）。

如果函数没有参数，其定义中的参数列表为空会是最自然的做法。但在 C 中，出于历史原因，这有特殊含义：“不检查对该函数的调用是否具有正确数量的参数。”因此，

```
int
foo ()
{
    return 5;
}
```

```
int
bar (int x)
{
    return foo (x);
}
```

将 x 作为参数传递给 foo 时不会报告编译错误。相比之下，

```
int
foo (void)
{
    return 5;
}
```

```
int
bar (int x)
{
    return foo (x);
}
```

会报告错误，因为 foo 应该不接收任何参数。

#### 22.1.2 前向函数声明

源代码中函数定义的顺序无关紧要，只是每个函数需要在代码使用之前被定义或声明。

函数定义也会为其余包含作用域声明其名称。但是，如果你想在函数定义之前调用它怎么办？为允许此操作，请在第一次调用之前编写同一函数的兼容声明。这种预示后续定义的声明称为前向声明。函数声明可以位于顶层或块内，并一直适用到包含作用域的末尾。

有关这些声明的更多信息，请参见第 22.2 节 [函数声明]，第 136 页。

#### 22.1.3 静态函数

函数定义中的关键字 static 将名称的可见性限制在当前编译模块中。（static 在变量声明中起同样的作用；参见第 20.6 节 [文件作用域变量]，第 124 页）。例如，如果一个编译模块包含以下代码：

```
static int
foo (void)
{
  ...
}
```

那么该编译模块的代码可以在定义后的任何位置调用 foo，但其他编译模块完全无法引用它。

要在定义之前调用 foo，它需要一个前向声明，该声明应使用 static，因为函数定义也使用了 static。对于此函数，它如下所示：

```
static int foo (void);
```

通常明智的做法是，对不会从同一编译模块外部调用的函数定义使用 static。这样可以确保不会在其他模块中添加调用。如果程序员决定更改函数的调用约定，或理解其使用的所有后果，他们只需检查同一编译模块中的调用即可。

#### 22.1.4 作为参数的数组

C 中的数组不是一等对象：无法复制它们。因此，它们不能像其他值一样作为参数传递。请参见第 16.6 节 [C 数组的局限性]，第 94 页。相反，数组参数以特殊方式工作。

##### 22.1.4.1 数组参数是指针

将函数参数变量声明为数组实际上会赋予其指针类型。C 这样做是因为，如果带有数组类型的表达式用作函数调用中的参数，则会自动转换为指针（指向数组的第零个元素）。如果将相应参数声明为“数组”，它将与实际传递的指针值正确配合工作。

这与 C 在访问数组元素时不检查数组边界的事实有关（参见第 16.1 节 [访问数组元素]，第 91 页）。

例如，在此函数中，

```
void
clobber4 (int array[20])
{
  array[4] = 0;
}
```

参数 array 的实际类型是 int *；指定的长度 20 对程序没有影响。你可以省略长度并这样写：

```
void
clobber4 (int array[])
{
array[4] = 0;
}
```

或将参数声明显式写为指针：

```
void
clobber4 (int *array)
{
    array[4] = 0;
}
```

它们都等价。

##### 22.1.4.2 传递数组参数

函数调用按值传递此指针，就像 C 中所有参数值一样。然而，结果具有悖论性，即数组本身是按引用传递的：其内容被视为共享内存——即调用者和被调用函数之间共享。当 clobber4 为数组的第 4 个元素赋值时，效果是更改调用中指定数组的第 4 个元素。

```
#include <stdio.h> /* Defines NULL. */
#include <stdlib.h> /* Declares malloc. */
/* Defines EXIT_SUCCESS. */

int
main (void)
{
    int data[] = {1, 2, 3, 4, 5, 6};
    int i;

    /* Show the initial value of element 4. */
    for (i = 0; i < 6; i++)
        printf ("data[%d] = %d\n", i, data[i]);

    printf ("\n");

    clobber4 (data);

    /* Show that element 4 has been changed. */
    for (i = 0; i < 6; i++)
        printf ("data[%d] = %d\n", i, data[i]);

    printf ("\n");

    return EXIT_SUCCESS;
}
```

表明在调用 clobber4 后，data[4] 已变为零。

数组 data 有 6 个元素，但将其传递给参数类型写为 int [20] 的函数并不是错误，因为这实际上代表 int *。该指针



实际参数并未指明其所指向数组的长度。它也不需要指向数组的开头。例如，

```
clobber4 (data+1);
```

传递了一个从 `data` 的第 1 个元素开始的"数组"，其效果是将 `data[5]` 清零，而不是 `data[4]`。

如果对该函数的所有调用都会提供特定大小的数组，可以将数组大小指定为 `static`：

```
void
clobber4 (int array[static 20])
...
```

这是对编译器的承诺，即该函数始终会用包含 20 个元素的数组来调用，以便编译器相应地优化代码。如果代码违背了这一承诺，例如用较短的数组调用该函数，可能会发生不可预料的情况。

##### 22.1.4.3 数组参数上的类型限定符

可以在数组参数上使用类型限定符 `const`、`restrict` 和 `volatile`；例如：

```
void
clobber4 (volatile int array[20])
...
```

表示 `array` 等同于指向 volatile `int` 的指针。或者：

```
void
clobber4 (int array[const 20])
...
```

将数组参数变为等同于指向 `int` 的常量指针。如果我们希望 `clobber4` 函数成功，那么这样写就没有意义：

```
void
clobber4 (const int array[20])
...
```

因为这会告诉编译器，该参数应指向一个包含常量 `int` 值的数组，然后我们就无法在其中存储零了。

在具有多个数组参数的函数中，可以使用 `restrict` 告诉编译器，传入的每个数组参数都将是不同的：

```
void
foo (int array1[restrict 10], int array2[restrict 10])
...
```

使用 `restrict` 向编译器承诺，调用者不会为多个 `restrict` 数组参数传入相同的数组。知晓这一点后，编译器可以进行更好的代码优化。这与使用 `restrict` 指针的效果相同（参见第 21.3 节 [restrict 指针]，第 129 页），但在阅读代码时能清楚地表明期望一个特定大小的数组。

#### 22.1.5 接受结构体参数的函数

在 GNU C 中，结构体是一等对象，因此将其用作函数参数和实参的工作方式很自然。此函数 `swapfoo` 接受一个带有两个字段的 `struct foo` 作为参数，并返回同类型但字段已交换的结构体。

```
struct foo { int a, b; };

struct foo x;

struct foo
swapfoo (struct foo inval)
{
  struct foo outval;
  outval.a = inval.b;
  outval.b = inval.a;
  return outval;
}
```

`swapfoo` 的这个更简单定义避免了使用局部变量来保存即将返回的结果，而是使用结构体构造函数（参见第 15.17 节 [结构体构造函数]，第 86 页），如下所示：

```
struct foo
swapfoo (struct foo inval)
{
  return (struct foo) { inval.b, inval.a };
}
```

在函数的参数列表中定义结构体类型是合法的，例如：

```
int
frob_bar (struct bar { int a, b; } inval)
{
  body
}
```

并且 `body` 可以访问 `inval` 的字段，因为结构体类型 `struct bar` 在整个函数体中都有定义。然而，除了使用一些变通方法外，没有办法创建一个 `struct bar` 参数来传递给 `frob_bar`。因此，在参数列表中定义结构体类型在实践中是无用的。

### 22.2 函数声明

要调用函数或将其名称用作指针，代码中该点必须生效该函数名称的 _函数声明_。函数的定义在其余包含作用域中充当该函数的声明，但在定义之前的代码中使用该函数，或从另一个编译模块使用时，必须在使用之前有一个单独的函数声明。

函数声明看起来像函数定义的开头。它以返回值类型（如果没有则为 `void`）和函数名称开头，后跟括号中的参数声明（有时可以省略）。但相似之处仅此而已：声明使用分号，而不是函数体。

指定参数类型的声明称为 *函数原型*。你可以包含参数名称或省略它们。如果在声明中包含名称，则它们没有效果，但可作为文档。

这种形式的原型指定固定参数类型：

```
rettype function (argtypes...);
```

这种形式表示函数不接受参数：

```
rettype function (void);
```

这种形式为某些参数声明类型，并允许类型未指定的其他参数：

```
rettype function (argtypes..., ...);
```

对于长度可变的数组参数，可以在通常放置数组“长度”的位置写入 '*' 来声明它；例如，以下都是等价的。

```
double maximum (int n, int m, double a[n][m]);
double maximum (int n, int m, double a[*][*]);
double maximum (int n, int m, double a [ ][*]);
double maximum (int n, int m, double a [*][m]);
```

老式的声明形式（不是原型）对参数类型或参数数量一概不提：

```
rettype function ();
```

警告：传递给未声明原型的函数的参数将使用默认参数提升进行转换（参见第 24.3 节 [参数提升]，第 155 页）。类型未指定的其他参数也是如此。

函数声明通常写在源文件的顶层，但也可以将它们放在代码块中。然后，函数名称在其余包含作用域中可见。例如：

```
void
foo (char *file_name)
{
  void save_file (char *);
  save_file (file_name);
}
```

如果代码的另一部分尝试调用函数 `save_file`，此声明将不生效。因此，该函数将获得形式为 `extern int save_file ();` 的隐式声明。这与这里的显式声明冲突，差异会生成警告。

C 语法传统上允许在函数声明中省略数据类型，如果它指定了存储类或限定符。然后类型默认为 `int`。例如：

```
static foo (double x);
```

这会将返回类型默认为 `int`。这是不良做法；如果你看到，请修复它。

调用未声明的函数会在最内层包含作用域中创建 *隐式* 声明，相当于：

```
extern int function ();
```

此声明表示该函数返回 `int`，但其参数类型未指定。如果这不能准确适配该函数，那么程序 **需要** 带有参数类型的函数显式声明才能正确调用它。

隐式声明已被弃用，创建隐式声明的函数调用会导致警告。

### 22.3 函数调用

启动程序会自动调用名为 `main` 的函数（参见第 22.6 节 [main 函数]，第 141 页）。除此之外，函数在被 *调用* 时才会执行操作。这发生在指定该函数的函数调用表达式执行期间。

函数调用表达式如下所示：

```
function (arguments)...
```

大多数时候，*函数* 是函数名称。但是，它也可以是带有函数指针值的表达式；这样，程序可以在运行时确定调用哪个函数。

*参数* 是一系列由逗号分隔的表达式。每个表达式指定要传递给函数的一个参数。

函数调用中的参数列表看起来就像使用逗号运算符（参见第 8.5 节 [逗号运算符]，第 38 页），但由于它填充了函数调用的括号，因此具有不同的含义。

下面是一个函数调用示例，摘自开头附近的示例（参见第 2 章 [完整程序]，第 9 页）。

```
printf ("Fibonacci series item %d is %d\n", 19, fib (19));
```

传递给 `printf` 的三个参数是一个常量字符串、整数 19，以及 `fib` (19) 返回的整数。

### 22.4 函数调用语义

函数调用的含义是计算指定的参数表达式，根据函数的声明转换它们的值，然后运行函数并向其提供转换后值的副本。（这种参数传递方法称为 *按值调用*。）当函数完成时，它返回的值成为函数调用表达式的值。

按值调用意味着对函数参数变量的赋值对调用者没有直接影响。

```
#include <stdlib.h> /* Defines EXIT_SUCCESS. */
#include <stdio.h> /* Declares printf. */

void
subroutine (int x)
{
  x = 5;
}
```





void
main (void)
{
  int y = 20;
  subroutine (y);
  printf ("y is %d\n", y);
  return EXIT_SUCCESS;
}

prints 'y is 20'. Calling `subroutine` initializes `x` from the value of `y`, but this does not establish any other relationship between the two variables. Thus, the assignment to `x`, inside `subroutine`, changes only *that* `x`.

If an argument's type is specified by the function's declaration, the function call converts the argument expression to that type if possible. If the conversion is impossible, that is an error.

If the function's declaration doesn't specify the type of that argument, then the *default argument promotions* apply. See Section 24.3 [Argument Promotions], page 155.

### 22.5 Function Pointers

A function name refers to a fixed function. Sometimes it is useful to call a function to be determined at run time; to do this, you can use a *function pointer* value that points to the chosen function (see Chapter 14 [Pointers], page 62).

Pointer-to-function types can be used to declare variables and other data, including array elements, structure fields, and union alternatives. They can also be used for function arguments and return values. These types have the peculiarity that they are never converted automatically to `void *` or vice versa. However, you can do that conversion with a cast.

#### 22.5.1 Declaring Function Pointers

The declaration of a function pointer variable (or structure field) looks almost like a function declaration, except it has an additional `*` just before the variable name. Proper nesting requires a pair of parentheses around the two of them. For instance, `int (*a) ();` says, "Declare `a` as a pointer such that `*a` is an `int`-returning function."

Contrast these three declarations:

```
/* Declare a function returning char *. */
char *a (char *);
/* Declare a pointer to a function returning char. */
char (*a) (char *);
/* Declare a pointer to a function returning char *. */
char *(*a) (char *);
```

The possible argument types of the function pointed to are the same as in a function declaration. You can write a prototype that specifies all the argument types:

```
rettype (*function) (arguments...);
```

or one that specifies some and leaves the rest unspecified:

```
rettype (*function) (arguments..., ...);
```

or one that says there are no arguments:

```
rettype (*function) (void);
```

You can also write a non-prototype declaration that says nothing about the argument types:

```
rettype (*function) ();
```

For example, here's a declaration for a variable that should point to some arithmetic function that operates on two doubles:

```
double (*binary_op) (double, double);
```

Structure fields, union alternatives, and array elements can be function pointers; so can parameter variables. The function pointer declaration construct can also be combined with other operators allowed in declarations. For instance,

```
int **(**foo) ();
```

declares foo as a pointer to a function that returns type int **, and

```
int **(**foo[30]) ();
```

declares foo as an array of 30 pointers to functions that return type int **.

```
int **(**foo) ();
```

declares foo as a pointer to a pointer to a function that returns type int **.

#### 22.5.2 Assigning Function Pointers

Assuming we have declared the variable binary_op as in the previous section, giving it a value requires a suitable function to use. So let's define a function suitable for the variable to point to. Here's one:

```
double
double_add (double a, double b)
{
 return a+b;
}
```

Now we can give it a value:

```
binary_op = double_add;
```

The target type of the function pointer must be upward compatible with the type of the function (see Chapter 23 [Compatible Types], page 153).

There is no need for '&' in front of double_add. Using a function name such as double_add as an expression automatically converts it to the function's address, with the appropriate function pointer type. However, it is ok to use '&' if you feel that is clearer:

```
binary_op = &double_add;
```

#### 22.5.3 Calling Function Pointers

To call the function specified by a function pointer, just write the function pointer value in a function call. For instance, here's a call to the function binary_op points to:

```
binary_op (x, 5)
```

Since the data type of binary_op explicitly specifies type double for the arguments, the call converts x and 5 to double.

The call conceptually dereferences the pointer `binary_op` to “get” the function it points to, and calls that function. If you wish, you can explicitly represent the dereference by writing the `*` operator:

```
(*binary_op) (x, 5)
```

The `*` reminds people reading the code that `binary_op` is a function pointer rather than the name of a specific function.

### 22.6 The main Function

Every complete executable program requires at least one function, called `main`, which is where execution begins. You do not have to explicitly declare `main`, though GNU C permits you to do so. Conventionally, `main` should be defined to follow one of these calling conventions:

```
int main (void) {...}
int main (int argc, char *argv[]) {...}
int main (int argc, char *argv[], char *envp[]) {...}
```

Using `void` as the parameter list means that `main` does not use the arguments. You can write `char **argv` instead of `char *argv[]`, and likewise for `envp`, as the two constructs are equivalent.

You can call `main` from C code, as you can call any other function, though that is an unusual thing to do. When you do that, you must write the call to pass arguments that match the parameters in the definition of `main`.

The `main` function is not actually the first code that runs when a program starts. In fact, the first code that runs is system code from the file `crt0.o`. In Unix, this was hand-written assembler code, but in GNU we replaced it with C code. Its job is to find the arguments for `main` and call that.

#### 22.6.1 Returning Values from main

When `main` returns, the process terminates. Whatever value `main` returns becomes the exit status which is reported to the parent process. While nominally the return value is of type `int`, in fact the exit status gets truncated to eight bits; if `main` returns the value 256, the exit status is 0.

Normally, programs return only one of two values: 0 for success, and 1 for failure. For maximum portability, use the macro values `EXIT_SUCCESS` and `EXIT_FAILURE` defined in `stdlib.h`. Here’s an example:

```
#include <stdlib.h> /* Defines EXIT_SUCCESS */
/* and EXIT_FAILURE. */

int
main (void)
{
  ...
  if (foo)
    return EXIT_SUCCESS;
  else
    return EXIT_FAILURE;
}
```

Some types of programs maintain special conventions for various return values; for example, comparison programs including cmp and diff return 1 to indicate a mismatch, and 2 to indicate that the comparison couldn't be performed.

#### 22.6.2 Accessing Command-line Parameters

If the program was invoked with any command-line arguments, it can access them through the arguments of main, argc and argv. (You can give these arguments any names, but the names argc and argv are customary.)

The value of argv is an array containing all of the command-line arguments as strings, with the name of the command invoked as the first string. argc is an integer that says how many strings argv contains. Here is an example of accessing the command-line parameters, retrieving the program's name and checking for the standard --version and --help options:

```
#include <string.h> /* Declare strcmp. */

int
main (int argc, char *argv[])
{
  char *program_name = argv[0];

  for (int i = 1; i < argc; i++)
    {
      if (!strcmp (argv[i], "--version"))
        {
          /* Print version information and exit. */
          ...
        }
      else if (!strcmp (argv[i], "--help"))
        {
          /* Print help information and exit. */
          ...
        }
    }
  ...
}
```

#### 22.6.3 Accessing Environment Variables

You can optionally include a third parameter to main, another array of strings, to capture the environment variables available to the program. Unlike what happens with argv, there is no additional parameter for the count of environment variables; rather, the array of environment variables concludes with a null pointer.

```
#include <stdio.h> /* Declares printf. */

int


main (int argc, char *argv[], char *envp[])
{
  /* Print out all environment variables. */
  int i = 0;
  while (envp[i])
  {
    printf ("%s\n", envp[i]);
    i++;
  }
}

获取环境变量的另一种方法是使用库函数 `getenv`，它定义在 `stdlib.h` 中。使用 `getenv` 无需定义 `main` 以接受 `envp` 指针。例如，下面是一个获取并打印用户主目录（如果已定义）的程序：

```
#include <stdlib.h>   /* Declares getenv. */
#include <stdio.h>    /* Declares printf. */

int
main (void)
{
  char *home_directory = getenv ("HOME");
  if (home_directory)
    printf ("My home directory is: %s\n", home_directory);
  else
    printf ("My home directory is not defined!\n");
}
```

### 22.7 高级函数特性

本节介绍了一些 GNU C 函数定义的高级或晦涩特性。如果你刚开始学习 C，可以跳过本章的其余部分。

#### 22.7.1 可变长度数组参数

数组参数可以具有可变长度：只需使用非恒定大小来声明数组类型即可。在嵌套函数中，长度可以引用包含作用域中定义的变量。在任何函数中，它可以引用前一个参数，如下所示：

```
struct entry
tester (int len, char data[len][len])
{
  ...
}
```

或者，在函数声明中（但不是在函数定义中），可以使用 `[*]` 表示数组参数是可变长度的，这样这两个声明就意味着同一件事：

```
struct entry
tester (int len, char data[len][len]);
struct entry
tester (int len, char data[*][*]);
```

在 GNU C 中，这两种输入形式是等价的，但强调数组参数是可变长度的，对研究代码的人可能有所帮助。

你还可以省略长度参数，而是在函数定义中使用某个作用域内的其他变量作为长度：

```
struct entry
tester (char data[*][*]);
...
int dataLength = 20;
...
struct entry
tester (char data[dataLength][dataLength])
{
...
}
```

在 GNU C 中，要先传递数组再传递长度，可以使用如下的参数前置声明：

```
struct entry
tester (int len; char data[len][len], int len)
{
...
}
```

分号前的 'int len' 是参数前置声明；它的作用是在解析 data 的声明时使名称 len 已知。

你可以在参数列表中写任意数量的此类参数前置声明。它们可以用逗号或分号分隔，但最后一个必须以分号结尾，后面跟着“真实”的参数声明。每个前置声明在参数名和数据类型上都必须与随后的“真实”声明匹配。

标准 C 不支持参数前置声明。

#### 22.7.2 可变长度参数列表

接受可变数量参数的函数称为可变参数函数。在 C 中，可变参数函数必须指定至少一个具有显式声明数据类型的固定参数。后面可以跟随其他参数，这些参数在数量和数据类型上都可以不同。

在函数头中，按正常方式声明固定参数，然后写一个逗号和省略号：', ...'。下面是一个可变参数函数头的示例：

```
int add_multiple_values (int number, ...)
```

函数体可以通过参数名称引用固定参数，但其他参数没有名称。在函数体中访问它们使用某些标准宏。它们定义在库头文件 stdarg.h 中，因此代码必须 #include 该文件。

在函数体中，写

```
va_list ap;
va_start (ap, last_fixed_parameter);
```

这声明了变量 ap（你可以为它使用任何名称），然后将其设置为指向第一个其他参数之前。

然后，要获取下一个连续的其他参数，写这个：

```
va_arg (ap, type)
```

在获取所有其他参数（或需要使用的尽可能多的参数）后，写这个：

```
va_end (ap);
```

下面是一个可变参数函数定义的示例，它添加任意数量的 int 参数。第一个（固定）参数说明后面跟随多少个参数。

```
#include <stdarg.h> /* Defines va... macros. */
...
int
add_multiple_values (int argcount, ...)
{
  int counter, total = 0;
  /* Declare a variable of type va_list. */
  va_list argptr;
  /* Initialize that variable.. */
  va_start (argptr, argcount);
  for (counter = 0; counter < argcount; counter++)
    {
      /* Get the next additional argument. */
      total += va_arg (argptr, int);
    }
  /* End use of the argptr variable. */
  va_end (argptr);
  return total;
}
```

在 GNU C 中，va_end 是多余的，但其他一些编译器可能会让 va_start 分配内存，因此调用 va_end 是避免内存泄漏所必需的。在使用同一个变量再次执行 va_start 之前，先执行 va_end。

由于可能存在这种内存分配，原则上通过赋值将一个 va_list 变量复制到另一个变量是有风险的。相反，使用 va_copy，它复制内容但在你复制到的变量中分配单独的内存。调用形式为 va_copy (to, from)，其中 to 和 from 都应该是 va_list 类型的变量。原则上，在每个变量的作用域结束前对其执行 va_end。

由于其他参数的类型在函数定义中未指定，默认参数提升（参见第 24.3 节 [参数提示]，第 155 页）在函数调用中适用于它们。函数定义必须考虑到这一点；因此，如果一个参数作为 short 传递，函数应将其作为 int 获取。如果一个参数作为 float 传递，函数应将其作为 double 获取。

C 没有机制告诉可变参数函数传递给它多少个参数，因此其调用约定必须给它一种确定此事的方法。这就是 add_multiple_values 采用一个固定参数来说明后面跟随多少个参数的原因。因此，你可以这样调用该函数：

```
sum = add_multiple_values (3, 12, 34, 190);
/* Value = 12*34+190. */
```

在 GNU C 中，实际上不需要使用 va_end 函数。事实上，它什么也不做。当这很重要时，它用于与其他编译器兼容。

除非以这里描述的特定方式访问，否则访问声明为 va_list 的变量是错误的。该类型具体包含什么是实现细节，可能因平台而异。

#### 22.7.3 嵌套函数

嵌套函数是在另一个函数内部定义的函数。（能够这样做对于将某些编程语言自动翻译成 C 是必不可少的。）嵌套函数的名称在其定义所在的块中是局部的。例如，这里我们定义一个名为 square 的嵌套函数，然后调用它两次：

```
foo (double a, double b)
{
  double square (double z) { return z * z; }
  return square (a) + square (b);
}
```

嵌套函数定义可以访问包含函数中在其定义点可见的所有变量。这称为词法作用域。例如，这里我们展示一个使用名为 offset 的继承变量的嵌套函数：

```
bar (int *array, int offset, int size)
{
  int access (int *array, int index)
    { return array[index + offset]; }
  int i;
  ...
  for (i = 0; i < size; i++)
    ... access (array, i) ...
}
```

嵌套函数定义可以出现在允许自动变量声明的任何地方；也就是说，在任何块中，与块中的其他声明和语句交错出现。

嵌套函数的名称仅在父块内可见；名称的作用域从其定义开始，并持续到包含块的末尾。如果嵌套函数的名称与父函数的名称相同，则在嵌套函数名称的作用域内将无法引用父函数。

在嵌套函数定义上使用 extern 或 static 是错误的。

可以通过存储其地址或将地址传递给另一个函数，从名称作用域之外调用嵌套函数。你可以安全地这样做，但必须小心：

```
hack (int *array, int size, int addition)
{
  void store (int index, int value)
  {
    array[index] = value + addition; }
  intermediate (store, size);
}
```

在这里，函数 intermediate 将 store 的地址作为参数接收。如果 intermediate 调用 store，则传递给 store 的参数用于存储到 array 中。store 还访问 hack 的局部变量 addition。

intermediate 调用 store 是安全的，因为 hack 的栈帧（带有其参数和局部变量）在调用 intermediate 期间继续存在。

在包含函数退出后通过其地址调用嵌套函数是在自找麻烦。如果在包含作用域级别退出后调用它，并且它引用了一些不再在作用域内的变量，它将引用包含垃圾或其他数据的内存。冒这个风险不明智。

GNU C 编译器使用一种称为 trampolines 的技术来实现获取嵌套函数的地址。该技术在《C++ 的词法闭包》（Lexical Closures for C++，Thomas M. Breuel，USENIX C++ 会议论文集，1988 年 10 月 17–21 日）中有所描述。

嵌套函数可以跳转到从包含函数继承的标签，前提是该标签在包含函数中被显式声明（参见第 19.13 节 [局部标签]，第 115 页）。这样的跳转会立即返回到包含函数，退出执行 goto 的嵌套函数以及任何中间函数调用。下面是一个示例：

```
bar (int *array, int offset, int size)
{
  /* Explicitly declare the label failure. */
  __label__ failure;
  int access (int *array, int index)
  {
    if (index > size)
    /* Exit this function,
       and return to bar. */
    goto failure;
    return array[index + offset];
  }
}
```





```
int i;
...
for (i = 0; i < size; i++)
    ... access (array, i) ...
...
return 0;
```

```
/* Control comes here from access
if it does the goto. */
failure:
    return -1;
}
```

要在嵌套函数定义之前声明它，请使用 auto（对于函数声明而言否则无意义；参见第 20.10 节 [auto and register]，第 126 页）。例如，

```
bar (int *array, int offset, int size)
{
    auto int access (int *, int);
    ...
    ... access (array, i) ...
    ...
    int access (int *array, int index)
    {
    ...
    }
    ...
}
```

#### 22.7.4 内联函数定义

要将函数声明为内联，请在其定义中使用 inline 关键字。下面是一个简单的函数，它接受指向 int 的指针并递增其中存储的整数——该函数被声明为内联。

```
struct list
{
    struct list *first, *second;
};
```

```
inline struct list *
list_first (struct list *p)
{
    return p->first;
}
```

```
inline struct list *
list_second (struct list *p)
{
    return p->second;
}
```

优化编译可以将内联函数的函数体替换为对它的任何调用。这称为对函数进行 *内联*。它使包含调用的代码运行得更快，如果内联函数较小，则速度提升显著。

下面是一个使用 `list_second` 的函数：

```
int
pairlist_length (struct list *l)
{
  int length = 0;
  while (1)
  {
    length++;
    l = list_second (l);
  }
  return length;
}
```

将 `list_second` 的代码替换到 `pairlist_length` 的定义中，实际上会得到以下代码：

```
int
pairlist_length (struct list *l)
{
  int length = 0;
  while (1)
  {
    length++;
    l = l->second;
  }
  return length;
}
```

由于 `list_second` 的定义没有说明 `extern` 或 `static`，该定义仅用于内联。它不会生成可在运行时调用的代码。如果函数的所有调用都未被内联，则另一个模块中必须有同名函数的定义供其调用。

向内联函数定义添加 `static` 意味着该函数定义仅限于此编译模块。此外，如果有未被内联的调用，则在必要时会生成运行时代码。如果所有调用都被内联，则函数定义不会生成运行时代码，但你可以使用选项 `-fkeep-inline-functions` 强制生成运行时代码。

同时指定 `extern` 和 `inline` 意味着该函数是外部的，并生成运行时代码以供其他单独编译的模块调用，同时也支持内联。你可以在其他模块中将函数定义为不带 `extern` 的 `inline`，以便对这些模块中同一函数的调用进行内联。

为什么有些调用不会被内联？首先，内联是一种优化，因此非优化编译不会进行内联。

出于技术原因，某些调用无法被内联。此外，函数定义中的某些用法会使其不适合内联替换。这些用法包括：可变参数函数、使用 alloca、使用计算 goto（参见第 21.14 节 [Labels as Values]，第 116 页）以及使用非局部 goto。选项 -Winline 会在标记为 inline 的函数不适合内联时请求警告。警告会说明是什么障碍使其不适合。

仅仅因为一个调用可以被内联，并不意味着它应该被内联。GNU C 编译器会权衡成本和收益，以决定内联特定调用是否有利。

你可以通过为函数指定 'always_inline' 属性，强制对给定函数的所有可内联调用进行内联，即使在非优化编译中也是如此，如下所示：

```
/* Prototype. */
inline void foo (const char *)__attribute__((always_inline));
```

这是 GNU C 扩展。参见附录 D [Attributes]，第 221 页。

在编译器可以确定这样做正确且可取的特殊情况下，即使未声明为 inline，函数调用也可能被内联。例如，当静态函数仅被调用一次时，它很可能会被内联。使用 -flto（链接时优化）时，任何函数都可能被内联。要绝对防止特定函数被内联，请在函数定义中指定 __attribute__((__noinline__))。

### 22.8 已过时的函数特性

函数定义的这些特性在旧程序中仍在使用，但你今天不应该这样编写代码。如果你刚开始学习 C，可以跳过本节。

#### 22.8.1 较旧的 GNU C 内联

在 GCC 5 版本之前，GNU C 对内联函数的规范将函数定义上的 extern inline 定义为对其调用进行内联但不生成可在运行时调用的函数代码。相比之下，不带 extern 的 inline 指定为函数生成运行时代码。实际上，ISO 不兼容地颠倒了这两种情况的含义。我们在 GCC 5 版本中更改了 GCC 以采用 ISO 规范。

许多程序仍然使用具有先前 GNU C 含义的这些情况。你可以使用选项 -fgnu89-inline 指定使用这些含义。你也可以使用 __attribute__ ((gnu_inline)) 为单个函数指定此含义。示例如下：

```
inline __attribute__ ((gnu_inline))
int
inc (int *a)
{
  (*a)++;
}
```

#### 22.8.2 旧式函数定义

C 语法传统上允许在函数声明中省略数据类型，前提是它指定了存储类或限定符。然后类型默认为 int。例如：

```
static foo (double x);
```

这会将返回类型默认为 int。这是不良做法；如果你看到，请修复它。

旧式（或“K&R”）函数定义是 20 世纪 80 年代编写函数定义的方式。它如下所示：

```
rettype
function (parmnames)
    parm_declarations
{
    body
}
```

在 parmnames 中，仅列出参数名称，用逗号分隔。然后 parm_declarations 声明它们的数据类型；这些声明看起来就像变量声明。如果参数在 parmnames 中列出但没有声明，则它会被隐式声明为 int。

如今没有理由以这种方式编写定义，但在旧的 GNU 程序中仍能看到它们。

旧式可变参数函数定义如下所示：

```
#include <varargs.h>

int
add_multiple_values (va_alist)
    va_dcl
{
    int argcount;
    int counter, total = 0;

    /* Declare a variable of type va_list. */
    va_list argptr;

    /* Initialize that variable. */
    va_start (argptr);

    /* Get the first argument (fixed). */
    argcount = va_arg (argptr, int);

    for (counter = 0; counter < argcount; counter++)
    { /* Get the next additional argument. */
        total += va_arg (argptr, int);
    }

    /* End use of the argptr variable. */
    va_end (argptr);

    return total;
}
```

请注意，旧式可变参数函数定义没有固定参数变量；所有参数都必须使用 `va_arg` 获取。

## 23 兼容类型

在 C 中，只有当两个声明指定 *兼容* 类型时，重复声明函数或变量才是有效的。此外，某些指针操作要求操作数具有兼容的目标类型。

在 C 中，两种不同的原始类型永远不兼容。对于定义的类型 *struct*、*union* 和 *enum* 也是如此：两个单独定义的类型除非以完全相同的方式定义，否则不兼容。

但是，有少数几种情况不同类型可以兼容：

- 每种枚举类型都与某个整数类型兼容。在 GNU C 中，整数类型的选择取决于最大的枚举值。
- 如果元素类型兼容且大小（当指定时）匹配，则数组类型兼容。
- 如果指针目标类型兼容，则指针类型兼容。
- 如果返回类型兼容且参数类型逐个兼容，则指定参数类型的函数类型兼容。此外，它们必须都一致是否使用 ... 来允许额外参数。
- 如果返回类型兼容，则不指定参数类型的函数类型兼容。
- 如果返回类型兼容且指定的参数类型未受参数提升影响（参见第 24.3 节 [Argument Promotions]，第 155 页），则指定参数类型的函数类型与省略参数类型的函数类型兼容。

为了使类型兼容，它们必须在类型限定符上一致。因此，*const int* 和 *int* 不兼容。由此可知，*const int** 和 *int** 也不兼容（它们是指向不兼容类型的指针）。

如果两种类型在忽略限定符的情况下兼容，我们称它们为 *近乎兼容*。（如果它们是数组类型，我们忽略元素类型上的限定符。）如果指针的目标类型近乎兼容，则指针比较是有效的。同样，条件表达式的两个分支可以是指向近乎兼容目标类型的指针。

如果两种类型在忽略限定符的情况下兼容，并且第一种类型具有第二种类型的所有限定符，则我们说第一种类型与第二种类型 *向上兼容*。指针赋值要求被赋值指针的目标类型与右操作数（新值）的目标类型向上兼容。





## 24 类型转换

C 在明显需要时会自动在数据类型之间进行转换。此外，你可以使用强制类型转换进行显式转换。

### 24.1 显式类型转换

你可以使用一元强制类型转换运算符进行显式转换，该运算符写作带括号的类型说明符（参见第 11.6 节 [类型说明符]，第 50 页）。例如，`(int)` 是转换为 int 类型的运算符。以下是使用示例：

```
{
  double d = 5.5;
  printf ("Floating point value: %f\n", d);
  printf ("Rounded to integer: %d\n", (int) d);
}
```

使用 `(int) d` 会将 int 值作为参数传递给 `printf`，因此你可以用 `%d` 打印它。如果不进行强制转换而直接使用 `d`，则会将值作为 `double` 传递。这与 `%d` 一起使用根本无法工作；结果将是乱码。

要在不四舍五入的情况下将一个整数除以另一个整数，请先将其中一个整数强制转换为 `double`：

```
(double) dividend / divisor
dividend / (double) divisor
```

只需转换其中一个即可，因为这会强制将公共类型设为 `double`，因此另一个会自动转换。

有效的强制类型转换包括：

- 一种数值类型到另一种。
- 一种指针类型到另一种。（在指向函数的指针和指向数据的指针之间转换不是标准 C。）
- 指针类型到整数类型。
- 整数类型到指针类型。
- 转换为联合类型，源自联合中任何备选项的类型（参见第 15.14 节 [联合]，第 83 页）。（这是 GNU 扩展。）
- 任何类型，到 void。

### 24.2 赋值类型转换

某些类型转换会在赋值和某些其他上下文中自动发生。以下是赋值可以进行的转换：

- 将任何数值类型转换为任何其他数值类型。
- 将 `void *` 转换为任何其他指针类型（指向函数的指针类型除外）。
- 将任何其他指针类型转换为 `void *`。（指向函数的指针类型除外）。
- 将 0（空指针常量）转换为任何指针类型。
- 将任何指针类型转换为 `bool`。（如果指针不为空，结果为 1。）
- 当左侧目标类型与右侧目标类型向上兼容时，在指针类型之间进行转换。参见第 23 章 [兼容类型]，第 153 页。

这些类型转换会在某些上下文中自动发生，即：

- 赋值会将右侧表达式的类型转换为左侧表达式所需的类型。例如，

```
double i;
i = 5;
```

将 5 转换为 double。

- 函数调用，当函数为该参数指定类型时，会将参数值转换为该类型。例如，

```
void foo (double);
foo (5);
```

将 5 转换为 double。

- return 语句会将指定值转换为函数声明的返回类型。例如，

```
double
foo ()
{
  return 5;
}
```

也将 5 转换为 double。

在所有三种上下文中，如果转换不可能，则构成错误。

### 24.3 参数提升

当函数的定义或声明未指定参数类型时，该参数将按其原有类型传递而不进行转换，但有以下例外：

- 一些窄数值会被提升到更宽的类型。如果表达式是窄整数，例如 char 或 short，则调用会自动将其转换为 int（参见第 11.1 节 [整数类型]，第 46 页）。¹

在此示例中，表达式 c 作为 int 传递：

```
char c = '$';
printf ("Character c is '%c'\n", c);
```

- 如果表达式的类型为 float，则调用会自动将其转换为 double。

- 作为参数的数组会转换为指向其第零个元素的指针。

- 作为参数的函数名会转换为指向该函数的指针。

¹ 在嵌入式控制器中，如果 char 或 short 与 int 宽度相同，则 unsigned char 或 unsigned short 会提升到 unsigned int，但这在 GNU C 的真实计算机上永远不会发生。

### 24.4 操作数提升

算术运算中的操作数会自动进行类型转换。这些操作数提升与参数提升相同，只是不将 float 转换为 double。换句话说，操作数提升会转换

- char 或 short（无论是否有符号）到 int。
- 数组到指向其第零个元素的指针，以及
- 函数名到指向该函数的指针。

### 24.5 公共类型

算术二元运算符（移位运算符除外）在操作前会将其操作数转换为公共类型。条件表达式也会将两个可能的结果转换为它们的公共类型。以下是确定公共类型的规则。

如果其中一个数具有浮点类型而另一个是整数，则公共类型是该浮点类型。例如，

```
5.6 * 2 => 11.2 /* a double value */
```

如果两者都是浮点数，则范围较大的类型是公共类型。

如果两者都是整数但宽度不同，则公共类型是两者中较宽的那个。

如果它们是相同宽度的整数类型，则如果任何一个操作数是无符号的，公共类型为 unsigned；如果任何一个操作数是 long，则为 long；如果任何一个操作数是 long long，则为 long long。

这些规则适用于加法、减法、乘法、除法、取余、比较和按位运算。它们也适用于条件表达式的两个分支，以及修改赋值操作中进行的算术运算。

## 25 作用域

标识符的每个定义或声明在程序的某些部分可见，这通常小于整个程序。可见的部分称为其作用域。

通常，在源代码顶层（即不在任何块和函数定义内）进行的声明在该点之后对源文件的整个内容可见。这称为文件作用域（参见第 20.6 节 [文件作用域变量]，第 124 页）。

在代码块（包括函数定义内）中进行的声明仅在这些块内可见。这称为块作用域。以下是示例：

```
void
foo (void)
{
  int x = 42;
}
```

在此示例中，变量 x 具有块作用域；它仅在 foo 函数定义块内可见。因此，其他块可以有自己的变量，也命名为 x，而这些变量之间不会有任何冲突。

在子块内声明的变量的作用域仅限于该子块，

```
void
foo (void)
{
  {
    int x = 42;
  }
  // x is out of scope here.
}
```

如果在块内声明的变量与该块外声明的变量同名，则块内的定义在其作用域内优先：

```
int x = 42;

void
foo (void)
{
  int x = 17;
  printf ("%d\n", x);
}
```

这将打印 17，即函数体块中声明的变量 x 的值，而不是文件作用域中变量 x 的值。我们说，在内部声明的作用域范围内，x 的内部声明遮蔽了外部声明。

具有块作用域的声明可以被子块中同名的另一个声明遮蔽。

```
void
foo (void)
{
    char *x = "foo";
    {
        int x = 42;
        ...
        exit (x / 6);
    }
}
```

函数参数的作用域是整个函数体，但它可以被遮蔽。例如：

```
int x = 42;
void
foo (int x)
{
    printf ("%d\n", x);
}
```

这将打印函数参数 x 的值，而不是文件作用域变量 x 的值。

标签（参见第 19.12 节 [goto 语句]，第 113 页）具有函数作用域：每个标签在包含函数体的整个范围内可见，无论在标签声明之前还是之后：

```
void
foo (void)
{
    ...
    goto bar;
    ...
    { // Subblock does not affect labels.
        bar:
        ...
    }
    goto bar;
}
```

除标签外，已声明的标识符在其声明之前对代码不可见。例如：

```
int x = 5;
int y = x + 10;
```

将工作，但：

```
int x = y + 10;
int y = 5;
```

不能在声明之前引用变量 y。

这是 GNU C 入门和参考手册的一部分，并受其许可证约束。





## 26 预处理

As the first stage of compiling a C source module, GCC transforms the text with text substitutions and file inclusions. This is called *preprocessing*.

作为编译 C 源模块的第一个阶段，GCC 通过文本替换和文件包含来转换文本。这称为 *预处理*。

### 26.1 预处理概述

GNU C performs preprocessing on each line of a C program as the first stage of compilation. Preprocessing operates on a line only when it contains a *preprocessing directive* or uses a *macro*—all other lines pass through preprocessing unchanged.

GNU C 在编译的第一阶段对 C 程序的每一行执行预处理。预处理仅在一行包含 *预处理指令* 或使用 *宏* 时才对该行进行操作——所有其他行都会不经修改地通过预处理。

Here are some jobs that preprocessing does. The rest of this chapter gives the details.

以下是预处理执行的一些工作。本章其余部分将给出详细信息。

- Inclusion of header files. These are files (usually containing declarations and macro definitions) that can be substituted into your program.
- 包含头文件。这些是文件（通常包含声明和宏定义），可以替换到您的程序中。
- Macro expansion. You can define *macros*, which are abbreviations for arbitrary fragments of C code. Preprocessing replaces the macros with their definitions. Some macros are automatically predefined.
- 宏展开。您可以定义 *宏*，它们是任意 C 代码片段的缩写。预处理将宏替换为其定义。有些宏是自动预定义的。
- Conditional compilation. You can include or exclude parts of the program according to various conditions.
- 条件编译。您可以根据各种条件包含或排除程序的部分内容。
- Line control. If you use a program to combine or rearrange source files into an intermediate file that is then compiled, you can use line control to inform the compiler where each source line originally came from.
- 行控制。如果您使用程序将源文件合并或重新排列为随后编译的中间文件，可以使用行控制来告知编译器每个源行最初来自哪里。
- Compilation control. `#pragma` and `_Pragma` invoke some special compiler features in how to handle certain constructs.
- 编译控制。`#pragma` 和 `_Pragma` 调用一些特殊的编译器功能，用于处理某些结构。
- Diagnostics. You can detect problems at compile time and issue errors or warnings.
- 诊断。您可以在编译时检测问题并发出错误或警告。

Except for expansion of predefined macros, all these operations happen only if you use preprocessing directives to request them.

除了预定义宏的展开之外，所有这些操作只有在您使用预处理指令请求时才会发生。

### 26.2 指令

Preprocessing directives are lines in the program that start with `#`. Whitespace is allowed before and after the `#`. The `#` is followed by an identifier, the *directive name*. It specifies the operation to perform. Here are a couple of examples:

预处理指令是以 `#` 开头的程序行。`#` 前后允许有空白。`#` 后面跟一个标识符，即 *指令名称*。它指定要执行的操作。以下是几个示例：

```
#define LIMIT 51
#undef LIMIT
#error You screwed up!
```

We usually refer to a directive as `#name` where *name* is the directive name. For example, `#define` means the directive that defines a macro.

我们通常将指令称为 `#name`，其中 *名称* 是指令名称。例如，`#define` 表示定义宏的指令。

The `#` that begins a directive cannot come from a macro expansion. Also, the directive name is not macro expanded. Thus, if `foo` is defined as a macro expanding to `define`, that does not make `#foo` a valid preprocessing directive.

开始指令的 `#` 不能来自宏展开。此外，指令名称不会被宏展开。因此，如果 `foo` 被定义为展开为 `define` 的宏，那也不会使 `#foo` 成为有效的预处理指令。

The set of valid directive names is fixed. Programs cannot define new preprocessing directives.

有效指令名称的集合是固定的。程序不能定义新的预处理指令。

Some directives require arguments; these make up the rest of the directive line and must be separated from the directive name by whitespace. For example, `#define` must be followed by a macro name and the intended expansion of the macro.

某些指令需要参数；这些参数构成了指令行的其余部分，并且必须与指令名称由空白分隔。例如，`#define` 后面必须跟一个宏名称和宏的预期展开内容。

A preprocessing directive cannot cover more than one line. The line can, however, be continued with backslash-newline, or by a '/* ... */'-style comment that extends past the end of the line. These will be replaced (by nothing, or by whitespace) before the directive is processed.

预处理指令不能跨越多行。但是，该行可以通过反斜杠换行，或通过延伸超过行尾的 '/* ... */' 风格注释来继续。这些内容将在指令处理之前被替换（为空或空白）。

### 26.3 预处理标记

Preprocessing divides C code (minus its comments) into tokens that are similar to C tokens, but not exactly the same. Here are the quirks of preprocessing tokens.

预处理将 C 代码（除去其注释）分成与 C 标记相似但不完全相同的标记。以下是预处理标记的一些特性。

The main classes of preprocessing tokens are identifiers, preprocessing numbers, string constants, character constants, and punctuators; there are a few others too.

预处理标记的主要类别包括标识符、预处理数字、字符串常量、字符常量和标点符号；还有少数其他类别。

- **标识符** 标识符预处理标记在语法上类似于 C 中的标识符：任何字母、数字或下划线的序列，以及使用 '\U' 或 '\u' 表示的非 ASCII 字符，且不以数字开头。

During preprocessing, the keywords of C have no special significance; at that stage, they are simply identifiers. Thus, you can define a macro whose name is a keyword. The only identifier that is special during preprocessing is defined (see Section 26.6.2.3 [defined], page 186).

在预处理期间，C 的关键字没有特殊意义；在那个阶段，它们只是标识符。因此，您可以定义一个名称是关键字的宏。预处理期间唯一特殊的标识符是 defined（参见第 26.6.2.3 节 [defined]，第 186 页）。

- **预处理数字** 预处理数字是预处理在文本上视为数字的内容，包括 C 数值常量以及其他类似数值常量的字符序列。预处理不会尝试验证预处理数字是否是 C 中的有效数字，事实上它不必是。

More precisely, preprocessing numbers begin with an optional period, a required decimal digit, and then continue with any sequence of letters, digits, underscores, periods, and exponents. Exponents are the two-character sequences 'e+', 'e-', 'E+', 'E-', 'p+', 'p-', 'P+', and 'P-'. (The exponents that begin with 'p' or 'P' are new to C99. They are used for hexadecimal floating-point constants.)

更准确地说，预处理数字以可选句点、必需的十进制数字开头，然后继续由任何字母、数字、下划线、句点和指数组成的序列。指数是两个字符的序列 'e+'、'e-'、'E+'、'E-'、'p+'、'p-'、'P+' 和 'P-'。（以 'p' 或 'P' 开头的指数是 C99 中的新内容。它们用于十六进制浮点常量。）

The reason behind this unusual syntactic class is that the full complexity of numeric constants is irrelevant during preprocessing. The distinction between lexically valid and invalid floating-point numbers, for example, doesn't matter at this stage. The use of preprocessing numbers makes it possible to split an identifier at any position and get exactly two tokens, and reliably paste them together using the ## operator (see Section 26.5.5 [Concatenation], page 171).

这种不寻常语法类的原因是，在预处理期间，数值常量的全部复杂性是无关紧要的。例如，词法上有效和无效的浮点数之间的区别在这个阶段并不重要。使用预处理数字可以在任何位置拆分标识符并得到恰好两个标记，并可使用 ## 运算符可靠地将它们粘合在一起（参见第 26.5.5 节 [Concatenation]，第 171 页）。

- **标点符号** 标点符号在语法上类似于运算符。以下是有效的标点符号：

```
[ ] ( ) { } . ->
++ -- & * + - ~ !
/ % << >> < <= >= == != ^ | & ||
? : ; : ...
= *= /= %= += -= <<= >>= &= ^= |=
, # ##
<: :> <% %> %: %:%:
```

- **字符串常量** 源代码中的字符串常量被预处理识别为单个预处理标记。

- **字符常量** 源代码中的字符常量被预处理识别为单个预处理标记。

- **头文件名** 在 #include 指令中，预处理识别头文件名标记。它由 "name" 组成，其中 name 是除换行符和 " 之外的源字符序列，或者 <name>，其中 name 是除换行符和 > 之外的源字符序列。
实际上，更方便地认为 #include 行免于标记化。

- **其他** C 源程序中任何其他有效字符都被视为单独的预处理标记。

Once the program is broken into preprocessing tokens, they remain separate until the end of preprocessing. Macros that generate two consecutive tokens insert whitespace to keep them separate, if necessary. For example,

一旦程序被分解为预处理标记，它们在预处理结束前保持分离。如果生成两个连续标记的宏，必要时会插入空白以保持它们分离。例如，

```
#define foo() bar
foo()
-> bar baz
not
-> barbar
```

The only exception is with the ## preprocessing operator, which pastes tokens together (see Section 26.5.5 [Concatenation], page 171).

唯一例外是 ## 预处理运算符，它将标记粘合在一起（参见第 26.5.5 节 [Concatenation]，第 171 页）。

Preprocessing treats the null character (code 0) as whitespace, but generates a warning for it because it may be invisible to the user (many terminals do not display it at all) and its presence in the file is probably a mistake.

预处理将空字符（代码 0）视为空白，但会为其生成警告，因为它对用户可能不可见（许多终端根本不显示它），并且它在文件中的存在可能是一个错误。

### 26.4 头文件

A header file is a file of C code, typically containing C declarations and macro definitions (see Section 26.5 [Macros], page 166), to be shared between several source files. You request the use of a header file in your program by including it, with the C preprocessing directive #include.

头文件是一个 C 代码文件，通常包含 C 声明和宏定义（参见第 26.5 节 [Macros]，第 166 页），用于在多个源文件之间共享。您可以通过在程序中使用 C 预处理指令 #include 来包含头文件，从而请求使用头文件。

Header files serve two purposes.

头文件有两个用途。

- System header files declare the interfaces to parts of the operating system. You include them in your program to supply the definitions and declarations that you need to invoke system calls and libraries.
- 系统头文件声明操作系统部分的接口。您将它们包含在程序中，以提供调用系统调用和库所需的定义和声明。

- Program-specific header files contain declarations for interfaces between the source files of a particular program. It is a good idea to create a header file for related declarations and macro definitions if all or most of them are needed in several different source files.
- 程序特定头文件包含特定程序的源文件之间接口的声明。如果所有或大部分相关声明和宏定义都需要在多个不同的源文件中使用，那么为它们创建一个头文件是个好主意。

Including a header file produces the same results as copying the header file into each source file that needs it. Such copying would be time-consuming and error-prone. With a header file, the related declarations appear in only one place. If they need to be changed, you can change them in one place, and programs that include the header file will then automatically use the new version when next recompiled. The header file eliminates the labor of finding and changing all the copies as well as the risk that a failure to change one copy will result in inconsistencies within a program.

包含头文件产生的结果与将头文件复制到每个需要它的源文件中相同。这种复制既费时又容易出错。使用头文件，相关声明只出现在一个地方。如果需要更改，您可以在一个地方更改它们，包含该头文件的程序在下次重新编译时会自动使用新版本。头文件消除了查找和更改所有副本的劳动，以及未更改某个副本会导致程序内不一致的风险。

In C, the usual convention is to give header files names that end with `.h`. It is most portable to use only letters, digits, dashes, and underscores in header file names, and at most one dot.

在 C 中，通常的约定是给头文件命名以 `.h` 结尾。在头文件名称中仅使用字母、数字、连字符和下划线，并且最多使用一个点，是最具可移植性的。

The operation of including another source file isn't actually limited to the sort of code we put into header files. You can put any sort of C code into a separate file, then use `#include` to copy it virtually into other C source files. But that is a strange thing to do.

包含另一个源文件的操作实际上并不局限于我们放入头文件的那种代码。您可以将任何类型的 C 代码放入单独的文件，然后使用 `#include` 将其虚拟地复制到其他 C 源文件中。但这是一件奇怪的事情。

#### 26.4.1 #include 语法

You can specify inclusion of user and system header files with the preprocessing directive `#include`. It has two variants:

您可以使用预处理指令 `#include` 指定包含用户和系统头文件。它有两种变体：

```
#include <file>
```

This variant is used for system header files. It searches for a file named `file` in a standard list of system directories. You can prepend directories to this list with the `-I` option (see Section “Invoking GCC” in *Using the GNU Compiler Collection*).

此变体用于系统头文件。它在标准系统目录列表中搜索名为 `file` 的文件。您可以使用 `-I` 选项将目录预添加到此列表（参见《使用 GNU 编译器集合》中的“调用 GCC”部分）。

```
#include "file"
```

This variant is used for header files of your own program. It searches for a file named `file` first in the directory containing the current file, then in the quote directories, then the same directories used for `<file>`. You can prepend directories to the list of quote directories with the `-iquote` option.

此变体用于您自己程序的头文件。它首先在包含当前文件的目录中搜索名为 `file` 的文件，然后在引号目录中搜索，然后搜索与 `<file>` 相同的目录。您可以使用 `-iquote` 选项将目录预添加到引号目录列表中。

The argument of `#include`, whether delimited with quote marks or angle brackets, behaves like a string constant in that comments are not recognized, and macro names are not expanded. Thus, `#include <x/*y>` specifies inclusion of a system header file named `x/*y$.

`#include` 的参数，无论是用引号还是尖括号分隔，其行为类似于字符串常量，即不识别注释，也不展开宏名称。因此，`#include <x/*y>` 指定包含名为 `x/*y` 的系统头文件。

However, if backslashes occur within `file`, they are considered ordinary text characters, not escape characters: character escape sequences such as used in string constants in C are not meaningful here. Thus, `#include "x\n\y"` specifies a filename containing three backslashes. By the same token, there is no way to escape `"` or `>` to include it in the header file name if it would instead end the file name.

但是，如果 `file` 中出现反斜杠，它们被视为普通文本字符，而不是转义字符：C 中字符串常量使用的字符转义序列在这里没有意义。因此，`#include "x\n\y"` 指定包含三个反斜杠的文件名。同样，没有办法转义 `"` 或 `>` 以将其包含在头文件名中，如果它们反而会结束文件名的话。

Some systems interpret `\` as a file name component separator. All these systems also interpret `/` the same way. It is most portable to use only `/`.

有些系统将 `\` 解释为文件名组件分隔符。所有这些系统也以相同的方式解释 `/`。最具可移植性的是仅使用 `/`。

It is an error to put anything other than comments on the `#include` line after the file name.

在 `#include` 行的文件名后放置除注释以外的任何内容都是错误。

#### 26.4.2 #include 操作

The `#include` directive works by scanning the specified header file as input before continuing with the rest of the current file. The result of preprocessing consists of the text already generated, followed by the result of preprocessing the included file, followed by whatever

`#include` 指令的工作方式是在继续处理当前文件的其余部分之前，先将指定的头文件作为输入进行扫描。预处理的结果由已生成的文本、随后是所包含文件的预处理结果，然后是...



源自 `#include` 指令之后的文本。例如，如果你有一个名为 `header.h` 的头文件，如下所示，

```
char *test (void);
```

以及一个名为 `program.c` 的使用该头文件的主程序，如下所示，

```
int x;
#include "header.h"

int
main (void)
{
  puts (test ());
}
```

结果等同于将此文本放入 `program.c` 中：

```
int x;
char *test (void);

int
main (void)
{
  puts (test ());
}
```

被包含的文件不仅限于声明和宏定义；那些仅是典型用途。C 程序的任何片段都可以从另一个文件中包含。包含的文件甚至可能包含在包含文件中结束的语句的开头，或在包含文件中开始的语句的结尾。但是，包含的文件必须由完整的标记组成。在包含文件结束时未关闭的注释和字符串字面量是无效的。为了错误恢复，编译器会在文件结束时终止它们。

为了避免混淆，最好让头文件仅包含完整的语法单元——函数声明或定义、类型声明等。

`#include` 指令之后的行始终被视为单独的一行，即使包含的文件缺少最终换行符。在那里放置预处理指令没有问题。

#### 26.4.3 搜索路径

GCC 会在几个不同的位置查找要包含的头文件。在 GNU 系统和 Unix 系统上，系统头文件的默认目录为：

- /libdir/gcc/target/version/include
- /usr/local/include
- libdir/gcc/target/version/include-fixed
- libdir/target/include
- /usr/include/target
- /usr/include

在某些操作系统中，列表可能不同。C++ 会添加其他目录。

在上述内容中，target 是 GCC 配置为针对其编译代码的系统的规范名称；通常但不总是与其运行所在系统的规范名称相同。version 是正在使用的 GCC 版本。

你可以使用 -Idir 命令行选项将目录添加到此列表中。所有由 -I 指定的目录都会在默认目录之前，按从左到右的顺序搜索。唯一的例外是 dir 已经在默认搜索范围内的情况。在这种情况下，该选项被忽略，系统目录的搜索顺序保持不变。

在将引号和括号搜索链合并为最终搜索链之前，会从中删除重复的目录。因此，如果某个目录同时在引号链和括号链中指定，则它可能在最终搜索链中出现两次。

你可以使用 -nostdinc 选项阻止 GCC 搜索任何默认目录。在编译操作系统内核或其他不使用标准 C 库设施（或标准 C 库本身）的程序时，这很有用。当 -nostdinc 生效时，-I 选项不会像上述那样被忽略。

GCC 查找通过 #include "file" 请求的头文件时，首先在当前文件所在的目录中查找，然后在 -iquote 选项指定的引号目录中查找，然后在查找系统头文件的相同位置中查找。例如，如果 /usr/include/sys/stat.h 包含 #include "types.h"，GCC 首先在 /usr/include/sys 中查找 types.h，然后在引号目录中查找，最后在其通常的搜索路径中查找。

#line（参见第 26.8 节 [行控制]，第 188 页）不会更改 GCC 对当前文件所在目录的概念。

-I- 是指定引号目录的一种老式、已弃用的方法。要在名为 - 的目录中查找头文件，请指定 -I-/-。还有几种其他方法可以调整头文件搜索路径。请参见《使用 GNU 编译器集合》中的“调用 GCC”一节。

#### 26.4.4 仅包含一次的头文件

如果某个头文件被包含两次，编译器将处理其内容两次。这很可能导致错误，例如，当编译器两次看到相同的结构体定义时。

防止这种情况的标准方法是将文件的全部实际内容包含在一个条件中，如下所示：

```
/* File foo.  */
#ifndef FILE_FOO_SEEN
#define FILE_FOO_SEEN

the entire file

#endif /* !FILE_FOO_SEEN */
```

这种结构通常称为 wrapper #ifndef。当头文件再次被包含时，条件将为假，因为 FILE_FOO_SEEN 已定义。预处理会跳过文件的全部内容，因此编译在一个模块中永远不会“看到”文件内容两次。

GCC 对此情况进行了更进一步的优化。它会记住某个头文件是否带有 wrapper #ifndef。如果后续的 #include 指定了该头文件，并且 #ifndef 中的宏仍然已定义，它根本不会重新扫描该文件。

你可以在头文件的 wrapper 外部放置注释。它们不会干扰此优化。

宏 FILE_FOO_SEEN 称为控制宏或保护宏。在用户头文件中，宏名称不应以下划线 ‘_’ 开头。在系统头文件中，它应以 ‘__’（或 ‘_’ 后跟一个大写字母）开头，以避免与用户程序冲突。在任何类型的头文件中，宏名称都应包含文件名和一些其他文本，以避免与其他头文件冲突。

#### 26.4.5 计算包含

有时有必要从几个不同的头文件中选择一个包含到你的程序中。例如，它们可能指定用于不同类型操作系统的配置参数。你可以使用一系列条件来实现这一点，

```
#if SYSTEM_1
 #include "system_1.h"
 #elif SYSTEM_2
 #include "system_2.h"
 #elif SYSTEM_3
 #include ...
 /* ... */
 #endif
```

这很快就会变得乏味。相反，GNU C 提供了使用宏作为头文件名称的功能。这称为计算包含。你不需要将头文件名称作为 #include 的直接参数，而是只需在那里放置一个宏名称：

```
#define SYSTEM_H "system_1.h"
 /* ... */
 #include SYSTEM_H
```

SYSTEM_H 会被展开，然后 system_1.h 会被包含，就好像 #include 是用那个名称写出来的一样。SYSTEM_H 可以通过你的 Makefile 使用 -D 选项来定义。

定义此类宏时必须小心。#define 保存的是标记，而不是文本。GCC 无法知道该宏将被用作 #include 的参数，因此它生成普通标记，而不是头文件名称。如果你使用双引号包含（语法上类似于字符串常量），这不太可能引起问题。但是，如果你使用尖括号，则可能会遇到麻烦。

计算包含的语法实际上比上述内容更通用。如果 #include 之后的第一个非空白字符不是 '"' 或 '<'，则整行将像普通文本一样进行宏展开。

如果该行展开为单个字符串常量，则该字符串常量的内容即为要包含的文件。预处理不会重新检查字符串中的嵌入引号，也不会处理字符串中的反斜杠转义。因此

```
#define HEADER "a\"b"
 #include HEADER
```

它会查找名为 a"b 的文件。预处理会根据双引号包含的规则搜索该文件。

如果该行展开为以 '<' 标记开头并包含 '>' 标记的标记流，则 '<' 和第一个 '>' 之间的标记将合并为要包含的文件名。标记之间的任何空白都将减少为单个空格；然后，初始 ‘<’ 之后的任何空格都会保留，但闭合 ‘>’ 之前的尾随空格会被忽略。预处理会根据尖括号包含的规则搜索该文件。

在任何一种情况下，如果文件名之后该行上还有任何标记，则会发生错误且该指令不会被处理。如果展开结果不符合上述两种预期形式之一，也是错误。

根据 C 标准，这些规则属于实现定义行为。为了最大限度地降低不同编译器对你的计算包含进行不同解释的风险，我们建议你仅使用一个展开为字符串常量的对象类宏。这也能让阅读你程序的人更清楚。

### 26.5 宏

宏是一段已命名的代码片段。每当使用该名称时，它都会被宏的内容替换。宏有两种类型。它们主要在使用时的外观上有所不同。对象类宏在使用时类似于数据对象，函数类宏类似于函数调用。

你可以将任何有效标识符定义为宏，即使它是 C 关键字。在预处理阶段，GCC 对关键字一无所知。如果你想向不理解该关键字的旧编译器隐藏诸如 `const` 之类的关键字，这很有用。但是，预处理运算符 `defined`（参见第 26.6.2.3 节 [defined]，第 186 页）永远不能定义为宏。

运算符 `#` 用于宏中的参数字符串化（参见第 26.5.4 节 [字符串化]，第 170 页），而 `##` 用于将参数连接为更大的标记（参见第 26.5.5 节 [连接]，第 171 页）

#### 26.5.1 对象类宏

对象类宏是一个简单的标识符，将被代码片段替换。之所以称为对象类，是因为在大多数情况下，宏的使用看起来像是对代码中数据对象的引用。这些宏最常用于为数值常量赋予符号名称。

使用 `#define` 指令定义宏的方法是：`#define` 后跟宏名称，然后是其应代表的标记序列，该序列通常被称为宏的主体、展开或替换列表。例如，

```
#define BUFFER_SIZE 1024
```

这定义了一个名为 `BUFFER_SIZE` 的宏，作为标记 1024 的缩写。如果在此 `#define` 指令之后的某个地方出现如下形式的 C 语句：

```
foo = (char *) malloc (BUFFER_SIZE);
```

那么预处理将识别并展开宏 `BUFFER_SIZE`，因此编译将看到以下标记：

```
foo = (char *) malloc (1024);
```

按照惯例，宏名称采用大写字母编写。当能一眼看出哪些名称是宏时，程序更易于阅读。以 ‘`_`’ 开头的宏名称保留用于内部用途，并且其中许多是自动定义的，因此不要



除非你真的知道自己在做什么，否则不要定义此类宏名称。以‘_’和大写字母开头的宏名称也是如此。

宏的主体在 `#define` 行的末尾结束。如果需要，可以使用反斜杠-换行将定义延续到多行。但是，当宏被展开时，它将全部显示在一行上。例如，

```
#define NUMBERS 1, \
    2, \
    3
int x[] = { NUMBERS };
    -> int x[] = { 1, 2, 3 };
```

这最显著的后果是错误消息中出现令人惊讶的行号。

只要宏主体能分解为有效的预处理标记，其中可以包含的内容没有限制。括号不需要匹配，主体也不必类似于有效的 C 代码。（如果不是，当你使用宏时，可能会从 C 编译器收到错误消息。）

预处理按顺序扫描程序。宏定义在出现后立即生效。因此，以下输入

```
foo = X;
#define X 4
bar = X;
```

产生

```
foo = X;
bar = 4;
```

当预处理展开宏名称时，宏的展开替换宏调用，然后检查展开结果以查找更多要展开的宏。例如，

```
#define TABLESIZE BUFSIZE
#define BUFSIZE 1024
TABLESIZE
    -> BUFSIZE
    -> 1024
```

TABLESIZE 首先展开以产生 BUFSIZE，然后该宏被展开以产生最终结果 1024。

请注意，定义 TABLESIZE 时尚未定义 BUFSIZE。TABLESIZE 的 `#define` 使用你指定的确切展开——在此例中为 BUFSIZE——而不检查它是否也包含宏名称。只有在你 `use` TABLESIZE 时，其展开结果才会被扫描以查找更多宏名称。

如果你在源文件中的某个点更改 BUFSIZE 的定义，这会产生影响。按所示定义的 TABLESIZE 将始终使用当前生效的 BUFSIZE 定义进行展开：

```
#define BUFSIZE 1020
#define TABLESIZE BUFSIZE
#undef BUFSIZE
#define BUFSIZE 37
```

现在 TABLESIZE 分两阶段展开为 37。

如果宏的展开包含其自身名称，无论是直接还是通过中间宏，在检查展开结果以查找更多宏时，它不会再次展开。这可以防止无限递归。有关精确细节，请参见第 26.5.10.6 节 [自引用宏]，第 181 页。

#### 26.5.2 函数式宏

你也可以定义使用方式看起来像函数调用的宏。这些称为 _函数式宏_。要定义一个，请在宏名称后紧跟一对括号来使用 `#define` 指令。例如，

```
#define lang_init() c_init ()
lang_init ()
  → c_init ()
lang_init ()
  → c_init ()
lang_init ()
  → c_init ()
```

在 `#define` 指令中，宏名称与后面的左括号之间不能有空格；这正是表明你正在定义函数式宏的标志。但是，当你 _call_ 宏时，可以在左括号（和右括号）周围添加不必要的空白；它们不会改变任何内容。

函数式宏仅在其名称后跟一对括号时才会展开。如果你只写名称而没有括号，它将保持不变。当你有一个同名的函数和宏，并且有时希望使用函数时，这很有用。调用宏时，括号前或之间的空白和换行符会被忽略。

```
extern void foo(void);
#define foo() /* optimized inline version */
/* ... */
foo(...)
funcptr = foo;
```

这里对 `foo()` 的调用会展开宏，但函数指针 `funcptr` 获取真实函数 `foo` 的地址。如果在那里展开宏，将导致语法错误。

如果你在宏定义中在宏名称和括号之间放置空格，这不会定义函数式宏，而是定义一个对象式宏，其展开恰好以一对括号开头。这是一个示例：

```
#define lang_init() c_init()
lang_init()
  → () c_init()
```

此展开中的前两对括号来自宏。第三对是最初在宏调用后的那对。由于 `lang_init` 是对象式宏，它不会消耗这些括号。

任何名称在同一时间最多只能有一个宏定义。因此，你不能同时将同一名称定义为对象式宏和函数式宏。

#### 26.5.3 宏参数

函数式宏可以接受参数，就像真正的函数一样。要定义一个使用参数的宏，请在使宏成为函数式的那对括号之间插入参数。参数必须是有效的 C 标识符，由逗号和可选的空白分隔。

要调用接受参数的宏，请写出宏名称，后跟括号中的实际参数列表，用逗号分隔。宏调用不必局限于单个逻辑行——它可以跨越源文件中你希望的任意多行。你给出的参数数量必须与宏定义中的参数数量匹配。当宏被展开时，其主体中每个参数的使用都会被相应参数的标记替换。（宏主体不需要使用所有参数。）

作为示例，下面是一个计算两个数值中最小值的宏，它在许多 C 程序中是这样定义的，以及一些用法。

```
#define min(X, Y)  ((X) < Y ? (X) : (Y))
x = min(a, b)      <- x = ((a) < (b) ? (a) : (b));
y = min(1, 2);     <- y = ((1) < (2) ? (1) : (2));
z = min(a+28, *p); <- z = ((a+28) < (*p) ? (a+28) : (*p));
```

在这个小示例中，你已经可以看到宏参数的几个危险。有关详细解释，请参见第 26.5.10 节 [宏陷阱]，第 178 页。

每个参数中的前导和尾随空白会被丢弃，参数标记之间的所有空白都会减少为单个空格。每个参数内的括号必须匹配；此类括号内的逗号不会结束参数。但是，方括号或花括号不需要匹配，它们也不会阻止逗号分隔参数。因此，

```
macro (array[x = y, x + 1])
```

向宏传递两个参数：array[x = y 和 x + 1]。如果你想将 array[x = y, x + 1] 作为参数提供，可以将其写为 array[(x = y, x + 1)]，这是等效的 C 代码。但是，将赋值放在数组下标中无论如何都应避免。

宏的所有参数在替换到宏主体之前都会被完全宏展开。替换后，完整文本会再次扫描要展开的宏，包括参数。这条规则可能看起来很奇怪，但它经过精心设计，因此你不必担心任何函数调用是否实际上是宏调用。不过，如果你试图过于聪明，可能会遇到麻烦。有关详细讨论，请参见第 26.5.10.7 节 [参数预扫描]，第 182 页。

例如，min (min (min (a, b), c) 首先展开为

```
min (((a) < (b) ? (a) : (b)), (c))
and then to
(((a) < (b) ? (a) : (b))) < (c)
? (((a) < (b) ? (a) : (b)))
: (c))
```

（此处为清晰起见显示的换行符实际上不会生成。）

你可以不报错地留空宏参数，但许多宏随后会展开为无效代码。你不能完全省略参数；如果宏接受两个参数，其参数列表的顶层必须恰好有一个逗号。以下是使用 min 的一些愚蠢示例：

```
min(, b)   -> ((( ) < (b) ? ( ) : (b)))
min(a, )   -> (((a) < ( ) ? (a) : ( )))
min(,)     -> ((( ) < ( ) ? ( ) : ( )))
min((,))   -> (((,(,)) < ( ) ? ((,)) : ( )))
```

```
min()      error macro "min" requires 2 arguments, but only 1 given
min(,)     macro "min" passed 3 arguments, but takes just 2
```

空白不是预处理标记，因此如果宏 foo 接受一个参数，foo () 和 foo() 都会将其提供给一个空参数。

字符串字面量内出现的宏参数不会被其相应的实际参数替换。

```
#define foo(x) x, "x"
foo(bar)   -> bar, "x"
```

关于如何将宏参数插入字符串字面量，请参见下一小节。

宏调用后的标记和宏展开的最后一个标记不会变成一个标记，即使看起来它们可能会：

```
#define foo() abc
foo()def   -> abc def
```

#### 26.5.4 字符串化

有时你可能希望将宏参数转换为字符串常量。参数在字符串常量内不会被替换，但你可以使用 # 预处理运算符。当宏参数带有前导 # 时，预处理会将其替换为实际参数的文本，转换为字符串常量。与正常参数替换不同，参数不会首先被宏展开。这称为字符串化。

没有办法将参数与周围文本组合并在一起进行字符串化。但你可以写一系列字符串常量和字符串化的参数。预处理将字符串化的参数替换为字符串常量后，连续的字符串常量将被连接成一个长字符串常量（参见第 12.7 节 [字符串常量]，第 56 页）。

下面是一个使用字符串化和字符串常量连接的示例：

```
#define WARN_IF(EXP) \
do { if (EXP) \
fprintf (stderr, "Warning: " #EXP "\n"); } \
while (0)

WARN_IF (x == 0);
->
do { if (x == 0)
fprintf (stderr, "Warning: " "x = 0" "\n"); }
while (0);
```

EXP 的参数会原样替换一次到 if 语句中，并字符串化后替换一次到 fprintf 的参数中。如果 x 是宏，它会在 if 语句中展开，但在字符串中不会展开。





`do` 和 `while (0)` 是一种技巧，用于使编写 `WARN_IF (arg);` 成为可能。`WARN_IF` 与函数的相似性使得以这种方式编写它很自然。参见第 26.5.10.3 节 [吞掉分号]，第 179 页。

C 中的字符串化不仅仅是在片段周围加上双引号字符。它还会对嵌入字符串常量周围的引号以及字符串和字符常量内的所有反斜杠进行反斜杠转义，以获得具有正确内容的有效 C 字符串常量。因此，将 `p = "foo\n";` 字符串化会得到 `"p = \"foo\\n\";"`。但是，字符串或字符常量外的反斜杠不会重复：单独的 `\n` 字符串化为 `"\n"`。

正在被字符串化的文本中的所有前导和尾随空白都会被忽略。文本中间的任何空白序列在字符串化结果中都会转换为单个空格。注释在字符串化发生很久之前就会被替换为空白，因此它们永远不会出现在字符串化的文本中。

无法将宏参数转换为字符常量。

要将宏参数展开的结果字符串化，必须使用两层宏，如下所示：

```
#define xstr(S) str(S)
#define str(S) #S
#define foo 4
str (foo)
↦ "foo"
xstr (foo)
↦ xstr (4)
↦ str (4)
↦ "4"
```

当 `s` 在 `str` 中使用时会被字符串化，因此它不会首先被宏展开。但 `S` 是 `xstr` 的普通参数，因此在 `xstr` 本身被展开之前，它会被完全宏展开（参见第 26.5.10.7 节 [参数预扫描]，第 182 页）。因此，当 `str` 获取其参数文本时，该文本已经被宏展开。

#### 26.5.5 连接

在展开宏时，将两个标记合并为一个通常很有用。这称为*标记粘贴*或*标记连接*。`##` 预处理运算符执行标记粘贴。当宏被展开时，每个 `##` 运算符两侧的两个标记会被合并为一个标记，该标记随后在宏展开中替换 `##` 和两个原始标记。通常两者都将是标识符，或者一个是标识符而另一个是预处理数字。粘贴后，它们会形成一个更长的标识符。

连接成标识符不是唯一的有效情况。还可以将两个数字（或一个数字和一个名称，例如 `1.5` 和 `e3`）连接成一个数字。此外，多字符运算符（如 `+=`）可以通过标记粘贴形成。

但是，不能将不共同形成有效标记的两个标记粘贴在一起。例如，你不能将 `x` 与 `+` 连接，无论哪种顺序都不行。尝试此操作会发出警告并保持两个标记分开。是否在标记之间插入空白是未定义的。在复杂宏中发现不必要的 `##` 用法很常见。如果收到此警告，很可能可以直接删除 `##`。

由 `##` 合并的标记可能都来自宏体，但那样你一开始就可以将它们写为一个标记。当一个或两个标记来自宏参数时，标记粘贴很有用。如果 `##` 旁边的任何一个标记是参数名，它会在 `##` 执行之前被替换为其实际参数。与字符串化一样，实际参数不会首先被宏展开。如果参数为空，该 `##` 没有效果。

请记住，预处理在查找宏使用之前会将注释转换为空白。因此，你不能通过连接 `'/` 和 `'*` 来创建注释。你可以在 `##` 及其操作数之间放置任意多的空白（包括注释），并且可以在将被连接的参数中放置注释。

在宏体开头或结尾使用 `##` 是错误的。

多个 `##` 运算符从左到右处理，因此 `'1 ## e ## e'` 会粘贴为 `'1e2'`。（从右到左处理会先生成 `'e-2'`，这是一个无效标记。）当 `##` 和 `##` 一起使用时，它们都从左到右处理。

考虑一个解释命名命令的 C 程序。可能需要一个命令表，也许是按以下方式声明的结构体数组：

```
struct command
{
  char *name;
  void (*function) (void);
};

struct command commands[] =
{
  { "quit", quit_command },
  { "help", help_command },
  /* ... */
};
```

不必在字符串常量和函数名中各写一次每个命令名称，这样会更整洁。一个将命令名称作为参数的宏可以使此变得不必要。它可以使用字符串化创建字符串常量，并通过将参数与 `'_command'` 连接来创建函数名。具体做法如下：

```
#define COMMAND(NAME) { #NAME, NAME ## _command }
```

```
struct command commands[] =
{
  COMMAND (quit),
  COMMAND (help),
  /* ... */
};
```

#### 26.5.6 可变参数宏

宏可以像函数一样声明为接受可变数量的参数。定义宏的语法与函数类似。以下是一个示例：

```
#define eprintf(...) fprintf (stderr, __VA_ARGS__)
```

这种宏称为可变参数宏。当宏被调用时，其参数列表中最后一个命名参数之后的所有标记（包括任何逗号）都会变成可变参数。这个标记序列会替换宏体中出现的标识符 __VA_ARGS__。因此，我们有以下展开：

```
eprintf ("%s:%d: ", input_file, lineno)
```

```
-> fprintf (stderr, "%s:%d: ", input_file, lineno)
```

可变参数在插入宏展开之前会被完全宏展开，就像普通参数一样。你可以使用 # 和 ## 运算符来字符串化可变参数，或将其首尾标记与另一个标记粘贴。（但请参见下文中关于 # 的一个重要特殊情况。）

警告：不要将标识符 __VA_ARGS__ 用于此以外的任何用途。

如果你的宏比较复杂，可能希望为可变参数使用比 __VA_ARGS__ 更具描述性的名称。你可以在 '...' 之前立即写一个参数名；该名称用于可变参数。上面的 eprintf 宏可以这样写：

```
#define eprintf(args...) fprintf (stderr, args)
```

可变参数宏可以同时具有命名参数和可变参数，因此 eprintf 可以这样定义：

```
#define eprintf(format, ...) \
fprintf (stderr, format, __VA_ARGS__)
```

这种表述更具描述性，但如果你想指定一个不接受参数的格式字符串怎么办？在 GNU C 中，如果可变参数为空，可以省略可变参数前的逗号，但这会在展开中放置一个额外的逗号：

```
eprintf ("success!\n")
```

```
-> fprintf(stderr, "success!\n", )
```

这是对 fprintf 调用的错误。

要消除该逗号，# 标记粘贴运算符在放置在逗号和可变参数之间时具有特殊含义。如果你写

```
#define eprintf(format, ...) \
fprintf (stderr, format, ##__VA_ARGS__)
```

然后将宏 eprintf 与空可变参数一起使用，## 会删除前面的逗号。

```
eprintf ("success!\n")
```

```
-> fprintf(stderr, "success!\n")
```

如果你传递一个空参数，则不会发生这种情况，如果 ## 前面的标记不是逗号，也不会发生这种情况。

当唯一的宏参数是可变参数参数，且宏调用根本没有参数时，这究竟表示空参数还是缺失参数并不明显。应该保留逗号还是删除它？C 标准规定保留逗号，但预先存在的 GNU C 扩展删除了逗号。如今，GNU C 在实现特定 C 标准时保留逗号，否则删除它。

C99 规定，标识符 `__VA_ARGS__` 唯一可以出现的地方是可变参数宏的替换列表中。它不能用作宏名、宏参数名，或在不同类型的宏中使用。它在普通文本中也可能被禁止；标准对此含糊不清。我们建议你除特殊用途外避免使用该名称。

指定参数名的可变参数宏是一种长期受支持的 GNU C 特性。标准 C（截至 C99）仅支持参数名为 `__VA_ARGS__` 的形式。为了与早期版本的 GNU C 兼容，你应该仅使用命名可变参数参数。另一方面，为了与其他 C99 编译器兼容，你应该仅使用 `__VA_ARGS__`。

#### 26.5.7 预定义宏

预定义了若干对象类宏；你无需提供其定义即可使用它们。这里解释了用户程序经常需要使用的宏。许多其他以下划线 `_` 开头的宏名也是预定义的；一般来说，你不应该自己定义此类宏名。

- `__FILE__` 此宏展开为当前输入文件的名称，形式为 C 字符串常量。这是 GCC 打开文件时的完整名称，而不是在 `#include` 中或作为输入文件名参数指定的短名称。例如，`"/usr/local/include/myheader.h"` 是此宏的可能展开结果。

- `__LINE__` 此宏展开为当前输入行号，形式为十进制整数常量。虽然我们称其为预定义宏，但它是一个相当奇怪的宏，因为其“定义”随源代码的每一新行而变化。

- `__func__` `__FUNCTION__` 这些名称类似于变量，其值为包含当前函数定义名称的字符串。它们不真正是宏，但这是提及它们的最佳位置。

`__FUNCTION__` 是自远古时代起在 GNU C 中定义的名称；`__func__` 由 C 标准定义。使用以下条件编译指令，你可以使用任意一个已定义的名称。

```
#if !defined __STDC_VERSION__ || __STDC_VERSION__ < 199901L
# if __GNUC__ >= 2
#  define __func__ __FUNCTION__
# else
#  define __func__ "__unknown__"
# endif
#endif
```

- `__PRETTY_FUNCTION__` 在 C 中等效于 `__FUNCTION__`，但在 C++ 中字符串还包括参数类型信息。它是 GNU C 扩展。





这些功能在生成错误消息以报告程序检测到的不一致性时很有用；消息可以说明检测到不一致性的源代码行。例如，

```
fprintf (stderr, "Internal error: "
       "negative string length "
       "in function %s "
       "%d at %s, line %d.",
       __func__, length, __FILE__, __LINE__);
```

#line 指令会更改 __LINE__、__FILE__，并且可能还会更改 __DATE__、__LINE__ 和 __FILE__。参见第 26.8 节 [行控制]，第 188 页。

##### __DATE__

此宏展开为一个字符串常量，用于描述编译日期。该字符串常量包含十一个字符，形式如 "Feb 12 1996"。如果月份中的日期只有一位数字，则其前面会多一个空格，以确保日期始终为十一个字符。如果编译器无法确定当前日期，它会发出一条警告消息（每次编译一次），并且 __DATE__ 展开为 "??? ?? ?????"。出于可重现编译的考虑，我们不推荐使用 __DATE__。

##### __TIME__

此宏展开为一个字符串常量，用于描述编译时间。该字符串常量包含八个字符，形式如 "23:59:01"。如果编译器无法确定当前时间，它会发出一条警告消息（每次编译一次），并且 __TIME__ 展开为 "??:??:??"。出于可重现编译的考虑，我们不推荐使用 __TIME__。

##### __STDC__

在正常操作中，此宏展开为常量 1，以表示该编译器实现了 ISO 标准 C。

##### __STDC_VERSION__

此宏展开为 C 标准的版本号，形式为 yyyymmL 的长整型常量，其中 yyyy 和 mm 分别是标准版本的年份和月份。这表明编译器实现了哪个版本的 C 标准。当前默认值为 201112L，表示 C 2011 标准。

##### __STDC_HOSTED__

如果编译器的目标是托管环境，则定义此宏，值为 1。托管环境提供标准 C 库的全部设施。

其余预定义宏均为 GNU C 扩展。

##### __COUNTER__

此宏展开为从 0 开始的连续整数值。换句话说，每次程序使用此宏时，它都会生成下一个连续整数。这与 ## 运算符一起，为宏生成唯一标识符提供了一种便捷的方式。

##### __GNUC__, __GNUC_MINOR__, __GNUC_PATCHLEVEL__

这些宏展开为编译器的主版本号、次版本号和补丁级别，以整型常量形式表示。例如，GCC 3.2.1 将 __GNUC__ 展开为 3，将 __GNUC_MINOR__ 展开为 2，将 __GNUC_PATCHLEVEL__ 展开为 1。

如果你只需要知道程序是否由 GCC 或声称接受 GNU C 扩展的非 GCC 编译器编译，可以直接测试 `__GNUC__`。如果你需要编写依赖于特定版本的代码，则必须更仔细地检查。次版本号的每次更改都会将补丁级别重置为零；主版本号的每次更改（这种情况很少发生）都会将次版本号和补丁级别重置为零。要在条件中直接使用预定义宏，请按如下方式编写：

```
/* Test for version 3.2.0 or later. */
#if __GNUC__ > 3 || \
(__GNUC__ == 3 && \
(__GNUC_MINOR__ > 2 || \
(__GNUC_MINOR__ == 2 && \
__GNUC_PATCHLEVEL__ > 0)))
```

另一种方法是使用预定义宏计算一个单一数字，然后将其与阈值进行比较：

```
#define GCC_VERSION (__GNUC__ * 1000 \
+ __GNUC_MINOR__ * 100 \
+ __GNUC_PATCHLEVEL__)
```

/* ... */
/* Test for GCC > 3.2.0 */
#if GCC_VERSION > 30200

许多人觉得这种形式更易于理解。

##### __VERSION__

此宏展开为一个字符串常量，用于描述正在使用的编译器的版本。你不应依赖其内容具有任何特定形式，但可以指望它至少包含发行版本号。

##### __TIMESTAMP__

此宏展开为一个字符串常量，用于描述当前源文件最后修改的日期和时间。该字符串常量包含缩写的星期几、月份、日期、hh:mm:ss 形式的时间以及年份，格式为 "Sun Sep 16 01:03:52 1973"。如果日期小于 10，则左侧会用空格填充。

如果 GCC 无法确定该日期信息，它会发出一条警告消息（每次编译一次），并且 `__TIMESTAMP__` 展开为 "??? ??? ?? ??:??:?? ???"。

出于可重现编译的考虑，我们不推荐使用此宏。

#### 26.5.8 取消定义和重新定义宏

你可以使用 `#undef` 指令来 `undefine` 一个宏。`#undef` 接受一个参数，即要取消定义的宏的名称。即使宏是函数式的，也要使用裸宏名。如果宏名称后面的行上有任何内容，则是错误的。如果名称不是宏，`#undef` 没有任何效果。

```
#define FOO 4
x = FOO;      => x = 4;
#undef FOO
x = FOO;      => x = FOO;
```

一旦宏被取消定义，该标识符可以通过随后的 `#define` 指令重新定义为宏。新定义不必与旧定义有任何相似之处。

只有当新定义与旧定义实际上相同时，才可以在不先取消定义的情况下再次定义宏。如果满足以下条件，则两个宏定义被视为实际上相同：

- 两者都是同一类型的宏（对象式或函数式）。
- 替换列表中的所有标记都相同。
- 如果有任何参数，它们都相同。
- 空格在两者中出现在相同的位置。不过，空格的数量不必完全相同。请记住，注释也算作空格。

这些定义实际上是相同的：

```
#define FOUR (2 + 2)
#define FOUR       (2 + 2)
#define FOUR (2 /* two */ + 2)
```

但这些不是：

```
#define FOUR (2 + 2)
#define FOUR ( 2+2 )
#define FOUR (2 * 2)
#define FOUR(score,and,seven,years,ago) (2 + 2)
```

这允许两个不同的头文件定义一个共同宏。

你可以使用 `#define` 重新定义现有宏，但用不同定义重新定义现有宏名称会导致警告。

#### 26.5.9 宏参数中的指令

GNU C 允许并处理作为宏参数提供的文本中的预处理指令。在 C 标准中，这种情况是未定义的，但在 GNU C 中，宏参数中的条件指令是明确且有效的。

一个悖论的情况是在对同一宏的调用中重新定义该宏。发生的情况是，新定义会及时生效以对所有参数进行预展开，然后原始定义被展开以替换调用。下面是一个病态示例：

```
#define f(x) x x
f (first f second
#undef f
#define f 2
f)
```

它展开为

```
first 2 second 2 first 2 second 2
```

按照上述语义。我们建议你避免编写此类代码。

#### 26.5.10 宏陷阱

在本节中，我们描述了一些适用于宏和宏展开的特殊规则，并指出某些情况，在这些情况下规则会产生反直觉的后果，你必须注意。

##### 26.5.10.1 错误嵌套

当带参数调用宏时，参数会被替换到宏体中，然后将结果连同输入文件的其余部分一起检查，以查找更多宏调用。有可能拼凑出一个宏调用，该调用部分来自宏体，部分来自参数。例如，

```
#define twice(x) (2*(x))
#define call_with_1(x) x(1)
call_with_1(twice)
→ twice(1)
→ (2*(1))
```

宏定义不必具有平衡的括号。通过在宏体中编写不平衡的左括号，可以创建一个宏调用，该调用开始于宏体内部但结束于宏体外部。例如，

```
#define strange(file) fprintf (file, "%s %d",
/* ... */
strange (stderr) p, 35)
→ fprintf (stderr, "%s %d", p, 35)
```

拼凑宏调用的能力可能很有用，但在宏体中使用不平衡的左括号只是令人困惑，应该避免。

##### 26.5.10.2 运算符优先级问题

你可能已经注意到，在上面所示的大多数宏定义示例中，宏参数名的每次出现都加了括号。此外，通常还有一对括号括住整个宏定义。以下是为什么最好以这种方式编写宏的原因。

假设你按如下方式定义一个宏，

```
#define ceil_div(x, y) (x + y - 1) / y
```

其目的是进行除法并向上取整。（此操作的一个用途是计算需要多少个 int 对象来容纳一定数量的 char 对象。）然后假设它被按如下方式使用：

```
a = ceil_div (b & c, sizeof (int));
→ a = (b & c + sizeof (int) - 1) / sizeof (int);
```

这并不符合预期。C 的运算符优先级规则使其等同于：

```
a = (b & (c + sizeof (int) - 1)) / sizeof (int);
```





我们想要的是这样：

```
a = ((b & c) + sizeof (int) - 1)) / sizeof (int);
```

定义宏如下

```
#define ceil_div(x, y) ((x) + (y) - 1) / (y)
```

可提供所需结果。

意外的分组还可能以另一种方式出现。考虑 sizeof ceil_div(1, 2)。它看起来像是一个 C 表达式，用于计算 ceil_div (1, 2) 的类型大小，但实际上含义完全不同。它的展开结果如下：

```
sizeof ((1) + (2) - 1) / (2)
```

这将取整数的大小并将其除以二。优先级规则将除法放在了 sizeof 之外，而本意是放在内部。

在整个宏定义周围加上括号可以防止此类问题。因此，定义 ceil_div 的推荐方法如下：

```
#define ceil_div(x, y) (((x) + (y) - 1) / (y))
```

##### 26.5.10.3 吞掉分号

通常，定义一个展开为复合语句的宏是可取的。例如，下面这个宏会在空白字符上推进指针（参数 p 指出在哪里找到它）：

```
#define SKIP_SPACES(p, limit) \
{ char *lim = (limit); \
while (p < lim) { \
if (*p++ != ' ') { \
p--; break; }}
```

这里使用反斜杠换行来拆分宏定义，宏定义必须是单个逻辑行，以便其布局类似于不作为宏定义一部分时的代码排列方式。

对该宏的调用可能是 SKIP_SPACES (p, lim)。严格来说，调用展开为一个复合语句，这是一个完整的语句，不需要分号来结束。但是，由于它看起来像函数调用，如果可以像函数调用一样使用它，并在之后写上分号，例如 SKIP_SPACES (p, lim)；，则可以最大限度地减少混淆。

这在 else 语句之前可能会引起麻烦，因为分号实际上是一个空语句。假设你写了

```
if (*p != 0)
SKIP_SPACES (p, lim);
else /* ... */
```

在 if 条件和 else 之间存在两条语句——复合语句和一个空语句——这会导致无效的 C 代码。

可以修改宏 SKIP_SPACES 的定义来解决此问题，使用 do ... while 语句。具体方法如下：

```
#define SKIP_SPACES(p, limit) \
do { while (p < lim); \
while (p < lim) {
if (*p++ != ' ') {
p--; break;
}
}}}
while (0)
```

现在 SKIP_SPACES (p, lim); 展开为

```
do { /* ... */ } while (0);
```

这是一条语句。循环恰好执行一次；大多数编译器不会为其生成额外代码。

##### 26.5.10.4 副作用重复

许多 C 程序定义了一个名为 min 的宏，表示“最小值”，如下所示：

```
#define min(X, Y) ((X) < (Y) ? (X) : (Y))
```

当你将包含副作用的参数与此宏一起使用时，如下所示，

```
next = min (x + y, foo (z));
```

它将展开如下：

```
next = ((x + y) < (foo (z)) ? (x + y) : (foo (z)));
```

其中 x + y 被替换为 X，foo (z) 被替换为 Y。

函数 foo 在程序中出现的语句里只使用了一次，但表达式 foo (z) 被替换了两次到宏展开中。结果，在执行语句时 foo 可能会被调用两次。如果它有副作用或计算耗时较长，这可能是不可取的。我们说 min 是一个不安全的宏。

解决此问题的最佳方法是以只计算一次 foo (z) 值的方式定义 min。一般来说，这需要使用 __auto_type（参见第 20.4 节 [自动类型]，第 123 页）。如何在此处使用它将在下一节中描述。参见第 26.5.10.5 节 [宏和自动类型]，第 181 页。

否则，使用宏 min 时需要小心。例如，你可以先计算 foo (z) 的值，将其保存在变量中，然后在 min 中使用该变量：

```
#define min(X, Y) ((X) < (Y) ? (X) : (Y)) /* ... */ { int tem = foo (z); next = min (x + y, tem); }
```

（此处假设 foo 返回 int 类型。）

当重复的值既作为 ?: 运算符的条件，又作为其 iftrue 表达式出现时，可以通过省略 iftrue 表达式来避免重复执行，如下所示：

```
#define x_or_y(X, Y) ((X) ? : (Y))
```

在 GNU C 中，如果第一个宏参数的值不为零，则展开为使用该值；如果为零，则编译第二个参数并使用该值。参见第 8.4 节 [条件表达式]，第 37 页。

##### 26.5.10.5 为局部变量使用 __auto_type

运算符 __auto_type 使得可以定义适用于任何数据类型的宏，即使它们需要生成局部变量声明。参见第 20.4 节 [自动类型]，第 123 页。

例如，以下是如何定义一个安全的“最大值”宏，它适用于任何算术类型，并且每个参数都只计算一次：

```
#define max(a,b) \
 ({ __auto_type _a = (a); \
 __auto_type _b = (b); \
 _a > _b ? _a : _b; })
```

`({ ... })` 表示法生成语句表达式——一种可以用作表达式的语句（参见第 19.15 节 [语句表达式]，第 117 页）。其值为最后一条语句的值。这使我们能够定义局部变量，并将每个参数值存储到其中。

为局部变量使用以下划线开头的名称，是为了避免与替换为 a 和 b 的表达式中出现的变量名冲突。下划线后跟小写字母不会以任何方式被系统预定义。

##### 26.5.10.6 自引用宏

自引用宏是指其名称出现在其定义中的宏。请回顾，所有宏定义都会被重新扫描以查找更多要替换的宏。如果自引用被视为宏的使用，它将产生无限大的展开。为防止这种情况，自引用不被视为宏调用：预处理将其保持不变。考虑一个示例：

```
#define foo (4 + foo)
```

其中 foo 也是你程序中的一个变量。

按照常规规则，每个对 foo 的引用都将展开为 (4 + foo)；然后这将被重新扫描并展开为 (4 + (4 + foo))；如此继续，直到计算机内存耗尽。

自引用规则在一步后中断此过程，即在 (4 + foo) 处停止。因此，此宏定义可能具有有用的效果，即在每处引用 foo 时，使程序将 foo 的值加 4。

在大多数情况下，利用此功能是个坏主意。阅读程序的人看到 foo 是一个变量，不会期望它也是一个宏。读者会在程序中遇到标识符 foo，并认为其值应该是变量 foo 的值，而实际上其值要大 4。

创建一个展开为宏名称本身的宏定义是有用的。如果你写

```
#define EPERM EPERM
```

那么宏 EPERM 展开为 EPERM。实际上，预处理在源代码中将其保持不变。你可以通过 #ifdef 判断它是一个宏。如果你想用 enum 定义数值常量，但希望每个常量的 #ifdef 都为真，则可以这样做。

如果宏 x 展开为使用宏 y，并且 y 的展开引用了宏 x，那么这就是 x 的间接自引用。x 也不会被展开。因此，如果我们有

```
#define x (4 + y)
#define y (2 * x)
```

那么 x 和 y 的展开如下：

```
x   -> (4 + y)
    -> (4 + (2 * x))
y   -> (2 * x)
    -> (2 * (4 + y))
```

每个宏在出现在另一个宏的定义中时都会被展开，但不会在间接出现在其自身定义中时展开。

##### 26.5.10.7 参数预扫描

宏参数在替换到宏体之前会被完全宏展开，除非它们被字符串化或与其他标记粘贴。替换后，包括替换后的参数在内的整个宏体会再次扫描以查找要展开的宏。结果是，参数被扫描两次以展开其中的宏调用。

大多数情况下，这没有影响。如果参数包含任何宏调用，它们会在第一次扫描期间展开。因此结果不包含宏调用，第二次扫描不会改变它。如果参数按原样替换，没有预扫描，那么单次剩余扫描会找到相同的宏调用并产生相同的结果。

你可能会预期双重扫描会在将自引用宏用作另一个宏的参数时改变结果（参见第 26.5.10.6 节 [自引用宏]，第 181 页）：自引用宏会在第一次扫描中展开一次，在第二次扫描中展开第二次。然而，情况并非如此。第一次扫描中不展开的自引用会被标记，以便在第二次扫描中也不展开。

你可能会想，“既然预扫描没有区别，为什么要提及它？为什么不跳过它来加快预处理速度？”答案是，预扫描在三种特殊情况下确实有区别：

- 对宏的嵌套调用。

当宏的参数包含对该宏本身的调用时，我们说发生了对宏的嵌套调用。例如，如果 f 是一个期望一个参数的宏，那么 f (f (1)) 就是对 f 的嵌套调用对。所需的展开是通过展开 f (1) 并将其替换到 f 的定义中来实现的。预扫描会导致预期的结果发生。如果没有预扫描，f (1) 本身会作为参数被替换，内部对 f 的使用会在主扫描期间作为间接自引用出现，而不会被展开。

- 调用其他宏的宏，这些宏执行字符串化或连接。

如果参数被字符串化或连接，则不会发生预扫描。如果你想展开一个宏，然后对其展开结果进行字符串化或连接，可以通过让一个宏调用另一个执行字符串化或连接的宏来实现。例如，如果你有

```
#define AFTERX(x) X_ ## x
```





```
#define XAFTERX(x) AFTERX(x)
#define TABLESIZE 1024
#define BUFSIZE TABLESIZE
```

然后 AFTERX(BUFSIZE) 展开为 X_BUFSIZE，而 XAFTERX(BUFSIZE) 展开为 X_1024。（不是 X_TABLESIZE。预扫描总是进行完全展开。）

- 参数中使用的宏，其展开包含未屏蔽的逗号。

这可能导致在第二次扫描中展开的宏以错误的参数个数被调用。示例如下：

```
#define foo a,b
#define bar(x) lose(x)
#define lose(x) (1 + (x))
```

我们希望 bar(foo) 变成 (1 + (foo))，然后再变成 (1 + (a,b))。但实际上，bar(foo) 展开为 lose(a,b)，这会报错，因为 lose 只需要一个参数。在这种情况下，问题可以通过用于防止算术运算嵌套错误的同样括号轻松解决：

```
#define foo (a,b)
```

或
#define bar(x) lose((x))

额外的一对括号防止 foo 定义中的逗号被解释为参数分隔符。

### 26.6 条件编译

条件编译是一种预处理指令，用于控制是否在最终编译的标记流中包含一段代码。预处理条件编译可以测试算术表达式，或测试某个名称是否定义为宏，或同时使用特殊的 defined 运算符进行两者测试。

C 中的预处理条件编译在某些方面类似于 C 中的 if 语句，但理解两者之间的区别很重要。if 语句中的条件在程序执行期间进行测试。其目的是允许程序根据正在处理的数据，在每次运行时表现不同。预处理条件编译指令中的条件在编译程序时进行测试。其目的是允许根据编译时的情况，在程序中包含不同的代码。

有时这种区别没有实际区别。GCC 和其他现代编译器在编译程序时，如果已知条件在运行时不会变化，通常会测试 if 语句，并消除永远不会执行的代码。如果你可以依赖编译器这样做，你可能会发现，如果可以对常量条件（可能由宏确定）使用 if 语句，你的程序会更易读。当然，你只能用此来排除代码，而不能用于类型定义或其他预处理指令，并且只有在不使用该代码时文件仍然在语法上有效的情况下才能这样做。

#### 26.6.1 条件指令的用途

使用预处理条件编译的三个常见原因。

- 程序可能需要根据其运行的机器或操作系统使用不同的代码。在某些情况下，一个操作系统上的代码在另一个操作系统上可能是错误的；例如，它可能引用另一个系统上不存在的数据类型或常量。在这种情况下，仅仅避免执行无效代码是不够的。其仅仅存在就会导致编译器拒绝该程序。使用预处理条件编译，当代码无效时，可以将有问题的代码有效地从程序中剔除。
- 你可能希望能够将同一个源文件编译成两个不同的程序。一个版本可能会对其中间数据进行频繁的耗时一致性检查，或打印这些数据的值以供调试，而另一个版本则不会。
- 条件始终为假的条件编译是一种从程序中排除代码但将其保留为一种备用注释以供将来参考的方法。

通常，不需要系统特定逻辑或复杂调试钩子的简单程序不需要使用预处理条件编译。

#### 26.6.2 预处理条件编译的语法

预处理条件编译以条件指令开始：#if、#ifdef 或 #ifndef。

##### 26.6.2.1 #ifdef 指令

最简单的条件编译形式是

```
#ifdef MACRO
controlled text
#endif /* MACRO */
```

此块称为条件组。主体（受控文本）仅在 MACRO 已定义时才会包含在编译中。我们说，如果 MACRO 已定义，则条件编译成功；如果未定义，则失败。

条件编译内部的受控文本可以包含预处理指令。它们仅在条件编译成功时执行。你可以将条件组嵌套在其他条件组中，但必须完全嵌套。换句话说，#endif 始终匹配最近的 #ifdef（或 #ifndef 或 #if）。此外，你不能在一个文件中启动条件组并在另一个文件中结束它。

即使条件编译失败，其中的受控文本仍会经过初始转换和标记化。因此，它必须全部是词法上有效的 C 代码。通常，唯一重要的是，失败的条件组内的所有注释和字符串字面量仍必须正确结束。

#endif 后面的注释不是必需的，但如果受控文本很多，这是一种良好的做法，因为它有助于人们将 #endif 与相应的 #ifdef 匹配起来。

较旧的程序有时会在 #endif 后直接放置宏而不将其括在注释中。根据 C 标准，这是无效代码，但在 GNU C 中只会产生警告。它永远不会影响 #endif 匹配哪个 #ifndef。

有时你希望在宏 *未* 定义时使用某些代码。你可以通过编写 `#ifndef` 而不是 `#ifdef` 来实现这一点。`#ifdef` 的一个常见用途是仅在头文件第一次包含时包含代码。参见第 26.4.4 节 [仅包含一次的头文件]，第 164 页。

宏定义在不同编译之间可能因多种原因而有所不同。以下是一些示例。

- 某些宏在每种机器上都是预定义的（参见《使用 GNU 编译器集合》中的“系统特定预定义宏”一节）。这允许你为特定机器提供专门调优的代码。
- 系统头文件定义更多宏，与其实现的功能相关联。你可以使用条件编译来测试这些宏，以避免在未实现该功能的机器上使用系统功能。
- 编译程序时，可以使用 `-D` 和 `-U` 命令行选项定义或取消定义宏。你可以选择一个宏名称来指定想要的程序，编写条件编译来测试该宏是否已定义或如何定义，然后使用命令行选项（可能在 `Makefile` 文件中设置）来控制宏的状态，从而将同一源文件编译成两个不同的程序。参见《使用 GNU 编译器集合》中的“调用 GCC”一节。
- 你的程序可能有一个特殊的头文件（通常称为 `config.h`），在编译程序时对其进行调整。它可以根据系统的功能和程序所需的功能来定义或不定义宏。这种调整可以由 `autoconf` 等工具自动化，也可以手动完成。

##### 26.6.2.2 #if 指令

#if 指令允许你测试整数算术表达式的值，而不仅仅是单个宏的存在性。其语法是

```
#if expression

controlled text

#endif /* expression */
```

expression 是整数类型的 C 表达式，受到严格限制，以便其值可以在编译时计算。它可以包含

- 整数常量。
- 字符常量，其解释方式与正常代码中相同。
- 用于加法、减法、乘法、除法、按位运算、移位、比较和逻辑运算（`&&` 和 `||`）的算术运算符。后两者遵循标准 C 的常规短路规则。
- 宏。表达式中的所有宏在开始实际计算表达式值之前都会展开。
- `defined` 运算符的用法，它允许你在 `#if` 中间检查宏是否已定义。
- 不是宏的标识符，都被视为数字零。这允许你编写 `#if MACRO` 而不是 `#ifdef MACRO`，前提是你知道 MACRO，



when defined, will always have a nonzero value. Function-like macros used without their function call parentheses are also treated as zero.

In some contexts this shortcut is undesirable. The -Wundef requests warnings for any identifier in an #if that is not defined as a macro.

Preprocessing does not know anything about the data types of C. Therefore, sizeof operators are not recognized in #if; sizeof is simply an identifier, and if it is not a macro, it stands for zero. This is likely to make the expression invalid. Preprocessing does not recognize enum constants; they too are simply identifiers, so if they are not macros, they stand for zero.

Preprocessing calculates the value of expression, and carries out all calculations in the widest integer type known to the compiler; on most machines supported by GNU C this is 64 bits. This is not the same rule as the compiler uses to calculate the value of a constant expression, and may give different results in some cases. If the value comes out to be nonzero, the #if succeeds and the controlled text is compiled; otherwise it is skipped.

##### 26.6.2.3 The defined test

The special operator defined is used in #if and #elif expressions to test whether a certain name is defined as a macro. defined name and defined (name) are both expressions whose value is 1 if name is defined as a macro at the current point in the program, and 0 otherwise. Thus, #if defined MACRO is precisely equivalent to #ifdef MACRO.

defined is useful when you wish to test more than one macro for existence at once. For example,

```
#if defined (__arm__) || defined (__PPC__)
```

would succeed if either of the names __arm__ or __PPC__ is defined as a macro—in other words, when compiling for ARM processors or PowerPC processors.

Conditionals written like this:

```
#if defined BUFSIZE && BUFSIZE >= 1024
```

can generally be simplified to just #if BUFSIZE >= 1024, since if BUFSIZE is not defined, it will be interpreted as having the value zero.

In GCC, you can include defined as part of another macro definition, like this:

```
#define MACRO_DEFINED(X) defined X
```

```
#if MACRO_DEFINED(BUFSIZE)
```

which would expand the #if expression to:

```
#if defined BUFSIZE
```

Generating defined in this way is a GNU C extension.

##### 26.6.2.4 The #else directive

The #else directive can be added to a conditional to provide alternative text to be used if the condition fails. This is what it looks like:

```
#if expression
text-if-true
#else /* Not expression */
text-if-false
#endif /* Not expression */
```

If expression is nonzero, the text-if-true is included and the text-if-false is skipped. If expression is zero, the opposite happens.

You can use #else with #ifdef and #ifndef, too.

##### 26.6.2.5 The #elif directive

One common case of nested conditionals is used to check for more than two possible alternatives. For example, you might have

```
#if X == 1
/* ... */
#else /* X != 1 */
#if X == 2
/* ... */
#else /* X != 2 */
/* ... */
#endif /* X != 2 */
#endif /* X == 1 */
```

Another conditional directive, #elif, allows this to be abbreviated as follows:

```
#if X == 1
/* ... */
#elif X == 2
/* ... */
/* ... */
#else /* X != 2 and X != 1 */
/* ... */
#endif /* X != 2 and X != 1 */
```

#elif stands for “else if”. Like #else, it goes in the middle of a conditional group and subdivides it; it does not require a matching #endif of its own. Like #if, the #elif directive includes an expression to be tested. The text following the #elif is processed only if the original #if-condition failed and the #elif condition succeeds.

More than one #elif can go in the same conditional group. Then the text after each #elif is processed only if the #elif condition succeeds after the original #if and all previous #elif directives within it have failed.

#else is allowed after any number of #elif directives, but #elif may not follow #else.

#### 26.6.3 Deleted Code

If you replace or delete a part of the program but want to keep the old code in the file for future reference, commenting it out is not so straightforward in C. Block comments do not nest, so the first comment inside the old code will end the commenting-out. The probable result is a flood of syntax errors.

One way to avoid this problem is to use an always-false conditional instead. For instance, put #if 0 before the deleted code and #endif after it. This works even if the code being turned off contains conditionals, but they must be entire conditionals (balanced `#if` and `#endif`).

Some people use `#ifdef notdef` instead. This is risky, because `notdef` might be accidentally defined as a macro, and then the conditional would succeed. `#if 0` can be counted on to fail.

Do not use `#if 0` around text that is not C code. Use a real comment, instead. The interior of `#if 0` must consist of complete tokens; in particular, single-quote characters must balance. Comments often contain unbalanced single-quote characters (known in English as apostrophes). These confuse `#if 0`. They don't confuse `/* */`.

#### 26.7 Diagnostics

The directive `#error` reports a fatal error. The tokens forming the rest of the line following `#error` are used as the error message.

The usual place to use `#error` is inside a conditional that detects a combination of parameters that you know the program does not properly support. For example,

```
#if defined(UNALIGNED_INT_ASM_OP) && defined(DWARF2_DEBUGGING_INFO)
#error "DWARF2_DEBUGGING_INFO requires UNALIGNED_INT_ASM_OP."
#endif
```

The directive `#warning` is like `#error`, but it reports a warning instead of an error. The tokens following `#warning` are used as the warning message.

You might use `#warning` in obsolete header files, with a message saying which header file to use instead.

Neither `#error` nor `#warning` macro-expands its argument. Internal whitespace sequences are each replaced with a single space. The line must consist of complete tokens. It is unwise to make the argument of these directives be a single string constant; this avoids problems with apostrophes and the like.

#### 26.8 Line Control

Due to C's widespread availability and low-level nature, it is often used as the target language for translation of other languages, or for the output of lexical analyzers and parsers (e.g., lex/flex and yacc/bison). Line control enables the user to track diagnostics back to the location in the original language.

The C compiler knows the location in the source file where each token came from: file name, starting line and column, and final line and column. (Column numbers are used only for error messages.)

When a program generates C source code, as the Bison parser generator does, often it copies some of that C code from another file. For instance parts of the output from Bison are generated from scratch or come from a standard parser file, but Bison copies the rest from Bison's input file. Errors in that code, at compile time or run time, should refer to that file, which is the real source code. To make that happen, Bison generates line-control directives that the C compiler understands.

`#line` is a directive that specifies the original line number and source file name for subsequent code. `#line` has three variants:

```
#line linenum
```

linenum is a non-negative decimal integer constant. It specifies the line number that should be reported for the following line of input. Subsequent lines are counted from linenum.

```
#line linenum filename
```

linenum is the same as for the first form, and has the same effect. In addition, filename is a string constant that specifies the source file name. Subsequent source lines are recorded as coming from that file, until something else happens to change that. filename is interpreted according to the normal rules for a string constant. Backslash escapes are interpreted, in contrast to #include.

```
#line anything else
```

anything else is checked for macro calls, which are expanded. The result should match one of the above two forms.

#line directives alter the results of the __FILE__ and __LINE__ symbols from that point on. See Section 26.5.7 [Predefined Macros], page 174.

#### 26.9 Null Directive

The null directive consists of a # followed by a newline, with only whitespace and comments in between. It has no effect on the output of the compiler.





## 27 深入理解整数

本章解释整数类型的机器级细节：它们如何作为内存中的位表示，以及每种整数类型可能的取值范围。

### 27.1 整数表示

现代计算机将整数值存储为二进制（基数-2）数，占用一个存储单元，通常是 8 位 `char`、16 位 `short int`、32 位 `int`，或者可能是 64 位 `long long int`。`long int` 是 32 位还是 64 位值取决于系统。¹

¹ 理论上，这些类型中的任何一种都可能有其他大小，但不值得花一分钟来迎合这种可能性。在 GNU/Linux 上永远不会发生。

宏 `CHAR_BIT`（定义在 `limits.h` 中）给出类型 `char` 的位数。在任何真实操作系统上，该值均为 8。

数值类型的固定大小必然限制其 *取值范围*，而整数的特定编码决定了该范围是什么。

对于无符号整数，整个空间用于表示非负值。有符号整数使用 *补码表示法* 存储：具有 *n* 位的有符号整数的范围从 $-(2^{n-1})$ 到 -1 到 0 到 $+2^{(n-1)} - 1$，包含两端。最左边的（或高阶）位称为 *符号位*。

在补码表示法中，只有一个值表示零，而最小负数没有正数对应物。因此，对该数取反会导致溢出；在实践中，其结果是该数本身。我们稍后将再次讨论这一特性。

例如，一个补码表示的有符号 8 位整数可以表示从 -128 到 +127 的所有十进制数。对 -128 取反理应得到 +128，但该值无法放入 8 位中，因此该操作结果为 -128。

几十年前，有些计算机使用其他表示法表示有符号整数，但它们早已消失，不值得花任何精力去支持。GNU C 语言不支持它们。

当算术运算产生的值太大而无法表示时，该运算被称为 *溢出*。在 C 语言中，整数溢出不会中断控制流或发出错误信号。其行为取决于有无符号性。

对于无符号算术，溢出运算的结果是正确值的 *n* 个低阶位。如果正确值可以在 *n* 位中表示，那始终是结果；因此我们常说“整数算术是精确的”，省略了关键的限定语“只要精确结果可表示”。

原则上，C 程序应编写得使有符号整数永不发生溢出，但在 GNU C 中，你可以指定各种处理此类溢出的方式（参见第 6.3 节 [整数溢出]，第 23 页）。

整数表示最好通过查看一个微小整数大小的表格来理解；以下是三位整数的可能取值：

| 无符号 | 有符号 | 位 | 补码 |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 000 | 000 (0) |
| 1 | 1 | 001 | 001 (1) |
| 2 | 2 | 010 | 010 (2) |
| 3 | 3 | 011 | 011 (3) |
| 4 | -4 | 100 | 100 (-4) |
| 5 | -3 | 101 | 101 (-3) |
| 6 | -2 | 110 | 110 (-2) |
| 7 | -1 | 111 | 111 (-1) |

最后一列中括号内的十进制数表示该行值的补码的有符号含义。回顾一下，在补码编码中，当数字为非负数时，高阶位为 0。

现在我们可以理解对最小负补码整数取反的特殊行为：从 0b100 开始，反转位得到 0b011，然后加 1：结果是 0b100，即我们开始时的值。

我们也可以看到补码中的溢出行为：

```
3 + 1 = 0b011 + 0b001 = 0b100 = (-4)
3 + 2 = 0b011 + 0b010 = 0b101 = (-3)
3 + 3 = 0b011 + 0b011 = 0b110 = (-2)
```

两个非负有符号值的和若发生溢出，其符号位为 1，因此精确的正结果会被截断为负值。

#### 27.2 最大值和最小值

对于每种基本类型，`limits.h` 中都定义了一个标准宏，用于给出该类型可容纳的最大值。例如，对于类型 `int`，最大值为 `INT_MAX`。在 32 位计算机上，它等于 2,147,483,647。`unsigned int` 的最大值为 `UINT_MAX`，在 32 位计算机上等于 4,294,967,295。同样，还有 `SHRT_MAX`、`LONG_MAX` 和 `LLONG_MAX`，以及相应的无符号限制 `USHRT_MAX`、`ULONG_MAX` 和 `ULLONG_MAX`。

由于有三种方式指定 `char` 类型，因此也有三个限制：`CHAR_MAX`、`SCHAR_MAX` 和 `UCHAR_MAX`。

对于每种有符号或可能有符号的类型，还有一个符号给出其可容纳的最小值。（只需将上述名称中的 `MAX` 替换为 `MIN`。）使用 `unsigned` 指定的类型没有最小限制符号，因为它们的最小值普遍为零。

`INT_MIN` 不是 `INT_MAX` 的负数。在补码表示法中，最小负数比最大正数的负数小 1。因此，在 32 位计算机上，`INT_MIN` 的值为 -2,147,483,648。你在 C 语言中实际上不能以这种方式写出该值，因为会发生溢出。这就是使用 `INT_MIN` 来指定该值的一个好理由。其定义的编写旨在避免溢出。

## 28 深入理解浮点数

### 28.1 浮点数表示

将数字存储为浮点数可以表示带有小数值的数字，其范围大于硬件整数。浮点数由符号位、一个 *有效数字*（也称为 *尾数*）和一个固定基数的幂组成。GNU C 使用 IEEE 754-2008 浮点运算标准中指定的浮点表示法。

IEEE 754-2008 规范定义了五种不同大小的基本二进制浮点格式：16 位、32 位、64 位、128 位和 256 位。32、64 和 128 位格式用于标准 C 类型 `float`、`double` 和 `long double`。GNU C 在某些平台上支持 16 位浮点类型 `_Float16`，但不支持 256 位浮点类型。

每种格式都将浮点数编码为一个符号位。之后是一个指数，指定 2 的幂（带有固定偏移量）。然后是有效数字。

有效数字的第一位（小数点前）始终为 1，因此无需在内存中存储它。它被称为 *隐藏位*，因为它不出现在计算机本身使用的浮点数中。

所有这些浮点格式都是符号-数值表示法，因此 +0 和 -0 是不同的值。

除了 IEEE 754 格式的 128 位浮点数外，GNU C 还提供一种由一对 64 位浮点数组成的格式。它缺少 IEEE 128 位格式的完整指数范围，但在底层硬件平台不支持该格式时很有用。

### 28.2 浮点类型规范

标准库头文件 `float.h` 定义了一些常量，用于描述平台对浮点类型 `float`、`double` 和 `long double` 的实现。它们包括：

- FLT_MIN
- DBL_MIN
- LDBL_MIN
- 定义该类型可表示的最小归一化正浮点值。

- FLT_HAS_SUBNORM
- DBL_HAS_SUBNORM
- LDBL_HAS_SUBNORM
- 定义浮点类型是否支持次正规（或“非规格化”）数（参见 [次正规数]，第 193 页）。

- FLT_TRUE_MIN
- DBL_TRUE_MIN
- LDBL_TRUE_MIN
- 定义该类型可表示的最小正值（包括次正规值）。

- FLT_MAX
- DBL_MAX
- LDBL_MAX
- 定义该类型可表示的最大值。

- FLT_DECIMAL_DIG
- DBL_DECIMAL_DIG
- LDBL_DECIMAL_DIG
- 定义十进制位数 n，使得类型中可表示的任何浮点数都可以四舍五入为具有 n 位十进制数字的浮点数，再转换回来，而不会丢失任何值的精度。

### 28.3 特殊浮点值

IEEE 浮点数提供了非普通数字的特殊值。

- 无穷大
- +无穷大和 -无穷大是两个不同的无穷值，一个正，一个负。它们来自 1 / 0、无穷大 + 无穷大、无穷大 * 无穷大和 无穷大 + 有限值等运算，也来自结果为有限但大于最大正可能值或小于最小负可能值的情况。
- 有关处理无穷大的更多信息，请参见第 28.13 节 [处理无穷大]，第 200 页。

- 非数 (NaN)
- 有两个特殊值，称为非数 (NaN)：安静 NaN (QNaN) 和 信号 NaN (SNaN)。
- QNaN 由在实数算术中值未定义的运算产生，例如 0 / 0、sqrt (-1)、无穷大 - 无穷大，以及任何操作数为 QNaN 的基本运算。
- 信号 NaN 用于初始化未分配的存储，其目标是与 QNaN 不同，SNaN 会导致可由软件处理程序捕获、诊断和报告的中断。在实践中，信号 NaN 很少被使用，因为桌面和便携式计算机中最常见的 CPU 未能实现完整的 IEEE 754 标准，只提供一种 NaN，即安静 NaN。此外，编程语言标准花了几十年才赶上 IEEE 754 标准，这些语言标准的实现又会造成额外延迟，直到程序员愿意使用这些功能。
- 要启用对信号 NaN 的支持，请使用 GCC 命令行选项 -fsignaling-nans，但这是一个实验性功能，在每种情况下可能都无法按预期工作。
- NaN 有一个符号位，但其值没有意义。
- 有关处理 NaN 的更多信息，请参见第 28.14 节 [处理 NaN]，第 201 页。

- 次正规数
- 计算出的浮点值可能太小而无法表示，例如当两个极小的数相乘时。此时结果被称为下溢。在 IEEE 754 标准之前，传统的行为是使用



作为结果的零，并可能以某种程序输出的形式报告下溢。

IEEE 754 标准对舍入是发生在浮点下溢和上溢检测之前还是之后含糊其辞，CPU 设计者可以任选其一。

然而，与早期设计相比，标准做了一件不同寻常的事情：当结果小于最小的可表示归一化值（即最高有效位为 1 的值）时，放宽归一化要求，允许前导零位，精度逐渐丢失，直到有效数字中不再有位。这种现象称为逐渐下溢，它服务于重要的数值目的，尽管它确实降低了最终结果的精度。某些浮点设计允许你在编译时，甚至在运行时，选择下溢是逐渐发生，还是突然刷新为零。进入逐渐下溢区域的数称为次正规数。

你可以使用库函数 fesetround 和 fegetround 来设置和获取舍入模式。舍入模式（如果平台支持）在 fenv.h 中定义为：FE_UPWARD 向正无穷方向舍入；FE_DOWNWARD 向负无穷方向舍入；FE_TOWARDZERO 向零方向舍入；以及 FE_TONEAREST 舍入到最接近的可表示值，即默认模式。除非有特殊需要使用其他模式，否则最好使用 FE_TONEAREST。

### 28.4 无效优化

带符号零、无穷大和 NaN 使程序员和编译员的一些优化失效，这些优化原本可能看起来显而易见：

- 当 x 为零时，x + 0 和 x - 0 与 x 不同，因为结果取决于舍入规则。有关舍入规则的更多信息，请参见第 28.7 节 [舍入]，第 195 页。
- 当 x 为无穷大、NaN 或负零时，x * 0.0 与 0.0 不同。
- 当 x 为无穷大、NaN 或零时，x / x 与 1.0 不同。
- (x - y) 与 -(y - x) 不同，因为当操作数为有限且相等时，一个求值为 +0，另一个求值为 -0。
- 当 x 为无穷大或 NaN 时，x - x 与 0.0 不同。
- 当 x 为 NaN 时，x == x 和 x != x 不等价于 1 和 0。
- x < y 和 isless (x, y) 不等价，因为当操作数为 NaN 时，第一个会设置一个粘性异常标志（参见第 28.5 节 [异常标志]，第 194 页），而第二个不影响该标志。其他与关系运算符配套的 isxxx 函数也是如此。请参阅《GNU C 库参考手册》中的“FP 比较函数”部分。

-funsafe-math-optimizations 选项启用这些优化。

### 28.5 浮点算术异常标志

粘性异常标志记录特定条件的发生：一旦设置，它们将保持设置状态，直到程序显式清除它们。

这些条件包括*无效操作数*、*除以零*、*非精确结果*（即需要舍入的结果*、*下溢*和*上溢*。某些扩展浮点设计提供多个额外的异常标志。函数 `feclearexcept`、`feraiseexcept`、`fetestexcept`、`fetestexceptflags` 和 `fesetexceptflags` 为这些标志提供了标准化接口。请参阅《GNU C 库参考手册》中的“状态位操作”部分。

这些标志的一个重要用途是执行通常预期在浮点算术中是精确的计算，但偶尔可能不是这种情况，在这种情况下，需要采取纠正措施。你可以通过调用 `feclearexcept` (`FE_INEXACT`) 清除*非精确结果*标志，执行计算，然后使用 `fetestexcept` (`FE_INEXACT`) 测试该标志；如果标志未设置（没有舍入），则该调用结果为 0，如果有舍入（我们推测这意味着程序需要纠正），则结果为 1。

### 28.6 精确浮点算术

只要数字是精确可表示的（分母是 2 的幂的分数），并且中间结果不需要舍入，浮点算术就是*精确*的。很容易预测算术运算结果需要多少位数字：

- 两个具有*相同*指数的 n 位数值的加法和减法最多需要 n + 1 位数字，但当指数不同时，可能需要更多位数字；
- 两个 n 位数值的乘法正好需要 2n 位数字；
- 虽然整数除法产生的商和余数不超过 n 位数字，但浮点余数和平方根可能需要无限多的位数字，商可能需要比可存储的多得多的位数字。

只要结果需要超过 n 位数字，就需要舍入。

### 28.7 舍入

当浮点算术产生的结果无法精确适合正在使用的类型的有效数字时，它必须对值进行*舍入*。基本算术运算——加法、减法、乘法、除法和平方根——始终产生一个结果，该结果等同于根据当前舍入规则舍入到存储精度的精确（可能是无限精度）结果。

舍入会设置 `FE_INEXACT` 异常标志（参见第 28.5 节 [异常标志]，第 194 页）。这使程序能够确定是否发生了舍入。

舍入包括调整指数以使有效数字回到所需的基点对齐，然后应用当前的*舍入规则*将有效数字压缩到固定的可用大小。

当前规则在运行时从四个选项中选择。它们如下：

- 向最近舍入，平局舍入到偶数整数；
- 向上舍入，向 +无穷大；
- 向下舍入，向 -无穷大；
- 向零舍入。

在这四种舍入规则下，十进制值 -1.2345 若舍入为四位结果，将分别变为 -1.234、-1.234、-1.235 和 -1.234。

默认舍入规则是向最近舍入，因为它偏差最小，并产生最低平均误差。当真实结果恰好位于两个可表示机器数的正中间时，结果将舍入到以偶数字结尾的那个数。

向零舍入规则在许多早期计算机设计中很常见，因为它最容易实现：只需静默截断所有额外位。

其他两个规则，向上舍入和向下舍入，对于实现区间算术至关重要，其中每个算术运算都会产生保证包含精确结果的下界和上界。

有关获取和设置当前舍入模式的详细信息，请参见第 28.17 节 [舍入控制]，第 203 页。

### 28.8 舍入问题

默认 IEEE 754 舍入模式可最大限度地减少错误，大多数正常计算不应因舍入而遭受任何严重的误差累积。

当然，你可以构造不存在此情况的示例。下面是一个示例：迭代平方根，然后尝试通过反复平方来恢复原始值。

```c
#include <stdio.h>
#include <math.h>

int main (void)
{
  double x = 100.0;
  double y;
  int n, k;
  for (n = 10; n <= 100; n += 10)
  {
    y = x;
    for (k = 0; k < n; ++k) y = sqrt (y);
    for (k = 0; k < n; ++k) y *= y;
    printf ("n = %3d; x = %.0f\ty = %.6f\n", n, x, y);
  }
  return 0;
}
```

以下是输出：

| n = 10; x = 100 | y = 100.0000000 |
| n = 20; x = 100 | y = 100.0000000 |
| n = 30; x = 100 | y = 99.9999977 |
| n = 40; x = 100 | y = 99.981025 |
| n = 50; x = 100 | y = 90.017127 |
| n = 60; x = 100 | y = 1.0000000 |
| n = 70; x = 100 | y = 1.0000000 |
| n = 80; x = 100 | y = 1.0000000 |
| n = 90; x = 100 | y = 1.0000000 |
| n = 100; x = 100 | y = 1.0000000 |

50 次迭代后，y 几乎只有一位正确数字，不久之后，就没有正确数字了。

### 28.9 有效数字丢失

浮点计算中一个更严重的误差来源是减去近似相等的值导致的有效数字丢失。这意味着结果的有效数字中的位数少于该值所允许的位数。如果被减数足够接近但仍不相等，一次减法就可能抹去所有正确数字，可能污染所有未来的计算。

浮点计算有时可以精心设计，使得不可能发生有效数字丢失，例如对所有项符号相同的级数求和。例如，三角正弦和双曲正弦的泰勒级数展开具有相同幅度的项，一般形式为 **(2n + 1)! / (2n + 1)!**。然而，三角正弦级数中的项符号交替，而双曲正弦级数中的项均为正。以下是两个小程序的输出，它们对 sin(x) 级数的 k 项求和，并将计算出的和与已知准确的库函数进行比较：

```
x = 10      k = 51
s (x) = -0.544_021_110_889_270
sin (x) = -0.544_021_110_889_370

x = 20      k = 81
s (x) = 0.912_945_250_749_573
sin (x) = 0.912_945_250_727_628

x = 30      k = 109
s (x) = -0.987_813_746_058_855
sin (x) = -0.988_031_624_092_862

x = 40      k = 137
s (x) = 0.617_400_430_980_474
sin (x) = 0.745_113_160_479_349

x = 50      k = 159
s (x) = 57.105_187_673_745_720_532
sin (x) = -0.262_374_853_703_929
```

```
// sinh(x) series summation with positive signs
// with k terms needed to converge to machine precision
```

```
x = 10      k = 47
t (x) = 1.101_323_287_470_340e+04
sinh (x) = 1.101_323_287_470_339e+04

x = 20      k = 69
t = 2.425_825_977_048_951e+08
sinh (x) = 2.425_825_977_048_951e+08
```






| x | k | t(x) | sinh(x) |
|---|---|------|---------|
| 30 | 87 | 5.343_237_290_762_229e+12 | 5.343_237_290_762_231e+12 |
| 40 | 105 | 1.176_926_334_185_100e+17 | 1.176_926_334_185_100e+17 |
| 50 | 121 | 2.592_352_764_293_534e+21 | 2.592_352_764_293_536e+21 |

我们在数字中添加了下划线以增强可读性。

带正项的 sinh(x) 级数可以高精度求和。相比之下，sin(x) 级数会遭受日益严重的有效数字损失，以至于当 x = 30 时只剩下两位正确数字。不久之后，所有数字都错误，结果完全毫无意义。

数值编程的一项重要技能是识别何时有效数字损失可能污染计算，并修订算法以减轻此问题。有时，做到这一点的唯一实际方法是在更高的中间精度下计算，这就是为什么 long double 等扩展类型很重要的原因。

### 28.10 融合乘加

1990年，当 IBM 推出 POWER 架构时，CPU 提供了一条此前未知的指令，即融合乘加（FMA）。它计算 x * y + z 的值，使用精确的双长乘积，然后进行一次舍入的加法。数值计算经常需要乘加操作对，FMA 非常适合此用途。

在 POWER 架构中，有两个专用寄存器分别保存永久值 0.0 和 1.0，普通乘法和加法指令只是围绕 FMA 的封装，分别计算 x * y + 0.0 和 x * 1.0 + z。

早期，人们认为 FMA 的主要好处是以一条指令的代价获得两个浮点运算，几乎使某些算法的性能翻倍。然而，数值分析人员此后展示了 FMA 的众多用途，可显著提高精度。我们将在下一节讨论其中最重要的一种用途。

此后，其他一些架构也加入了 FMA，大多数都为相关操作 x * y - z（FMS）、-x * y + z（FNMA）和 -x * y - z（FNMS）提供变体。

函数 fmaf、fma 和 fmal 分别为 float、double 和 long double 数据类型实现了融合乘加。在软件中正确实现 FMA 很困难，一些看似提供这些函数的系统并不满足单舍入要求。随着更多程序员使用 FMA 操作，更多 CPU 在硬件中提供 FMA，这种情况应该会改变。

使用 -ffp-contract=fast 选项允许生成 FMA 指令，或使用 -ffp-contract=off 禁止生成。

### 28.11 错误恢复

当两个数字通过四种基本运算之一组合时，结果通常需要舍入到存储精度。为了进行精确计算，人们希望能够恢复该舍入误差。在历史浮点设计中，可移植地做到这一点很困难，但现在 IEEE 754 算术几乎是通用的，这项工作要容易得多。

对于使用默认舍入到最近舍入模式的加法，我们可以这样确定求和中的误差：

```c
volatile double err, sum, tmp, x, y;

if (fabs (x) >= fabs (y))
{
  sum = x + y;
  tmp = sum - x;
  err = y - tmp;
}
else /* fabs (x) < fabs (y) */
{
  sum = x + y;
  tmp = sum - y;
  err = x - tmp;
}
```

现在，x + y 由 sum + err 精确表示。这种基本操作在数值分析文献中被称为 twosum，是跟踪和解释舍入误差的第一个关键。

要确定减法中的误差，只需交换 + 和 - 运算符。

我们在变量声明中使用了 volatile 限定符（参见第 21.2 节 [volatile]，第 128 页），这迫使编译器从内存中存储和检索它们，并防止编译器将 err = y - ((x + y) - x) 优化为 err = 0。

对于乘法，我们可以使用 FMA 操作（参见第 28.10 节 [Fused Multiply-Add]，第 198 页）在不进行大小测试的情况下计算舍入误差，如下所示：

```c
volatile double err, prod, x, y;

prod = x * y;       /* rounded product */
err = fma (x, y, -prod); /* exact product = prod + err */
```

对于加法、减法和乘法，我们可以用两个值的名义和来表示精确结果。然而，除法、取余或平方根的精确结果可能需要无限多位数字，因此我们最多只能近似它。尽管如此，我们可以计算一个接近真实误差的误差项：它只是该误差值，舍入到机器精度。

对于除法，你可以用 quo + err 近似 x / y，如下所示：

```c
volatile double err, quo, x, y;

quo = x / y;
err = fma (-quo, y, x) / y;
```

对于平方根，我们可以用 root + err 近似 sqrt(x)，如下所示：

```c
volatile double err, root, x;

root = sqrt (x);
err = fma (-root, root, x) / (root + root);
```

借助 IEEE 754 算术提供的可靠且可预测的浮点设计，我们现在拥有跟踪五种基本浮点运算中误差所需的工具，并可以有效地模拟双倍工作精度下的计算，这有时足以消除几乎所有算术误差的痕迹。

### 28.12 精确浮点常量

自数字计算机诞生以来，数值程序员一直苦恼于无法在程序中精确指定数字。在早期的十进制机器上，这不是问题：你可以写一个常量 1e-30，并确信该精确值会在浮点运算中使用。然而，当硬件使用非10进制时，人为指定的数字必须转换为该进制，并在输出时再转换回来。这两次进制转换很少是精确的，并引入了不需要的舍入误差。

由于计算机通常使用非10进制表示数字，数字经常需要在不同进制之间转换，转换过程中可能出现舍入误差。C语言使用十六进制浮点常量解决了这个问题。例如，+0x1.fffffcp-1 是最接近但小于 1.0 的 IEEE 754 32位值。尾数表示为十六进制分数，2的幂写在指数字母 p 之后的十进制数中（传统的指数字母 e 不可能，因为它是十六进制数字）。

在 printf、scanf 及相关函数中，你可以使用 '%a' 和 '%A' 格式说明符来写入和读取十六进制浮点值。'%a' 使用小写字母写入，'%A' 使用大写字母写入。例如，这段代码复现了我们的示例数字：

```
printf ("%a\n", 1.0 - pow (2.0, -23));
0x1.fffffcp-1
```

strtod 家族也同样扩展以识别该新格式中的数字。

如果你想确保在不同计算机上的 C 程序之间传输浮点数时具有精确的数据表示，那么十六进制常量是最佳选择。

### 28.13 处理无穷大

如前所述，IEEE 754 计算模型在发生异常情况时不会停止程序。它通过设置粘性异常标志，或生成带有特殊值 Infinity 和 QNaN 的结果来记录异常值或条件。本节讨论 Infinity；有关另一种情况，请参见第 28.14 节 [Handling NaN]，第 201 页。

在 GNU C 中，你可以这样在软件中创建负无穷大值：

```
double x;
x = -1.0 / 0.0;
```

GNU C 提供了 `__builtin_inf`、`__builtin_inff` 和 `__builtin_infl` 宏，GNU C 库提供了 `INFINITY` 宏，它们都是正无穷大的编译时常量。

GNU C 还提供了一个标准函数来测试无穷大：`isinf(x)` 如果参数是有符号无穷大则返回 1，否则返回 0。

无穷大可以比较，同符号的所有无穷大都相等：IEEE 754 算术中没有不同种类的无穷大的概念，如同数学某些领域那样。正无穷大大于任何有限值，负无穷小于任何有限值。

无穷大在加法、减法、乘法和平方根中传播，但在除法中会消失，因为规则规定 `finite / Infinity` 为 `0.0`。因此，中间计算中产生无穷大的溢出很可能在最终结果中被注意到。程序员随后可以决定该溢出是预期且可接受的，还是代码可能存在错误，或者需要以更高精度运行，或者重新设计以避免产生无穷大。

### 28.14 处理 NaN

NaN 不是数字：它们表示产生未定义结果的计算中的值。它们有一个独特的属性，使它们不同于任何其他浮点值：它们不等于一切，包括它们自身！因此，你可以这样编写 NaN 测试：

```
if (x != x)
  printf ("x is a NaN\n");
```

此测试在 GNU C 中有效，但某些编译器可能在不正确检查 NaN 值的情况下将该测试表达式求值为 false。一种更可移植的 NaN 测试方法是使用在 `math.h` 中声明的 `isnan` 函数：

```
if (isnan (x))
  printf ("x is a NaN\n");
```

请参见 _GNU C 库参考手册_ 中的“浮点类”部分。

NaN 的一个重要用途是标记缺失数据。例如，在统计学中，此类数据必须从计算中省略。为缺失数据使用任何特定的有限值最终都会与真实数据冲突，而此类数据永远不可能是 NaN，因此它是理想的标记。处理可能存在空缺的数据集合的函数可以编写为测试并忽略 NaN 值。

在计算中生成 NaN 很容易：求值 `0.0 / 0.0` 是最常见的方法，但 `Infinity - Infinity`、`Infinity / Infinity` 和 `sqrt(-1.0)` 也有效。接收越界参数的函数可以选择返回存储的 NaN 值，例如使用在 `math.h` 中定义的 `NaN` 宏，但这不会设置 _无效操作数_ 异常标志，这可能会欺骗某些程序。

与无穷大一样，NaN 在计算中传播，但它们更顽固，因为它们在除法中永远不会消失。因此，一旦 NaN 出现在一系列数值运算中，它几乎肯定会出现在最终结果中。程序员必须决定这是否是预期的，或者是否存在需要修复的编码或算法错误。





通常，当函数接收到 NaN 参数时，它通常会返回 NaN。但是，数学库函数中存在一些你需要了解的例外，因为它们违反了 NaN 始终传播的规则：

- pow (x, 0.0) 始终返回 1.0，即使 x 是 0.0、Infinity 或 NaN。
- pow (1, y) 始终返回 1，即使 y 是 NaN。
- hypot (INFINITY, y) 和 hypot (-INFINITY, y) 始终都返回 INFINITY，即使 y 是 NaN。
- 如果 fmax (x, y) 或 fmin (x, y) 的参数中只有一个是 NaN，则返回另一个参数。如果两个参数都是 NaN，则返回一个 NaN，但对其来源没有要求：它可能是 x，也可能是 y，或者是某个其他静默 NaN。

NaN 也用于数学库函数的返回值，当结果在实数运算中无法表示，或在数学上未定义或不确定时，例如 sqrt (-1.0) 和 sin (Infinity)。但是，请注意，仅仅是太大而无法表示的结果应始终产生 Infinity，例如 exp (1000.0)（太大）和 exp (Infinity)（真正的无穷大）。

#### 28.15 带符号的零

零的符号很重要，因为它记录了创建一个太小而无法表示的值，该值来自负轴或正轴。这种细微的区别对于在复数运算中正确处理分支切割至关重要（参见第 28.19 节 [复数运算]，第 205 页）。

关于带符号零的关键点是，在比较中，它们的符号无关紧要：0.0 == -0.0 必须始终求值为 1（真）。但是，它们不是同一个数字，C 代码中的 -0.0 代表负零。

#### 28.16 按基数的幂进行缩放

本章多次讨论了舍入误差，但重要的是要记住，当结果所需的位数不超过指数和尾数位所能表示的位数时，这些结果是精确的。

一种特别有用的精确操作是按基数的幂进行缩放。原则上，可以使用如下代码：

```
y = x * pow (2.0, (double)k); /* Undesirable scaling: avoid! */
```

这不推荐，因为它依赖于数学库幂函数的质量，而该函数恰好是 C 数学库中最难实现准确的函数之一。在许多系统上，可能发生的情况是 pow 返回的值接近 2 的幂，但略有不同，因此后续乘法会引入舍入误差。

进行缩放的正确且最快的方法是使用传统的 C 库函数，或其 C99 等价函数：

```
y = ldexp (x, k);        /* Traditional pre-C99 style. */
y = scalbn (x, k);       /* C99 style. */
```

两个函数都返回 x * 2**k。请参阅《GNU C 库参考手册》中的“规范化函数”一节。

#### 28.17 舍入控制

这里描述如何在运行时指定舍入模式。系统头文件 `fenv.h` 提供了这些函数的原型。请参阅《GNU C 库参考手册》中的“舍入”一节。

该头文件还提供了四种舍入模式的常量名称：`FE_DOWNWARD`、`FE_TONEAREST`、`FE_TOWARDZERO` 和 `FE_UPWARD`。

函数 `fegetround` 检查并返回当前的舍入模式。在具有 IEEE 754 浮点的平台上，该值始终等于上述四个常量之一。在其他平台上，它可能返回负值。函数 `fesetround` 设置当前的舍入模式。

更改舍入模式可能很慢，因此尽量减少更改次数很有用。对于区间运算，我们似乎需要每个操作三次更改，但实际上只需要两次，因为我们可以像下面这样为两个实数的区间加法编写代码：

```
{
  struct interval_double
  {
    double hi, lo;
  } v;
  extern volatile double x, y;
  int rule;

  rule = fegetround ();

  if (fesetround (FE_UPWARD) == 0)
  {
    v.hi = x + y;
    v.lo = -(-x - y);
  }
  else
    fatal ("ERROR: failed to change rounding rule");

  if (fesetround (rule) != 0)
    fatal ("ERROR: failed to restore rounding rule");
}
```

`volatile` 限定符（参见第 21.2 节 [volatile]，第 128 页）在 x86 平台上至关重要，可防止优化编译器为两个边界生成相同的值。

#### 28.18 机器 epsilon

在任何浮点系统中，有三个属性特别重要：`base`（指数指定其幂的数字）、`precision`（尾数中的位数）和 `range`（最大正值与最小负值之间的差）。指数和尾数之间的位分配决定了这些问题的答案。

精度的一个度量是以下问题的答案：可以加到 1.0 上使得和与 1.0 不同的最小数字是多少？该数字称为机器 epsilon。

我们可以像这样为 `float`、`double` 和 `long double` 定义所需的机器 epsilon 常量：

```
static const float epsf = 0x1p-23; /* about 1.192e-07 */
static const double eps = 0x1p-52; /* about 2.220e-16 */
static const long double epsl = 0x1p-63; /* about 1.084e-19 */
```

而不是使用十六进制常量，我们也可以使用标准 C 宏 FLT_EPSILON、DBL_EPSILON 和 LDBL_EPSILON。

在运行时计算机器 epsilon 很有用，我们可以通过将常量 1.0 替换为用户提供的值来轻松地将该操作泛化：

```
double
macheps (double x)
{
/* Return machine epsilon for x, */
/* such that x + macheps (x) > x. */
static const double base = 2.0;
double eps;

if (isnan (x))
eps = x;
else
{
eps = (x == 0.0) ? 1.0 : x;
while ((x + eps / base) != x)
eps /= base; /* Always exact! */
}
return (eps);
}
```

如果我们用 0 到 10 以及 Infinity 和 NaN 作为参数调用该函数，并以十六进制打印返回值，则会得到如下输出：

```
macheps ( 0) = 0x1.0000000000000p-1074
macheps ( 1) = 0x1.0000000000000p-52
macheps ( 2) = 0x1.0000000000000p-51
macheps ( 3) = 0x1.8000000000000p-52
macheps ( 4) = 0x1.0000000000000p-50
macheps ( 5) = 0x1.4000000000000p-51
macheps ( 6) = 0x1.8000000000000p-51
macheps ( 7) = 0x1.c000000000000p-51
macheps ( 8) = 0x1.0000000000000p-49
macheps ( 9) = 0x1.2000000000000p-50
macheps ( 10) = 0x1.4000000000000p-50
macheps (Inf) = infinity
macheps (NaN) = nan
```

请注意，macheps 针对 NaN 有特殊测试，以防止无限循环。

我们的代码还针对零参数进行了另一项测试，以避免返回零。在这种情况下，返回的值是最小的可表示浮点数，即次正规值 2^-1074，约为 4.941e-324。

对于 Infinity 不需要特殊测试，因为 eps-缩减循环在第一次迭代时就会终止。

这里的 macheps 函数假设是二进制浮点；某些架构可能不同。

C 库包含一些相关函数，也可用于在运行时确定机器 epsilon：

```
#include <math.h>         /* Include for these prototypes. */

double      nextafter (double x, double y);
float       nextafterf (float x, float y);
long double nextafterl (long double x, long double y);
```

这些函数返回沿 y 方向与 x 最近的机器数。例如，`nextafter (1.0, 2.0)` 产生的结果与 `1.0 + macheps (1.0)` 和 `1.0 + DBL_EPSILON` 相同。请参阅《GNU C 库参考手册》中的“FP 位操作”一节。

重要的是要知道，机器 epsilon 关于所有数字都不是对称的。在规范化改变指数的边界处，x 下方的 epsilon 比 x 上方的 epsilon 小一个 1 / base 的因子。例如，`macheps (1.0)` 返回 `+0x1p-52`，而 `macheps (-1.0)` 返回 `+0x1p-53`。一些作者通过称其为 *正* 和 *负*，或 *大* 和 *小* 机器 epsilon 来区分这些情况。你可以像这样生成它们的值：

```
eps_neg = 1.0 - nextafter (1.0, -1.0);
eps_pos = nextafter (1.0, +2.0) - 1.0;
```

如果 x 是一个变量，即你在编译时不知道其值，那么可以用 `-inf()` 或 `+inf()` 替换字面量 y 值，如下所示：

```
eps_neg = x - nextafter (x, -inf());
eps_pos = nextafter (x, +inf()) - x;
```

在这种情况下，如果 x 是 Infinity，则当 x 等于 y 时，`nextafter` 函数返回 y。我们的两个赋值语句随后会为 `eps_neg` 生成 `+0x1.ffffffffffffp+1023`（这是一个十六进制浮点常数，其值约为 1.798e+308；参见第 12.3 节 [浮点常数]，第 53 页），并为 `eps_pos` 生成 Infinity。因此，调用 `nextafter (INFINITY, -INFINITY)` 可用于查找最大可表示的有限数，而调用 `nextafter (0.0, 1.0)` 则可用于查找最小可表示的数（这里为 `0x1p-1074`（约 4.491e-324），这是我们之前从 `macheps (0.0)` 的输出中看到的数字）。

#### 28.19 复数运算

我们已经研究过定义和引用复数（参见第 11.3 节 [复数数据类型]，第 49 页）。此处重要的讨论是一些问题，对于缺乏数值计算和数学复数运算丰富经验的程序员来说，这些问题不太可能显而易见。





首先要注意的是，与实数运算不同，在复数运算中，有效数字丢失的危险无处不在，并影响每一个基本运算以及几乎所有数学库函数。要理解原因，请回顾复数乘法和除法的规则：

```
a = u + I*v                      /* First operand. */
b = x + I*y                      /* Second operand. */

prod = a * b
   = (u + I*v) * (x + I*y)
   = (u * x - v * y) + I*(v * x + u * y)

quo = a / b
   = (u + I*v) / (x + I*y)
   = [(u + I*v) * (x - I*y)] / [(x + I*y) * (x - I*y)]
   = [(u * x + v * y) + I*(v * x - u * y)] / (x*x + y**2)
```

关于这些公式有四个关键观察：

- 右侧的乘法引入了提前下溢或上溢的可能性；
- 乘积必须精确到两倍工作精度；
- 右侧始终*有一个*减法易遭受灾难性有效数字丢失；并且
- 复数乘法最多有*六个*舍入误差，复数除法有*十个*舍入误差。

另一个需要仔细研究的事实是，复数运算中的许多函数都有*分支截断*。你可以将带有复数参数的函数 f(z) 视为 f(x + I*y)，因此，它定义了复平面上一点 (x, y) 与曲面上高程值之间的关系。分支截断看起来像是该曲面上的一个撕裂，因此从一侧接近截断会产生特定值，而从另一侧则会产生截然不同的值。正确处理分支截断需要格外小心，即使是微小的数值错误也可能将结果从一侧推到另一侧，从而彻底改变返回值。如前所述，正确处理零的符号对于在分支截断附近进行计算至关重要。

我们能给需要复数运算的程序员的最佳建议是始终使用*可用的最高精度*，然后仔细检查测试计算的结果，以评估计算结果的可能准确性。很容易提供实部和虚部的测试值，其中复数运算中的所有五个基本运算，以及几乎所有复数数学函数，都会丢失*所有*有效数字，并且无法产生哪怕一个正确的数字。

尽管复数运算使某些编程任务更容易，但从数值角度来看，重写算法以便在实数运算中执行可能更可取。这在矩阵代数中通常是可能的。

如果不需要某些边界检查，GNU C 可以对复数乘法和除法进行代码优化。命令行选项 `-fcx-limited-range` 告诉编译器，在执行复数除法时不需要范围缩减步骤，并且不需要检查复数乘法或除法是否会导致 NaN + iNaN 值。默认情况下，这些检查已启用。你可以使用 -fno-cx-limited-range 选项显式启用它们。

### 28.20 往返基数转换

大多数数值程序都涉及在计算机表示的基数-2浮点数与程序员输入和处理的基数-10浮点数之间进行转换。可能不明显的是，每种表示所需的基数-2位数与基数-10位数的数量。请考虑以下表格，显示给定位数可表示的十进制位数，反之亦然：

| 二进制输入 | 24 | 53 | 64 | 113 | 237 |
| 十进制输出 | 9 | 17 | 21 | 36 | 73 |
| 十进制输入 | 7 | 16 | 34 | 70 | |
| 二进制输出 | 25 | 55 | 114 | 234 | |

可以使用这两个函数计算表格数字：

```
int
matula(int nbits)
{
    /* Return output decimal digits needed for nbits-bits input. */
    return ((int)ceil((double)nbits / log2(10.0) + 1.0));
}

int
goldberg(int ndec)
{
    /* Return output bits needed for ndec-digits input. */
    return ((int)ceil((double)ndec / log10(2.0) + 1.0));
}
```

从这些数字中得出的一个重要观察是，我们无法在相同存储大小中实现十进制和二进制格式之间的正确往返转换！例如，我们需要 25 位来表示来自 32 位十进制格式的 7 位数值，但二进制格式只有 24 位可用。类似的观察也适用于其他每个转换对。

一般输入/输出基数转换问题异常复杂，直到 1990 年两篇论文发表后才广为人知，这两篇论文将在本章末尾附近列出。对于 128 位格式，最坏情况需要超过 11,500 位十进制精度才能保证二进制到十进制转换中的正确舍入！

有关详细信息，请参阅 Bennett Goldberg 和 David Matula 的参考文献。

### 28.21 进一步阅读

浮点运算的主题比许多程序员似乎认为的要复杂得多，很少有编程语言书籍会花大量时间在该领域。在本章中，我们试图让读者了解一些关键思想，并警告那些容易被忽视的陷阱，这些陷阱很快就会导致荒谬的结果。我们推荐一些优秀的参考文献供进一步阅读，并用于查找关于计算机运算的其他重要材料：

当我们获得这些参考文献的 URL 且推荐它们在道德上是合法的时，我们会包含这些 URL；我们省略了需要付费墙或需要运行非自由 JavaScript 代码才能运行的 URL。我们希望你能找到可以合法访问这些作品的网站。

- Paul H. Abbott 和其他 15 人，IBM S/390 并行企业服务器中 IEEE 浮点运算的架构和软件支持，IBM 研究与开发杂志 43(5/6) 723-760 (1999)。本文很好地描述了 IBM 用于精确十进制到二进制转换的算法，补充了 Clinger 等人之前的文章。

- Nelson H. F. Beebe，《数学函数计算手册：使用 MathCW 可移植软件库进行编程》，Springer (2017)。本书描述了许多编程语言中可用的大量数学函数的可移植实现，扩展到未来的 256 位格式（70 位十进制数字），适用于二进制和十进制浮点数。它包括著名的 NIST《数学函数手册》，Cambridge (2018)，ISBN 0-521-19225-0 中描述的大量函数。有关编译器和库，请参见 https://www.math.utah.edu/pub/mathcw/。

- William D. Clinger，如何准确读取浮点数，ACM SIGPLAN 通知 25(6) 92-101 (1990 年 6 月)，https://doi.org/10.1145/93548.93557。另请参见 Steele & White 的论文。

- I. Bennett Goldberg，27 位不足以保证 8 位精度，ACM 通信 10(2) 105-106 (1967 年 2 月)，https://doi.acm.org/10.1145/363067.363112。本文及其 David Matula 的配套文章探讨了基数转换问题，并表明天真的公式会错一位或两位。

- David Goldberg，每个计算机科学家都应该了解的浮点运算知识，ACM 计算机调查 23(1) 5-58 (1991 年 3 月)，勘误表 23(3) 413 (1991 年 9 月)，https://doi.org/10.1145/103162.103163。本文已广泛流传，并供应商编程语言文档中重新发布。值得一读，并不时重读。

- Norbert Juffa 和 Nelson H. F. Beebe，关于浮点运算的出版物参考书目，https://www.math.utah.edu/pub/tex/bib/fparith.bib。这是关于浮点运算（也包括整数运算）的已知最大参考书目。它积极维护，截至 2019 年中期，包含超过 6400 条关于该主题的原始研究论文、报告、学位论文、书籍和网站的参考文献。它可用于查找该领域的最新研究，历史覆盖范围可追溯到 1726 年关于带符号数字运算的论文，以及查尔斯·巴贝奇（机械计算机之父）于 1837 年发表的一篇论文。之前引用的 Abbott、Clinger 和 Steele & White 论文的条目中包含指向几篇其他关于基数转换问题的重要相关论文的指针。

- William Kahan，复数初等函数的分支截断，或关于“无事生疑”符号位的大惊小怪，(1987)，https://people.freebsd.org/~das/kahan86branch.pdf。关于复数运算细节的这份 Web 文档也收录在 A. Iserles 和 M. J. D. Powell 编辑的 The State of the Art in



数值分析：联合 IMA/SIAM 数值分析前沿会议论文集，会议于 1986 年 4 月 14–18 日在伯明翰大学举行，牛津大学出版社（1987），ISBN 0-19-853614-3（xiv + 719 页）。其作者是 IEEE 754 算术系统的著名首席架构师，也是浮点运算领域世界顶尖专家之一。他在加州大学伯克利分校培养的一整代学生，后来都从事学术界和工业界的工作，传播了如何正确进行浮点运算的知识。

- Donald E. Knuth, 《一个证明不成立的简单程序》，收录于《美是我们的事业：致敬 Edsger W. Dijkstra 诞辰》，W. H. J. Feijen、A. J. M. van Gasteren、D. Gries 和 J. Misra（编），Springer（1990），ISBN 1-4612-8792-8。本书章节为 TeX 排版系统中定点算术的十进制到二进制、以及二进制到十进制的转换提供了修正证明。该证明困扰了其作者十多年。

- David W. Matula, 《进出转换》，ACM 通讯 11(1) 57–50（1968 年 1 月），https://doi.org/10.1145/362851.362887。

- David W. Matula, 《基数转换定理》，美国数学学会会议录 19(3) 716–723（1968 年 6 月）。另请参见本处该作者及 I. Bennett Goldberg 的其他论文。

- David W. Matula, 《浮点数值基数转换的形式化》，IEEE 计算机汇刊 C-19(8) 681–692（1970 年 8 月）。

- Jean-Michel Muller 等八人，《浮点运算手册》，Birkhäuser-Boston（2010），ISBN 0-8176-4704-X（xxiii + 572 页）。这是一本由法国团队撰写的全面论著，该团队成员是浮点运算领域的世界顶尖专家之一，也是该领域最多产的研究论文撰写者之一。他们有很多值得传授的内容，他们的书值得每一位认真的数值程序员收藏。

- Jean-Michel Muller 等八人，《浮点运算手册》，第二版，Birkhäuser-Boston（2018），ISBN 3-319-76525-6（xxv + 627 页）。这是前一条目的新版。

- Michael Overton, 《基于 IEEE 浮点运算的数值计算：包含一个定理、一条经验法则和一百零一道练习》，SIAM（2001），ISBN 0-89871-482-6（xiv + 104 页）。这是一本薄薄的小册子，几个小时就可以读完。

- Guy L. Steele Jr. 和 Jon L. White, 《如何准确打印浮点数》，ACM SIGPLAN 通知 25(6) 112–126（1990 年 6 月），https://doi.org/10.1145/93548.93559。另请参见 Clinger 的论文。

- Guy L. Steele Jr. 和 Jon L. White, 《回顾：如何准确打印浮点数》，ACM SIGPLAN 通知 39(4) 372–389（2004 年 4 月），1990 年论文的重印，附有额外评论。

- Pat H. Sterbenz, 《浮点计算》，Prentice-Hall（1974），ISBN 0-13-322495-3（xiv + 316 页）。这本经常被引用的书籍，对 IEEE 754 算术出现之前的浮点运算状况提供了扎实的覆盖。

## 29 编译

本手册前面曾解释过如何编译仅由单个源文件组成的简单 C 程序（参见第 2.4 节 [编译示例]，第 11 页）。但这种方式只适用于短程序。典型的 C 程序由许多源文件组成，每个源文件通常是一个独立的*编译模块*—这意味着它必须单独编译。（那些不是独立编译模块的源文件，是指通过 `#include` 使用的文件；参见第 26.4 节 [头文件]，第 161 页。）

要编译多模块程序，需分别编译程序的每个编译模块，为该模块生成一个*目标文件*。最后一步是将众多目标文件*链接*为整个程序的单个可执行文件。

关于如何使用 GCC 编译 C 程序（及其他程序）的完整细节记录在 xxxx 中。此处仅作简单介绍。

这些命令编译两个编译模块 `foo.c` 和 `bar.c`，为每个模块运行编译器：

```
gcc -c -O -g foo.c
gcc -c -O -g bar.c
```

在这些命令中，`-g` 表示生成调试信息，`-O` 表示进行一些优化，`-c` 表示将该模块的编译代码放入相应的目标文件中，并且不再继续。`foo.c` 的目标文件自动命名为 `foo.o`，以此类推。

如果需要，可以指定其他编译选项。例如，`-Wformat -Wparenthesis -Wstrict-prototypes` 请求额外警告。

编译完程序的所有模块后，将目标文件链接为一个组合可执行文件，如下所示：

```
gcc -o foo foo.o bar.o
```

在此命令中，`-o foo` 指定可执行文件的文件名，其余参数是要链接的目标文件。生成可执行文件的命令中，始终要指定可执行文件名。

将大型程序划分为多个编译模块的一个原因，是控制每个模块如何访问其他模块的内部。当模块将函数或变量声明为 `extern` 时，其他模块可以访问它。模块中定义的其他函数和变量，无法从该模块外部访问。

使用多个模块的另一个原因是，修改一个源文件时，不必重新编译所有文件来试用修改后的程序。只需重新编译你更改的源文件，然后再次链接所有文件即可。以这种方式将大型程序划分为多个实质性模块，通常能使重新编译快得多。

通常我们不会直接运行这些命令中的任何一个。相反，我们为程序编写一组*make 规则*，然后使用 `make` 程序，按照这些规则仅重新编译需要重新编译的源文件。参见《GNU Make 手册》。

## 30 指导编译

本章描述的 C 构造*本身*不改变程序的含义，而是指导编译器如何处理程序的某些方面。

### 30.1 预处理指令

*预处理指令*是程序中的一种注释，用于向编译器提供指示。

#### 30.1.1 预处理指令基础

C 为预处理指令定义了两种语法形式：行形式和标记形式。任何预处理指令都可以用这两种形式之一编写，含义相同。

行形式是源代码中的一行，如下所示：

```
#pragma line
```

行预处理指令对其周围行的解析没有影响。这种形式的缺点是无法通过宏展开生成。

标记形式是一系列标记；它可以出现在程序中其他标记之间的任何位置。

```
_Pragma (string constant)
```

预处理指令对其周围标记的语法没有影响；因此，下面是在 if 语句中间的一个预处理指令示例：

```
if _Pragma ("hello") (x > 1)
```

不过，这样做不够清晰；为了可理解性，最好将预处理指令单独放在一行，而不是嵌入在另一个构造的中间。

两种形式的预处理指令都带有文本参数。在行预处理指令中，文本是该行的其余部分。`_Pragma` 的文本参数使用与 C 字符串常量相同的语法：用两个 `"` 字符将文本括起来，并在其中的每个 `"` 或 `\\` 字符前添加反斜杠。

无论使用哪种语法，文本参数都指定要执行的操作。它以一个或多个指定操作的单词开头。如果编译器不认识这些单词，则会忽略该预处理指令。

以下是 GNU C 支持的预处理指令操作。

```
#pragma GCC dependency "file" [message]
```

```
_Pragma ("GCC dependency \"file\" [message]")
```

声明当前源文件依赖于 *文件*，因此 GNU C 会比较文件时间，如果该文件比当前源文件新，则会发出警告。

该指令查找 *文件* 的方式，与 `#include` 查找非系统头文件的方式相同。

如果给出了 *消息*，则警告消息将包含该文本。

示例：

```
#pragma GCC dependency "parse.y"
_Pragma ("GCC dependency \"/usr/include/time.h\" \\
rerun fixincludes")
```





##### #pragma GCC poison identifiers
_Pragma ("GCC poison identifiers")

毒化列出的 *标识符*。

这有助于确保程序中所有对 *标识符* 的引用都已被删除，且不会再有引用悄悄出现。如果在该指令之后源代码的任何位置出现这些标识符中的任何一个，将导致编译错误。

例如，

```
#pragma GCC poison printf sprintf fprintf
sprintf(some_string, "hello");
```

将生成一个错误。

如果一个被毒化的标识符出现在在该标识符被毒化之前定义的宏的展开中，它将 *不会* 导致错误。因此，定义使用该标识符的宏的系统头文件不会导致错误。

例如，

```
#define strrchr rindex
_Pragma ("GCC poison rindex")
strrchr(some_string, 'h');
```

不会导致编译错误。

##### #pragma GCC system_header
_Pragma ("GCC system_header")

指定将当前源文件的其余部分视为来自系统头文件。参见 *使用 GNU 编译器集* 中的“系统头文件”章节。

##### #pragma GCC warning message
_Pragma ("GCC warning message")

等效于 `#warning`。其优势在于 `_Pragma` 形式可以包含在宏定义中。

##### #pragma GCC error message
_Pragma ("GCC error message")

等效于 `#error`。其优势在于 `_Pragma` 形式可以包含在宏定义中。

##### #pragma GCC message message
_Pragma ("GCC message message")

类似于 ‘`GCC warning`’ 和 ‘`GCC error`’，这只是打印一条信息性消息，可用于包含额外的警告或错误文本而不触发更多警告或错误。（请注意，与 ‘`warning`’ 和 ‘`error`’ 不同，‘`message`’ 不将 ‘`GCC`’ 作为 pragma 的一部分。）

#### 30.1.2 Severity Pragmas

这些 pragma 控制诊断类别的严重性。您可以使用生成这些诊断的 GCC 选项来指定诊断类别。

##### #pragma GCC diagnostic error option
_Pragma ("GCC diagnostic error option")

对于此 pragma 之后的代码，将 option 指定的诊断视为错误。例如：

_Pragma ("GCC diagnostic error -Wformat")

指定将由 -Wformat 选项启用的诊断视为错误而非警告。

##### #pragma GCC diagnostic warning option
_Pragma ("GCC diagnostic warning option")

对于此 pragma 之后的代码，将 option 指定的诊断视为警告。这会覆盖 -Werror 选项（该选项规定将警告视为错误）。

##### #pragma GCC diagnostic ignore option
_Pragma ("GCC diagnostic ignore option")

对于此 pragma 之后的代码，不报告 option 指定的任何诊断。

##### #pragma GCC diagnostic push
_Pragma ("GCC diagnostic push")

##### #pragma GCC diagnostic pop
_Pragma ("GCC diagnostic pop")

这些 pragma 维护严重性设置的状态栈。‘GCC diagnostic push’ 将当前设置保存到栈中，‘GCC diagnostic pop’ 弹出栈上的最后一个项目并从该项目恢复当前设置。
当严重性设置栈为空时，‘GCC diagnostic pop’ 将设置恢复为编译开始时的状态。

以下是示例：

```
_Pragma ("GCC diagnostic error -Wformat")
/* -Wformat messages treated as errors. */

_Pragma ("GCC diagnostic push")
_Pragma ("GCC diagnostic warning -Wformat")
/* -Wformat messages treated as warnings. */

_Pragma ("GCC diagnostic push")
_Pragma ("GCC diagnostic ignore -Wformat")
/* -Wformat messages suppressed. */

_Pragma ("GCC diagnostic pop")
/* -Wformat messages treated as warnings again. */

_Pragma ("GCC diagnostic pop")
/* -Wformat messages treated as errors again. */

/* This is an excess 'pop' that matches no 'push'. */

_Pragma ("GCC diagnostic pop")

/* -Wformat messages treated once again as specified by the GCC command-line options. */
```

#### 30.1.3 Optimization Pragmas

这些 pragma 为特定函数定义启用特定优化。设置在函数定义结束时生效，因此使用这些 pragma 的最佳位置是在函数定义之间。

##### #pragma GCC optimize optimization
_Pragma ("GCC optimize optimization")

这些 pragma 为以下函数启用优化 optimization。例如，

_Pragma ("GCC optimize -fforward-propagate")

表示将对所有后续函数定义应用 'forward-propagate' 优化。为单个函数（而非整个程序）指定优化虽然罕见，但有时可用于绕过编译器中的错误。

如果 optimization 不对应于定义的优化选项，则该 pragma 有误。要关闭优化，请使用相应的 '-fno-' 选项，例如 '-fno-forward-propagate'。

##### #pragma GCC target optimizations
_Pragma ("GCC target optimizations")

'GCC target' pragma 与 'GCC optimize' 类似，但用于平台特定优化。因此，

_Pragma ("GCC target popcnt")

为所有后续函数定义激活 'popcnt' 优化。此优化在少数常见目标上受支持，但在其他目标上不受支持。

##### #pragma GCC push_options
_Pragma ("GCC push_options")

'push_options' pragma 将当前使用 'target' 和 'optimize' pragma 指定的设置保存到栈中。

##### #pragma GCC pop_options
_Pragma ("GCC pop_options")

'pop_options' pragma 从该栈中弹出保存的设置。

以下是使用此栈的示例。

```
_Pragma ("GCC push_options")

_Pragma ("GCC optimize forward-propagate")

/* Functions to compile
with the forward-propagate optimization. */
_Pragma ("GCC pop_options")
/* Ends enablement of forward-propagate. */
```

##### #pragma GCC reset_options
_Pragma ("GCC reset_options")

清除所有 pragma 定义的 'target' 和 'optimize' 优化设置。

### 30.2 Static Assertions

您可以使用 _Static_assert 在代码中添加编译时测试以检查必要条件。例如，这可用于检查编译目标平台是否支持代码期望的类型大小。例如，

```
_Static_assert ((sizeof (long int) >= 8),
"long int needs to be at least 8 bytes");
```

如果在长整型小于 8 字节的系统上编译，则会报告编译时错误，错误消息为 'long int needs to be at least 8 bytes'。

由于 _Static_assert 调用在编译时处理，表达式必须在编译时可计算，且错误消息必须是字符串字面量。表达式可以引用变量的大小，但不能引用它们的值。例如，以下静态断言因两个原因无效：

```
char *error_message
= "long int needs to be at least 8 bytes";
int size_of_long_int = sizeof (long int);

_Static_assert (size_of_long_int == 8, error_message);
```

表达式 size_of_long_int == 8 在编译时不可计算，且错误消息不是字符串字面量。

不过，您可以将预处理器定义值与 _Static_assert 一起使用：

```
#define LONG_INT_ERROR_MESSAGE "long int needs to be \\
at least 8 bytes"

_Static_assert ((sizeof (long int) == 8),
LONG_INT_ERROR_MESSAGE);
```

静态断言在允许语句或声明的任何位置均被允许，包括文件顶层以及类型定义内部。

```
union y
{
int i;
int *ptr;
_Static_assert (sizeof (int *) == sizeof (int),
"Pointer and int not same size");
};
```

## Appendix A Type Alignment

设备驱动程序及其他与低级硬件通信的代码有时需要关注内存中数据对象的对齐方式。

每种数据类型都有一个所需的对齐方式，始终是 2 的幂，它规定该类型的对象可以在哪些内存地址有效地开始。类型的有效地址必须是其对齐方式的倍数。如果类型的对齐方式为 1，则表示它可以在任何地址有效地开始。如果类型的对齐方式为 2，则表示它只能从偶数地址开始。如果类型的对齐方式为 4，则表示它只能从 4 的倍数地址开始。

类型（char 除外）的对齐方式可能取决于所使用的计算机类型。要在 C 程序中引用类型的对齐方式，请使用 _Alignof，其语法与 sizeof 类似。与 sizeof 一样，_Alignof 是编译时操作，不会计算用作其参数的表达式的值。

名义上，每种整型和浮点型的对齐方式等于能整除其大小的最大 2 的幂。因此，大小为 4 的 int 的名义对齐方式为 4，大小为 8 的 long long int 的名义对齐方式为 8。

然而，每种计算机通常都有一个最大对齐方式，且没有类型需要超过该值的对齐方式。如果计算机的最大对齐方式为 4（这很常见），则没有类型的对齐方式超过 4。

任何类型的大小始终是其对齐方式的倍数；这样，在元素具有该类型的数组中，如果第一个元素对齐正确，则所有元素都对齐正确。

这些规则适用于当今所有真实计算机，但某些嵌入式控制器有奇怪的例外。我们没有可引用的参考资料。

普通 C 代码保证给定类型的每个对象实际上都按该类型要求的方式对齐。

如果 _Alignof 的操作数是结构体字段，则对齐方式的值是该字段所需的对齐方式。由于其他字段，它可能碰巧具有更大的对齐方式，但 _Alignof 不关心这一点。参见第 15 章 [结构体]，第 74 页。

旧版 GNU C 为此使用关键字 __alignof__，但现在该功能已标准化，最好使用标准关键字 _Alignof。

您可以通过将 _Alignas (alignment) 添加到声明中，为特定变量或结构体字段显式指定对齐要求，其中 alignment 是 2 的幂或类型名。例如：

```
char _Alignas (8) x;
```

或

```
char _Alignas (double) x;
```

指定 x 必须从 8 的倍数地址开始。但是，如果 alignment 超过了机器的最大对齐方式，则 x 将获得的对齐方式就是该最大值。

此功能的旧版 GNU C 语法是将 __attribute__ ((__aligned__ (alignment))) 添加到声明中，并在变量之后添加。例如：

```
char x __attribute__ ((__aligned__ (8)));
```

参见附录 D [属性]，第 221 页。





## 附录 B 别名

我们已经介绍了将 void * 指针转换为其他指针类型，以及将其他指针类型转换为 void * 的示例。

一种常见的指针转换是保证安全的：转换由 malloc 及相关函数返回的值（参见第 15.3 节 [动态内存分配]，第 76 页）。之所以安全，是因为这些函数不会在其他地方保存指针；程序访问新分配内存的唯一方式是通过刚刚返回的指针。

实际上，C 允许将任何指针类型转换为任何其他指针类型。使用这种方式通过两种不同的数据类型访问内存中的同一位置，称为别名。

在某些进行复杂内存管理的程序中（例如 GNU Emacs），别名是必需的，但大多数 C 程序不需要使用别名。当不需要时，请远离它！正确进行别名需要遵循下面说明的规则。否则，别名可能导致程序运行时出现故障。

本附录的其余部分解释了别名的陷阱和规则。

### B.1 别名与对齐

为了使类型转换后的指针有效，它必须具有新指针类型所要求的对齐方式。例如，在大多数计算机上，int 的对齐方式为 4；int 的地址必须是 4 的倍数。然而，char 的对齐方式为 1，因此 char 的地址通常不是 4 的倍数。获取这样的 char 的地址并将其转换为 int * 可能会导致无效指针。尝试解引用它可能会导致 SIGBUS 信号，具体取决于所使用的平台（参见附录 E [信号]，第 223 页）。

```
foo ()
{
  char i[4];
  int *p = (int *) &i[1]; /* Misaligned pointer! */
  return *p;              /* Crash! */
}
```

在转换 malloc 的返回值时，此要求从来都不是问题，因为该函数总是返回具有任何类型可能要求的最大对齐方式的指针。

### B.2 别名与长度

当将指针转换为不同的指针类型时，请确保它实际指向的对象至少与转换后指针的目标一样长。例如，假设 p 的类型为 int *，并按如下方式转换：

```
int *p;
struct
{
  double d, e, f;
} foo;
struct foo *q = (struct foo *)p;
q->f = 5.14159;
```

q->f 的值将超过 p 所指向的 int 的末尾。如果 p 被初始化为 int[6] 类型数组的开头，则该对象足以容纳三个 double。但如果 p 指向更短的内容，q->f 将继续超过其末尾，覆盖其他一些数据。存储该值会使该其他数据混乱。或者它可能会超过内存空间的末尾并导致 SIGSEGV 信号（参见附录 E [信号]，第 223 页）。

### B.3 别名的类型规则

将指针转换为不同指针类型的 C 代码可以使用指针以两种不同的数据类型访问相同的内存位置。如果在单个控制线程中以不同类型访问同一地址，优化可能会导致代码做出令人惊讶的事情（实际上，导致其故障）。

下面是一个具体示例，其中别名在优化时可能会更改代码的行为。我们假设 float 长度为 4 字节，与 int 相同，每个指针也是如此。因此，结构体 struct a 和 struct b 都是 8 字节。

```
#include <stdio.h>
struct a { int size; char *data; };
struct b { float size; char *data; };

void sub (struct a *p, struct b *q)
{
  int x;
  p->size = 0;
  q->size = 1;
  x = p->size;
  printf("%d\n", x);
  printf("p->size =%d\n", (int)p->size);
  printf("q->size =%d\n", (int)q->size);
}

int main(void)
{
  struct a foo;
  struct a *p = &foo;
  struct b *q = (struct b *) &foo;

  sub (p, q);
}
```

在未优化的情况下编译时，此代码按预期工作。所有操作都按编写顺序依次执行。代码将 x 设置为 p->size，但实际上它得到的是浮点数 1 的位，类型为 int。

然而，在优化时，编译器被允许假设（此处为错误）q 不指向与 p 相同的存储，因为它们的数据类型不允许别名。

基于此假设，编译器可以推断（此处为错误）向 `q->size` 的赋值对 `p->size` 的值没有影响，因此它必须仍然是 0。因此，x 将被设置为 0。

GNU C 遵循 C 标准，将此优化定义为合法。按照这些规则优化时表现不当的代码，按定义是不正确的 C 代码。

C 中存储别名的规则基于两种数据类型：对象的类型和访问它所使用的类型。规则允许仅使用以下类型访问类型 t 的存储对象的一部分：

- *t*。
- *与 t 兼容的类型。*参见第 23 章 [兼容类型]，第 153 页。
- *上述类型之一的有符号或无符号版本。*
- *上述类型之一的限定版本。*参见第 21 章 [类型限定符]，第 127 页。
- *包含上述类型之一的数组、结构体（参见第 15 章 [结构体]，第 74 页）或联合体类型（联合体），无论是直接作为字段还是通过多级字段。如果 t 是 double，这将包括 `struct s { union { double d[2]; int i[4]; } u; int i; };`，因为其中某处有一个 `double`。*
- *字符类型。*

这些规则对本小节中的示例有何说明？

对于 `foo.size`（等效于 `a->size`），t 是 `int`。根据这些规则，类型 `float` 不被允许作为别名类型，因此 `b->size` 不应与 p 的元素别名。基于该假设，GNU C 进行了一种允许的优化，但在此情况下，该优化与程序员预期程序的行为不一致。

GCC 是否实际执行基于类型的别名分析取决于代码的细节。GCC 有其他方法来确定（在某些情况下）对象是否别名，如果它以这种方式获得可靠的答案，它就不会回退到基于类型的启发式方法。

了解基于类型的别名规则的重要性不在于确保优化在安全的地方进行，而在于确保它不会以破坏程序的方式进行。您可以通过给 GCC 提供选项 `-fno-strict-aliasing` 来关闭基于类型的别名分析。

## 附录 C 双字符

C 接受某些字符的别名。显然，在 1990 年代，一些计算机系统在输入这些字符或显示它们时遇到困难。这些双字符如今几乎从不出现在 C 程序中，但我们为了完整性而提及它们。

- `'<:'` 是 `'['` 的别名。
- `':>'` 是 `']'` 的别名。
- `'<%'` 是 `'{'` 的别名。
- `'%>'` 是 `'}'` 的别名。
- `'%:'` 是 `'#'` 的别名，用于预处理指令（参见第 26.2 节 [指令]，第 159 页）和宏（参见第 26.5 节 [宏]，第 166 页）。

## 附录 D 声明中的属性

您可以在声明中指定某些附加要求，以便对代码生成进行细粒度控制，并在编译期间获得有用的信息性消息。我们在本手册的代码示例中使用了一些属性，包括

### aligned

aligned 属性为变量或结构体字段指定最小对齐方式，以字节为单位：

```
int foo __attribute__ ((aligned (8))) = 0;
```

这指示 GNU C 在 8 字节的倍数地址处分配 foo。但是，您不能强制对齐大于计算机的最大有意义对齐方式。

### packed

packed 属性指定通过不在字段之间留出间隙来压缩结构体的字段。例如，

```
struct __attribute__ ((packed)) bar
{
  char a;
  int b;
};
```

将整数字段 b 分配在结构体的第 1 字节，紧跟在字符字段 a 之后。压缩后的结构体长度仅为 5 字节（假设 int 为 4 字节），其对齐方式为 1，即 char 的对齐方式。

### deprecated

适用于变量和函数，deprecated 属性告诉编译器，如果在源文件中使用了变量或函数，则发出警告。

```
int old_foo __attribute__ ((deprecated));
```

```
int old_quux () __attribute__ ((deprecated));
```

### __noinline__

__noinline__ 属性在函数的声明或定义中，指定永远不内联对该函数的调用。在具有此属性的编译单元中，对该函数的所有调用都将编译为调用单独编译的函数。参见第 22.7.4 节 [内联函数定义]，第 148 页。

### __noclone__

__noclone__ 属性在函数的声明或定义中，指定永远不克隆该函数。因此，该函数只有一个编译版本。有关克隆的更多信息，请参见第 19.14.2 节 [标签值注意事项]，第 117 页。

### always_inline

always_inline 属性在函数的声明或定义中，指定内联对该函数的所有调用（除非函数的某些方面使内联不可能）。这适用于具有此属性的编译单元中对该函数的所有调用。参见第 22.7.4 节 [内联函数定义]，第 148 页。





### gnu_inline

gnu_inline 属性，在函数的声明或定义中，指定按照 GNU C 最初实现 inline 关键字的方式来处理，这比 ISO C 关于内联的任何说明早了很多年。参见第 22.7.4 节 [内联函数定义]，第 148 页。

有关属性的完整文档，请参阅 GCC 手册。参见《使用 GNU 编译器集合》中的“系统头文件”一节。

## Appendix E Signals

有些程序操作会引发一种称为信号的错误条件。默认情况下，这些信号会终止程序。

各种不同类型的信号，每种都有名称。本手册中已出现过几种此类错误条件：

- SIGSEGV 当程序尝试读取或写入分配给它的内存之外，或写入只能读取的内存时，会生成此信号。该名称是“段违规”的缩写。

- SIGFPE 此信号表示发生致命算术错误。该名称是“浮点异常”的缩写，但涵盖所有类型的算术错误，包括除以零和溢出。

- SIGBUS 当解引用无效指针时，会生成此信号，通常是解引用未初始化指针的结果。它与 SIGSEGV 类似，但 SIGSEGV 表示对有效内存的无效访问，而 SIGBUS 表示尝试访问无效地址。

这些类型的信号允许程序指定一个函数作为信号处理程序。当信号有处理程序时，它不会终止程序；而是调用处理程序。

还有许多其他类型的信号；此处仅列出源自 C 操作运行时错误的信号。其余信号与操作系统的运行有关。《GNU C 库参考手册》对信号作了更多说明（参见《GNU C 库参考手册》中的“程序信号处理”一节）。

## Appendix F GNU Free Documentation License

版本 1.3，2008 年 11 月 3 日

版权所有 © 2000、2001、2002、2007、2008 自由软件基金会公司。

http://fsf.org/

任何人都被允许复制和分发本许可证文档的逐字副本，但不得修改。

### 0. PREAMBLE

本许可证的目的是使手册、教科书或其他功能性和有用的文档在自由意义上成为自由文档：保证每个人都有有效的自由来复制和重新分发它，无论是否修改，无论是商业还是非商业用途。其次，本许可证为作者和出版商保留了一种为其作品获得认可的方式，而不会因他人所做的修改而被视为负责。

本许可证是一种“左版权”，这意味着文档的衍生作品本身也必须以同样的意义成为自由。它补充了 GNU 通用公共许可证，后者是专为自由软件设计的左版权许可证。

我们设计本许可证是为了用于自由软件的手册，因为自由软件需要自由文档：自由程序应附带提供与软件相同自由的手册。但本许可证不仅限于软件手册；它可以用于任何文本作品，无论主题如何或是否以印刷书籍形式出版。我们主要推荐本许可证用于以教学或参考为目的的作品。

### 1. APPLICABILITY AND DEFINITIONS

本许可证适用于任何介质中包含版权所有者声明的任何手册或其他作品，该声明表示可以根据本许可证的条款分发。此类声明授予一种全球性的、免版税的、期限无限的许可，以在本文所述条件下使用该作品。下文中的“文档”指任何此类手册或作品。公众中的任何成员都是被许可人，并被称为“你”。如果您以需要根据版权法获得许可的方式复制、修改或分发作品，则表示您接受该许可证。

文档的“修改版”是指包含文档或其部分的任何作品，无论是逐字复制，还是进行了修改和/或翻译成另一种语言。

文档的“次要部分”是指文档中专门处理文档出版者或作者与文档总体主题（或相关事项）之间关系的命名附录或前置部分，且不包含可能直接属于该总体主题的任何内容。（因此，如果文档部分是数学教科书，次要部分不得解释任何数学。）该关系可能涉及与主题或相关事项的历史联系，也可能涉及对其的法律、商业、哲学、伦理或政治立场。

“不变部分”是某些次要部分，其标题在声明文档根据本许可证发布的通知中被指定为不变部分。如果某部分不符合上述次要部分的定义，则不得将其指定为不变部分。文档可以包含零个不变部分。如果文档未标识任何不变部分，则没有不变部分。

“封面文字”是某些短文本段落，在声明文档根据本许可证发布的通知中列为封面前文字或封面后文字。封面前文字最多可包含 5 个单词，封面后文字最多可包含 25 个单词。

文档的“透明”副本是指机器可读的副本，其表示格式的规范对公众开放，适于使用通用文本编辑器（或用于由像素组成的图像的通用绘图程序，或用于绘图的某些广泛可用的绘图编辑器）直接修改文档，并适于输入到文本格式化程序或自动翻译为多种适于输入到文本格式化程序的格式。以其他方式透明的文件格式制作的副本，如果其标记或缺乏标记的安排旨在阻碍或劝阻读者随后的修改，则不是透明的。如果图像格式用于大量文本，则不是透明的。不是“透明”的副本称为“不透明”。

适用于透明副本的合适格式示例包括不带标记的纯 ASCII、Texinfo 输入格式、LaTeX 输入格式、使用公开可用 DTD 的 SGML 或 XML，以及为人类修改而设计的符合标准的简单 HTML、PostScript 或 PDF。透明图像格式示例包括 PNG、XCF 和 JPG。不透明格式包括仅可由专有字处理器读取和编辑的专有格式、其 DTD 和/或处理工具通常不可用的 SGML 或 XML，以及某些字处理器仅为输出目的生成的机器生成的 HTML、PostScript 或 PDF。

“标题页”是指，对于印刷书籍，标题页本身，加上为清晰容纳本许可证要求出现在标题页上的材料而需要的后续页面。对于没有标题页的格式的作品，“标题页”是指作品标题最显著出现位置附近的文本，位于正文开始之前。

“出版者”是指向公众分发文档副本的任何个人或实体。

名为“标题为 XYZ”的部分是指文档的一个命名子单元，其标题要么精确为 XYZ，要么包含在另一种语言中翻译 XYZ 的文本后跟括号内的 XYZ。（此处 XYZ 代表下文中提到的特定部分名称，例如“致谢”、“献词”、“背书”或“历史”。）在修改文档时，“保留标题”意味着该部分仍根据此定义是一个“标题为 XYZ”的部分。

文档可以在声明本许可证适用于文档的通知旁边包含免责声明。这些免责声明被视为通过引用包含在本许可证中，但仅限于免除保证：这些免责声明可能具有的任何其他含义均无效，对本许可证的含义没有影响。

### 2. VERBATIM COPYING

### 2. 逐字复制





您可以在任何媒介上复制和分发本文档，无论是商业还是非商业用途，前提是将本许可证、版权声明以及声明本许可证适用于本文档的许可通知在所有副本中复制，并且您不得向本许可证的条件添加任何其他条件。您不得使用技术手段阻碍或控制您制作或分发的副本的阅读或进一步复制。但是，您可以接受以副本交换的补偿。如果您分发足够数量的副本，还必须遵守第3节的条件。

您还可以在上述相同条件下出借副本，并可以公开展示副本。

### 3. 大量复制

如果您出版本文档的印刷副本（或通常带有印刷封面的媒介中的副本），数量超过100份，且本文档的许可通知要求封面文字，则您必须将副本装入封面中，封面上清晰易读地印有所有这些封面文字：前封面上的前封面文字，以及后封面上的后封面文字。两个封面还必须清晰易读地标明您是这些副本的出版者。前封面必须完整呈现标题，标题的所有单词应同样醒目且可见。您可以在封面上添加其他材料。仅限于封面更改的复制，只要保留本文档的标题并满足这些条件，在其他方面可视为逐字复制。

如果任何一封面所需文字过多，无法清晰易读地装下，则应将列出的前几个（尽可能多地合理放置）放在实际封面上，并将其余部分继续放在相邻页面上。

如果您出版或分发超过100份的本文档不透明副本，则必须随每个不透明副本附带一份可机读的透明副本，或者在每个不透明副本中或随其附带说明一个计算机网络位置，普通网络使用公众可从该位置使用公共标准网络协议下载本文档的完整透明副本，且不含添加材料。如果您采用后一种选项，则在开始大量分发不透明副本时，必须采取合理谨慎的措施，确保该透明副本在所述位置保持可访问状态，直到您向公众（直接或通过您的代理人或零售商）分发该版本的最后一次不透明副本后至少一年。

建议（但非强制）您在重新分发任何大量副本之前尽早联系本文档的作者，以便他们有机会向您提供本文档的更新版本。

### 4. 修改

您可以根据上述第2节和第3节的条件复制和分发本文档的修改版本，前提是您按照本许可证的精确条款发布修改版本，由修改版本承担本文档的角色，从而向任何持有其副本的人授予修改版本的分发和修改许可。此外，您必须在修改版本中执行以下操作：

- A. 在标题页（以及封面，如果有的话）上使用与本文档及之前版本（如果有，应在本文档的“历史”部分列出）标题不同的标题。如果该版本的原始出版者给予许可，您可以使用与之前版本相同的标题。

- B. 在标题页上，作为作者，列出一个或多个负责修改版本修改著作权的人员或实体，以及本文档至少五位主要作者（如果少于五位，则为所有主要作者），除非他们免除您的此项要求。

- C. 在标题页上注明修改版本的出版者名称，作为出版者。

- D. 保留本文档的所有版权声明。

- E. 在其他版权声明旁边为您的修改添加适当的版权声明。

- F. 在版权声明之后立即包含一个许可通知，授予公众根据本许可证条款使用修改版本的权限，格式如下方附录所示。

- G. 在该许可通知中保留本文档许可通知中给出的不变章节和必需封面文字的完整列表。

- H. 包含本许可证的一份未更改副本。

- I. 保留标题为“历史”的章节，保留其标题，并向其中添加一项，至少说明标题页上给出的修改版本的标题、年份、新作者和出版者。如果本文档中没有标题为“历史”的章节，则创建一个，说明其标题页上给出的本文档的标题、年份、作者和出版者，然后添加一项描述修改版本，如上一句所述。

- J. 保留本文档中为公众访问本文档透明副本而给出的网络位置（如果有），以及本文档中为其基于的先前版本给出的网络位置。这些可以放在“历史”部分。对于在本文档本身出版至少四年前出版的作品，或者如果其引用的版本的原始出版者给予许可，您可以省略网络位置。

- K. 对于任何标题为“致谢”或“献词”的章节，保留该章节的标题，并保留该章节中每个贡献者致谢和/或献词的全部实质和语气。

- L. 保留本文档的所有不变章节，其文本和标题均不得更改。章节编号或等效项不被视为章节标题的一部分。

- M. 删除任何标题为“认可”的章节。此类章节不得包含在修改版本中。

- N. 不得将任何现有章节重新标题为“认可”或与任何不变章节的标题冲突。

- O. 保留任何担保免责声明。

如果修改版本包含新的前置部分或附录，这些部分符合次要章节的资格且不包含从本文档复制的任何材料，您可以自行决定将其中一些或全部指定为不变章节。为此，将它们的标题添加到修改版本许可通知的不变章节列表中。这些标题必须与任何其他章节标题不同。

您可以添加一个标题为“认可”的章节，前提是该章节仅包含各方对您修改版本的认可——例如，同行评审声明或文本已被组织批准为标准权威定义的声明。

您可以在修改版本的封面文字列表末尾添加一段最多五个词的前封面文字，以及一段最多25个词的后封面文字。任何单一实体只能添加（或通过其安排添加）一段前封面文字和一段后封面文字。如果本文档已经为同一封面包含封面文字，之前由您或由您代表的同一实体安排添加，则您不得添加另一段；但您可以在先前添加旧文字的出版者明确许可的情况下替换旧文字。

本文档的作者和出版者不通过本许可证授权使用其姓名进行宣传，或声称或暗示对任何修改版本的认可。

### 5. 合并文档

您可以根据上述第4节为修改版本定义的条款，将本文档与根据本许可证发布的其他文档合并，前提是您在合并作品中包含所有原始文档的所有不变章节，且不做修改，并在其许可通知中将它们全部列为合并作品的不变章节，并且保留它们的所有担保免责声明。

合并作品只需包含一份本许可证，多个相同的不变章节可以替换为单一副本。如果存在名称相同但内容不同的多个不变章节，则通过在每个此类章节标题末尾加上括号内的原始作者或出版者姓名（如果已知），或者一个唯一编号，使每个章节标题唯一。对合并作品许可通知中不变章节列表中的章节标题做出相同调整。

在合并中，您必须将各原始文档中任何标题为“历史”的章节合并，形成一个标题为“历史”的章节；同样合并任何标题为“致谢”的章节，以及任何标题为“献词”的章节。您必须删除所有标题为“认可”的章节。

### 6. 文档集合

您可以制作一个由本文档和其他根据本许可证发布的文档组成的集合，并将各文档中的本许可证单独副本替换为包含在集合中的单一副本，前提是您在所有其他方面遵循本许可证关于逐字复制每个文档的规则。

您可以从这样的集合中提取单一文档，并根据本许可证单独分发它，前提是您将本许可证的一份副本插入到提取的文档中，并在所有其他方面遵循本许可证关于该文档逐字复制的规定。





### 7. 与独立作品的汇编

将文档或其衍生作品与其他独立的单独文档或作品汇编在存储或分发介质的一个卷中或在其上，如果由此汇编产生的版权未被用于超出各个作品所允许的范围限制汇编用户的合法权利，则称为“汇编”。当文档包含在汇编中时，本许可证不适用于汇编中不是文档本身衍生作品的其他作品。

如果第3节的封面文字要求适用于这些文档副本，那么如果文档小于整个汇编的一半，文档的封面文字可以放置在汇编中围绕文档的封面上，或者如果文档是电子形式，则放置在封面的电子等效物上。否则，它们必须出现在围绕整个汇编的印刷封面上。

### 8. 翻译

翻译被视为一种修改，因此你可以根据第4节的条款分发文档的翻译。用翻译替换不变章节需要获得其版权持有人的特别许可，但你可以在保留这些不变章节原始版本的同时，包含部分或全部不变章节的翻译。你可以包含本许可证的翻译、文档中的所有许可证通知以及任何担保免责声明，前提是你也包含本许可证的原始英文版本以及那些通知和免责声明的原始版本。如果翻译与本许可证或通知或免责声明的原始版本之间存在分歧，以原始版本为准。

如果文档中的一节标题为“致谢”、“献词”或“历史”，则保留其标题（第1节）的要求（第4节）通常需要更改实际标题。

### 9. 终止

除非本许可证明确规定，否则你不得复制、修改、再许可或分发文档。任何其他试图复制、修改、再许可或分发的行为均无效，并将自动终止你根据本许可证获得的权利。

但是，如果你停止对本许可证的所有违反行为，那么你来自特定版权持有人的许可将被恢复：(a) 临时恢复，除非且直到版权持有人明确且最终终止你的许可；(b) 如果版权持有人在停止违反行为后60天内未通过某些合理方式通知你违反情况，则永久恢复。

此外，如果版权持有人通过某些合理方式通知你违反情况，这是你首次从该版权持有人处收到违反本许可证（针对任何作品）的通知，并且你在收到通知后30天内纠正了违反行为，那么你来自特定版权持有人的许可将被永久恢复。

根据本节终止你的权利不会终止根据本许可证从你处收到副本或权利的各方的许可。如果你的权利已被终止且未被永久恢复，收到相同材料的部分或全部副本并不会赋予你任何使用权利。

### 10. 本许可证的未来修订版

自由软件基金会可能不时发布GNU自由文档许可证的新修订版本。这些新版本在精神上将与当前版本相似，但可能在细节上有所不同，以解决新的问题或顾虑。请参见 http://www.gnu.org/copyleft/。

许可证的每个版本都有一个区别性的版本号。如果文档指定本许可证的某个特定编号版本“或任何后续版本”适用于它，你可以选择遵循该指定版本或自由软件基金会已发布（非草稿）的任何后续版本的条款和条件。如果文档未指定本许可证的版本号，你可以选择自由软件基金会曾经发布（非草稿）的任何版本。如果文档指定代理可以决定可以使用本许可证的哪些未来版本，则该代理对某个版本接受的公开声明将永久授权你为文档选择该版本。

### 11. 再许可

“大规模多作者协作站点”（或“MMC站点”）是指任何发布可版权作品并为任何人提供编辑这些作品的突出设施的万维网服务器。任何人都可以编辑的公共wiki是此类服务器的一个示例。站点中包含的“大规模多作者协作”（或“MMC”）是指因此在MMC站点上发布的任何可版权作品集。

“CC-BY-SA”是指由创意共享公司（一家主要营业地点位于加利福尼亚州旧金山的非营利公司）发布的创意共享署名-相同方式共享3.0许可证，以及该同一组织发布的该许可证的未来左翼版本。

“合并”是指将文档全部或部分作为另一文档的一部分发布或再发布。

如果MMC根据本许可证获得许可，并且所有最初根据本许可证在MMC以外的某处发布，随后全部或部分合并到MMC中的作品，（1）没有封面文字或不变章节，且（2）因此在2008年11月1日之前合并，则该MMC“符合再许可资格”。

MMC站点的运营商可以在2009年8月1日之前的任何时间，在同一站点上根据CC-BY-SA再发布站点中包含的MMC，前提是该MMC符合再许可资格。

### 附录：如何在你的文档中使用本许可证

要在你编写的文档中使用本许可证，请在文档中包含一份许可证副本，并在标题页之后放置以下版权和许可证通知：

```
Copyright (C)  year  your name.
Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3
or any later version published by the Free Software Foundation;
with no Invariant Sections, no Front-Cover Texts, and no Back-Cover
Texts. A copy of the license is included in the section entitled ‘GNU
Free Documentation License’.
```

如果你有不变章节、封面前文字和封面后文字，请用以下内容替换“with...Texts.”行：

```
with the Invariant Sections being  list  their titles, with
the Front-Cover Texts being  list,  and with the Back-Cover Texts
being  list.
```

如果你有没有封面文字的不变章节，或这三者的其他某种组合，请合并这两种替代方案以适应情况。

如果你的文档包含非平凡的程序代码示例，我们建议在你选择的自由软件许可证（例如GNU通用公共许可证）下并行发布这些示例，以允许它们在自由软件中使用。

## 符号和关键字索引

### #

- #define . . . . . . . . . . . . . . . . . 166
- #else . . . . . . . . . . . . . . . . . . . 187
- #elif . . . . . . . . . . . . . . . . . . . 186
- #endif . . . . . . . . . . . . . . . . . . . 184
- #error . . . . . . . . . . . . . . . . . . . 188
- #if . . . . . . . . . . . . . . . . . . . . 184
- #ifdef . . . . . . . . . . . . . . . . . . . 184
- #ifndef . . . . . . . . . . . . . . . . . . . 184
- #include . . . . . . . . . . . . . . . . . . 162
- #line . . . . . . . . . . . . . . . . . . . 188
- #undef . . . . . . . . . . . . . . . . . . . 176
- #warning . . . . . . . . . . . . . . . . . . 188

### __

- __aligned__ . . . . . . . . . . . . . . . . 216
- __alignof__ . . . . . . . . . . . . . . . . 216
- __attribute__ . . . . . . . . . . . . . . . 221
- __auto_type . . . . . . . . . . . . . . . . 123
- __complex__ . . . . . . . . . . . . . . . . . 49
- __label__ . . . . . . . . . . . . . . . . . . 115
- __Alignas . . . . . . . . . . . . . . . . . 216
- __Alignof . . . . . . . . . . . . . . . . . 216
- __Complex . . . . . . . . . . . . . . . . . 49
- __Static_assert . . . . . . . . . . . . . . 215

### A

- auto . . . . . . . . . . . . . . . . . . . . 126

### B

- bool . . . . . . . . . . . . . . . . . . . . 48
- break . . . . . . . . . . . . . . . . . . . 105

### C

- case . . . . . . . . . . . . . . . . . . . . 109
- char . . . . . . . . . . . . . . . . . . . . 46
- CHAR_MAX . . . . . . . . . . . . . . . . . . 191
- const . . . . . . . . . . . . . . . . . . . 127
- continue . . . . . . . . . . . . . . . . . . 108

### D

- DBL_DECIMAL_DIG . . . . . . . . . . . . . . 192
- DBL_HAS_SUBNORM . . . . . . . . . . . . . . 192
- DBL_MAX . . . . . . . . . . . . . . . . . . 192
- DBL_MIN . . . . . . . . . . . . . . . . . . 192
- DBL_TRUE_MIN . . . . . . . . . . . . . . . . 192
- default . . . . . . . . . . . . . . . . . . 109
- do . . . . . . . . . . . . . . . . . . . . . 105
- double . . . . . . . . . . . . . . . . . . . 48

### E

- else . . . . . . . . . . . . . . . . . . . . 103
- extern . . . . . . . . . . . . . . . . . . . 125

### F

- float . . . . . . . . . . . . . . . . . . . . 48
- FLT_DECIMAL_DIG . . . . . . . . . . . . . . 192
- FLT_HAS_SUBNORM . . . . . . . . . . . . . . 192
- FLT_MAX . . . . . . . . . . . . . . . . . . 192
- FLT_MIN . . . . . . . . . . . . . . . . . . 192
- FLT_TRUE_MIN . . . . . . . . . . . . . . . . 192
- for . . . . . . . . . . . . . . . . . . . . . 106

### G

- goto . . . . . . . . . . . . . . . . . . . . 113

### I

- if . . . . . . . . . . . . . . . . . . . . . 102
- inline . . . . . . . . . . . . . . . . . . . 148
- int . . . . . . . . . . . . . . . . . . . . . 46
- INT_MAX . . . . . . . . . . . . . . . . . . 191

### L

- LDBL_DECIMAL_DIG . . . . . . . . . . . . . . 192
- LDBL_HAS_SUBNORM . . . . . . . . . . . . . . 192
- LDBL_MAX . . . . . . . . . . . . . . . . . . 192
- LDBL_MIN . . . . . . . . . . . . . . . . . . 192
- LDBL_TRUE_MIN . . . . . . . . . . . . . . . . 192
- long . . . . . . . . . . . . . . . . . . . . . 48
- long double . . . . . . . . . . . . . . . . . 46
- long long int . . . . . . . . . . . . . . . . 46
- LONG_MAX . . . . . . . . . . . . . . . . . . 191

### M

- main . . . . . . . . . . . . . . . . . . . . 141

### R

- register . . . . . . . . . . . . . . . . . . 126
- restrict . . . . . . . . . . . . . . . . . . 129
- return . . . . . . . . . . . . . . . . . . . 104





### S
- SCHAR_MAX ............ 191
- short int ............ 46
- SHRT_MAX ............. 191
- signed ............... 46
- sizeof ............... 60
- static ............... 124, 133
- struct ............... 74
- switch ............... 109

### T
- typedef .............. 100
- typeof ............... 123

### U
- UCHAR_MAX ............ 191
- UINT_MAX ............. 191
- ULONG_MAX ............ 191
- ULLONG_MAX ........... 191
- union ................ 83
- unsigned ............. 46
- USHRT_MAX ............ 191

### V
- void ................. 50
- volatile ............. 128

### W
- while ................ 104

## Concept Index
### #
- # 运算符 ........... 170
- ## 运算符 .......... 171

### ?
- ?: 副作用 ....... 38

### -
- 宏中变量中的 ' ........ 181
- __attribute__((packed)) ........... 78
- __complex__ ................ 49
- __complex__ 关键字 ............... 49
- Complex 关键字 ................... 49
- Complex.I ......................... 54

### \
- \a ................... 55
- \b ................... 55
- \e ................... 55
- \f ................... 55
- \n ................... 55
- \r ................... 55
- \t ................... 55
- \v ................... 55

### A
- 访问数组元素 .......... 91
- 加法运算符 ................. 22
- 标签的地址 ................ 116
- 取地址运算符 ............... 62
- 别名（存储） ............. 217
- 类型对齐 ................. 216
- 动态分配内存 ..... 76
- 文件作用域变量的分配 ... 125
- 参数提升 ............... 155
- 参数 ......................... 169
- 宏定义中的参数 .... 169
- 算术运算符 .............. 22
- 算术指针 ................ 66
- 数组 ............................. 91
- 数组作为参数 ............... 133
- 数组元素，访问 ......... 91
- 数组示例 ..................... 14
- 数组字段，灵活 ............ 81
- 长度为零的数组 .............. 81
- 可变长度数组 .......... 96
- 数组参数，可变长度 . 143
- 数组类型，不完整 ........... 93
- 构造数组值 ........ 96
- 数组，声明 .................. 91, 119
- 数组，内存布局 ........... 95

- 数组，多维 ............ 95
- 数组和指针 ............... 69
- 赋值函数指针 ....... 140
- 赋值结构体 .............. 82
- 赋值表达式 ............ 30
- 子表达式中的赋值 ...... 34
- 赋值类型转换 ....... 154
- 赋值，修改 ............. 31
- 赋值，简单 ................ 30
- 结合性和顺序 ........ 43
- 属性 ........................ 221
- __attribute__ 声明 ........ 126

### B
- 退格 ......................... 55
- 基数转换（浮点数） .. 207
- 响铃字符 .................... 55
- 二进制整数常量 .......... 52
- 二元运算符语法 ........... 41
- 位字段 ........................ 79
- 位运算符 ................. 28
- 块 ............................. 103
- 块作用域 ....................... 157
- 布尔类型 ...................... 48
- 分支切割 ....................... 206
- 条件表达式的分支 . 38
- break 语句 ................... 105
- 字节 ............................. 12

### C
- 按值调用 ..................... 138
- 调用函数指针 ....... 140
- 调用函数 ................. 138
- 源代码中的回车 ......... 18
- 初始化器中的 case 标签 ....... 121
- 标识符中字母的大小写 .... 19
- case 范围 ....................... 112
- 强制转换 .................... 154
- 强制转换为联合体 ................... 85
- CHAR_BIT .......................... 190
- 字符常量 ............... 55
- 字符集 ..................... 17
- 克隆 ........................... 117
- 组合变量声明 ... 120
- 逗号运算符 .................... 38
- 命令行参数 ........... 142
- 注释掉代码 ............... 187
- 注释 .......................... 18
- 公用类型 ....................... 156
- 比较，指针 ............... 66
- 比较 ....................... 29
- 兼容类型 .................. 153
- 编译模块 ............ 210
- 整数溢出的编译器选项 . . 24
- 编译 ....................... 11
- 复数示例程序 ......... 9
- 浮点计算中的复数运算 ............ 205
- 复数共轭 ............. 50
- 复数常量 ............... 54
- 复数类型 ................... 49
- 复合语句 .............. 103
- 计算 goto .................. 116
- 计算包含 ............... 165
- 连接 ................... 171
- 条件表达式 .......... 37
- 条件组 ............... 184
- 条件 .................... 183
- 逻辑与运算符 ............ 36
- 按位与 ............ 28
- const 字段 .................... 80
- const 变量和字段 ...... 127
- 整数常量数据类型 .... 52
- 常量 ....................... 52
- 常量，字符 ............ 55
- 常量，浮点数 ....... 53
- 常量，虚数 ............ 54
- 常量，整数 .............. 52
- 常量，字符串 ............... 56
- 常量，宽字符 ....... 58
- 常量，宽字符串 .......... 58
- 构造数组值 ....... 96
- 结构体构造函数 ......... 86
- 行延续 ........... 20
- continue 语句 .............. 108
- 控制宏 ............... 165
- 指针和整数之间的转换 . 72
- 转换，类型 ............... 154
- 元音和标点计数 . . 110
- 崩溃 ........................... 5

### D
- 声明函数 ............. 136
- 变量声明 ........ 119
- 表达式内的声明 . . 117
- 声明，组合 ......... 120
- 声明，extern ............ 125
- 声明数组 .............. 91
- 声明数组和指针 ... 119
- 声明函数指针 ..... 139
- 自减运算符 .............. 32
- 指针自减 ........... 70
- 已定义 ......................... 186
- 定义函数 .............. 131
- 解引用指针 .......... 63
- 指定初始化器 ......... 121
- 诊断 ...................... 138
- 二字符 ........................ 220
- 指令行 .................. 159

- 指令名 .................. 159
- 指令 ...................... 159
- 逻辑或运算符 ............ 36
- 按位或 ............ 28
- 零除 ................ 26
- 除法运算符 ............... 27
- do-while 语句 .............. 105
- 向下探索 ................. 146
- 指针运算的缺点 . . 71
- Duff 设备 ................... 111
- 动态内存分配 ....... 70

### E
- 数组元素 .............. 91
- 空宏参数 ........... 169
- 枚举类型 ............... 98
- 枚举量 ...................... 98
- 环境变量 ........... 142
- 相等运算符 .................. 26
- 错误恢复（浮点数） . . 199
- 转义（ASCII 字符） ........ 55
- 转义序列 ................. 55
- 精确浮点运算 . . 195
- 浮点常量的精确规范 . . 200
- 完整示例程序 ....... 9
- 异常标志（浮点数） . . 194
- 可执行文件 ................. 11
- 执行控制表达式 . . 36
- 退出状态 ..................... 141
- EXIT_FAILURE .................... 141
- EXIT_SUCCESS .................... 141
- 参数展开 .......... 182
- 显式类型转换 ........ 154
- 表达式语句 ............ 102
- 表达式，条件 ......... 37
- 包含语句的表达式 . 117
- 表达式，执行控制 . . 36
- extern 声明 ............. 125
- extern 内联函数 .......... 149

### F
- 失败 ......................... 141
- 斐波那契函数，迭代 . . . 6
- 斐波那契函数，递归 . . . 3
- 字段偏移 .................... 77
- 结构体中的字段 ............ 74
- 文件作用域变量 ............ 124
- 文件作用域变量，分配 . . 125
- 一等对象 .............. 94
- 灵活数组字段 ........... 81
- 浮点运算异常标志 . 194
- 浮点溢出 ............... 194
- 浮点示例 .......... 53
- 浮点下溢 .............. 193, 194




- 浮点运算无效 . . . . . . . . . . . . 194
- 优化。
- 浮点运算，带 . . . . . . . . . . . . 205
- 复数 . . . . . . . . . . . . . . . . . . . 205
- 精确浮点运算 . . . . . . . . . . . 195
- 浮点常量 . . . . . . . . . . . . . . . 53
- 精确浮点常量 . . . . . . . . . . . 200
- 规范 . . . . . . . . . . . . . . . . . . . 200
- 浮点错误恢复 . . . . . . . . . . . . 199
- 浮点不精确 . . . . . . . . . . . . . . . . 198
- 浮点不精确乘加 . . . . . . . . . 200
- 浮点无效 . . . . . . . . . . . . . . . . 200
- 浮点机器epsilon . . . . . . . . . . . 203
- 浮点NaN . . . . . . . . . . . . . . . . . . 201
- 浮点表示 . . . . . . . . . . . . . 192
- 浮点往返基数转换 . . . . . . . . . 207
- 浮点舍入控制 . . . . . . . . . . . 203
- 浮点舍入问题 . . . . . . . . . . . . 196
- 浮点按基数幂缩放 . . . . . . . . . 202
- 浮点有符号零 . . . . . . . . . . . . . 202
- 浮点有效数字丢失 . . . . . . . . . . 197
- 浮点类型 . . . . . . . . . . . . . . . . . 48
- 特殊浮点值 . . . . . . . . . . . . . 193
- for语句 . . . . . . . . . . . . . . . . . . . 106
- 换页符 . . . . . . . . . . . . . . . . . . . . . . 55
- 源中的换页符 . . . . . . . . . . . . . . . . . . 18
- 前向声明 . . . . . . . . . . . . . . . . . . 133
- 前向函数声明 . . . . . . . . . . . . . 132
- 完整表达式 . . . . . . . . . . . . . . . . . 44
- 函数体 . . . . . . . . . . . . . . . . . . . . 4
- 函数调用语义 . . . . . . . . . . . . . . . 138
- 函数调用 . . . . . . . . . . . . . . . . . . . 138
- 函数声明 . . . . . . . . . . . . . . . . . 136
- 前向函数声明 . . . . . . . . . . . . . 132
- 函数定义 . . . . . . . . . . . . . . . . . . 131
- 内联函数定义 . . . . . . . . . . . . . . 148
- 旧式函数定义 . . . . . . . . . . . . . . 150
- 函数头 . . . . . . . . . . . . . . . . . . . 4
- 变长函数参数列表 . . . . . . . . . . . 144
- 函数参数变量 . . . . . . . . . . . . . . 131
- 函数指针 . . . . . . . . . . . . . . . . . 139
- 函数指针赋值 . . . . . . . . . . . . . . 140
- 函数指针调用 . . . . . . . . . . . . . . 140
- 函数指针声明 . . . . . . . . . . . . . . 139
- 函数原型 . . . . . . . . . . . . . . . . . . 136
- 函数原型作用域 . . . . . . . . . . . . . . 157
- 函数作用域 . . . . . . . . . . . . . . . . . . 157
- 函数式宏 . . . . . . . . . . . . . . . . . 168
- 函数 . . . . . . . . . . . . . . . . . . . . . . 131
- 接受变长数组的函数 . . . . . . . . . . . 143
- 带数组参数的函数 . . . . . . . . . . . . 133
- 嵌套函数 . . . . . . . . . . . . . . . . . . 146
- 静态函数 . . . . . . . . . . . . . . . . . 133
- 浮点计算中的融合乘加 . . . . . . . . . . . . . . . . . . . . . . . . 198

### G
- 全局变量 . . . . . . . . . . . . . . . . . . . 124
- goto语句 . . . . . . . . . . . . . . . . . . . . 113
- 带计算标签的goto . . . . . . . . . . . . . . . 116
- 语法，二元运算符 . . . . . . . . . . . . . . . 41
- 大于等于运算符 . . . . . . . . . . . . . . . 26
- 大于运算符 . . . . . . . . . . . . . . . . . . 26
- 保护宏 . . . . . . . . . . . . . . . . . . . . . 165

### H
- 信号处理程序 . . . . . . . . . . . . . . . . . . 223
- 头文件 . . . . . . . . . . . . . . . . . . . . . 161
- 十六进制浮点常量 . . . . . . . . . . . 200

### I
- 标识符 . . . . . . . . . . . . . . . . . . . . . 19, 160
- IEEE 754-2008标准 . . . . . . . . . . . . . . . . 192
- if语句 . . . . . . . . . . . . . . . . . . . . . 102
- if...else语句 . . . . . . . . . . . . . . . . . 103
- 虚数常量 . . . . . . . . . . . . . . . . . . . 54
- 仅包含一次 . . . . . . . . . . . . . . . . . . . 164
- 不完整数组类型 . . . . . . . . . . . . . . . . . 93
- 不完整类型 . . . . . . . . . . . . . . . . . . . . 87
- 自增运算符 . . . . . . . . . . . . . . . . . . . 32
- 指针递增 . . . . . . . . . . . . . . . . . . . 70
- 浮点运算中的无穷大 . . . . . . . . . . 200
- 初始化器 . . . . . . . . . . . . . . . . . . . . 120
- 带标记元素的初始化器 . . . . . . . . . . . 121
- 内联函数定义 . . . . . . . . . . . . . . . 148
- 内联函数，省略 . . . . . . . . . . . . . . . 149
- 整数运算 . . . . . . . . . . . . . . . . . . . . 22
- 整数常量数据类型 . . . . . . . . . . . . . . 52
- 整数常量 . . . . . . . . . . . . . . . . . . . 52
- 整数溢出 . . . . . . . . . . . . . . . . . . . . 23
- 整数溢出，编译器选项 . . . . . . . . . . . . 24
- 整数范围 . . . . . . . . . . . . . . . . . . . . 191
- 整数表示 . . . . . . . . . . . . . . . . . . . 190
- 整数类型 . . . . . . . . . . . . . . . . . . . . . 46
- 内部块 . . . . . . . . . . . . . . . . . . . . . 103
- intptr_t . . . . . . . . . . . . . . . . . . . . . . 70
- 浮点运算中的无效优化 . . . . . . . . . . . . . . . . . . . . . . . . . 194
- 迭代 . . . . . . . . . . . . . . . . . . . . . . 104
- 迭代斐波那契函数 . . . . . . . . . . . . . . . . 6

### K
- K&R风格函数定义 . . . . . . . . . . . . . . . 150
- 关键字 . . . . . . . . . . . . . . . . . . . . . . . 19

### L
- 标签 .... 113
- 初始化器中的标记元素 .... 121
- 标签作为值 .... 116
- 结构体布局 .... 77
- 左结合 .... 41
- 长度为零的数组 .... 81
- 小于等于运算符 .... 26
- 小于运算符 .... 26
- 词法语法 .... 17
- C数组的局限性 .... 94
- 行延续 .... 20
- 行控制 .... 188
- 源中的换行符 .... 18
- 链接 .... 210
- 链接目标文件 .... 210
- 局部标签 .... 115
- 局部变量 .... 123
- 宏中的局部变量 .... 181
- 逻辑运算符 .... 36
- 循环语句 .... 104
- 低级指针运算 .... 69
- 左值 .... 31

### M
- 机器epsilon（浮点） .... 203
- 宏参数展开 .... 182
- 宏参数和指令 .... 177
- 宏 .... 166
- include中的宏 .... 165
- 带参数的宏 .... 169
- 带可变参数的宏 .... 172
- 宏，局部标签 .... 115
- 宏中的局部变量 .... 181
- 宏，参数类型 .... 123
- 主函数 .... 141
- 构建规则 .... 210
- 显式常量 .... 166
- 最大整数值 .... 191
- 动态内存分配 .... 76
- 内存组织 .... 12
- 最小整数值 .... 191
- 修改赋值 .... 31
- 取模 .... 25
- 多维数组 .... 95
- 乘法运算符 .... 22

### N
- 浮点运算中的NaN .... 201
- NaN始终传播规则 .... 201
- 否定运算符 .... 22
- 逻辑否定运算符 .... 36
- 按位否定 .... 28
- 嵌套块 .... 103
- 嵌套函数 .... 146
- 换行符 .... 55
- 源中的换行符 .... 18
- 非数 .... 201
- 空运算符 .... 26
- 空语句 .... 189
- 空指针 .... 64
- 空语句 .... 112
- 预处理中的数字 .... 160
- 数值比较 .... 26

### O
- 目标文件 .... 210
- 对象式宏 .... 166
- 结构体字段偏移量 .... 77
- 旧式函数定义 .... 150
- 声明中省略类型 .... 126
- 操作数执行顺序 .... 43
- 操作数顺序 .... 45
- 操作数提升 .... 45
- 运算符优先级 .... 41
- 运算符，加法 .... 22
- 运算符，逗号 .... 38
- 运算符，自减 .... 32
- 运算符，除法 .... 22
- 运算符，相等 .... 26
- 运算符，大于等于 .... 26
- 运算符，大于 .... 26
- 运算符，自增 .... 32
- 运算符，小于等于 .... 26
- 运算符，小于 .... 26
- 运算符，乘法 .... 22
- 运算符，否定 .... 22
- 运算符，不等于 .... 26
- 运算符，后自增 .... 33
- 运算符，后自增 .... 33
- 运算符，取余 .... 33
- 运算符，取余 .... 25
- 运算符，减法 .... 22
- 运算符 .... 20
- 运算符，算术 .... 22
- 运算符，赋值 .... 30
- 运算符，按位 .... 28
- 运算符，比较 .... 26
- 运算符，逻辑 .... 36
- 运算符，移位 .... 26
- 优化和排序 .... 45
- 执行顺序 .... 43
- 排序和优化 .... 45
- 排序和后自增 .... 45
- 操作数排序 .... 43, 45




### O

| 条目 | 页码 |
|-------|------|
| 溢出，编译器选项 | 24 |
| 溢出，浮点 | 194 |
| 溢出，整数 | 23 |
| 覆盖结构 | 82 |

### P

| 条目 | 页码 |
|-------|------|
| 打包结构 | 78 |
| 参数前置声明 | 144 |
| 参数列表 | 131 |
| 函数中的参数变量 | 131 |
| 参数列表，可变长度 | 144 |
| 参数，命令行 | 142 |
| 宏体中的圆括号 | 178 |
| 宏的陷阱 | 178 |
| 指针运算 | 66 |
| 指针运算，缺点 | 71 |
| 指针运算，低级 | 69 |
| 指针比较 | 66 |
| 指针解引用 | 65 |
| 指针递增和递减 | 70 |
| 指针类型转换 | 217 |
| 指针到整数转换 | 72 |
| 指针 | 62 |
| 指针和数组 | 69 |
| 函数指针 | 139 |
| 指针，声明 | 119 |
| 指针，空 | 64 |
| 指针，限定型 | 129 |
| 指针，void | 65 |
| 后递减表达式 | 33 |
| 后递增和顺序 | 44 |
| 后递增表达式 | 33 |
| 运算符优先级 | 41 |
| 预定义表达式 | 32 |
| 预定义宏 | 174 |
| 前递增表达式 | 32 |
| 预处理 | 159 |
| 预处理指令 | 159 |
| 预处理数字 | 100 |
| 预处理标记 | 160 |
| 宏参数预扫描 | 182 |
| 打印 | 46 |
| printf | 10 |
| 宏的问题 | 178 |
| 参数提升 | 155 |
| 函数原型 | 136 |
| 标点符号 | 20 |

### Q

| 条目 | 页码 |
|-------|------|
| QNaN | 193 |
| 引用目录 | 164 |

### R

| 条目 | 页码 |
|-------|------|
| case 语句中的范围 | 112 |
| 整数类型的范围 | 191 |
| 递归 | 4 |
| 递归，缺点 | 5 |
| 递归斐波那契函数 | 3 |
| 重新定义宏 | 176 |
| 结构字段寄存器化 | 75 |
| 寄存器声明 | 126 |
| 取余运算符 | 25 |
| 操作数重排 | 43 |
| 表示 | 164 |
| 错误报告 | 188 |
| 警告报告 | 188 |
| 浮点数的表示 | 192 |
| 整数的表示 | 190 |
| 保留字 | 19 |
| 限定指针 | 129 |
| 回车（ASCII 字符） | 55 |
| return 语句 | 104 |
| 从 main 返回值 | 141 |
| 往返进制转换 | 207 |
| 舍入 | 195 |
| 舍入控制（浮点） | 205 |
| 舍入问题（浮点） | 196 |

### S

| 条目 | 页码 |
|-------|------|
| 按基数的幂缩放浮点数 | 202 |
| 作用域 | 157 |
| 段错误 | 5 |
| 自引用 | 181 |
| 函数调用语义 | 138 |
| 分号（宏调用之后） | 179 |
| 序列点 | 44 |
| 移位计数 | 26 |
| 移位运算符 | 26 |
| 三元运算符中的副作用 | 38 |
| 副作用（在宏参数中） | 180 |
| SIGBUS | 223 |
| SIGFPE | 223 |
| SIGILL | 223 |
| 信号类型 | 223 |
| 浮点运算中的带符号零 | 46 |
| 有效数字丢失（浮点） | 197 |
| SIGSEGV | 223 |
| 简单赋值 | 30 |
| 类型大小 | 60 |
| SNaN | 193 |
| 源代码中的空格字符 | 18 |
| 特殊浮点值 | 193 |
| 栈 | 5 |
| 栈帧 | 5 |
| 栈溢出 | 5 |
| 标准输出 | 10 |
| 语句，break | 105 |
| 语句，continue | 108 |
| 语句，do-while | 105 |
| 语句，表达式 | 102 |
| 语句，for | 106 |
| 语句，goto | 113 |
| 语句，if | 102 |
| 语句，if ... else | 103 |
| 语句，空 | 112 |
| 语句，return | 104 |
| 语句，switch | 109 |
| 语句，while | 104 |
| 语句 | 102 |
| 表达式内的语句 | 117 |
| 语句，循环 | 104 |
| 静态断言 | 215 |
| 静态函数，声明 | 133 |
| 静态函数 | 133 |
| 静态局部变量 | 124 |
| 粘性异常标志（浮点） | 194 |
| 存储组织 | 12 |
| 字符串 | 92 |
| 字符串常量 | 56 |
| 字符串化 | 170 |
| 字符串字面量 | 82 |
| 结构赋值 | 86 |
| 结构构造函数 | 70 |
| 结构字段偏移量 | 77 |
| 结构字段，常量 | 80 |
| 结构字段，引用 | 75 |
| 结构布局 | 77 |
| 结构 | 74 |
| 结构，覆盖 | 82 |
| 结构，无名 | 86 |
| 子表达式中的赋值 | 34 |
| 次正规数 | 193 |
| 减法运算符 | 22 |
| 成功 | 141 |
| switch 语句 | 109 |
| 符号常量 | 166 |
| 系统头文件 | 161 |

### T

| 条目 | 页码 |
|-------|------|
| 制表符（ASCII 字符） | 55 |
| 源代码中的制表符字符 | 18 |
| 暂定定义 | 126 |
| thunks | 146 |
| 标记 | 17 |
| 标记粘贴 | 171 |
| 标记粘贴 | 171 |
| 截断 | 47 |
| 真值 | 26 |
| 补码表示 | 190 |
| twosum | 199 |
| 类型对齐 | 216 |
| 类型转换，指针 | 217 |
| 类型转换 | 154 |
| 类型指定符 | 50 |
| 类型大小 | 60 |
| 类型标签 | 88 |
| 类型，布尔 | 48 |
| 类型，void | 50 |
| typedef 名称 | 100 |
| 整数常量的类型 | 52 |
| 类型，兼容 | 153 |
| 类型，复数 | 49 |
| 类型，枚举 | 98 |
| 类型，浮点 | 48 |
| 类型，函数 | 87 |
| 类型，不透明 | 46 |
| 类型，整数 | 46 |
| 类型，原始 | 46 |
| 类型，有符号 | 46 |
| 类型，无符号 | 46 |

### U

| 条目 | 页码 |
|-------|------|
| uintptr_t | 72 |
| 未定义宏 | 176 |
| 下溢，浮点 | 193, 194 |
| 宏中变量中的下划线 | 181 |
| Unicode | 17 |
| Unicode 字符代码 | 57 |
| 联合体，强制转换为 | 85 |
| 联合体 | 83 |
| 联合体，无名 | 86 |
| 通用字符名 | 57 |
| 无名结构 | 86 |
| 无名联合体 | 86 |
| 不安全宏 | 180 |
| 无符号类型 | 46 |
| UTF-8 字符串常量 | 57 |

### V

| 条目 | 页码 |
|-------|------|
| va_copy | 145 |
| va_end | 144 |
| va_list | 144 |
| va_start | 144 |
| 变量声明 | 119 |
| 变量声明，组合 | 120 |
| 可变数量的参数 | 172 |
| 可变长度数组参数 | 143 |
| 可变长度数组 | 96 |
| 可变长度参数列表 | 144 |
| 变量 | 119 |
| 变量，const | 127 |
| 变量，文件作用域 | 124 |
| 变量，全局 | 124 |
| 变量，局部 | 123 |
| 变量，局部，在宏中 | 181 |
| 变量，静态局部 | 124 |
| 变量，volatile | 128 |
| 变量函数 | 114 |
| 变量宏 | 172 |
| 垂直制表符 | 55 |
| 源代码中的 void | 18 |
| void 指针 | 65 |
| void 类型 | 50 |
| 易变变量和字段 | 128 |





### W

- while 语句 ........................ 104
- 源文件中的空白字符 .... 18
- 宽字符常量 ................. 58
- 宽字符串常量 .................... 58
- 包装器 #ifndef ........................ 164

### Z

- 零，除以 ...................... 26
- 零长度数组 ..................... 81
- 零起始索引 ................... 14

