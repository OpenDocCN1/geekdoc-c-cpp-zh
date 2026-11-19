

int fork();

当在一个进程中执行 fork() 时，它会创建一个新的（子）进程，该进程基本上是其父进程的副本。将复制相同的程序代码，包括 fork() 语句、状态、用户数据和系统数据段。唯一的区别是，两个进程（父进程和子进程）将从系统调用 fork() 接收不同的返回值。

子进程接收返回值 0，而父进程接收子进程的进程 ID。如果父进程接收到 "-1" 值，则在创建子进程时发生了错误。fork() 没有参数，调用者不可能做错什么。错误的唯一原因是资源耗尽（例如，内存不足）。在异常处理中，父进程可能希望等待一段时间（使用 sleep 调用），然后稍后再试。

另一个通常与 fork() 配合使用的 Unix 系统是 exec(parameters)。通常，子进程在 fork() 返回后执行 exec(parameters) 系统调用，而父进程则等待子进程终止或去做其他事情。图 B.4 显示了 fork() 和 exec(parameters) 的典型用法。

exec(parameters) 系统调用根据参数中给定的程序和数据文件重新初始化子进程。新进程的创建和重新初始化步骤在图 B.4 图表的下半部分中标记。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_431_0.png)

图 B.4. 系统调用 fork() 和 exec() 的典型应用

用于方便不同参数格式的系统调用有不同版本。以下是两个系统调用版本的 C 规范：

```
// Version 1: list all parameters
int execl(path, arg0, arg1, ..., argn, null)
char *path; // path (location) of program file
char *arg0; // first argument (program file)
char *arg1; // second argument
...
char *argn; // last argument
char *null; // null indicates end of arguments
// Version 2: Use a file name and an array as the parameters
int execvp(file, argv)
char *file; // program file name
char *argv[]; // pointer to the array of arguments
```

以下 C 程序展示了命令行解释器（CLI）的简化设计，它等待输入命令，并将与命令关联的程序作为其自身的子进程启动：

```
#include <fcntl.h> // Command Line Interpreter
static void main ( int argc, char *argv[] ) {
    while (TRUE) { // read, execute a command and wait for termination
        read_command(argv);
        // read command name in argv[0] and data in argv[1] ... argv[argc-1]
        switch(fork()) {
        case -1:
            printf("Cannot create new process \n");
            break;
        case 0:
            execvp (argv[0], argv);
            // The execvp function should never return. If it returns
            printf("Cannot execute \n"); // an error must have occurred
            break;
        default: // CLI process itself will come to this case
            if (wait(NULL) == -1)
                printf("Cannot execute wait system call \n");
            // Parent process receives the PID of child process
            // and then waits for the termination of child
        }
    }
}
```

## B.2.4 在 Unix 操作系统下入门 GNU GCC

GNU GCC 是 Unix 操作系统下的 C/C++ 开发环境。我们假设您知道如何编写 C/C++ 程序，并已阅读上一节关于 Unix 命令的内容。

首先，您需要编写 C/C++ 程序。您可以在台式计算机上编写程序，并使用 SSH 或 PuTTy 软件将程序传输到 Unix 操作系统。您也可以使用 Unix 上可用的不同文本编辑器（例如 pico、nano、vi 和 vim）在 Unix 中编写程序。

第 B.1 节简要介绍了 Unix 和基本 Unix 命令。如果您使用 SSH Secure Shell，可以通过选择菜单项“Window”，然后选择“New Terminal”来启动控制台窗口。要输入和编辑程序，可以使用任何 Unix 文本编辑器（例如 pico 或 vi）。例如，您输入：

- pico hello.c

将打开一个新的文本窗口，您可以开始输入程序。

```
// My first program, file name hello.c
```

```
#include <stdio.h> // the library functions standard I/O will be used
int main() {
    printf("hello, world\n");
    return 0;
}
```

输入程序后，输入 ctrl-X 退出 pico 编辑器。然后可以使用 GCC 编译器编译程序。

您可以执行命令

```
gcc -Wall hello.c -o output
```

该命令将获取您的 "hello.c" 文件并输出名为 "output" 的可执行文件。添加 -Wall 标志是个好主意，它启用编译器的警告消息，以便学习生成更好的代码。-o 标志也是可选的，因此如果您选择不指定输出文件名，它将默认将文件命名为 a.out。我们在下面的示例中运行 gcc -Wall hello.c -o output，可以看到编译器提供了几条警告消息，但没有错误，因此代码已成功编译。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_433_0.png)

现在，要运行可执行文件“output”，只需键入以下命令：

```
./output
```

它将执行程序并打印输出。

如果您的程序有语法错误，例如缺少分号，您将收到错误消息，如下所示：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_434_0.png)

注意，您也可以使用 C++ 编译器 g++ 编译 C 程序，例如：

```
g++ hello.c -o output
```

如果未发现编译错误，该命令将创建目标代码（机器代码）并将代码存储在文件 output 中。要运行程序，您键入

```
./output
```

程序将被执行，输出将打印在屏幕上。

编译器 g++ 可以编译 C 和 C++ 程序。C 程序的名称必须带有扩展名 .c，而 C++ 程序的名称必须带有扩展名 .cpp。

注意，gcc 也可以用于编译 C 和 C++ 程序。区别在于 g++ 也会将 C 程序视为 C++ 程序，而 gcc 不会将 C 程序视为 C++ 程序。

## B.2.5 在 GNU GCC 中调试 C/C++ 程序

现在，我们将介绍如何在 GNU GCC 中进行基本调试。

- 1. 要调试程序，我们首先使用 -g 标志启用调试信息来编译代码。换句话说，gcc -g hello.c -o debugthis。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_434_1.png)

- 2. 现在，可以使用 gdb debugthis 运行调试器。

```
-bash-3.2$ ls
hello.c  output
-bash-3.2$ gcc -g hello.c -o debugthis
-bash-3.2$ ls
debugthis  hello.c  output
-bash-3.2$ gdb debugthis
GNU gdb (GDB) 7.6.1
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-unknown-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Reading symbols from /afs/asu.edu/users/k/1/k1/klaiao/CSE240/debugthis...done.
(gdb)
```

- 3. 注意，我们可以同时打开多个 SSH/PuTTy 终端，因此最好在一个终端中打开代码，在另一个终端中打开调试过程。一旦进入 `gdb`，就可以向程序添加断点，断点规定程序应在何处停止执行。可以为行号和函数调用添加断点。下面，我们分别使用命令 `break 10` 和 `break foo` 为第 10 行和函数调用 `foo()` 添加断点。

```
-bash-3.2$ gdb debugthis
GNU gdb (GDB) 7.6.1
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-unknown-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Reading symbols from /afs/asu.edu/users/k/1/k1/klaiao/CSE240/debugthis...done.
(gdb) Break 10 at 0x400538: file hello.c, line 10.
(gdb) break foo
Breakpoint 2 at 0x400524: file hello.c, line 5.
Breakpoint 1 out
```

- 4. 设置断点后，可以使用命令 `run` 运行程序，程序在命中断点时应停止。此时，可以开始逐行执行程序。一种方法是“逐语句进入”，它将逐行执行程序，包括所有函数调用。可以使用 `s` 命令逐语句进入，如下所示，我们逐语句进入 `foo()` 函数。

