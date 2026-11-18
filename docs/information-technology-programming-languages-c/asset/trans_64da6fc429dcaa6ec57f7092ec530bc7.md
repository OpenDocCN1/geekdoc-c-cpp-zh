

拥有 recursive_timed_mutex 对象的线程可以通过在该对象上调用 lock()、try_lock()、try_lock_for() 或 try_lock_until() 来获取额外的所有权级别。单个线程可获取的所有权级别数量未指定。如果线程已为 recursive_timed_mutex 对象获取了最大所有权级别，则对 try_lock()、try_lock_for() 或 try_lock_until() 的额外调用将失败，对 lock() 的额外调用将抛出类型为 system_error 的异常。线程应为通过 lock()、try_lock()、try_lock_for() 和 try_lock_until() 调用获取的每个所有权级别各调用一次 unlock()。只有在所有所有权级别都已释放后，另一个线程才能获取该对象的所有权。

如果满足以下条件，程序的行为是未定义的：

- (4.1) — 它销毁由任何线程拥有的 recursive_timed_mutex 对象，或
- (4.2) — 线程在拥有 recursive_timed_mutex 对象时终止。

## 33.4.3.4 共享互斥量类型 [thread.sharedmutex.requirements]

1 标准库类型 shared_mutex 和 shared_timed_mutex 是共享互斥量类型。共享互斥量类型应满足互斥量类型（33.4.3.2）的要求，并且还应满足下文列出的要求。在此描述中，m 表示共享互斥量类型的一个对象。

2 除了 33.4.3.2 中指定的独占锁所有权模式外，共享互斥量类型还提供共享锁所有权模式。多个执行代理可以同时持有共享互斥量类型的共享锁所有权。但当另一个执行代理持有同一共享互斥量类型的独占锁时，任何执行代理都不得持有共享锁，反之亦然。单个共享互斥量类型上可共享共享锁的执行代理的最大数量未指定，但应至少为 10000。如果超过最大数量的执行代理尝试获取共享锁，则多余的执行代理应阻塞，直到其他执行代理释放其共享锁，使共享锁的数量减少到最大数量以下。

3 表达式 m.lock_shared() 应格式正确并具有以下语义：

- 4 要求：调用线程对互斥量没有所有权。
- 5 效果：阻塞调用线程，直到可以为调用线程获取互斥量的共享所有权。如果抛出异常，则当前线程不应获取共享锁。
- 6 后条件：调用线程在互斥量上持有共享锁。
- 7 返回类型：void。
- 8 同步：同一对象上的先前 unlock() 操作应与（4.7）此操作同步。
- 9 抛出：当需要异常时抛出 system_error（33.2.2）。
- 10 错误条件：
  - (10.1) — operation_not_permitted — 如果线程没有执行该操作的权限。
  - (10.2) — resource_deadlock_would_occur — 如果实现检测到将发生死锁。

11 表达式 m.unlock_shared() 应格式正确并具有以下语义：

- 12 要求：调用线程应在互斥量上持有共享锁。
- 13 效果：释放调用线程持有的互斥量上的共享锁。
- 14 返回类型：void。
- 15 同步：此操作与（4.7）随后在同一对象上获取所有权的 lock() 操作同步。
- 16 抛出：无。

表达式 m.try_lock_shared() 应格式正确并具有以下语义：
要求：调用线程对互斥量没有所有权。
效果：尝试在不阻塞的情况下为调用线程获取互斥量的共享所有权。如果未获取共享所有权，则无效果且 try_lock_shared() 立即返回。即使没有任何其他线程持有锁，实现也可能无法获取锁。
返回类型：bool。
返回：如果获取了共享所有权锁，则返回 true，否则返回 false。
同步：如果 try_lock_shared() 返回 true，则同一对象上的先前 unlock() 操作与（4.7）此操作同步。
抛出：无。

### 33.4.3.4.1 类 shared_mutex

```cpp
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

using native_handle_type = implementation-defined; // see 33.2.3
native_handle_type native_handle(); // see 33.2.3
};
}
```

类 shared_mutex 提供具有共享所有权语义的非递归互斥量。

类 shared_mutex 应满足所有共享互斥量要求（33.4.3.4）。它应是标准布局类（第 12 章）。

如果满足以下条件，程序的行为是未定义的：

- (3.1) — 它销毁由任何线程拥有的 shared_mutex 对象，
- (3.2) — 线程尝试递归获取 shared_mutex 的任何所有权，或
- (3.3) — 线程在持有 shared_mutex 的任何所有权时终止。

shared_mutex 可以是 shared_timed_mutex 的同义词。

## 33.4.3.5 共享定时互斥量类型

标准库类型 shared_timed_mutex 是共享定时互斥量类型。共享定时互斥量类型应满足定时互斥量类型（33.4.3.3）、共享互斥量类型（33.4.3.4）的要求，并且还应满足下文列出的要求。在此描述中，m 表示共享定时互斥量类型的一个对象，rel_type 表示 duration（23.17.5）的一个实例化对象，abs_time 表示 time_point（23.17.6）的一个实例化对象。

表达式 m.try_lock_shared_for(rel_time) 应格式正确并具有以下语义：
要求：调用线程对互斥量没有所有权。
效果：尝试在 rel_time 指定的相对超时（33.2.4）内为调用线程获取共享锁所有权。如果 rel_time 指定的时间小于或等于 rel_time.zero()，则函数尝试在不阻塞的情况下获取所有权（仿佛调用 try_lock_shared()）。只有在获取了互斥量对象的共享所有权时，函数才应在 rel_time 指定的超时内返回。[注：与 try_lock() 类似，即使锁可用，也不能保证会获取所有权，但实现应尽力而为。——结束注] 如果抛出异常，则当前线程不应获取共享锁。
返回类型：bool。
返回：如果获取了共享锁，则返回 true，否则返回 false。
同步：如果 try_lock_shared_for() 返回 true，则同一对象上的先前 unlock() 操作与（4.7）此操作同步。
抛出：与超时相关的异常（33.2.4）。

表达式 m.try_lock_shared_until(abs_time) 应格式正确并具有以下语义：
要求：调用线程对互斥量没有所有权。
效果：函数尝试获取互斥量的共享所有权。如果 abs_time 已过，则函数尝试在不阻塞的情况下获取共享所有权（仿佛调用 try_lock_shared()）。只有在获取了互斥量对象的共享所有权时，函数才应在 abs_time 指定的绝对超时（33.2.4）之前返回。[注：与 try_lock() 类似，即使锁可用，也不能保证会获取所有权。——结束注] 如果抛出异常，则当前线程不应获取共享锁。
返回类型：bool。
返回：如果获取了共享锁，则返回 true，否则返回 false。
同步：如果 try_lock_shared_until() 返回 true，则同一对象上的先前 unlock() 操作与（4.7）此操作同步。
抛出：与超时相关的异常（33.2.4）。

### 33.4.3.5.1 类 shared_timed_mutex [thread.sharedtimedmutex.class]

```cpp
namespace std {
class shared_timed_mutex {
public:
shared_timed_mutex();
~shared_timed_mutex();
shared_timed_mutex(const shared_timed_mutex&) = delete;
shared_timed_mutex& operator=(const shared_timed_mutex&) = delete;
// Exclusive ownership
// blocking
void lock();
bool try_lock();
template <class Rep, class Period>
bool try_lock_for(const chrono::duration<Rep, Period>& rel_time);
```

