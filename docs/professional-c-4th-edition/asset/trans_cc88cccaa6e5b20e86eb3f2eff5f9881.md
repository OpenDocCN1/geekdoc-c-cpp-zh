

直到队列中有项目。当一个项目被插入队列时，线程会醒来，处理该项目，然后再次进入休眠，等待下一个项目。假设你有以下队列：

```
queue<string> mQueue;
```

你需要确保在任何给定时间只有一个线程在修改这个队列。你可以使用互斥量来实现这一点：

```
mutex mMutex;
```

为了在添加项目时能够通知后台线程，你需要一个条件变量：

```
condition_variable mCondVar;
```

想要向队列添加项目的线程首先会获取互斥量上的锁，然后将项目添加到队列中，并通知后台线程。你可以调用 `notify_one()` 或 `notify_all()`（无论你当前是否持有锁；两者都有效）。

```
// Lock mutex and add entry to the queue.
unique_lock<mutex> lock(mMutex);
mQueue.push(entry);
// Notify condition variable to wake up thread.
mCondVar.notify_all();
```

后台线程在无限循环中等待通知，如下所示。注意使用接受谓词的 `wait()` 来正确处理虚假唤醒。该谓词检查队列中是否真的有内容。当 `wait()` 调用返回时，你可以确定队列中有内容。

```
unique_lock<mutex> lock(mMutex);
while (true) {
    // Wait for a notification.
    mCondVar.wait(lock, [this]{ return !mQueue.empty(); });
    // Condition variable is notified, so something is in the queue.
    // Process queue item...
}
```

本章末尾的章节“示例：多线程日志类”提供了一个完整示例，说明如何使用条件变量向其他线程发送通知。

C++ 标准还定义了一个名为 `std::notify_all_at_thread_exit(cond, lk)` 的辅助函数，其中 `cond` 是条件变量，`lk` 是 `unique_lock<mutex>` 实例。调用此函数的线程应该已经获取了锁 `lk`。当线程退出时，它会自动执行以下操作：

```
lk.unlock();
cond.notify_all();
```

注意：锁 lk 会保持锁定状态直到线程退出。因此，你需要确保这不会在你的代码中导致任何死锁，例如，由于锁顺序不正确。死锁在本章前面已讨论。

## FUTURES

如前所述，在本章中，使用 `std::thread` 启动一个计算单个结果的线程，在线程执行完毕后不容易获取计算结果。`std::thread` 的另一个问题是它如何处理异常等错误。如果线程抛出异常且该异常未被线程本身捕获，C++ 运行时会调用 `std::terminate()`，这通常会终止整个应用程序。

`future` 可用于更轻松地从线程中获取结果，并在线程之间传输异常，接收线程可以随意处理该异常。当然，最佳实践仍然是尽量在实际线程中处理异常，以防止异常离开线程。

`promise` 是线程存储其结果的地方。`future` 用于获取存储在 `promise` 中的结果的访问权。也就是说，`promise` 是结果的输入端，`future` 是结果的输出端。一旦在同一线程或另一线程中运行的函数计算出了想要返回的值，它就可以将该值放入 `promise` 中。然后可以通过 `future` 检索该值。你可以将此机制视为结果的线程间通信通道。

C++ 提供了一个标准的 `future`，称为 `std::future`。你可以从 `std::future` 中检索结果，如下所示。T 是计算结果的类型。

```cpp
future<T> myFuture = ...; // Is discussed later
T result = myFuture.get();
```

调用 `get()` 会检索结果并将其存储在变量 `result` 中。如果计算结果尚未完成，调用 `get()` 会阻塞，直到值可用为止。你只能在一个 `future` 上调用一次 `get()`。第二次调用的行为由标准定义为未定义。

如果你想避免阻塞，可以先询问 `future` 是否有可用结果：

```cpp
if (myFuture.wait_for(0)) { // Value is available
  T result = myFuture.get();
} else { // Value is not yet available
  ...
}
```

### std::promise 和 std::future

C++ 提供了 `std::promise` 类作为实现 promise 概念的一种方式。你可以在 promise 上调用 `set_value()` 来存储结果，或者调用 `set_exception()` 来在 promise 中存储异常。请注意，你只能在特定的 promise 上调用一次 `set_value()` 或 `set_exception()`。如果多次调用，将抛出 `std::future_error` 异常。

线程 A 启动另一个线程 B 来计算某个内容，可以创建一个 `std::promise` 并将其传递给启动的线程。请注意，`promise` 不能复制，但可以移动到线程中！线程 B 使用该 `promise` 来存储结果。在将 `promise` 移动到线程 B 之前，线程 A 在创建的 promise 上调用 get_future()，以便在 B 完成后能够访问结果。下面是一个简单示例：

```
void DoWork(promise<int> thePromise)
{
    // ... Do some work ...
    // And ultimately store the result in the promise.
    thePromise.set_value(42);
}

int main()
{
    // Create a promise to pass to the thread.
    promise<int> myPromise;
    // Get the future of the promise.
    auto theFuture = myPromise.get_future();
    // Create a thread and move the promise into it.
    thread theThread{ DoWork, std::move(myPromise) };

    // Do some more work...

    // Get the result.
    int result = theFuture.get();
    cout << "Result: " << result << endl;

    // Make sure to join the thread.
    theThread.join();
}
```

> 注意：此代码仅用于演示目的。它在新线程中启动计算，然后在 future 上调用 get()，该调用会阻塞直到结果计算完成。这听起来像是一个非常昂贵的函数调用。在实际应用中，你可以像之前讨论的那样，通过定期检查是否有可用结果（使用 wait_for()）来使用 futures，或者使用条件变量等同步机制。当结果尚未可用时，你可以在此期间做其他事情，而不是阻塞。

### std::packaged_task

与前一节中显式使用 `std::promise` 相比，`std::packaged_task` 使得使用 promise 更加容易。以下代码演示了这一点。它创建一个 packaged_task 来执行 CalculateSum()。通过调用 get_future() 从 packaged_task 中获取 future。启动一个线程，并将 packaged_task 移动到其中。packaged_task 不能复制！线程启动后，在检索到的 future 上调用 get() 以获取结果。这会阻塞直到结果可用。

请注意，CalculateSum() 不需要在任何类型的 promise 中显式存储任何内容。packaged_task 会自动创建一个 promise，自动将被调用函数（本例中为 CalculateSum()）的结果存储在 promise 中，并自动将函数抛出的任何异常存储在 promise 中。

```
int CalculateSum(int a, int b) { return a + b; }
```

```
int main()
{
 // Create a packaged task to run CalculateSum.
 packaged_task<int(int, int)> task(CalculateSum);
 // Get the future for the result of the packaged task.
 auto theFuture = task.get_future();
 // Create a thread, move the packaged task into it, and
 // execute the packaged task with the given arguments.
 thread theThread(std::move(task), 39, 3);
 // Do some more work...
 // Get the result.
 int result = theFuture.get();
 cout << result << endl;
 // Make sure to join the thread.
 theThread.join();
}
```

### std::async

如果你想让 C++ 运行时更多地控制是否创建线程来计算某个内容，可以使用 std::async()。它接受一个要执行的函数，并返回一个你可以用来检索结果的 future。async() 运行你的函数有两种方式：

- 在单独的线程中异步运行你的函数
- 在调用返回的 future 上调用 get() 时，在调用线程上同步运行你的函数

如果不带额外参数调用 async()，运行时会根据系统 CPU 核心数量以及已经进行的并发量等因素，自动选择上述两种方法之一。你可以通过指定策略参数来影响运行时的行为。

- launch::async：强制运行时在不同线程上异步执行函数。
- launch::deferred：强制运行时在调用 get() 时，在调用线程上同步执行函数。
- launch::async | launch::deferred：让运行时选择（= 默认行为）。

以下示例演示了 async() 的用法：

