
程序在默认信号处理程序被重新安装之前，会在循环内显示三次输出，然后通常在用户按下 CTRL-C 导致程序终止之前再显示第四次。

### 7.4.2 kill()

信号可以由用户、操作系统或其他进程生成。用户可以通过键盘序列生成信号，例如按下 CTRL-C。用户通常使用此信号请求操作系统终止进程。当程序出错时，操作系统通常会生成信号，例如除以零或尝试访问无效或受限的内存位置。通常这些信号也会导致进程终止。另一个进程可以通过调用 kill() 系统函数调用来生成信号。此类信号通常从父进程发送到子进程，指示子进程终止。但是，这些信号可以双向发送，并可用于提供有限形式的进程间通信（IPC）。例如，请考虑以下代码：

```
#include <stdio.h>
#include <unistd.h>
#include <signal.h>

int running;

main()
{
    void    f(int);
    int     i,j;
    char    text[80];

i=fork();    /* parent & child process running now */
if (i == 0)
{   /* child process */
    signal(SIGUSR1,f);    /* install the handler */
    printf("Child waiting...\n");
    running=1;
    while (running == 1)
        sleep(1);
}
else
{
while (1)
{
sleep(1);
printf("Command? ");
scanf("%s",text);
if (strcmp(text,"frog") == 0)
kill(1,SIGUSR1);
if (strcmp(text,"quit") == 0)
break;
}
}
```

```
void f(int signum)
{
printf("Child received a frog!\\n");
running=0;
}
```

该程序首先执行 fork()，创建一个子进程。子进程为 SIGUSR1 信号安装了一个信号处理程序，用于显示一行简单的文本。然后子进程进入无限循环。父进程进入自己的循环，要求用户输入一个字符串。如果用户输入“frog”，则父进程使用 kill() 函数向子进程发送 SIGUSR1 信号。如果将此代码存储在名为 kill1.c 的文件中，则编译并执行它会产生以下输出：

```
ahover@video> gcc -o kill1 kill1.c
ahover@video> kill1
Child waiting...
Command? turtle
Command? frog
Child received a frog!
Command? quit
ahover@video>
```

该程序还使用全局变量在 f() 信号处理程序函数和 main() 函数之间进行通信。

在 7.3 节中介绍的 kill shell 命令调用 kill() 系统调用。它允许用户从 shell 向进程发送信号。它可以通过命令行参数向给定进程发送特定信号。例如，请考虑以下代码：

```
#include <stdio.h>
#include <signal.h>

main()
{
void f(int),g(int);

signal(SIGUSR1,f); /* install the handler */
signal(SIGUSR2,g); /* install the handler */
while (1)
sleep(1);
}

void f(int signum)
{
printf("Received a frog!\\n");
}

void g(int signum)
{
printf("Received a giraffe!\\n");
exit(SIGUSR2);
}
```

该程序为 SIGUSR1 和 SIGUSR2 信号安装自定义信号处理程序，然后进入无限循环。如果将此代码存储在名为 kill12.c 的文件中，则编译并执行它会产生以下输出：

```
ahover@video> gcc -o kill12 kill12.c
ahover@video> kill12 &
[1] 20166
ahover@video> kill -USR1 20166
ahover@video> Received a frog!
ahover@video> kill -USR2 20166
ahover@video> Received a giraffe!
[1] Exit 12 kill12
ahover@video>
```

该程序使用 & 命令在后台运行，此时 shell 会打印出 PID 20166。然后使用 kill 命令向进程 20166 发送 SIGUSR1 信号。kill 命令还用于向进程发送 SIGUSR2，这会导致进程打印一行输出并调用 exit()。

## 7.5 套接字系统调用

套接字系统调用用于网络上的进程间通信。它们允许一台计算机上的进程与另一台计算机上的进程进行通信。为了进行通信，每个进程都会进行一些套接字系统调用以设置自身以发送或接收数据。然后会进行额外的系统调用来实际发送或接收数据。最后，每个进程都会进行一个系统调用来终止通信。这三个步骤（connect、send/receive data、terminate）与基本文件 I/O（open、read/write data、close）相似。主要区别在于，文件和访问该文件的程序位于同一系统上，因此通信选项更有限。套接字系统调用与用于文件 I/O 的系统调用类似，但它们提供了一组更大的选项，以促进不同机器上进程之间的通信。

为了解释套接字系统调用，本节将首先介绍一些基本的网络概念和系统命令。然后将解释客户端-服务器模型，并考察最常见的套接字系统调用。在本节末尾，将考察两个进程间通信问题，以展示套接字系统调用如何解决这些问题。请注意，本节并未详细解释每种可能的场景或套接字系统调用的用法，因为这超出了本文的范围。有兴趣的读者可参阅《Unix 网络编程，第 1 卷：套接字网络 API，第 3 版》（Unix Network Programming, Volume 1: The Sockets Networking API, 3rd ed.），作者 R. Stevens、B. Fenner 和 A. Rudoff，Addison-Wesley，2003 年，ISBN 0131411551，该书全面介绍了整个 sockets API 和一般网络背景。本节的目标是向读者介绍网络进程通信和套接字系统调用涉及的概念。

### 7.5.1 网络概念和系统命令

计算机的网络接口由其互联网协议（IP）地址标识。IP 地址是网络上单台计算机的唯一数字标识符。在撰写本文时，互联网正在从 32 位标识符（IPv4）过渡到 128 位标识符（IPv6），以便容纳连接到互联网的计算机数量的大幅增长。然而，互联网的大部分仍在使用 IPv4，且所有概念都相似，因此本节中使用的示例将使用 IPv4 寻址进行演示。IPv4 地址的 32 位通常写成由句点分隔的四个 8 位数字组成的集合；例如，192.168.0.100。从历史上看，IPv4 地址的前导部分（通常是前两个或三个 8 位数字）用于指定一组同地或共同管理的计算机网络，而最后一个 8 位数字用于指定本地网络上的特定机器，也称为子网或子网络。使用域名系统（DNS），IP 地址会被赋予相应的人类可读名称。例如，130.127.69.75 的域名是 www.clemson.edu。

端口是计算机上的一个标识符，网络进程通信通过该标识符进行。一台计算机可能同时有多个进程参与独立的网络通信；每个进程都分配了不同的端口号。端口由一个 16 位非负整数标识。0–1023 范围内的端口值通常保留给系统进程。其中大部分已标准化为传统服务，例如 telnet（端口 23）、安全 shell（端口 22）、Web 服务器（端口 80）等。在 Unix 系统上，文件 /etc/services 包含标准化端口的完整列表。1024–49151 范围内的端口值通常分配给应用程序。49152–65535 范围内的端口值未保留，通常用于临时连接。进行网络通信的两台计算机上使用的端口不需要匹配。但是在建立连接时，呼叫计算机必须知道它希望呼叫的计算机的 IP 地址以及它希望与之通信的进程的端口号。

有许多系统程序用于管理和报告 IP 和端口号信息。在 Unix 系统上，ifconfig 程序报告机器的 IP 地址。例如：

```
ahover@video> ifconfig eth0
eth0      Link encap:Ethernet  HWaddr 00:D0:09:F7:C1:07
          inet addr:130.127.24.92  Bcast:130.127.24.255  [...]
          UP BROADCAST RUNNING MULTICAST  MTU:1500  [...]
          RX packets:31551262 errors:1 dropped:0  [...]
          TX packets:34052244 errors:0 dropped:0  [...]
          collisions:0 txqueuelen:1000
          RX bytes:3858447316 (3679.7 Mb)  TX bytes: [...]
          Interrupt:5 Base address:0xf00
ahover@video>
```

系统的 IP 地址 130.127.24.92 可以在输出的第二行中看到（部分输出被截断以适应页面）。在 MS Windows 系统上，ipconfig 程序生成类似的输出。nslookup 程序可用于查找 IP 地址的 DNS 名称，或者反之。例如：

```
ahover@video> nslookup -silent 130.127.24.92
Server:         130.127.24.10
Address:        130.127.24.10#53

92.24.127.130.in-addr.arpa      name = video.parl.clemson.edu.

ahover@video>
