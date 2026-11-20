
当使用时，它会向运行中的程序发送一个 **SIGTERM** 信号。该消息的默认处理程序会终止程序。由于我们自己处理了该信号，因此 **SIGTERM** 的处理程序，即 **termhandler( )** 会被调用。结果，**termhandler( )** 函数中的 **printf( )** 语句会被执行，消息 'SIGTERM Received' 会显示在屏幕上。一旦 **termhandler( )** 函数执行完毕，程序将恢复执行并继续打印 'Program Running'。那么我们该如何终止程序呢？很简单。从另一个终端窗口使用以下命令：

```
$ kill -SIGKILL 23312
```

正如该命令所示，我们正尝试向我们的程序发送一个 **SIGKILL** 信号。**SIGKILL** 信号会终止程序。

大多数信号可能会被进程捕获，但有一些信号进程无法捕获，它们会导致进程终止。此类信号通常称为不可捕获信号。**SIGKILL** 信号是一种不可捕获信号，它会强制终止进程的执行。

请注意，即使进程尝试通过为 **SIGKILL** 信号注册处理程序来处理它，控制权也始终会落在默认的 **SIGKILL** 处理程序中，该处理程序会终止程序。

**SIGKILL** 信号应作为最后手段，用于终止失控的程序。使用此类信号的一个进程是系统关机进程。它首先向所有进程发送 **SIGTERM** 信号，等待一段时间，从而为所有运行中的进程提供一个“宽限期”。然而，宽限期结束后，它会使用 **SIGKILL** 信号强制终止所有剩余进程。

请注意，也可以使用一个公共信号处理程序来处理多个信号。为此，我们只需在调用 **signal( )** 函数时，为多个信号注册相同的函数即可。以下代码片段演示了这一点：

```
signal ( SIGINT, sighandler );
signal ( SIGTERM, sighandler );
signal ( SIGCONT, sighandler );
```

在此，每次调用 **signal( )** 函数时，我们都指定了名为 **sighandler( )** 的公共信号处理程序的地址。因此，当接收到三个信号中的任何一个时，都会调用同一个信号处理程序函数。这不会导致问题，因为在 sighandler() 内部，我们可以使用该函数的 signum 参数来确定信号 ID。

请注意，我们可以轻松地在程序中混合使用两种信号注册方法。也就是说，我们可以为某些信号注册独立的信号处理程序，为其他信号注册公共处理程序。如果我们希望以完全相同的方式响应不同的信号，那么注册公共处理程序是有意义的。

## 阻塞信号

有时，我们可能希望程序中关键/时间关键部分的执行流程不会被一个或多个信号的发生所干扰。在这种情况下，我们可以决定阻塞信号。在处理完关键/时间关键代码后，我们可以解除对信号的阻塞。请注意，如果信号在被阻塞时到达，它会被简单地排入信号队列。当信号被解除阻塞时，进程会立即一个接一个地接收所有待处理的信号。因此，阻塞信号会推迟信号向进程的传递，直到某些关键/时间关键代码执行完毕。与其完全忽略信号或让信号中断执行，不如暂时阻塞信号，并在稍后传递它们。现在让我们编写一个程序来理解信号阻塞。以下是该程序...

```
#include <stdio.h>
#include <signal.h>

void sighandler ( int signum )
{
 switch ( signum )
 {
 case SIGTERM :
 printf ( "SIGTERM Received\n" ) ;
 break ;
 case SIGINT :
 printf ( "SIGINT Received\n" ) ;
 break ;
 case SIGCONT :
 printf ( "SIGCONT Received\n" ) ;
 break ;
 }
}

int main()
{
    char buffer [ 80 ] = "\0" ;
    sigset_t block ;

    signal ( SIGTERM, sighandler ) ;
    signal ( SIGINT, sighandler ) ;
    signal ( SIGCONT, sighandler ) ;

    sigemptyset ( &block ) ;
    sigaddset ( &block, SIGTERM ) ;
    sigaddset ( &block, SIGINT ) ;

    sigprocmask ( SIG_BLOCK, &block, NULL ) ;

    while ( strcmp ( buffer, "n" ) != 0 )
    {
        printf ( "Enter a string: " ) ;
        gets ( buffer ) ;
        puts ( buffer ) ;
    }

    sigprocmask ( SIG_UNBLOCK, &block, NULL ) ;

    while ( 1 )
        printf ( "Program Running\n" ) ;

    return 0 ;
}
```

在这个程序中，我们为 SIGINT、SIGTERM 和 SIGCONT 信号注册了一个公共处理程序。接下来，我们希望反复在缓冲区中接受字符串并在屏幕上显示它们，直到用户从键盘输入“n”为止。此外，我们希望这个接收输入的活动不会被 SIGINT 或 SIGTERM 信号中断。但是，应允许 SIGCONT。因此，在进入循环之前，我们必须阻塞 SIGINT 和 SIGTERM 信号。循环结束后，我们必须解除对这些信号的阻塞。这种信号的阻塞和解除阻塞可以使用 **sigprocmask()** 库函数来实现。

在我们关注这个函数之前，先回答一个问题——进程何时接收 **SIGCONT** 信号？嗯，在 Linux 下，可以使用 Ctrl+Z 命令挂起一个进程。进程被停止但未终止，也就是说，它被挂起了。这会产生不可捕获的 **SIGSTOP** 信号。要恢复挂起进程的执行，可以使用 **fg**（前台）命令。结果，挂起的程序恢复执行并接收 **SIGCONT** 信号（CONT 表示继续执行）。

现在让我们来理解 **sigprocmask( )** 函数。**sigprocmask( )** 函数的第一个参数指定我们是要**阻塞/解除阻塞**一组信号。下一个参数是结构体的地址（**typedefed as sigset_t**），该结构体描述了我们要阻塞/解除阻塞的一组信号。最后一个参数可以是 NULL，也可以是 **sigset_t** 类型变量的地址，该变量将在阻塞/解除阻塞信号之前设置为现有的信号集。

有一些库函数可以帮助我们填充 **sigset_t** 结构体。**sigemptyset( )** 函数清空一个 **sigset_t** 变量，使其不引用任何信号。该函数接受的唯一参数是 **sigset_t** 变量的地址。我们使用此函数快速将 **sigset_t** 变量 block 初始化为已知的空状态。要阻塞 **SIGINT** 和 **SIGTERM**，我们需要将信号添加到空信号集中。这可以使用 **sigaddset( )** 库函数来实现。**sigaddset( )** 的第一个参数是 **sigset_t** 变量的地址，第二个参数是我们希望添加到现有信号集中的信号 ID。

循环之后，我们还使用了一个无限的 **while** 循环来打印 '**程序运行**' 消息。这样做是为了让我们轻松检查：在接收输入的循环结束之前，程序无法使用 Ctrl+C 或 **kill** 命令终止，因为信号被阻塞了。一旦用户从键盘输入 '**n**'，控制权就会退出 **while** 循环并解除信号阻塞。结果，任何待处理的信号都会立即传递给程序。因此，如果在接收输入的循环执行未结束时按下 Ctrl+C 或使用 **kill** 命令，这些信号将被保持为待处理状态。一旦循环结束，信号处理程序就会被调用。

## 事件驱动编程

在理解了信号处理机制后，让我们现在看看如何在基于 Linux 的库中使用信号来创建事件驱动的 GUI 程序。如您所知，在 GUI 程序中，事件通常发生在我们单击窗口、输入字符、关闭窗口、重绘窗口等情况。我们选择了 GTK 库版本 2.0 来创建 GUI 应用程序。这里，GTK 代表 Gimp's Tool Kit。以下是使用此工具包在屏幕上创建窗口的第一个程序。

```
/* mywindow.c */
#include <gtk/gtk.h>

int main ( int argc, char *argv[] )
{
	GtkWidget *p ;
	gtk_init ( &argc, &argv ) ;
	p = gtk_window_new ( GTK_WINDOW_TOPLEVEL ) ;
	gtk_window_set_title ( p , "Sample Window" ) ;
	g_signal_connect ( p , "destroy", gtk_main_quit, NULL ) ;
	gtk_widget_set_size_request ( p, 300, 300 ) ;
	gtk_widget_show ( p ) ;
	gtk_main( ) ;
	return 0 ;
}
```

我们需要按如下方式编译此程序：

```
$ gcc mywindow.c `pkg-config gtk+-2.0 --cflags --libs`
```

在这里，我们正在编译程序 ‘mywindow.c’，然后将其与 GTK 的必要库链接。请注意命令中使用的引号。这里我们使用了程序 ‘pkg-config’，可以从 www.freedesktop.org 获得。该程序读取随 GTK 附带的 .pc 文件，以确定编译使用 GTK 的程序所需的编译器开关。--cflags 将输出编译器查找的包含目录列表，--libs 将输出编译器链接的库列表以及查找它们的目录。

图 23.1 显示了程序的输出。
