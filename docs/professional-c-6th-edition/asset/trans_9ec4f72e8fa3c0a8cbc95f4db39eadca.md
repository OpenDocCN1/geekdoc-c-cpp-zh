

以下示例演示如何使用通用 lock() 函数。process() 函数首先创建两个锁，每个互斥量一个，并将 std::defer_lock_t 的实例作为第二个参数传递，以告知 unique_lock 在构造期间不获取锁。然后对 std::lock() 的调用会在没有死锁风险的情况下获取两个锁。

```cpp
mutex mtx1;
mutex mtx2;

void process()
{
    unique_lock lock1 { mtx1, defer_lock };
    unique_lock lock2 { mtx2, defer_lock };
    lock(lock1, lock2);
    // Locks acquired.

} // Locks automatically released.
```

## scoped_lock

std::scoped_lock 定义于 <mutex> 中，与 lock_guard 类似，只不过它接受可变数量的互斥量。这大大简化了获取多个锁的操作。例如，上一节中 process() 函数的示例可以使用 scoped_lock 重写如下：

```cpp
mutex m1;
mutex m2;

void process()
{
    scoped_lock locks { m1, m2 }; // Uses class template argument deduction, CTAD.
    // Locks acquired.

} // Locks automatically released.
```

> 注意 scoped_lock 简化了获取多个锁的操作，因为你不需要担心以正确顺序获取它们。

scoped_lock 是一个可变参数类模板，能够锁定任意数量的互斥量。假设你有一个带有互斥量的 std::array，并且需要一次性对所有这些互斥量获取锁。为了简化此操作，你可以编写一个辅助可变参数函数模板，并配合使用 std::index_sequence 和 make_index_sequence（这两者均在第 26 章中介绍）。以下是一个示例：

```cpp
// Helper function to create the actual scoped_lock instance.
template <size_t N, size_t... Is>
auto make_scoped_lock(array<mutex, N>& mutexes, index_sequence<Is...>)
{
    return scoped_lock { mutexes[Is]... };
}
```

```cpp
// Helper function to make it easy to use.
template <size_t N>
auto make_scoped_lock(array<mutex, N>& mutexes)
{
    return make_scoped_lock(mutexes, make_index_sequence<N>{});
}

int main()
{
    array<mutex, 4> mutexes;
    auto lockAll { make_scoped_lock(mutexes) };
}
```

## std::call_once

你可以将 std::call_once() 与 std::once_flag 配合使用，以确保某个函数或成员函数被调用恰好一次，无论有多少个线程尝试使用相同的 once_flag 调用 call_once()。只有一个 call_once() 调用实际会执行给定的函数。如果给定的函数没有抛出任何异常，则此调用称为有效的 call_once() 调用。如果给定的函数抛出异常，则异常会传播回调用者，并选择另一个调用者来执行该函数。特定 once_flag 实例上的有效调用会在同一 once_flag 上的所有其他 call_once() 调用之前完成。其他在相同 once_flag 上调用 call_once() 的线程会阻塞，直到有效调用完成。图 27.4 通过三个线程说明了这一点。线程 1 执行有效的 call_once() 调用，线程 2 阻塞直到有效调用完成，而线程 3 不会阻塞，因为线程 1 的有效调用已经完成。

![](img/1e3dba313b3eae12647163eeefc3f762_1065_0.png)

以下示例演示了 call_once() 的用法。该示例启动三个运行 processingFunction() 的线程，这些线程使用一些共享资源。这些共享资源通过调用 initializeSharedResources() 一次来初始化。为了实现此目的，每个线程都使用全局 once_flag 调用 call_once()。结果是只有一个线程有效执行 initializeSharedResources()，且恰好执行一次。在此 call_once() 调用进行期间，其他线程会阻塞，直到 initializeSharedResources() 返回。

```cpp
once_flag gOnceFlag;

void initializeSharedResources()
{
    // ... Initialize shared resources to be used by multiple threads.
    println("Shared resources initialized.");
}
```

```cpp
void processingFunction()
{
    // Make sure the shared resources are initialized.
    call_once(gOnceFlag, initializeSharedResources);

    // ... Do some work, including using the shared resources
    printf("Processing");
}
```

```cpp
int main()
{
    // Launch 3 threads.
    vector<jthread> threads(3);
    for (auto& t : threads) {
        t = jthread { processingFunction };
    }
    // No need to manually call join(), as we are using jthread.
}
```

此代码的输出如下：

```
Shared resources initialized.
Processing
Processing
Processing
```

当然，在此示例中，你可以在启动线程之前于 main() 函数开头调用一次 initializeSharedResources()；然而，这无法演示 call_once() 的用法。

## 使用互斥量的示例

以下各节提供几个示例，说明如何使用互斥量来同步多个线程。

### 向流进行线程安全写入

本章前面在“线程”部分中，有一个名为 Counter 的类的示例。该示例提到，C++ 流（例如 cout）默认是无数据竞争的，但多个线程的输出可能会交错。以下是解决此交错问题的两种方案：

- 使用同步流。
- 使用互斥量，确保同一时间只有一个线程在读取/写入流对象。

### 同步流

<syncstream> 定义了 std::basic_osyncstream，并为 char 和 wchar_t 流分别预定义了类型别名 osyncstream 和 wosyncstream。这些类名中的 o 代表 output。这些类保证，通过它们进行的所有输出将在同步流销毁的那一刻出现在最终输出流中。只要其他线程也在使用它们自己的 osyncstream 对象，就保证输出不会被其他线程的输出交错。就线程安全性而言，osyncstream 与 ostream 之间的关系与 atomic_ref<int> 与 int 之间的关系完全类似。

前面 Counter 类的函数调用运算符可以按如下方式使用 osyncstream 实现，以防止输出交错：

```cpp
class Counter
{
public:
    explicit Counter(int id, int numIterations)
        : m_id { id }, m_numIterations { numIterations } { }

    void operator()() const
    {
        for (int i { 0 }; i < m_numIterations; ++i) {
            osyncstream syncedCout { cout };
            syncedCout << format("Counter {} has value {}", m_id, i);
            syncedCout << endl;
            // Upon Destruction, syncedCout atomically flushes
            // its contents into cout.
        }
    }

private:
    int m_id { 0 };
    int m_numIterations { 0 };
};
```

### 使用互斥量

如果无法使用同步流，可以使用互斥量，如下面的代码片段所示，以同步 Counter 类中对 cout 的所有访问。为此，添加了一个静态互斥量数据成员。它应该是静态的，因为类的所有实例都应使用同一个互斥量实例。lock_guard 用于在写入 cout 之前获取互斥量的锁。

```cpp
class Counter
{
public:
    explicit Counter(int id, int numIterations)
        : m_id { id }, m_numIterations { numIterations } { }

    void operator()() const
    {
        for (int i { 0 }; i < m_numIterations; ++i) {
            lock_guard lock { m_mutex };
            cout << format("Counter {} has value {}", m_id, i) << endl;
        }
    }

private:
    int m_id { 0 };
    int m_numIterations { 0 };
    inline static mutex m_mutex;
};
```

此代码在 for 循环的每次迭代中创建一个 lock_guard 实例。建议尽可能限制锁被持有的时间；否则，你会阻塞其他线程太久。

例如，如果 `lock_guard` 实例在 `for` 循环之前仅创建一次，那么你基本上会失去此代码中的所有多线程，因为一个线程会在其 `for` 循环的整个持续时间内持有锁，而所有其他线程都会等待此锁被释放。

注意 尽可能缩短锁的持有时间。这意味着你应避免在持有锁时使用慢操作，例如向控制台打印消息、从文件读取数据、访问数据库、执行长时间计算、进行显式休眠等等。

### 使用定时互斥量

以下示例演示如何使用定时互斥量。这是与之前相同的 `Counter` 类，但这次它将 `timed_mutex` 与 `unique_lock` 配合使用。一个相对时间为 200 毫秒的值被传递给 `unique_lock` 构造函数，导致它尝试获取锁 200 毫秒。如果在此超时间隔内无法获取锁，则构造函数返回。之后，你可以检查是否已获取锁。你可以通过对 `lock` 变量使用 `if` 语句来完成此操作，因为 `unique_lock` 定义了一个 bool 转换运算符。超时使用 chrono 库指定，该库在第 22 章中讨论。

```cpp
class Counter
{
public:
    explicit Counter(int id, int numIterations)
        : m_id { id }, m_numIterations { numIterations } { }

    void operator()() const
    {
        for (int i { 0 }; i < m_numIterations; ++i) {
            unique_lock lock { m_timedMutex, 200ms };
            if (lock) {
                cout << format("Counter {} has value {}", m_id, i) << endl;
            } else {
                // Lock not acquired in 200ms, skip output.
            }
        }
    }

private:
    int m_id { 0 };
    int m_numIterations { 0 };

    inline static timed_mutex m_timedMutex;
};
```

### 双重检查锁定

`double-checked locking pattern` 实际上是一种反模式，你应该避免使用！这里展示它是因为你可能在现有代码库中遇到它。双重检查锁定模式的想法是尝试避免使用互斥量。这是一种试图编写比使用互斥量更高效代码的不成熟尝试。当你尝试使其比所示内容更快时，它可能会出错。

