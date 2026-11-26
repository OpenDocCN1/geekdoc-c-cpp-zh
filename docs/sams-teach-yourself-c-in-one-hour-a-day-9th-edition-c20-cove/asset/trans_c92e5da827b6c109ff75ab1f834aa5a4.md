

## 提示

请记得显式启用受支持的 C++20 特性。使用 g++ 或 clang++ 时，在命令行中添加 -std=c++20。MSVC 用户可以通过“项目属性”下的“C++ 语言标准”选项启用 /std:c++20。

## 输入

## 清单 30.1 使用 std::jthread 的简单多线程应用程序

```
#include <thread>
#include <stop_token>
#include <iostream>
using namespace std;

void ThreadFunction(std::stop_token stopSoon)
{
    while (true)
    {
        cout << "Worker thread: Hello!\n";
        std::this_thread::sleep_for(1s);
        if (stopSoon.stop_requested())
        {
            cout << "Worker thread: asked to end, bye\n";
            break;
        }
    }
}

int main()
{
    cout << "Main thread: Starting a worker thread\n";
    // Construct a thread object (it starts execution too)
    jthread thSayHello(ThreadFunction);
    // pause the main thread for 5 seconds
    this_thread::sleep_for(5s);
    cout << "Main thread: Sending a stop request to worker\n";
    // send a stop "request" to child thread (not a kill)
    thSayHello.request_stop();
    if (thSayHello.joinable())
    {
        cout << "Main thread: Waiting on worker to end\n";
        thSayHello.join(); // waiting on thread to end
        cout << "Main thread: wait has ended. Exiting now\n";
    }

    return 0;
}
```

## 输出

Main thread: Starting a worker thread
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Main thread: Sending a stop request to worker
Main thread: Waiting on worker to end
Worker thread: asked to end, bye
Main thread: wait has ended. Exiting now

## 分析

本示例中的程序包含两部分：main() 和 ThreadFunction()。main() 执行应用程序的主线程。它实例化一个工作线程，并行执行 ThreadFunction()。ThreadFunction() 定义在第 5 至 18 行，除了每秒在屏幕上输出 worker thread: Hello! 之外什么也不做。它被编程为一直这样做，直到收到停止信号，形式为 std::stop_token stop_requested()。主线程在第 25 行触发工作线程的执行，其中 ThreadFunction 作为参数传递给线程的构造函数。

在第 32 行，主线程发送请求工作线程结束的信号。如果 ThreadFunction() 选择在第 12 行不处理停止令牌，则该请求被忽略。如果 joinable() 方法是从同一线程对象调用的，则返回 false。它有助于确保线程不会对自身使用 join()。出于演示目的，主线程在第 34 行对工作线程对象查询 joinable() 方法，尽管在本简单程序中 joinable() 肯定会返回 true。让 main() 等待工作线程的实际操作在第 37 行执行，使用 join()。

显然，这是一个非常简单的应用程序，演示了实例化线程并等待它的基础知识。实际应用程序包括在线程之间共享数据，因此伴随着确保数据完整性的额外挑战。

## 线程如何交换数据？

线程可以共享变量。线程可以访问全局放置的数据。可以创建一个带有指向共享对象（`struct` 或 `class`）的指针的线程，该对象中包含数据，如图 30.1 所示。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_731_0.png)

图 30.1 工作线程和用户界面线程共享数据。

不同线程可以通过访问或写入存储在所有线程都可访问的内存位置（因此是共享的）的数据来进行通信。在之前提到的磁盘碎片整理器示例中，工作线程知道进度，而用户界面线程需要被告知进度，工作线程可以不断将进度（以百分比表示）存储为整数，供用户界面线程用于显示进度。

不过，这是一个简单的情况：一个线程创建信息，另一个线程消费它。如果多个线程向同一位置写入和读取，会发生什么？有些线程可能会开始读取数据，而其他线程尚未完成写入。所涉及数据的完整性将受到破坏。这就是为什么我们需要线程同步。

## 使用互斥量和信号量同步线程

线程是操作系统级实体，用于同步它们的对象也由操作系统提供。大多数操作系统都提供信号量和互斥量来执行线程同步活动。

您使用互斥量（即互斥同步对象）来确保一次只有一个线程可以访问一段代码。换句话说，互斥量用于括起一段代码，其中一个线程必须等待当前正在执行该代码的另一个线程完成并释放互斥量。下一个线程获取互斥量，完成其工作，然后释放它。

C++ 在类 `std::mutex` 中为您提供互斥量的实现，该类可通过头文件 `<mutex>` 使用。

通过使用 _信号量_，您可以控制执行一段代码的线程数量。一次只允许一个线程访问的信号量也称为 _二进制信号量_。

## C++20 协程

C++20 引入协程作为一种替代方案，有助于实现高效的线程同步。协程是可以暂停的函数；也就是说，它们的执行可以被挂起并在合适的时候重新启动。使它们区别于常规函数的另一点是，它们不使用堆栈。当被挂起时，协程在堆栈外（例如，堆或自由存储区）存储可靠恢复所需的状态。

## 摘要

多线程并非在每个场景中都是必需的，使用它的决定必须谨慎做出，同时将应用程序的目标放在视角中。编程多线程应用程序需要耐心和彻底性。本课让您熟悉与多线程相关的关键术语，以便您可以在在线资源的帮助下，通过实践继续学习。

## 问答

**Q. 我对我的应用程序的性能非常满意。我还应该实现多线程功能吗？**

**A. 完全不需要。** 多线程并非每个应用程序都需要。只有需要并发执行任务或并行服务许多用户的应用程序才需要多线程。

## 研习

研习包含练习，帮助您巩固对所学内容的理解。在查看附录 E 中的答案之前，请尝试完成练习。

## 练习

- 1. 如果主线程没有使用 `join()`，清单 30.1 中的工作线程会发生什么？

## 第 31 课。C++20 模块和 C++23

您现在已熟悉 C++ 编程。您已学习现代化语言的最近新增内容：lambda 表达式、自动类型推导、范围、视图和适配器，仅举几例。我们现在将讨论模块，该功能已在 C++20 标准中引入，但在撰写本文时，尚未被流行编译器一致支持。在结束本课之前，我们还将简要讨论 C++23 预计带来的修订内容。

在本课中，您将学习

- 即将取代头文件的 C++20 模块
- C++23 中预期的新功能
- 超越本书提升您的 C++ 技能

## 模块

模块是对最原始但又非常成熟的 C++ 功能之一：头文件的改进。到目前为止，您无疑熟悉诸如

```
#include<header>
```

的语法。

例如：

```
#include<iostream>
```

## #include<header> 的问题

#include<header> 是从 C 继承的遗留指令。该指令由预处理器执行，并在声明包含的代码点插入 <header> 的全部内容。当包含多个头文件时，预处理器会按插入顺序逐行插入文本内容。头文件通常包含其他头文件，预处理器只是增加了编译器的负担。这种作为编译前置的简单包含逻辑会带来一系列问题：

- 它不智能，多个头文件中常见的工件会被重复包含。
- 它会导致代码膨胀，因为与正在编译的程序无关的代码也会被包含并由编译器评估。
- 它会显著减慢编译时间，并增加因重复工件定义导致错误的概率。
- 包含顺序很重要，因为其他预处理器指令（如带有 #ifdef 和 #ifndef 的 #define MACRO）会影响要编译的代码。

## C++20 模块

