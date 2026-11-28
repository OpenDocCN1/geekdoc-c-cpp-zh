

for (x=10; x>=0; x--)
    y=y/x;
    printf("%d\n", y);
}

在 shell 中，我们编译并执行程序，却发现它崩溃了：

```
ahoover@video> gcc -o crash1 crash1.c
ahoover@video> crash1
Floating exception (core dumped)
ahoover@video>
```

错误消息“Floating exception”只能让人对出了什么问题有有限的了解，几乎无法了解问题出在哪里。系统已创建一个核心转储文件来帮助程序员。它包含程序崩溃那一刻的内存内容快照以及关于系统的其他信息。然而，核心转储文件通常很大，包含远多于常规调试所需的内容。通常，核心转储文件仅用于高级系统编程问题。

一个天真的程序员可能会打开 C 代码文件并开始研究代码，寻找可能的错误来源。在像我们示例这样小的程序中，这甚至可能奏效。然而，使用调试器要简单得多，并能节省大量时间。其思路是在调试器中运行程序直到它崩溃，然后查看发生了什么：

```
ahoover@video> gcc -g -o crash1 crash1.c
ahoover@video> gdb crash1
(gdb) run
Starting program: /home/ahoover/crash1
Program received signal SIGFPE, Arithmetic exception.
0x0804848b in main () at crash1.c:10
10 y=y/x;
(gdb) display x
1: x = 0
(gdb)
```

调试器告诉我们程序在第 10 行崩溃，并显示了第 10 行的代码。查看该行，很容易看出出错的可能性不多。y 或 x 的值一定有一个出了问题。最可能的情况是 x 的值为零，因此程序正在尝试除以零。我们可以通过要求调试器显示 x 的值来验证这一点：

正如我们所料，x 的值为零。现在我们可以检查代码，以确定这是否是有意为之，还是我们存在实现错误。例如，我们可能本不打算让循环一直运行到 x>=0，而是本打算让它运行到 x>0。

除以零不是导致程序崩溃的唯一原因。也许最常见的导致崩溃的错误发生在使用数组或指针时。例如，假设以下代码存储在名为 crash2.c 的文件中：

```
#include <stdio.h>
main()
{
    int x,y,z[3];
    y=54389;
    for (x=10; x>=1; x--)
        z[y]=y/x;
    printf("%d\n",z[0]);
}
```

当我们编译并执行此代码时，程序崩溃：

```
ahoover@video> gcc -o crash2 crash2.c
ahoover@video> crash2
Segmentation fault (core dumped)
ahoover@video>
```

使用调试器，我们运行程序直到它崩溃，以找出问题出在哪里：

```
ahoover@video> gcc -g -o crash2 crash2.c
ahoover@video> gdb crash2
(gdb) run
Starting program: /home/ahoover/crash2
Program received signal SIGSEGV, Segmentation fault.
0x80484a2 in main () at crash2.c:10
10 z[y]=y/x;
(gdb)
```

“段错误”通常是一次错误的内存访问；换句话说，程序尝试访问不属于该程序的内存位置。例如，数组有指定的大小。尝试访问指定大小之外的单元索引是一次错误的内存访问。查看程序崩溃处的代码行，我们可以看到对数组 z[y] 在单元索引 y 处的访问。我们可以要求调试器提供 y 的值，并将其与允许的范围进行比较（z[] 被定义为三元素数组，因此允许范围是 0 . . . 2）：

```
(gdb) display y
1: y = 54389
(gdb)
```

正如我们所料，y 的值超出了数组 z[] 索引允许的范围。再次，我们快速定位了程序出错的位置，现在可以着手确定是程序逻辑还是实现存在问题。

使用调试器发现程序在哪里崩溃，可能是调试器最常见的用途。在程序开发过程中，如果观察到崩溃，第一步几乎总是应该在调试器中运行程序以定位问题。

## 1.3.2 程序陷入无限循环

当程序运行很长时间却没有显示任何新内容，或提示用户输入新内容时，它很可能陷入了无限循环。这意味着循环中执行的代码永远不会导致控制循环的条件失败，因此循环会一遍又一遍地运行。当然，“很长时间”是一个相对的表达。有些程序可能需要 10 秒钟、一分钟或更长时间来完成复杂计算。然而，如果你可以去喝杯咖啡、查看棒球比分，回来后仍然看到程序没有响应，那么它很可能陷入了无限循环。例如，假设以下代码存储在文件 infloop.c 中：

```
#include <stdio.h>

main()
{
    int x,y;

    for (x=0; x<10; x++)
    {
        y=y+x;
        if (y > 10)
x--;
    }
}
```

当我们编译并执行此代码时，程序似乎“永远运行”：

```
ahoover@video> gcc -o infinloop infinloop.c
ahoover@video> infinloop
_
```

“_”符号表示光标。程序正在运行但永远不会结束，因此我们再也看不到 shell 提示符。最终我们按 CTRL-C 强制程序停止执行。

我们可以使用调试器执行相同的操作，但在调试器中按 CTRL-C 并不会导致程序退出。相反，它告诉调试器暂停当前正在执行的行的程序执行。然后我们可以查看周围的代码，以确定哪个循环正在无限执行：

```
ahoover@video> gcc -g -o infinloop infinloop.c
ahoover@video> gdb infinloop
(gdb) run
Starting program: /home/ahoover/infinloop
- - [...user presses CTRL-C...]
Program received signal SIGINT, Interrupt.
0x08048444 in main () at infinloop.c:8
8           for (x=0; x<10; x++)
(gdb) display x
1: x = 0
(gdb) next
10          y=y+x;
1: x = 0
(gdb) next
11          if (y > 10)
1: x = 0
(gdb) next
12          x--;
1: x = 0
(gdb) next
8   for (x=0; x<10; x++)
1: x = -1
(gdb) next
10  y=y+x;
1: x = 0
(gdb)
```

在观察完一次完整的循环迭代后，我们发现计数器变量 x 在每次迭代开始时都有相同的值（零）。由于它永远不会达到 10，循环永远不会结束。现在我们可以着手检查循环中涉及 x 的代码以确定问题。

这种调试技术在程序中有许多独立循环时特别有用。它是确定哪个循环有故障的最快方法，也是确定循环为何无法正常终止的好方法。

## 1.3.3 程序部分正常工作

有时程序在某一点之前运行正常，然后突然开始出现异常。例如，程序可能正在处理用户的一系列输入命令。对于前几个命令，程序似乎运行良好，但到了某个点，它开始产生错误的输出。调试器如何帮助找到问题？它可以通过将时间和精力集中在有问题的代码上，跳过所有看似运行正确的代码来帮助。例如，考虑以下代码：

```
#include <stdio.h>

main()
{
int choice;
float ppg,rpg;

ppg=rpg=0.0;
choice=0;
do
{
printf(" (1) Enter points per game\n");
printf(" (2) Enter rebounds per game\n");
printf(" (3) Quit\n");
scanf("%d",&choice);
if (choice == 1 || choice == 2)
{
printf("Amount: ");
if (choice == 1)
    scanf("%f", &ppg);
else if (choice == 2)
    scanf("%f", &rpg);
printf("Points=%f Rebounds=%f\n", ppg, rpg);
}
while (choice != 3);
}
```

该程序旨在跟踪两个统计数据：每场得分和每场篮板。程序旨在允许用户更新这些统计数据，一直运行到用户决定退出。然而，当此代码被编译和执行时，会发生以下情况：

```
ahoover@video> gcc -o wrong wrong.c
ahoover@video> wrong
(1) Enter points per game
(2) Enter rebounds per game
(3) Quit
1
Amount: 14
Points=14.000000 Rebounds=0.000000
(1) Enter points per game
(2) Enter rebounds per game
(3) Quit
2
Amount: 5.3
Points=5.300000 Rebounds=0.000000
(1) Enter points per game
(2) Enter rebounds per game
(3) Quit
```

第一个选项似乎运行良好，将输入的值 14 放入 ppg 变量。但第二个选项将输入的值 5.3 放入了错误的变量。哪里出了问题？

使用调试器，我们可以努力找到问题。我们重新编译程序以进行调试并将其加载到调试器中：

```
ahoover@video> gcc -g -o wrong wrong.c
ahoover@video> gdb wrong
(gdb)
```

