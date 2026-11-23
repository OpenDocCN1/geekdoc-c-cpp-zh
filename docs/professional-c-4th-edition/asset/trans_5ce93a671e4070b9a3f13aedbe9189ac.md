

void processingFunction()
{
    // Make sure the shared resources are initialized.
    call_once(gOnceFlag, initializeSharedResources);

    // ... Do some work, including using the shared resources
    cout << "Processing" << endl;
}

int main()
{
    // Launch 3 threads.
    vector<thread> threads(3);
    for (auto& t : threads)
        t = thread{ processingFunction };

    // Join on all threads
    for (auto& t : threads) {
        t.join();
    }
}

此代码的输出如下：

共享资源已初始化。
处理中
处理中
处理中

当然，在本示例中，你可以在启动线程之前于 main() 函数开头调用一次 initializeSharedResources()；然而，那样就无法演示 call_once() 的用法。

## 使用互斥对象的示例

以下各节将介绍如何使用互斥对象来同步多个线程的几个示例。

## 向流进行线程安全写入

本章前面在“线程”部分中，有一个名为 Counter 的类示例。该示例提到，C++ 流默认是数据竞争自由的，但多个线程的输出可能会交错。为了解决这个交错问题，你可以使用互斥对象来确保同一时间只有一个线程在读取/写入流对象。

以下示例同步了 Counter 类中对 cout 的所有访问。为此，添加了一个静态互斥对象。它应该是静态的，因为类的所有实例都应使用同一个互斥实例。在写入 cout 之前，lock_guard 用于获取互斥锁。与早期版本相比的更改以**粗体**显示。

```
class Counter
{
    public:
    Counter(int id, int numIterations)
        : mId(id), mNumIterations(numIterations)
    {
    }

    void operator()() const
    {
        for (int i = 0; i < mNumIterations; ++i) {
            lock_guard<mutex> lock(sMutex);
            cout << "Counter " << mId << " has value " << i << endl;
        }
    }

private:
    int mId;
    int mNumIterations;
    static mutex sMutex;
};

mutex Counter::sMutex;
```

此代码在 for 循环的每次迭代中都会创建一个 lock_guard 实例。建议尽可能限制锁被持有的时间；否则，你会阻塞其他线程太久。例如，如果在 for 循环之前只创建一次 lock_guard 实例，那么基本上就会失去此代码中的所有多线程，因为一个线程会在其 for 循环的整个持续时间内持有锁，而所有其他线程都会等待该锁被释放。

## 使用定时锁

以下示例演示如何使用定时互斥锁。它与之前的 Counter 类相同，但这次它将 timed_mutex 与 unique_lock 结合使用。向 unique_lock 构造函数提供了 200 毫秒的相对时间，导致它尝试获取锁 200 毫秒。如果在此超时间隔内无法获取锁，则构造函数返回。之后，你可以检查是否已获取锁。你可以通过对 lock 变量使用 if 语句来做到这一点，因为 unique_lock 定义了一个 bool 转换运算符。超时是使用 chrono 库指定的，该库将在第 20 章中讨论。

```
class Counter
{
public:
    Counter(int id, int numIterations)
        : mId(id), mNumIterations(numIterations)
        {}

    void operator()() const
    {
        for (int i = 0; i < mNumIterations; ++i) {
            unique_lock lock(timedMutex, 200ms);
            if (lock) {
                cout << "Counter " << mId << " has value " << i << endl;
            }
            else {
                // Lock not acquired in 200ms, skip output.
            }
        }
    }
private:
    int mId;
    int mNumIterations;
    static timed_mutex sTimedMutex;
};

timed_mutex Counter::sTimedMutex;
```

## 双重检查锁定

双重检查锁定模式实际上是一种反模式，你应该避免使用！这里展示它是因为你可能在现有代码库中遇到它。双重检查锁定模式的想法是尝试避免使用互斥对象。这是一种试图编写比使用互斥对象更高效代码的不成熟尝试。当你尝试使其比即将展示的示例更快时，它可能会出错，例如，使用放宽原子（不再进一步讨论）、使用常规布尔值而不是 atomic<bool> 等等。该模式对数据竞争敏感，并且很难正确实现。讽刺的是，使用 call_once() 实际上会更快，而使用魔法静态变量¹（如果适用）会比那更快。

> 警告 避免使用双重检查锁定模式！改用其他机制，例如简单锁、原子变量、call_once()、魔法静态变量等等。

例如，双重检查锁定可用于确保资源仅初始化一次。以下示例展示了如何实现这一点。之所以称为双重检查锁定模式，是因为它检查 gInitialized 变量的值两次：一次是在获取锁之前，另一次是在获取锁之后立即检查。第一次 gInitialized 检查用于在不需要时避免获取锁。第二次检查是为了确保在第一次 gInitialized 检查和获取锁之间，没有其他线程执行初始化。

```
void initializeSharedResources()
{
    // ... Initialize shared resources to be used by multiple threads.
    cout << "Shared resources initialized." << endl;
}
```

```
atomic<bool> gInitialized(false);
mutex gMutex;
```

```
void processingFunction()
{
 if (!gInitialized) {
   unique_lock lock(gMutex);
   if (!gInitialized) {
     initializeSharedResources();
     gInitialized = true;
   }
 }
 cout << "OK" << endl;
}
```

```
int main()
{
 vector<thread> threads;
 for (int i = 0; i < 5; ++i) {
   threads.push_back(thread{ processingFunction });
 }
 for (auto& t : threads) {
   t.join();
 }
}
```

输出清楚地表明，只有一个线程初始化了共享资源：

```
Shared resources initialized.
OK
OK
OK
OK
OK
OK
```

> 注意 对于本示例，建议使用本章前面演示过的 call_once()，而不是双重检查锁定！

## 条件变量

条件变量允许一个线程阻塞，直到另一个线程设置某个条件，或者直到系统时间达到指定时间。这些变量允许显式的线程间通信。如果你熟悉使用 Win32 API 进行多线程编程，可以将条件变量与 Windows 中的事件对象进行比较。

有两种条件变量可用，两者都定义在 <condition_variable> 头文件中。

- std::condition_variable：一种只能在 unique_lock<mutex> 上等待的条件变量，根据 C++ 标准，这在某些平台上可实现最大效率。

- std::condition_variable_any：一种可以在任何类型的对象上等待的条件变量，包括自定义锁类型。

condition_variable 支持以下方法：

- `notify_one();`

此方法会唤醒等待此条件变量的一个线程。这类似于 Windows 中的自动重置事件。

- `notify_all();`

此方法会唤醒等待此条件变量的所有线程。

- `wait(unique_lock<mutex>& lk);`

调用 `wait()` 的线程应该已经对 `lk` 获取了锁。调用 `wait()` 的效果是它会原子性地调用 `lk.unlock()` 然后阻塞线程，等待通知。当线程被另一个线程中的 `notify_one()` 或 `notify_all()` 调用解除阻塞时，函数会再次调用 `lk.lock()`，可能会阻塞直到获取锁，然后返回。

- `wait_for(unique_lock<mutex>& lk, const chrono::duration<Rep, Period>& rel_time);`

此方法与 `wait()` 类似，只不过线程会在 `notify_one()` 调用、`notify_all()` 调用或给定超时过期时解除阻塞。

- `wait_until(unique_lock<mutex>& lk, const chrono::time_point<Clock, Duration>& abs_time);`

此方法与 `wait()` 类似，只不过线程会在 `notify_one()` 调用、`notify_all()` 调用或系统时间超过给定绝对时间时解除阻塞。

还有 `wait()`、`wait_for()` 和 `wait_until()` 的版本接受额外的谓词参数。例如，接受额外谓词的 `wait()` 版本等效于以下内容：

```
while (!predicate())
    wait(lk);
```

`condition_variable_any` 类支持与 `condition_variable` 相同的方法，只不过它接受任何类型的锁类，而不仅仅是 `unique_lock<mutex>`。使用的锁类应具有 `lock()` 和 `unlock()` 方法。

## 虚假唤醒

等待条件变量的线程可以在另一个线程调用 `notify_one()` 或 `notify_all()`、出现相对超时，或系统时间达到某个时间时唤醒。但是，它们也可能 _虚假地_ 唤醒。这意味着即使没有其他线程调用任何通知方法，且尚未达到任何超时，线程也可能会唤醒。因此，当线程在条件变量上等待并醒来时，它需要检查自己为什么醒来。检查这一点的一种方法是使用接受谓词的 `wait()` 版本，如以下示例所示。

## 使用条件变量

例如，条件变量可用于后台线程处理队列中的项目。你可以定义一个队列，向其中插入待处理的项目。后台线程等待

