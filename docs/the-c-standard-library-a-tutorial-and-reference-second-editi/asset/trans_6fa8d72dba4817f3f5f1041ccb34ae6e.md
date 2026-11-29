

```
// do something while task has not finished (might never happen!)
while (f.wait_for(chrono::seconds(0)) != future_status::ready) {
    ...
}
```

不过要注意，这样的循环可能永远不会结束，例如，在单线程环境中，该调用会被推迟直到调用 `get()` 为止。因此，你要么应当将 `std::launch::async` 启动策略作为第一个参数传递给 `async()`，要么应当显式检查 `wait_for()` 是否返回 `std::future_status::deferred`：

```
// check whether task was deferred:
if (f.wait_for(chrono::seconds(0)) != future_status::deferred) {
    // do something while task has not finished
    while (f.wait_for(chrono::seconds(0)) != future_status::ready) {
        ...
    }
}
...
auto r = f.get(); // force execution of task and wait for result (or exception)
```

这里出现死循环的另一个原因可能是，执行循环的线程占用了处理器，而其他线程没有机会使线程就绪。这会显著降低程序的运行速度。最快的修复方法是在循环中调用 `yield()`（参见第 18.3.7 节，第 981 页）：

```
std::this_thread::yield(); // hint to reschedule to the next thread
```

和/或休眠一小段时间。

有关可作为参数传递给 `wait_for()` 和 `wait_until()` 的持续时间和时间点的详细信息，请参见第 5.7 节，第 143 页。请注意，在处理系统时间调整时，`wait_for()` 和 `wait_until()` 通常会有所不同（详情请参见第 5.7.5 节，第 160 页）。

### 18.1.2 等待两个任务的示例

这个第三个程序演示了刚才提到的一些功能：

```
// concurrency/async3.cpp
#include <future>
#include <thread>
#include <chrono>
#include <random>
#include <iostream>
#include <exception>
using namespace std;
void doSomething (char c)
{
// random-number generator (use c as seed to get different sequences)
default_random_engine dre(c);
uniform_int_distribution<int> id(10,1000);

// loop to print character after a random period of time
for (int i=0; i<10; ++i) {
    this_thread::sleep_for(chrono::milliseconds(id(dre)));
    cout.put(c).flush();
}
}

int main()
{
    cout << "starting 2 operations asynchronously" << endl;

    // start two loops in the background printing characters . or +
    auto f1 = async([]{ doSomething('.'); });
    auto f2 = async([]{ doSomething('+'); });

    // if at least one of the background tasks is running
    if (f1.wait_for(chrono::seconds(0)) == future_status::deferred ||
    f2.wait_for(chrono::seconds(0)) == future_status::deferred) {
    // poll until at least one of the loops finished
    while (f1.wait_for(chrono::seconds(0)) != future_status::ready &&
    f2.wait_for(chrono::seconds(0)) != future_status::ready) {
        ...;
        this_thread::yield(); // hint to reschedule to the next thread
    }
    }

    cout.put('\n').flush();

    // wait for all loops to be finished and process any exception
    try {
    f1.get();
    f2.get();
    }
    catch (const exception& e) {
    cout << "\nEXCEPTION: " << e.what() << endl;
    }

    cout << "\ndone" << endl;
}
```

同样，我们有一个 doSomething() 操作，它会不时打印作为参数传递的字符（参见第 18.1.1 节，第 948 页）。

现在，使用 async()，我们在后台启动 doSomething() 两次，使用相应随机数序列生成的不同延迟打印两个不同的字符：

```
auto f1 = std::async([]{ doSomething('.'); });
auto f2 = std::async([]{ doSomething('+'); });
```

同样，在多线程环境中，现在会有两个操作同时运行，不时打印不同的字符。

接下来，我们“轮询”以查看两个操作中是否有一个已完成。

```
while (f1.wait_for(chrono::seconds(0)) != future_status::ready &&
       f2.wait_for(chrono::seconds(0)) != future_status::ready) {
   ...
   this_thread::yield(); // hint to reschedule to the next thread
}
```

但是，因为如果在调用 async() 时没有任何任务在后台启动，这个循环将永远不会结束，所以我们首先必须检查至少有一个操作没有被推迟：

```
if (f1.wait_for(chrono::seconds(0)) != future_status::deferred ||
    f2.wait_for(chrono::seconds(0)) != future_status::deferred) {
   ...
}
```

或者，我们可以使用 std::launch::async 启动策略调用 async()。

当至少有一个后台操作完成或它们都未启动时，我们写入一个换行符，然后等待两个循环结束：

```
f1.get();
f2.get();
```

我们在此处使用 get() 来处理可能发生的任何异常。

在多线程环境中，程序可能会产生例如以下输出：

```
starting 2 operations asynchronously
++...+.+...+.+++
.
done
```

请注意，关于 +、. 和换行符这三个字符的顺序，没有任何保证。第一个字符通常是一个点，因为这是第一个操作的输出——因此启动得稍微早一些——但如你在此处所见，+ 也可能先出现。字符 . 和 + 可能会混合，但这也不保证。事实上，如果你移除 sleep_for() 语句（该语句强制在每次打印传递的字符之间延迟），第一个循环会在第一次上下文切换到另一个线程之前完成，因此输出更有可能变成：

```
starting 2 operations asynchronously
..................++++++++++
done
```

7 如果在循环内不做任何有用的工作，这将只是忙等，这意味着该问题最好使用条件变量来解决（参见第 18.6.1 节，第 1003 页）。

```
starting 2 operations asynchronously
..................++++++++++
done
```

如果环境不支持多线程，也会产生此输出，因为在这种情况下，doSomething() 的两次调用将与 get() 的调用同步执行。

另外，不清楚换行符何时打印。如果两个后台任务的执行都被推迟到调用 get() 时，这可能会在任何其他字符被写入之前发生。然后，推迟的任务将一个接一个地被调用：

```
starting 2 operations asynchronously
..................++++++++++
done
```

我们唯一知道的是，在某个循环完成之前不会打印换行符。甚至不能保证换行符紧跟在某个序列的最后一个字符之后，因为可能需要一些时间才能将某个循环的结束记录在相应的 future 对象中并评估此记录的状态（请注意，这不是实时处理）。因此，你可能会得到这样的输出：在最后一个点之后、换行符之前写入几个 + 字符：

```
starting 2 operations asynchronously
...+...+...+...+...
+++
done
```

### 传递参数

前一个示例演示了向后台任务传递参数的一种方法：你只需使用一个 lambda（参见第 3.11.0 节，第 28 页），它调用后台功能：

```
auto f1 = std::async([]{ doSomething('.'); });
```

当然，你也可以传递在 async() 语句之前就存在的参数。像往常一样，你可以按值或按引用传递它们：

```
char c = '.';
auto f = std::async([=]{ // can access objects in scope by value
doSomething(c); // pass copy of c to doSomething()
});
```

通过将捕获定义为 [=]，你将 c 的副本和所有其他可见对象传递给 lambda，因此在 lambda 内部，你可以将 c 的此副本传递给 doSomething()。

但是，还有其他方法可以向 async() 传递参数，因为 async() 为可调用对象提供了常规接口（参见第 4.4 节，第 54 页）。例如，如果你将函数指针作为第一个参数传递给 async()，你可以传递多个其他参数，这些参数将作为参数传递给被调用的函数：

```
char c = '?';
auto f = std::async(doSomething, c); // call doSomething(c) asynchronously
```

你也可以按引用传递参数，但这样做的风险是，传递的值在后台任务甚至开始之前就变得无效。这既适用于 lambda，也适用于直接调用的函数：

```
char c = '?';
auto f = std::async([]{ doSomething(c); }); // risky!
```

```
char c = '?';
auto f = std::async(doSomething, std::ref(c)); // risky!
```

如果你控制所传递参数的生命周期，使其超过后台任务，那么你可以这样做。例如：

```
void doSomething (const char& c); // pass character by reference
...
char c = '?';
auto f = std::async([]{ doSomething(c); }); // pass c by reference
...
f.get(); // needs lifetime of c until here
```

但要小心：如果你按引用传递参数以便从单独的线程修改它们，很容易导致未定义行为。请考虑以下示例：在尝试在后台启动打印字符的输出循环后，你切换了要打印的字符：

```
void doSomething (const char& c); // pass character by reference
...
char c = '?';
auto f = std::async([]{ doSomething(c); }); // pass c by reference
...
c = '_'; // switch output of doSomething() to underscores, if it still runs
f.get(); // needs lifetime of c until here
```

首先，在此处 doSomething() 中访问 c 的顺序是未定义的。因此，输出字符的切换可能发生在输出循环之前、中间或之后。更糟的是，因为我们在一个线程中修改 c，而另一个线程读取 c，这是对同一对象的非同步并发访问（即所谓的数据竞争，参见第 18.4.1 节，第 982 页），除非你使用互斥量（参见第 18.5 节，第 989 页）或原子类型（参见第 18.7 节，第 1012 页）来保护并发访问，否则这会导致未定义行为。

因此，让我明确一下：如果你开始使用 async()，你应该按值传递处理所传递功能所需的所有对象，以便 async() 仅使用局部副本。如果复制开销太大，请确保对象作为常量引用传递，并且不使用 mutable。在任何其他情况下，请阅读第 18.4 节，第 982 页，并确保你理解你的方法的含义。

你也可以将成员函数指针传递给 async()。在这种情况下，成员函数之后的第一个参数必须是对调用该成员函数的对象的引用或指针：

