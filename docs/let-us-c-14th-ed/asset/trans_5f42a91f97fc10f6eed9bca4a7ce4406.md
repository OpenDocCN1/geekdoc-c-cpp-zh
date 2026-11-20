

![](img/ba4d03fb54edbb0717add6d6c33d7c02_539_0.png)

## 图 23.1

GTK 库提供了大量函数，使我们创建 GUI 程序变得非常容易。GTK 下的每个窗口都称为小部件（widget）。要创建一个简单的窗口，我们需要执行以下步骤：

- (a) 通过调用 `gtk_init()` 函数初始化 GTK 库。该函数需要 `main()` 中接收到的命令行参数的地址。

- (b) 接下来，调用 `gtk_window_new()` 函数创建顶级窗口。该函数只接受一个参数，即要创建的窗口类型。通过指定 `GTK_WINDOW_TOPLEVEL` 值可以创建顶级窗口。此调用在内存中创建一个窗口，并返回指向小部件对象的指针。小部件对象是一个结构体（`GtkWidget`）变量，存储了包括其所代表窗口属性在内的大量信息。我们已将此指针收集在一个名为 `p` 的 `GtkWidget` 结构体指针中。

- (c) 通过调用 `gtk_window_set_title()` 函数设置窗口标题。该函数的第一个参数是指向要设置标题的窗口所代表的 `GtkWidget` 结构体的指针。第二个参数是一个字符串，描述要在窗口标题中显示的文本。

- (d) 为 destroy 信号注册信号处理程序。每当我们尝试关闭窗口时，就会收到 **destroy** 信号。**destroy** 信号的处理程序应执行清理活动，然后关闭应用程序。GTK 提供了一个名为 `gtk_main_quit()` 的现成函数来完成此工作。我们只需将此函数与 destroy 信号关联即可。这可以通过使用 `g_signal_connect()` 函数来实现。该函数的第一个参数是需要为其注册 destroy 信号处理程序的小部件指针。第二个参数是一个字符串，指定信号的名称。第三个参数是信号处理程序例程的地址。我们未使用第四个参数。

- (e) 使用 `gtk_widget_set_size_request()` 函数将窗口调整为所需大小。第二个和第三个参数分别指定窗口的高度和宽度。

- (f) 使用函数 `gtk_widget_show()` 在屏幕上显示窗口。

- (g) 在循环中等待以接收窗口的事件。这可以使用 `gtk_main()` 函数来完成。

窗口中绘制几个图形的另一个程序怎么样呢？这是该程序...

```
/* myshapes.c */
#include <gtk/gtk.h>

int expose_event(GtkWidget *widget, GdkEventExpose *event)
{
    GdkGC *p;
    GdkPoint arr[5] = { 250, 150, 250, 300, 300, 350, 400, 300, 320, 190 };

    p = gdk_gc_new(widget->window);
    gdk_draw_line(widget->window, p, 10, 10, 200, 10);
    gdk_draw_rectangle(widget->window, p, TRUE, 10, 20, 200, 100);
    gdk_draw_arc(widget->window, p, TRUE, 200, 10, 200, 200, 315 * 64, 90 * 64);
    gdk_draw_polygon(widget->window, p, TRUE, arr, 5);
    /* True - fill */
    gdk_gc_unref(p);

    return TRUE;
}

int main(int argc, char *argv[])
{
    GtkWidget *p;

    gtk_init(&argc, &argv);
    p = gtk_window_new(GTK_WINDOW_TOPLEVEL);
    gtk_window_set_title(p, "Sample Window");
    g_signal_connect(p, "destroy", gtk_main_quit, NULL);
    g_signal_connect(p, "expose_event", expose_event, NULL);
    gtk_widget_set_size_request(p, 500, 500);
    gtk_widget_show(p);
    gtk_main();
    return 0;
}
```

图 23.2 显示了该程序的输出。

![](img/ba4d03fb54edbb0717add6d6c33d7c02_542_0.png)

## 图 23.2

该程序与前一个程序类似。唯一的区别是，除了 destroy 信号外，我们还使用 `g_signal_connect()` 函数为 expose_event 注册了一个信号处理程序。每当窗口需要重绘时，此信号就会发送到我们的进程。通过在此信号的处理程序中编写绘制图形的代码，我们可以确保，如果窗口被拖到屏幕外面然后再拖回来，或者其他窗口遮盖了我们窗口之前重叠的部分等等，绘图永远不会消失。这是因为 expose_event 信号会发送到我们的应用程序，该程序会立即重绘我们窗口中的图形。

为了在窗口中绘图，我们需要使用 `gdk_gc_new()` 函数为窗口获取一个图形上下文。该函数返回指向图形上下文结构体的指针。此指针必须传递给 `gdk_draw_line()`、`gdk_draw_rectangle()`、`gdk_draw_arc()`、`gdk_draw_polygon()` 等绘图函数。传递给这些函数中的大多数参数都是不言自明的。请注意，传递给 `gdk_draw_arc()` 的最后两个参数表示圆弧的起始角度和结束角度。这些角度始终表示为 64 的倍数，且结束角度是相对于起始角度测量的。绘图完成后，我们应使用 `gdk_gc_unref()` 函数释放图形上下文。

## 你接下来要去哪里？

你现在已经了解了信号处理，这是 Linux 下编程的核心。有了这些知识，你现在有能力独立探索 Linux 的广阔世界。完整的 Linux 编程本身就值得一本书。这里的想法是揭开引擎盖，向你展示其下方是什么。我相信，如果你仔细看过了，就可以尝试其余部分。祝你好运！

## 总结

- (a) Linux 是一个免费操作系统，其内核由 Linus Torvalds 和朋友们构建。
- (b) Linux 下的 C 程序可以使用流行的 `gcc` 编译器编译。
- (c) `fork()` 库函数可用于创建子进程。
- (d) `exec()` 库函数用于在运行中的程序内执行另一个程序。
- (e) `exec()` 函数会覆盖调用进程的镜像（代码和数据）。
- (f) `ps` 命令可用于获取所有进程的列表。
- (g) `kill` 命令可用于终止进程。
- (h) “僵尸进程”是指已终止但其父进程仍在运行且未调用函数获取子进程退出码的子进程。
- (i) “孤儿进程”是指其父进程已终止的子进程。
- (j) 孤儿进程会自动被 `init` 进程收养。
- (k) 父进程可以使用 `waitpid()` 函数避免创建僵尸进程和孤儿进程。
- (l) 程序可以使用库函数与 Linux 操作系统通信。
- (m) Linux 操作系统通过信号与程序通信。
- (n) 当我们按下 Ctrl+C 时，内核会向我们的程序发送中断信号（SIGINT）。
- (o) 当我们使用 kill 命令时，终止信号（SIGTERM）会发送到程序。
- (p) 进程无法处理不可捕获的信号。
- (q) kill -SIGKILL 变体的 kill 命令会生成一个不可捕获的 SIGKILL 信号，该信号会终止进程。
- (r) 进程可以使用 `sigprocmask()` 函数阻塞一个信号或一组信号。
- (s) 当信号被解除阻塞时，被阻塞的信号会被传递给进程。
- (t) 当我们按下 Ctrl+Z 时，会生成 SIGSTOP 信号。
- (u) SIGSTOP 信号是不可捕获的信号。
- (v) 挂起的进程可以使用 fg 命令恢复。
- (w) 当进程恢复执行时，它会接收到 SIGCONT 信号。
- (x) 在 GTK 中，`g_signal_connect()` 函数可用于将函数与事件连接。

## 练习

### [A] 判断正误：

- (a) 我们可以修改 Linux 操作系统的内核。
- (b) 所有 Linux 发行版都包含相同的应用程序、库和安装脚本集合。
- (c) Linux 中的基本调度单位是文件。
- (d) exec() 库函数可用于创建新的子进程。
- (e) 调度进程是所有进程的父进程。
- (f) 有一组 fork() 和 exec() 函数可用，它们基本完成相同的工作，但有细微差别。
- (g) fork() 会将父进程的代码和数据完全复制到子进程中。

