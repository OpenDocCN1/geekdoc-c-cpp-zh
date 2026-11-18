

同一个互斥量，观察到它不再被使用，解锁它并销毁它，在线程 A 看起来已从其 unlock 调用返回之前。实现必须正确处理此类场景，只要线程 A 在 unlock 调用返回后不访问互斥量。这些情况通常发生在引用计数对象包含用于保护引用计数的互斥量时。— 结束注释]

3 类 mutex 应满足所有互斥量要求（33.4.3）。它应是标准布局类（第 12 条）。

4 [注意: 如果拥有 mutex 对象的线程在该对象上调用 lock()，程序可能会死锁。如果实现能检测到死锁，可能会观察到 resource_deadlock_would_occur 错误条件。— 结束注释]

5 如果程序销毁由任何线程拥有的 mutex 对象，或某个线程在拥有 mutex 对象时终止，则其行为未定义。

### 33.4.3.2.2 类 recursive_mutex

```cpp
namespace std {
class recursive_mutex {
public:
recursive_mutex();
~recursive_mutex();
recursive_mutex(const recursive_mutex&) = delete;
recursive_mutex& operator=(const recursive_mutex&) = delete;

void lock();
bool try_lock() noexcept;
void unlock();

using native_handle_type = implementation-defined; // see 33.2.3
native_handle_type native_handle(); // see 33.2.3
};
}
```

1 类 recursive_mutex 提供具有独占所有权语义的递归互斥量。如果一个线程拥有 recursive_mutex 对象，则另一个线程获取该对象所有权的尝试将失败（try_lock()）或阻塞（lock()），直到第一个线程完全释放所有权。

2 类 recursive_mutex 应满足所有互斥量要求（33.4.3）。它应是标准布局类（第 12 条）。

3 拥有 recursive_mutex 对象的线程可以通过在该对象上调用 lock() 或 try_lock() 来获取额外的所有权级别。单个线程可获取的所有权级别数量未指定。如果线程已为 recursive_mutex 对象获取了最大所有权级别，则对 try_lock() 的进一步调用将失败，对 lock() 的进一步调用将抛出类型为 system_error 的异常。线程应为通过 lock() 和 try_lock() 调用获取的每个所有权级别调用一次 unlock()。只有在释放所有所有权级别后，另一个线程才能获取所有权。

4 程序的行为未定义：
- (4.1) 它销毁由任何线程拥有的 recursive_mutex 对象，或
- (4.2) 线程在拥有 recursive_mutex 对象时终止。

## 33.4.3.3 带时限的互斥量类型

1 带时限的互斥量类型是标准库类型 timed_mutex、recursive_timed_mutex 和 shared_timed_mutex。它们应满足下文列出的要求。在此描述中，m 表示互斥量类型的对象，rel_time 表示 duration（23.17.5）的一个实例化对象，abs_time 表示 time_point（23.17.6）的一个实例化对象。

带时限的互斥量类型应满足 TimedLockable 要求（33.2.5.4）。

表达式 m.try_lock_for(rel_time) 应格式正确并具有以下语义：

要求: 如果 m 的类型为 timed_mutex 或 shared_timed_mutex，则调用线程不拥有互斥量。

效果: 函数尝试在 rel_time 指定的相对超时（33.2.4）内获取互斥量的所有权。如果 rel_time 指定的时间小于或等于 rel_time.zero()，则函数尝试在不阻塞的情况下获取所有权（仿佛调用了 try_lock()）。函数仅在已获取互斥量对象所有权时，才在 rel_time 指定的超时内返回。[ 注意: 与 try_lock() 类似，即使锁可用，也不能保证会获得所有权，但实现应尽力做到。— 结束注释 ]

返回类型: bool。

返回: 如果获得了所有权，则为 true，否则为 false。

同步: 如果 try_lock_for() 返回 true，则同一对象上的先前 unlock() 操作与（4.7）此操作同步。

抛出: 与超时相关的异常（33.2.4）。

表达式 m.try_lock_until(abs_time) 应格式正确并具有以下语义：

要求: 如果 m 的类型为 timed_mutex 或 shared_timed_mutex，则调用线程不拥有互斥量。

效果: 函数尝试获取互斥量的所有权。如果 abs_time 已过，则函数尝试在不阻塞的情况下获取所有权（仿佛调用了 try_lock()）。函数仅在已获取互斥量对象所有权时，才在 abs_time 指定的绝对超时（33.2.4）之前返回。[ 注意: 与 try_lock() 类似，即使锁可用，也不能保证会获得所有权，但实现应尽力做到。— 结束注释 ]

返回类型: bool。

返回: 如果获得了所有权，则为 true，否则为 false。

同步: 如果 try_lock_until() 返回 true，则同一对象上的先前 unlock() 操作与（4.7）此操作同步。

抛出: 与超时相关的异常（33.2.4）。

### 33.4.3.3.1 类 timed_mutex [thread.timedmutex.class]

```cpp
namespace std {
class timed_mutex {
public:
    timed_mutex();
    ~timed_mutex();
    timed_mutex(const timed_mutex&) = delete;
    timed_mutex& operator=(const timed_mutex&) = delete;

    void lock(); // blocking
    bool try_lock();
    template <class Rep, class Period>
    bool try_lock_for(const chrono::duration<Rep, Period>& rel_time);
    template <class Clock, class Duration>
    bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
    void unlock();

    using native_handle_type = implementation-defined; // see 33.2.3
    native_handle_type native_handle(); // see 33.2.3
};
}
```

1 类 timed_mutex 提供具有独占所有权语义的非递归互斥量。如果一个线程拥有 timed_mutex 对象，则另一个线程获取该对象所有权的尝试将失败（try_lock()）或阻塞（lock()、try_lock_for() 和 try_lock_until()），直到拥有线程通过调用 unlock() 释放所有权，或对 try_lock_for() 或 try_lock_until() 的调用超时（未能获得所有权）。

2 类 timed_mutex 应满足所有带时限的互斥量要求（33.4.3.3）。它应是标准布局类（第 12 条）。

3 如果发生以下情况，程序的行为未定义：
- (3.1) 它销毁由任何线程拥有的 timed_mutex 对象，
- (3.2) 拥有 timed_mutex 对象的线程在该对象上调用 lock()、try_lock()、try_lock_for() 或 try_lock_until()，或
- (3.3) 线程在拥有 timed_mutex 对象时终止。

### 33.4.3.3.2 类 recursive_timed_mutex [thread.timedmutex.recursive]

```cpp
namespace std {
class recursive_timed_mutex {
public:
recursive_timed_mutex();
~recursive_timed_mutex();

recursive_timed_mutex(const recursive_timed_mutex&) = delete;
recursive_timed_mutex& operator=(const recursive_timed_mutex&) = delete;

void lock(); // blocking
bool try_lock() noexcept;
template <class Rep, class Period>
bool try_lock_for(const chrono::duration<Rep, Period>& rel_time);
template <class Clock, class Duration>
bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
void unlock();

using native_handle_type = implementation-defined; // see 33.2.3
native_handle_type native_handle(); // see 33.2.3
};
}
```

1 类 recursive_timed_mutex 提供具有独占所有权语义的递归互斥量。如果一个线程拥有 recursive_timed_mutex 对象，则另一个线程获取该对象所有权的尝试将失败（try_lock()）或阻塞（lock()、try_lock_for() 和 try_lock_until()），直到拥有线程完全释放所有权，或对 try_lock_for() 或 try_lock_until() 的调用超时（未能获得所有权）。

2 类 recursive_timed_mutex 应满足所有带时限的互斥量要求（33.4.3.3）。它应是标准布局类（第 12 条）。

