

```c
main()
{
int i,j;

j=0;
printf("Ready to fork...\n");
i=fork();
if ( i == 0 )
{
printf("The child executes this code.\n");
for (i=0; i<5; i++)
j++;
printf("Child j=%d\n",j);
}
else
{
j=wait();
printf("The parent executes this code.\n");
printf("Parent j=%d\n",j);
}
}
```

这段代码与第 7.3.2 节中的示例非常相似。但是，wait() 函数是在父进程到达的代码块中执行的。这会导致父进程暂停，直到子进程完成，此时父进程恢复执行。如果此代码存储在名为 wait1.c 的文件中，则编译并执行它将产生以下输出：

```
ahoover@video> gcc -o wait1 wait1.c
ahoover@video> wait1
Ready to fork...
The child executes this code.
Child j=10
The parent executes this code.
Parent j=24148
ahoover@video>
```

与第 7.3.2 节中的类似示例不同，执行此代码将始终按此顺序生成其输出。请注意，wait() 函数的返回值是子进程的 PID。

wait() 函数会暂停，直到任何子进程完成。可以使用 waitpid() 函数获得对同步的更精细控制，该函数可以等待特定 PID 的进程，或者可以等待进程以特定方式或特定条件终止。可以使用互斥量和线程库（如 pthreads）提供的其他概念来获得更精细的同步和进程控制。但是，这些主题超出了本文的范围。鼓励感兴趣的读者查阅书籍《UNIX 系统编程：通信、并发与线程，第 2 版》，作者 K. Robbins 和 S. Robbins，Prentice Hall，2003 年，ISBN 0130424110，以了解 pthreads 和相关系统调用的内容。

system() 函数是 C 标准库函数，它将 fork()、exec() 和 wait() 函数合并为一个方便的调用。例如，考虑以下代码：

```
#include <stdio.h>
#include <stdlib.h>

main()
{
    char    text[80];

    printf("Ready to system() ...\n");
    sprintf(text, "date -u");
    system(text);
    printf("Did it work?\n");
    sleep(4);
    printf("Indeed it did.\n");
}
```

该程序打印出一条“就绪”消息，然后使用 system() 执行 date 程序。然后调用 sleep() 函数以强调原程序的继续执行。sleep() 函数会暂停程序给定的秒数（在此例中为 4）。假设此代码存储在名为 system1.c 的文件中，则编译并执行它将产生以下输出：

```
ahoover@video> gcc -o system1 system1.c
ahoover@video> system1
Ready to system()...
Tue Jul 15 20:23:57 UTC 2008
Did it work?
Indeed it did.
ahoover@video>
```

输出的最后两行之间会有明显的暂停，这是由 sleep() 函数调用引起的。

## 7.4 信号系统调用

如本章开头所述，操作系统（O/S）有两项主要工作：它管理计算机的资源（外围设备、文件、内存等），并管理在计算机上运行的所有其他程序。管理程序最重要的方面之一是支持它们之间的通信。运行中的程序之间的通信称为进程间通信（IPC）。由于 O/S 本身也是一个程序，因此有一组主要用于促进 O/S 与应用程序之间通信的系统调用。这些通信称为信号。最常见的是，O/S 使用它们来告诉程序它需要终止。

使用信号的 IPC 仅限于信号类型的字母表。现代操作系统通常提供 30–40 种不同的信号类型。表 7.2 列出了 POSIX.1 标准中最常见信号的名称和 ID。每个信号通信涉及发送其中一个信号，通过信号名称或 ID 引用，发送到进程。

进程通过声明或安装信号处理程序来决定如何处理信号。信号处理程序是在接收到信号时执行的函数。不同的信号 ID 可以执行不同的信号处理程序。信号处理程序是异步执行的，这意味着它会在进程当前的执行点中断进程，并将执行跳转到信号处理程序函数。每个进程都为每个信号提供了一个默认信号处理程序，通常包含终止进程的代码。以下小节解释如何设置自定义信号处理程序以及如何在进程之间发送信号。

### 7.4.1 signal()

signal() 函数要求 O/S 为给定信号安装一个信号处理程序函数。安装意味着 O/S 成功地将该函数与给定信号关联，并使其准备好在进程接收到给定信号时执行。例如，考虑以下代码：

- 在 Unix 系统上，命令 man 7 signal 将显示列出系统所有信号的手册页。也可以通过执行命令 kill -l 列出它们，或者可以在 /usr/include/signal.h 或派生系统头文件中找到它们。

```
#include <stdio.h>
#include <signal.h>

main()
{
    void f(int); /* prototype for signal handler function */
    int i;

    signal(SIGFPE, f); /* install the handler */
    for (i=3; i<3; i++)
        printf("%d\n",12/i);
}

void f(int signum)
{
    printf("You can't divide by zero!\n");
    exit(SIGFPE);
}
```

此代码为 SIGFPE 信号安装一个信号处理程序。每当程序导致浮点异常（一种算术错误）时，函数

## 表 7.2 POSIX.1 标准中的常见信号名称和 ID。

| 名称 | ID | 通常用于 ... |
|---|---|---|
| SIGHUP | 1 | 控制进程挂断或死亡 |
| SIGINT | 2 | 来自键盘的中断 |
| SIGQUIT | 3 | 来自键盘的退出 |
| SIGILL | 4 | 非法指令 |
| SIGABRT | 6 | 来自 abort() 函数的中止信号 |
| SIGFPE | 8 | 浮点异常 |
| SIGKILL | 9 | 终止信号（不能忽略/捕获） |
| SIGUSR1 | 10 | 用户定义的信号 1 |
| SIGSEGV | 11 | 无效内存引用 |
| SIGUSR2 | 12 | 用户定义的信号 2 |
| SIGPIPE | 13 | 破损的管道：写入没有读取者的管道 |
| SIGALRM | 14 | 来自 alarm() 函数的定时器信号 |
| SIGTERM | 15 | 终止信号 |

f() 将被执行。如果此代码存储在名为 sig1.c 的文件中，则编译并执行它将产生以下输出：

```
ahoover@video> gcc -o sig1 sig1.c
ahoover@video> sig1
4
6
12
You can't divide by zero!
ahoover@video>
```

当变量 i 的值达到零时，程序尝试除以零，并生成 SIGFPE 信号。程序跳转到 f() 信号处理函数，并执行其代码。按照传统，exit() 函数应返回信号值，指示程序终止的原因。

应用程序也可以请求忽略信号。例如，考虑以下代码：

```
#include <stdio.h>
#include <signal.h>

main()
{
    signal(SIGINT,SIG_IGN); /* tell the O/S to ignore the signal */
    printf("I'm running ...\n");
    while (1)
    {
        printf("Still going ...\n");
        sleep(1);
    }
}
```

此示例中 signal() 的第二个参数被赋值为 SIG_IGN，这要求 O/S 忽略该信号。当用户按下 CTRL-C 终止程序时，通常会生成 SIGINT 信号。如果此代码存储在名为 sig2.c 的文件中，则编译并执行它将产生以下输出：

```
ahoover@video> gcc -o sig2 sig2.c
ahoover@video> sig2
I'm running ...
Still going ...
[... CTRL-C ... nothing happens ...]
Still going ...
Still going ...
[... CTRL-\ ...]
Quit
ahoover@video>
```

除非用户终止，否则此程序将无限期运行。但是，当用户按下 CTRL-C 时，什么都不会发生。用户可以按下 CTRL-\ 键序列来强制程序终止。这会生成 SIGQUIT 信号，其效果与 SIGINT 信号大致相同。

最后，先前定义了替代信号处理函数的程序可以使用 signal() 将信号处理程序返回其默认值。例如，考虑以下代码：

```
#include <stdio.h>
#include <signal.h>

main()
{
int i;

signal(SIGINT,SIG_IGN); /* ignore the signal */
printf("I'm running ...\n");
for (i=1; i<10; i++)
{
printf("Still going ...\n");
sleep(1);
if (i == 3)
signal(SIGINT,SIG_DFL); /* re-install default handler */
}
}
```

如果此代码存储在名为 sig3.c 的文件中，则在反复按下 CTRL-C 的同时编译并执行它将产生以下输出：

```
ahoover@video> gcc -o sig3 sig3.c
ahoover@video> sig3
I'm running ...
Still going ...
Still going ...
Still going ...
Still going ...
Still going ...
ahoover@video>
```

