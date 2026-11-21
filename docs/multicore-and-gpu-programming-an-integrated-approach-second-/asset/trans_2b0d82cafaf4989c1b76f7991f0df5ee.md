

## 使用 Qt 库进行高级多线程编程

### 本章你将学习：

- 了解 Qt 提供的高级线程管理设施。
- 使用 Qt 内置线程池减少线程构建的开销。
- 利用 map、reduce 和 filter 语义发挥多核 CPU 的性能。
- 探索多个关于部署和使用 `QtConcurrent` 设施的测试用例。

### 9.1 简介

Qt 库 1 是一个跨平台双许可库，支持 UI 开发、数据库连接、网络、XML 处理以及其他功能，并提供一组非常易于使用的类来管理线程。Qt 既作为开源库提供，也作为商业产品提供，供需要闭源开发的开发者使用。目前 Qt 运行在 Windows、MacOS X、Linux 以及一小部分嵌入式操作系统之上，在程序部署方面提供了显著的灵活性。

虽然 C++ 标准自 C++11 版本起最终纳入了线程支持，但 Qt 提供了更完整的实现以及更易于掌握的线程理念。一个额外的好处是，Qt 对线程的处理方式与 Java 非常接近，唯一的主要差异源于这两种语言处理数据分配的方式。例如，创建线程需要派生自 `QThread` 或 `QRunnable` 类的类的实例。这种面向对象的方法使得学习曲线更加平缓。

Qt 提供了信号量（`QMutex` 和 `QSemaphore`）、条件变量（`QWaitCondition`）以及一个完整的并发支持库所能提供的所有其他功能的实现。本章我们关注的是 Qt 提供的高级功能，即 `QThreadPool` 类和 `QtConcurrent` 模块。类似的功能最近已被添加到 C++17 STL 中。然而，由于 Qt 依赖继承而非模板，人们往往会得到不那么可怕的错误消息，使其成为一个更易于接近的工具包。就性能而言，STL 算法通常占优势，例如，Qt 顺序执行归约操作。当然，这一切都取决于所采用的设计，Qt 设施仍然可以产生出色的性能，正如后续案例研究所证明的那样。

本章不明确讨论 Qt 与其他软件平台的互操作性。然而，这不是问题，因为 Qt 可以通过适当构建 qmake 项目文件或 Makefile，与本书涵盖的所有工具结合使用，包括 C++11 线程、OpenMP、MPI、CUDA 和 OpenCL。前几章中涵盖的许多案例研究已经使用了 Qt，尽管不是为了其并发支持。

1 http://www.qt.io.

## 9.2 隐式线程创建

偶尔会出现这种情况：一个辅助任务需要执行，而无需创建线程对象、启动它，然后等待它完成的形式。Qt 通过 QtConcurrent 命名空间中的一组函数支持这种场景。语法如下：

```
#include <QtConcurrent>

extern void foo ();
...
QtConcurrent::run(foo);
```

当调用静态 QtConcurrent::run 函数时，会使用一个单独的线程来运行提供的函数。这看起来可能类似于 C++11 中的 async 调用，但有一个主要区别：线程是从一组预先分配的 Qt 管理线程池中获取的，以消除程序执行期间启动线程所关联的操作系统开销。QThreadPool 类负责此任务。

使用 QtConcurrent::run 有三个问题：

- 如何传递参数：由于在调用线程之前没有可初始化的对象，传递参数的技术是在函数引用之后将参数列为 QtConcurrent::run 方法的参数。这些参数在线程运行时被复制并依次传递给函数。这也防止函数修改原始参数，除非它们是按引用传递的。

- 如何检测线程何时完成：QtConcurrent::run 函数返回一个 QFuture 对象的引用，可用于检查执行状态，甚至阻塞直到对象完成。因此可以进行轮询和阻塞检查。QFuture 支持的一些最有用的方法是：

  - isStarted()：如果线程已开始执行，则返回 true。如果 QThreadPool 中没有可用线程，执行可能会延迟。
  - isRunning()：如果线程当前正在运行，则返回 true。
  - isFinished()：如果线程已完成提供函数的执行，则返回 true。

- **如何收集函数的结果：** QFuture 是一个类模板，还允许检索函数返回值。下面的示例说明了如何操作。

让我们考虑一个 MD5 哈希计算程序，它应该为每个指定为参数的文件打印出 16 字节的校验和。清单 9.1 的特点是每个 MD5 计算都并发运行：

清单 9.1：一个程序，通过为每个文件调用 Q 管理线程来计算作为参数传递给它的每个文件的 MD5 哈希。

```
// File : md5Ex/md5Ex.cpp

#include "md5.h"
#include <QtConcurrentRun>
#include <QFuture>

int main(int argc, char *argv[])
{
    int N = argc - 1;
    QFuture < string > f[N];
    char *buffers[N];
    // scan all the filenames supplied
    for (int i = 0; i < N; i++)
    {
        buffers[i] = 0;
        FILE *fin;
        fin = fopen(argv[i + 1], "r");
        if (fin != 0) // if the file exists
        {
            fseek(fin, 0, SEEK_END);
            int fileSize = ftell(fin); // find out the size
            fseek(fin, 0, SEEK_SET);

            buffers[i] = new char[fileSize + 1]; // allocate enough memory
            fread(buffers[i], fileSize, 1, fin); // read all of it in memory
            buffers[i][fileSize + 1] = 0; // terminate by 0 as md5() expects a string
            fclose(fin);
            string s(buffers[i]);
            f[i] = QtConcurrent::run(md5, move(s)); // calculate the MD5 hash in another thread
        }
    }
    for (int i = 0; i < N; i++)
    {
    if (buffers[i] == 0)     // if file existed
    {
    f[i].waitForFinished(); // wait for the calculation to complete
    cout << argv[i + 1] << ": " << f[i].result() << endl;
    delete[] buffers[i];      // cleanup the buffer
    return 0;
    }
    }
```

上述程序的关键点是：

- 第 30 行使用的 md5 函数由基于参考 C 实现的公开可用 MD5 源代码库提供。完整代码在本书的补充材料中提供。
- 命令行中提供的文件名数量 N 在第 9 行检索。随后用于分配 QFuture<QString> 对象数组（第 10 行）以访问每个单独线程运行的结果。
- 每个文件在处理前都加载到内存中。指针缓冲区数组（在第 11 行声明）引用所使用的各个块。
- 每个文件的大小（在第 21-23 行确定）用于为其内容分配空间（第 25 行）并一次性读取（第 26 行）。每个块都以零终止（第 27 行）。应注意，该程序对二进制文件不会产生正确的输出，因为 md5 函数是为处理 string 类型数据而编码的。
- 第 30 行用于请求由单独线程执行 md5 函数。这将发生的确切时间未知，取决于空闲线程的可用性。
- 主线程使用第 34-40 行的循环等待每个运行完成（第 37 行），打印从 QFuture 对象检索到的 16 字符长字符串（第 38 行），并释放文件内容占用的内存。

取决于所使用的 Qt 版本，可能需要将类似以下的行添加到 .pro 文件中，以便使用 QtConcurrent 设施的程序成功编译：

```
INCLUDEPATH += /usr/include/x86_64-linux-gnu/qt5/QtConcurrent
LIBS += -lQt5Concurrent
```

这完全取决于操作系统采用的目录结构，并且这可能会随版本发布而变化。使用 Qt 感知的 IDE，例如 QtCreator，可以减轻正确设置项目文件所带来的麻烦。

## 9.3 Qt 的线程池

如前一节所述，Qt 维护一个随时可用的线程池，无需操作系统分配和初始化新的线程实体。虽然

