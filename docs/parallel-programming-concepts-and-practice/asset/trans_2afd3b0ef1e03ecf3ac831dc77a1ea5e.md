

- 1. 等待线程必须使用与信号阶段相同的互斥量来获取 std::unique_lock。请注意，此处不能使用 std::lock_guard。

- 2. 在持有锁期间，使用上述条件变量调用 cv.wait()、cv.wait_for() 或 wait_until() 中的任意一个。锁会自动释放，以确保其他线程可以再次获取互斥量。

- 3. 在以下情况下：(i) 条件变量 cv 被通知，(ii) cv.wait() 或 cv.wait_for() 的超时过期，或 (iii) 发生虚假唤醒，线程将被唤醒，并重新获取锁。此时，我们需要检查全局共享状态是指示继续执行，还是再次等待（休眠）。

主线程发出信号唤醒的休眠线程的示例实现如清单 4.17 所示。首先，我们在第 12-14 行定义互斥量、条件变量和全局共享状态。随后，我们生成一个线程，该线程迭代探测全局变量 time_for_breakfast 是否为 true，随后进入休眠。因此，由于共享状态的值不正确，虚假唤醒将导致另一轮等待。请注意，如果我们借助闭包指定谓词（如第 29-30 行所示），可以避免循环。最后，我们在主线程中修改共享状态（第 42 行）并通知等待线程。

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <mutex> // std::mutex
#include <chrono> // std::this_thread::sleep_for
#include <condition_variable> // std::condition_variable

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {

std::mutex mutex;
std::condition_variable cv;
bool time_for_breakfast = false; // globally shared state

// to be called by thread
auto student = [&]() -> void {

{ // this is the scope of the lock
std::unique_lock<std::mutex> uniqueLock(mutex);

// check the globally shared state
while (!time_for_breakfast) {
// lock is released during wait
cv.wait(uniqueLock);
}

// alternatively, you can specify the
// predicate directly using a closure
// cv.wait(uniqueLock,
// [&](){ return time_for_breakfast; });
} // lock is finally released
std::cout << "Time to make some coffee!" << std::endl;
};
// create the waiting thread and wait for 2 s
std::thread my_thread(student);
std::this_thread::sleep_for(2s);

{
    // prepare the alarm clock
    std::lock_guard<std::mutex> lock_guard(mutex);
    time_for_breakfast = true;
} // here the lock is released

// ring the alarm clock
cv.notify_one();

// wait until breakfast is finished
my_thread.join();
}
```

清单 4.17：早晨向休眠的学生发出信号。

## 使用条件变量玩乒乓球

接下来，我们编写一个简单的程序，由两个线程组成，它们相互向命令行写入“ping”和“pong”。当线程 0 向 std::cout 写入“ping”时，线程 1 仍在休眠，等待线程 0 发出信号以执行“pong”。线程 0 写入“ping”后，会修改一个共享的二进制变量，指示程序处于“pong”状态，随后使用条件变量向线程 1 发出信号，最后进入休眠。上述过程以互换角色的方式重复，直到达到固定的迭代次数或遇到另一个用户定义的终止条件。为简单起见，我们忽略终止条件，让程序永久运行。

相应的代码如清单 4.18 所示。其结构非常简单：我们定义两个闭包，ping（第 16 行）和 pong（第 33 行），由两个独立线程执行（第 50–53 行）。指示程序处于 ping 阶段还是 pong 阶段的全局二进制状态编码在第 14 行的变量 is_ping 中。两个线程都在等待循环中使用 cv.wait 等待另一个线程执行其打印语句，并配合一个检查谓词的闭包（第 21 行和第 38 行）。请注意，在本示例中，通知被移至锁定作用域，以避免源代码中不必要的杂乱。

```
#include <iostream>    // std::cout
#include <thread>      // std::thread
#include <mutex>       // std::mutex
#include <chrono>      // std::this_thread::sleep_for
#include <condition_variable> // std::condition_variable

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {
std::mutex mutex;
std::condition_variable cv;

bool is_ping = true; // globally shared state

auto ping = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return is_ping;});

    // print "ping" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "ping" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

auto pong = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return !is_ping;});

    // print "pong" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "pong" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

std::thread ping_thread(ping);
std::thread pong_thread(pong);
ping_thread.join();
pong_thread.join();
}
```

清单 4.18：使用条件变量玩乒乓球。

## 使用 future 和 promise 进行一次性同步

当许多线程执行非平凡或重复的同步模式时，条件变量非常有用。后者的一个例子是我们的乒乓球应用程序，其中两个线程重复使用一个条件变量进行潜在的无限信号步骤。如果我们的目标仅像介绍性闹钟示例中那样一次性向一个或多个线程发送信号，那么定义条件变量、另一个独立的全局状态、对调用线程的通知，以及在锁定作用域中随后使用 cv.wait 进行探测的开销似乎有点过大。通过使用 future 和 promise，所谓的一次性同步场景的源代码量可以大幅减少。该技术最初由 Scott Meyers [4] 提出，利用 future f 及其对应的 promise p 的同步属性，如第 4.2 节所述。

为了展示这种方法的优势，我们重新实现本节开头的闹钟示例。通信模式的工作流程很简单：

- 1. 我们将任意类型的 future f（为简单起见假设为 std::future<void>）传递给模拟休眠学生的函数。

- 2. future f 在函数体开头立即通过调用 f.get() 进行访问。

- 3. 对应的 promise p 在主线程中通过 p.set_value() 写入任意值来完成。实际值无关紧要。

发出信号的主线程与休眠学生之间的同步是通过 f.get() 对 future 值的访问实现的，该访问会阻塞直到通过 p.set_value() 完成对应的 promise。所述方法的实现很简单，无需进一步解释。

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <future> // std::future
#include <chrono> // std::this_thread::sleep_for

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {
// create pair (future, promise)
std::promise<void> promise;
auto future = promise.get_future();

// to be called by thread
auto student = [&] () -> void {
future.get(); // blocks until fulfilling promise
std::cout << "Time to make coffee!" << std::endl;
};

// create the waiting thread and wait for 2s
std::thread my_thread(student);
std::this_thread::sleep_for(2s);

// ring the alarm clock
promise.set_value();
}
```

