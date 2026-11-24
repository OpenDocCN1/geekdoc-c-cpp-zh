
点击此处查看代码图像

```
DEBUG (3, "number of elements = %i\\n", nelems);
```

变为

点击此处查看代码图像

```
if (Debug >= 3)
    fprintf (stderr, "number of elements = %i\\n", nelems);
```

同样，如果 DEBUG 被定义为空，则 DEBUG 调用将变为空语句。

以下定义提供了所有提到的功能，以及在编译时控制 DEBUG 定义的能力。

点击此处查看代码图像

```
#ifdef DEBON
# define DEBUG(level, fmt, ...) \\
    if (Debug >= level) \\
        fprintf (stderr, fmt, __VA_ARGS__)
#else
# define DEBUG(level, fmt, ...)
#endif
```

编译包含上述定义的程序时（你可以方便地将其放入头文件并在程序中包含），你要么定义 DEBON，要么不定义。如果按如下方式编译 prog.c：

```
$ gcc prog.c
```

它会根据前面预处理语句中显示的 #else 子句编译 DEBUG 的空定义。另一方面，如果按如下方式编译你的程序：

```
$ gcc -D DEBON prog.c
```

基于调试级别调用 fprintf 的 DEBUG 宏将与你的其余代码一起被编译进去。

在运行时，如果你已编译调试代码，可以选择调试级别。如前所述，可以通过命令行选项完成，如下所示：

```
$ a.out -d3
```

在此处，调试级别被设置为 3。推测，你会在程序中处理此命令行参数，并将调试级别存储在名为 Debug 的变量（可能是全局变量）中。在这种情况下，只有指定级别为 3 或更高的 DEBUG 宏才会导致 fprintf 调用被执行。

请注意，a.out -d0 将调试级别设置为零，即使调试代码仍然存在，也不会生成调试输出。

总结一下，你在这里看到了一个两级调试方案：调试代码可以被编译进或编译出代码，当被编译进去时，可以设置不同的调试级别以产生不同数量的调试输出。

## 使用 gdb 调试程序

gdb 是一个强大的交互式调试器，常用于调试用 GNU 的 gcc 编译器编译的程序。它允许你运行程序、在预定位置停止、显示和/或设置变量，并继续执行。它允许你跟踪程序的执行，甚至逐行执行。gdb 还具有确定核心转储发生位置的功能。核心转储是由于某些异常事件（可能是除以零或尝试访问数组末尾之外）发生的。这会导致创建一个名为 core 的文件，其中包含程序终止时进程内存内容的快照。1

1. 你的系统可能被配置为禁用此核心文件的自动创建，通常是因为这些文件的大小。有时，这与最大文件创建大小有关，可以使用 ulimit 命令更改。

你的 C 程序必须使用 gcc 编译器和 -g 选项编译，以充分利用 gdb 的功能。-g 选项会导致 C 编译器向输出文件添加额外信息，包括变量和结构类型、源文件名以及 C 语句到机器代码的映射。

程序 17.4 展示了一个尝试访问数组末尾之外元素的程序。

### 程序 17.4 用于 gdb 的简单程序

点击此处查看代码图像

```c
#include <stdio.h>

int main (void)
{
    const int data[5] = {1, 2, 3, 4, 5};
    int i, sum;

    for (i = 0; i >= 0; ++i)
        sum += data[i];

    printf ("sum = %i\n", sum);

    return 0;
}
```

当在 Mac OS X 系统的终端窗口中运行该程序时会发生以下情况（在其他系统上，运行程序时可能会显示不同的消息）：

```
$ a.out
Segmentation fault
```

使用 Gdb 尝试追踪错误。这当然是一个人为构造的示例；尽管如此，它具有说明性。

首先，确保使用 -g 选项编译程序。然后，你可以在可执行文件上启动 gdb，默认情况下它是 a.out。这可能会在你的系统上显示几行介绍性消息：

点击此处查看代码图像

```
$ gcc -g p18.4.c Recompile with debugging information
for gdb
$ gdb a.out Start up gdb on the executable file
GNU gdb 5.3-20030128 (Apple version gdb-309) (Thu Dec 4
15:41:30 GMT 2003)
Copyright 2003 Free Software Foundation, Inc.
GDB is free software, covered by the GNU General Public
License, and you are
welcome to change it and/or distribute copies of it under
certain conditions.
Type "show copying" to see the conditions.
There is absolutely no warranty for GDB. Type "show
warranty" for details.
This GDB was configured as "powerpc-apple-darwin".
Reading symbols for shared libraries .. done
```

当 gdb 准备好接受命令时，它会显示 (gdb) 提示符。在我们的简单示例中，你只是通过输入 run 命令告诉它运行你的程序。这会导致 gdb 开始执行你的程序，直到它结束或发生异常事件：

点击此处查看代码图像

```
(gdb) run
Starting program: /Users/stevekochian/MySrc/c/a.out
Reading symbols for shared libraries . done

Program received signal EXC_BAD_ACCESS, Could not access
memory.
0x00001d7c in main () at p18-4.c:9
9 sum += data[i];
(gdb)
```

因此，你的程序收到了一个错误（与之前一样），但它仍然处于 gdb 的控制之下。这很好，因为现在你可以看到错误发生时它正在做什么，以及查看错误发生时变量的值。

如前面的显示所示，程序尝试在程序的第 9 行执行无效内存访问。相关的实际行会自动从你的源文件中显示。为了获得该行周围的上下文，你可以使用 list 命令，它会显示指定行周围 10 行的窗口（前 5 行和后 4 行）：

点击此处查看代码图像

```
(gdb) list 9
4     {
5         const int data[5] = {1, 2, 3, 4, 5};
6         int i, sum;
7
8         for (i = 0; i >= 0; ++i)
9             sum += data[i];
10

11        printf ("sum = %i\n", sum);
12

13        return 0;
(gdb)
```

你可以使用 print 命令查看变量。看看程序停止时出错时 sum 的值：

```
(gdb) print sum
$1 = -1089203864
```

sum 的这个值显然不正确（在你的系统上可能与这里显示的不同）。gdb 使用 $n 表示法来跟踪你之前显示的值，以便你以后可以轻松引用它们。

看看索引变量 i 被设置为什么：

```
(gdb) print i
$2 = 232
```

哎呀！这不好。数组中只有五个元素，而当错误发生时，你尝试访问第 233 个元素。在你的系统上，错误可能发生得更早或更晚。但最终，你应该会得到一个错误。

在退出 gdb 之前，再看看另一个变量。看看 gdb 如何优雅地处理数组和结构等变量：

| (gdb) print data | 显示 data 数组的内容 |
| --- | --- |
| $3 = {1, 2, 3, 4, 5} | |
| (gdb) print data[0] | 显示第一个元素的值 |
| $4 = 1 | |

稍后你将看到一个结构体的示例。为了完成这个 gdb 的第一个示例，你需要知道如何退出。你可以使用 quit 命令：

点击此处查看代码图像

```
(gdb) quit
The program is running. Exit anyway? (y or n) y
$
```

尽管程序出现了错误，从技术上讲，它仍然在 gdb 中处于活动状态；错误仅导致程序的执行被挂起，而不是终止。这就是 gdb 要求确认退出的原因。

## 使用变量

gdb 有两个基本命令允许你处理程序中的变量。你已经看到的一个是 print。另一个允许你设置变量的值。这是通过 set var 命令完成的。set 命令实际上接受许多不同的选项，但 var 是你想要用来为变量赋值的选项：

点击此处查看代码图像

```
(gdb) set var i=5
(gdb) print i
$1 = 5
(gdb) set var i=i*2        You can write any valid expression
(gdb) print i
$2 = 10
(gdb) set var i=$1+20      You can use so-called "convenience variables"
(gdb) print i
$3 = 25
```

变量必须可由当前函数访问，并且进程必须处于活动状态，即正在运行。gdb 维护着当前行（类似于编辑器）、当前文件（程序的源文件）和当前函数的概念。当 gdb 在没有核心文件的情况下启动时，当前函数是 main()，当前文件是包含 main() 的文件，当前行是 main() 中的第一个可执行行；否则，当前行、文件和过程会被设置为程序中止的位置。

如果不存在指定名称的局部变量，gdb 会查找同名的外部变量。在前面的示例中，发生无效访问时正在执行的函数是 main()，而 i 是 main() 局部变量。
