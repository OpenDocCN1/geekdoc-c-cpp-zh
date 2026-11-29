
or:
static std::vector<std::string> staticData;

void foo()
{
    static std::once_flag oc;
    std::call_once(oc, []
    {
        staticData = initializeStaticData();
    });
}
...
```

正如你所见，传递给 call_once() 的第一个参数必须是相应的 once_flag。其余参数是可调用对象的常规参数：函数、成员函数、函数对象或 lambda，以及被调用函数的可选参数（参见第 4.4 节，第 54 页）。因此，多线程中使用的对象的延迟初始化可能如下所示：

```
class X {
private:
    mutable std::once_flag initDataFlag;
    void initData() const;
public:
    data getData() const {
        std::call_once(initDataFlag, &X::initData, this);
    }
    ...
}
```

原则上，你可以为同一个 once flag 调用不同的函数。作为第一个参数传递给 call_once() 的 once flag 确保传递的功能只执行一次。因此，如果第一次调用成功，那么使用同一个 once flag 的后续调用不会执行传递的功能，即使该功能不同。

由被调用功能引起的任何异常也会由 call_once() 抛出。在这种情况下，“第一次”调用被视为不成功，因此下一次 call_once() 可能仍会执行传递的功能。22

22 标准还规定，如果 once_flag 参数不再“有效”（即已销毁），call_once() 可能会抛出 std::system_error。然而，这一说法被认为是一个错误，因为传递一个已销毁的 once flag 要么不可能，要么会导致未定义行为。

## 18.6 条件变量

有时，不同线程执行的任务需要相互等待。因此，你有时出于访问相同数据以外的原因，需要同步并发操作。

现在，你可能会争辩说我们已经引入了这样的机制：Future（参见第 18.1 节，第 946 页）允许你阻塞，直到另一个线程提供数据或另一个线程完成。然而，一个 future 只能在两个线程之间传递一次数据。事实上，future 的主要目的是处理线程的返回值或异常。

在这里，我们介绍并讨论条件变量，它可以用于多次同步线程间数据流中的逻辑依赖。

### 18.6.1 条件变量的用途

第 18.5.1 节，第 997 页，介绍了一种天真的方法，让一个线程等待另一个线程，即使用类似就绪标志的东西，当一个线程为另一个线程准备或提供了某物时发出信号。这通常意味着等待线程轮询，以注意到其所需的数据或前提条件是否已到达：

```
bool readyFlag;
std::mutex readyFlagMutex;
// wait until readyFlag is true:
{
  std::unique_lock<std::mutex> ul(readyFlagMutex);
  while (!readyFlag) {
    ul.unlock();
    std::this_thread::yield(); // hint to reschedule to the next thread
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    ul.lock();
  } // release lock
}
```

然而，这种对满足条件的轮询通常不是一个好的解决方案。

或者正如 [Williams:C++Conc] 所指出的：

> 等待线程反复检查标志而消耗宝贵的处理时间，当它锁定互斥量时，设置就绪标志的线程被阻塞。……此外，很难把握好睡眠周期：检查之间睡眠时间太短，线程仍然浪费处理时间进行检查；睡眠时间太长，线程即使在等待的任务已完成后仍会继续睡眠，从而引入延迟。

更好的方法是使用条件变量，C++ 标准库在 <condition_variable> 中提供了条件变量。条件变量是一个线程可以用来唤醒一个或多个其他等待线程的变量。

原则上，条件变量的工作方式如下：

- 你必须同时包含 `<mutex>` 和 `<condition_variable>` 来声明互斥量和条件变量：

```
#include <mutex>
#include <condition_variable>

std::mutex readyMutex;
std::condition_variable readyCondVar;
```

- 发出条件满足信号的线程（或多个线程之一）必须调用 `readyCondVar.notify_one()`；// 通知一个等待线程
  - 或
  - `readyCondVar.notify_all()`；// 通知所有等待线程

- 任何等待条件的线程都必须调用
  `std::unique_lock<std::mutex> lck(readyMutex);`
  `std::condition_variable::wait(lck);`

因此，提供或准备某物的线程只需为条件变量调用 `notify_one()` 或 `notify_all()`，这对一个或所有等待线程来说就是唤醒的时刻。

到目前为止，很好。听起来很简单。但还有更多。首先，请注意，要等待条件变量，你需要一个互斥量和一个 unique_lock，在第 18.5.1 节，第 996 页中介绍过。lock_guard 不够，因为等待函数可能会锁定和解锁互斥量。

此外，条件变量一般来说可能会有所谓的虚假唤醒。也就是说，对条件变量的等待可能会在条件未被通知的情况下返回。引用 Anthony Williams 来自 [Williams::CondVar]：“虚假唤醒无法预测：从用户的角度来看，它们本质上是随机的。然而，当线程库无法可靠地确保等待线程不会错过通知时，它们通常会发生。由于错过的通知会使条件变量变得无用，线程库会唤醒等待中的线程，而不是冒这个风险。”

因此，唤醒不一定意味着所需条件现在成立。相反，唤醒后，你仍然需要一些代码来验证条件是否确实已到达。因此，例如，我们必须检查提供的数据是否真正可用，或者我们仍然需要类似就绪标志的东西。为了设置和查询这些提供的数据或就绪标志，我们可以使用同一个互斥量。

### 18.6.2 条件变量的第一个完整示例

以下代码是一个完整示例，演示如何使用条件变量：

```
// concurrency/condvar1.cpp

#include <condition_variable>
#include <mutex>
#include <future>
#include <iostream>

bool readyFlag;
std::mutex readyMutex;
std::condition_variable readyCondVar;

void thread1()
{
    // do something thread2 needs as preparation
    std::cout << "<return>" << std::endl;
    std::cin.get();

    // signal that thread1 has prepared a condition
    std::lock_guard<std::mutex> lg(readyMutex);
    readyFlag = true;
    // release lock
    readyCondVar.notify_one();
}

void thread2()
{
    // wait until thread1 is ready (readyFlag is true)
    {
        std::unique_lock<std::mutex> ul(readyMutex);
        readyCondVar.wait(ul, []{ return readyFlag; });
    } // release lock

    // do whatever shall happen after thread1 has prepared things
    std::cout << "done" << std::endl;
}

int main()
{
    auto f1 = std::async(std::launch::async, thread1);
    auto f2 = std::async(std::launch::async, thread2);
}
```

在包含必要的头文件后，我们需要三样东西来在线程之间通信：
- 要处理的数据对象或表示条件确实满足的标志（这里：readyFlag）
- 一个互斥量（这里：readyMutex）
- 一个条件变量（这里：readyCondVar）

提供线程 thread1() 锁定互斥量 readyMutex，更新条件（数据对象或就绪标志），解锁互斥量，并通知条件变量：

```
{
    std::lock_guard<std::mutex> lg(readyMutex);
    readyFlag = true;
} // release lock
readyCondVar.notify_one();
```

请注意，通知本身不必在锁的保护区域内。

等待（消费/处理）线程使用 unique_lock 锁定互斥量（第 18.5.1 节，第 996 页），在等待通知的同时检查条件，并释放锁：

```
{
    std::unique_lock<std::mutex> ul(readyMutex);
    readyCondVar.wait(ul, []{ return readyFlag; });
} // release lock
```

在这里，条件变量的 wait() 成员函数的用法如下：你将互斥量 readyMutex 的锁 ul 作为第一个参数传递，并将 lambda 作为可调用对象（参见第 4.4 节，第 54 页）作为第二个参数，用于双重检查条件。其效果是 wait() 在内部调用一个循环，直到传递的可调用对象返回 true。因此，代码的效果与以下代码相同，其中处理虚假唤醒所需的循环显式可见：

```
{
    std::unique_lock<std::mutex> ul(readyMutex);
    while (!readyFlag) {
        readyCondVar.wait(ul);
    }
} // release lock
```

再次请注意，你必须使用 unique_lock，不能在这里使用 lock_guard，因为 wait() 在内部会显式解锁和锁定互斥量。

你可以争辩说这是使用条件变量的一个糟糕示例，因为 future 可以用于阻塞直到某些数据到达。所以让我们展示第二个示例。

### 18.6.3 使用条件变量为多个线程实现队列

在这个示例中，三个线程将值推入队列，另外两个线程读取并处理：

```
// concurrency/condvar2.cpp
#include <condition_variable>
#include <mutex>
#include <future>
#include <thread>
#include <iostream>
#include <queue>
```

