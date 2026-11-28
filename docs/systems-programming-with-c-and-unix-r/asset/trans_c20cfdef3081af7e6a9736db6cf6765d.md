

使用 bg 命令，程序可以被移至后台并恢复执行：

```
ahoover@video> bg
[1]   loop &
ahoover@video> ps
```

| PID | TTY | TIME | CMD |
|-----|-----|------|-----|
| 15461 | pts/3 | 00:00:00 | tcsh |
| 16904 | pts/3 | 00:00:06 | loop |
| 16906 | pts/3 | 00:00:00 | ps |

```
ahoover@video>
```

程序可以通过执行 fg 命令移回前台，并将其 stdin 流重新连接到键盘：

```
ahoover@video> fg
loop
[]
[CTRL-C]
ahoover@video>
```

上面显示的最后一个命令 CTRL-C 会终止当前在前台运行的程序。对于在后台运行的程序，必须将其移至前台，或使用 kill 命令将其终止。例如：

```
ahoover@video> loop
[]
CTRL-Z
Suspended
ahoover@video> bg
[1]   loop &
ahoover@video> ps
```

| PID | TTY | TIME | CMD |
|-----|-----|------|-----|
| 15461 | pts/3 | 00:00:00 | tcsh |
| 16974 | pts/3 | 00:00:06 | loop |
| 16975 | pts/3 | 00:00:00 | ps |

```
ahoover@video> kill 16974
ahoover@video>
[1] + Terminated      loop
ahoover@video> ps
```

| PID | TTY | TIME | CMD |
|-----|-----|------|-----|
| 15461 | pts/3 | 00:00:00 | tcsh |
| 16976 | pts/3 | 00:00:00 | ps |

```
ahoover@video>
```

在这个示例中，通过运行 ps 程序找到了 loop 程序的 PID。然后在 kill 命令中使用该 PID 来终止 loop 程序。最后，可以使用 & 命令在从 shell 运行程序时立即将其置于后台执行：

```
ahoover@video> loop &
[1] 16909
ahoover@video>
```

loop 程序在后台开始执行，其 PID（16909）由 shell 显示。

为什么程序需要在后台运行？有些程序不需要键盘输入。例如，许多系统程序监控资源或记录日志，而无需用户输入。这可以在本节前面显示的较长的 ls 列表中看到，其中几个 root 进程没有关联的终端（它们在 TTY 字段中有一个 "?"）。一些用户应用程序也可以被推到后台。例如，假设启动了一个要对数百万条记录的数据库进行排序的程序，可能运行数小时。该程序在运行时无需占用终端键盘和屏幕流。相反，它可以在后台运行。每当后台进程终止时，shell 都会报告。

### 7.3.2 fork()

fork() 系统调用创建当前运行程序的副本。原程序在 fork() 函数调用后的下一行代码处继续执行。副本也从下一行代码开始执行。例如，考虑以下代码：

```
#include <stdio.h>
#include <unistd.h>

main()
{
    int     i;

    printf("Ready to fork...\n");
    i=fork();
    printf("Fork returned %d\n",i);
    while (1);
}
```

![](img/3bfbcfb46d240f555427c57f41220558_234_0.png)

图 7.2 fork 系统调用期间的事件时间线。

该程序调用 fork() 函数，然后进入无限循环。假设代码存储在名为 fork1.c 的文件中，则可以按如下方式编译和执行：

```
ahoover@video> gcc -o fork1 fork1.c
ahoover@video> fork1
Ready to fork...
Fork returned 18077
Fork returned 0
[]
```

图 7.2 显示了事件的时间线。原程序（父进程）显示输出 "Ready to fork..."，然后调用 fork() 函数。此时，程序被克隆（子进程启动），并且有两个副本在运行。每个副本都执行显示代码 "Fork returned ..." 的行。但是，请注意返回值不同。父进程（原程序）从 fork() 获得的返回值与子进程（副本）不同。在父进程中，fork() 返回新子进程的 PID，而在子进程中，fork() 返回零。继续此示例，可以挂起前台进程，以便查看进程表：

```
[]
[CTRL-Z]
Suspended
ahoover@video> ps
```

| PID | TTY | TIME | CMD |
|-----|-----|------|-----|
| 15461 | pts/3 | 00:00:00 | tcsh |
| 18076 | pts/3 | 00:00:01 | fork1 |
| 18077 | pts/3 | 00:00:01 | fork1 |
| 18078 | pts/3 | 00:00:00 | ps |

```
ahoover@video> kill 18076
[1] + Terminated              fork1
ahoover@video> ps
```

| PID | TTY | TIME | CMD |
|-----|-----|------|-----|
| 15461 | pts/3 | 00:00:00 | tcsh |
| 18079 | pts/3 | 00:00:00 | ps |

```
ahoover@video>
```

请注意，有两个 fork1 副本在运行。kill 命令用于父进程，导致它连同子进程一起终止。但是，两个进程的终止是系统相关的行为；在某些系统上，可能需要独立终止子进程。

克隆程序并以相同方式运行并不十分有用。fork() 的返回值允许程序影响其副本将执行哪些代码。例如，考虑以下代码：

```
#include <stdio.h>
#include <unistd.h>

main()
{
    int i,j;

    j=0;
    printf("Ready to fork...\n");
    i=fork();
    if (i == 0)
    {
        printf("The child executes this code.\n");
        for (i=0; i<5; i++)
            j=j+1;
        printf("Child j=%d\n",j);
    }
    else
    {
        printf("The parent executes this code.\n");
        for (i = 0; i<5; i++)
            j=j+1;
        printf("Parent j=%d\n",j);
    }
}
```

该程序使用 fork() 的返回值来决定接下来执行什么。父进程和子进程将分别进入不同的代码块。如果此代码存储在名为 fork2.c 的文件中，那么编译并执行它将产生类似以下的输出：

```
ahoover@video> fork2
Ready to fork...
The parent executes this code.
The child executes this code.
Child j=10
Parent j=8
ahoover@video>
```

输出行的顺序会因运行而异。这是因为 fork() 后，两个进程并发运行，执行顺序不可预测。我们可以确定的是 ". . . executes this code" 和 "j==" 行的相对顺序（对于每个代码块，前者在后者之前）。但是，需要注意的是，每个进程都有自己的变量，并且它们正在执行不同的代码。

fork() 函数可以迭代调用，这意味着一个进程可以启动多个新进程，而这些进程又可以启动多个新进程，以此类推。例如，考虑以下代码：

```
#include <stdio.h>
#include <unistd.h>
main()
{
    int i;
    i=getpid();
    printf("Parent=%d\n",i);
    fork();
    fork();
    i=getpid();
    printf("Who am I? %d\n",i);
}
```

getpid() 函数是一个系统调用，返回当前进程的 PID。该程序调用 fork()，创建一个副本。然后，这些程序中的每一个都调用 fork()，各自再创建一个副本。假设此代码存储在名为 fork3.c 的文件中，那么编译并执行它将产生类似以下的输出：

```
ahoover@video> gcc -o fork3 fork3.c
ahoover@video> fork3
Parent=18210
Who am I? 18210
Who am I? 18211
Who am I? 18212
Who am I? 18213
ahoover@video>
```

同样，输出行的顺序会因运行而异，因为所有进程都在并发执行。在循环或嵌套方式中使用 fork() 时应谨慎。如果编码错误，可能会导致“fork炸弹”，即不断生成进程直到进程表填满，从而使系统崩溃或进入不可用状态。

### 7.3.3 exec() 家族

exec() 系列系统调用用另一段代码替换进程当前正在执行的代码。进程保留其 PID，但除此之外变成一个新程序。例如，考虑以下代码：

```
#include <stdio.h>
#include <unistd.h>

main()
{
    char   program[80],*args[3];
    int    i;

    printf("Ready to exec() ...\n");
    strcpy(program,"date");
    args[0]="date";
    args[1]="-u";
    args[2]=NULL;
    i=execvp(program,args);
    printf("i=%d ... did it work?\n",i);
}
```

该程序调用 execvp() 函数，用 date 程序替换其代码。如果代码存储在名为 exec1.c 的文件中，那么编译并执行它将产生以下输出：

```
ahoover@video> gcc -o exec1 exec1.c
ahoover@video> exec1
Ready to exec()...
Tue Jul 15 20:17:53 UTC 2008
ahoover@video>
```

该程序输出行 “Ready to exec() . . .”，并在调用 execvp() 函数后，用 date 程序替换其代码。请注意，行 “... did it work” 不会显示，因为此时代码已被替换。相反，我们看到执行 “date -u” 的输出。

如果 execvp() 函数无法找到或执行替换代码，则函数失败，原始代码继续执行。可以通过更改上述示例中的一行代码来看到这一点，如下所示：

```
strcpy(program,"find_a_date"); /* changed program */
```

重新编译并执行此程序将产生以下输出：

```
ahoover@video> gcc -o exec1 exec1.c
ahoover@video> exec1
Ready to exec()...
i=-1 ... did it work?
ahoover@video>
```

因为找不到程序 “find_a_date”，execvp() 函数失败，原始代码继续执行。

exec() 系列函数有多种变体，包括 execl()、execlp()、execle()、execv() 和 execvp()。它们都实现相同的效果，但在替换代码和参数的命名或调用方式上有所不同。

### 7.3.4 wait()

wait() 系统调用挂起一个进程，等待子进程结束。这允许对父进程和子进程的同步操作进行一定控制。例如，考虑以下代码：

```
#include <stdio.h>
#include <unistd.h>
```

