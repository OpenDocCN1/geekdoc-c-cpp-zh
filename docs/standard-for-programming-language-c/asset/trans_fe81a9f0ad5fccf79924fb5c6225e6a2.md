

```
using native_handle_type = implementation-defined; // See 30.2.3
native_handle_type native_handle(); // See 30.2.3
};
```

1 类 timed_mutex 提供具有独占所有权语义的非递归互斥量。如果一个线程拥有 timed_mutex 对象，则另一个线程尝试获取该对象的所有权将失败（对于 try_lock()）或阻塞（对于 lock()、try_lock_for() 和 try_lock_until()），直到拥有线程通过调用 unlock() 释放所有权，或者对 try_lock_for() 或 try_lock_until() 的调用超时（未能获得所有权）。

2 类 timed_mutex 应满足所有定时互斥量要求（30.4.3.3）。它应是标准布局类（第 9 条）。

3 如果出现以下情况，程序的行为是未定义的：

- (3.1) — 它销毁由任何线程拥有的 timed_mutex 对象，
- (3.2) — 拥有 timed_mutex 对象的线程在该对象上调用 lock()、try_lock()、try_lock_for() 或 try_lock_until()，或
- (3.3) — 线程在拥有 timed_mutex 对象时终止。

## 30.4.3.3.2 类 recursive_timed_mutex [thread.timedmutex.recursive]

```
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
using native_handle_type = implementation-defined; // See 30.2.3
native_handle_type native_handle(); // See 30.2.3
};
```

1 类 recursive_timed_mutex 提供具有独占所有权语义的递归互斥量。如果一个线程拥有 recursive_timed_mutex 对象，则另一个线程尝试获取该对象的所有权将失败（对于 try_lock()）或阻塞（对于 lock()、try_lock_for() 和 try_lock_until()），直到拥有线程完全释放所有权，或者对 try_lock_for() 或 try_lock_until() 的调用超时（未能获得所有权）。

2 类 recursive_timed_mutex 应满足所有定时互斥量要求（30.4.3.3）。它应是标准布局类（第 9 条）。

3 拥有 recursive_timed_mutex 对象的线程可以通过在该对象上调用 lock()、try_lock()、try_lock_for() 或 try_lock_until() 来获取额外的所有权级别。单个线程可以获取的所有权级别数量未指定。如果线程已经为 recursive_timed_mutex 对象获取了最大所有权级别，则对 try_lock()、try_lock_for() 或 try_lock_until() 的额外调用将失败，对 lock() 的额外调用将抛出类型为 system_error 的异常。线程应为通过调用 lock()、try_lock()、try_lock_for() 和 try_lock_until() 获取的每个所有权级别调用一次 unlock()。只有在释放所有所有权级别后，另一个线程才能获取该对象的所有权。

4 如果出现以下情况，程序的行为是未定义的：

- (4.1) — 它销毁由任何线程拥有的 recursive_timed_mutex 对象，或
- (4.2) — 线程在拥有 recursive_timed_mutex 对象时终止。

## 30.4.3.4 共享互斥量类型 [thread.sharedmutex.requirements]

1 标准库类型 shared_mutex 和 shared_timed_mutex 是共享互斥量类型。共享互斥量类型应满足互斥量类型的要求（30.4.3.2），并且还应满足以下列出的要求。在此描述中，m 表示共享互斥量类型的一个对象。

2 除了 30.4.3.2 中指定的独占锁所有权模式外，共享互斥量类型还提供共享锁所有权模式。多个执行代理可以同时持有共享互斥量类型的共享锁所有权。但是，当另一个执行代理在同一共享互斥量类型上持有独占锁时，不允许任何执行代理持有共享锁，反之亦然。可以在单个共享互斥量类型上共享共享锁的执行代理的最大数量未指定，但应至少为 10000。如果超过最大数量的执行代理尝试获取共享锁，则超出的执行代理应阻塞，直到其他执行代理释放其共享锁，使共享锁的数量减少到最大数量以下。

3 表达式 m.lock_shared() 应格式正确并具有以下语义：

4 要求：调用线程对互斥量没有所有权。

5 效果：阻塞调用线程，直到可以为调用线程获得互斥量的共享所有权。如果抛出异常，则当前线程不应获得共享锁。

6 后条件：调用线程在互斥量上持有共享锁。

7 返回类型：void。

8 同步：同一对象上的先前 unlock() 操作应与（1.10）此操作同步。

9 抛出：当需要异常时抛出 system_error（30.2.2）。

10 错误条件：

- (10.1) — operation_not_permitted — 如果线程没有执行该操作的权限。
- (10.2) — resource_deadlock_would_occur — 如果实现检测到将发生死锁。

11 表达式 m.unlock_shared() 应格式正确并具有以下语义：

12 要求：调用线程应在互斥量上持有共享锁。

13 效果：释放调用线程持有的互斥量上的共享锁。

14 返回类型：void。

15 同步：此操作与（1.10）随后在同一对象上获取所有权的 lock() 操作同步。

16 抛出：无。

17 表达式 m.try_lock_shared() 应格式正确并具有以下语义：

18 要求：调用线程对互斥量没有所有权。效果：尝试在不阻塞的情况下为调用线程获取互斥量的共享所有权。如果未获得共享所有权，则无效果且 try_lock_shared() 立即返回。即使没有其他线程持有锁，实现也可能无法获取锁。返回类型：bool。如果获得了共享所有权锁则返回 true，否则返回 false。同步：如果 try_lock_shared() 返回 true，则同一对象上的先前 unlock() 操作与（1.10）此操作同步。抛出：无。

## 30.4.3.4.1 类 shared_mutex

```
namespace std {
class shared_mutex {
public:
shared_mutex();
~shared_mutex();
shared_mutex(const shared_mutex&) = delete;
shared_mutex& operator=(const shared_mutex&) = delete;
// Exclusive ownership
void lock(); // blocking
bool try_lock();
void unlock();
// Shared ownership
void lock_shared(); // blocking
bool try_lock_shared();
void unlock_shared();
using native_handle_type = implementation-defined; // See 30.2.3
native_handle_type native_handle(); // See 30.2.3
};
}
```

1 类 shared_mutex 提供具有共享所有权语义的非递归互斥量。

2 类 shared_mutex 应满足所有共享互斥量要求（30.4.3.4）。它应是标准布局类（第 9 条）。

3 如果出现以下情况，程序的行为是未定义的：

- (3.1) — 它销毁由任何线程拥有的 shared_mutex 对象，
- (3.2) — 线程尝试递归地获取 shared_mutex 的任何所有权，或
- (3.3) — 线程在持有 shared_mutex 的任何所有权时终止。

4 shared_mutex 可以是 shared_timed_mutex 的同义词。

## 30.4.3.5 共享定时互斥量类型

1 标准库类型 shared_timed_mutex 是共享定时互斥量类型。共享定时互斥量类型应满足定时互斥量类型的要求（30.4.3.3）、共享互斥量类型的要求（30.4.3.4），并且还应满足以下列出的要求。在此描述中，m 表示共享定时互斥量类型的一个对象，rel_type 表示 duration（20.17.5）的一个实例化对象，abs_time 表示 time_point（20.17.6）的一个实例化对象。

