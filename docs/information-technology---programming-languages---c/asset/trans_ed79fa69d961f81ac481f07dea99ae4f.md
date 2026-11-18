

## § 30.5.1

后置条件: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定。
返回: 如果由 abs_time 指定的绝对超时（30.2.4）已过期，则返回 cv_status::timeout，否则返回 cv_status::no_timeout。
抛出: 当需要异常时（30.2.2）抛出 system_error。
错误条件:

- 来自 lock.lock() 或 lock.unlock() 的等效错误条件。

```
template <class Rep, class Period>
cv_status wait_for(unique_lock<mutex>& lock,
const chrono::duration<Rep, Period>& rel_time);
```

要求: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定，并且满足以下条件之一：
- 没有其他线程正在等待此 condition_variable 对象，或
- lock.mutex() 为所有并发等待（通过 wait、wait_for 或 wait_until）线程提供的每个 lock 参数返回相同的值。

效果: 等效于
return wait_until(lock, chrono::steady_clock::now() + rel_time);

返回: 如果由 rel_time 指定的相对超时（30.2.4）已过期，则返回 cv_status::timeout，否则返回 cv_status::no_timeout。

后置条件: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定。

抛出: 当需要异常时（30.2.2）抛出 system_error。

错误条件:

- 来自 lock.lock() 或 lock.unlock() 的等效错误条件。

```
template <class Clock, class Duration, class Predicate>
bool wait_until(unique_lock<mutex>& lock,
const chrono::time_point<Clock, Duration>& abs_time,
Predicate pred);
```

要求: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定，并且满足以下条件之一：
- 没有其他线程正在等待此 condition_variable 对象，或
- lock.mutex() 为所有并发等待（通过 wait 或 timed_wait）线程提供的每个 lock 参数返回相同的值。

效果:

```
while (!pred())
if (wait_until(lock, abs_time) == cv_status::timeout)
return pred();
return true;
```

返回: pred()

后置条件: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定。

> [ 注：返回值指示谓词是否计算为 true，无论是否触发了超时。— 结束注 ]

抛出: 当需要异常时（30.2.2）抛出 std::system_error。

错误条件:

- 来自 lock.lock() 或 lock.unlock() 的等效错误条件。

```
template <class Rep, class Period, class Predicate>
bool wait_for(unique_lock<mutex>& lock,
const chrono::duration<Rep, Period>& rel_time,
Predicate pred);
```

要求: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定，并且满足以下条件之一：

- 没有其他线程正在等待此 condition_variable 对象，或
- lock.mutex() 为所有并发等待（通过 wait、wait_for 或 wait_until）线程提供的每个 lock 参数返回相同的值。

效果: 等效于

```
return wait_until(lock, chrono::steady_clock::now() + rel_time, std::move(pred));
```

> [注：如果 pred() 初始为 true，则不会阻塞，即使超时已过期。— 结束注]

后置条件: lock.owns_lock() 为 true 且 lock.mutex() 已由调用线程锁定。

返回: pred()

> [注：返回值指示谓词是否计算为 true，无论是否触发了超时。— 结束注]

抛出: 当需要异常时（30.2.2）抛出 system_error。

错误条件:

- 来自 lock.lock() 或 lock.unlock() 的等效错误条件。

## 30.5.2 Class condition_variable_any [thread.condition.condvarany]

1 Lock 类型应满足 BasicLockable 要求（30.2.5.2）。[注：所有标准互斥量类型均满足此要求。如果与 condition_variable_any 一起使用的 Lock 类型不是标准互斥量类型之一或标准互斥量类型的 unique_lock 包装器，则用户必须确保针对 condition_variable_any 实例关联的谓词已就位任何必要的同步。— 结束注]

```
namespace std {
class condition_variable_any {
public:
condition_variable_any();
~condition_variable_any();
condition_variable_any(const condition_variable_any&) = delete;
condition_variable_any& operator=(const condition_variable_any&) = delete;
void notify_one() noexcept;
void notify_all() noexcept;
template <class Lock>
void wait(Lock& lock);
}
```

```
template <class Lock, class Predicate>
void wait(Lock& lock, Predicate pred);

template <class Lock, class Clock, class Duration>
cv_status wait_until(Lock& lock, const chrono::time_point<Clock, Duration>& abs_time);
template <class Lock, class Clock, class Duration, class Predicate>
bool wait_until(Lock& lock, const chrono::time_point<Clock, Duration>& abs_time,
Predicate pred);

template <class Lock, class Rep, class Period>
cv_status wait_for(Lock& lock, const chrono::duration<Rep, Period>& rel_time);
template <class Lock, class Rep, class Period, class Predicate>
bool wait_for(Lock& lock, const chrono::duration<Rep, Period>& rel_time,
Predicate pred);
};
```

```
condition_variable_any();
```

2 效果: 构造一个 condition_variable_any 类型的对象。

3 抛出: 当需要异常时（30.2.2）抛出 bad_alloc 或 system_error。

4 错误条件:

- resource_unavailable_try_again — 如果所操作的任何原生句柄类型不可用。
- operation_not_permitted — 如果线程没有执行该操作的权限。

```
~condition_variable_any();
```

5 要求: 不得有任何线程在 *this 上被阻塞。[注：也就是说，所有线程都已被通知；它们随后可能会在 wait 指定的锁上阻塞。这放宽了通常规则，通常规则要求所有 wait 调用都必须在销毁之前发生。只有用于取消阻塞 wait 的通知必须在销毁之前发生。用户必须注意确保在析构函数启动后没有任何线程等待 *this，尤其是当等待线程在循环中调用 wait 函数或使用带有谓词的 wait、wait_for 或 wait_until 重载时。— 结束注]

6 效果: 销毁该对象。

```
void notify_one() noexcept;
```

7 效果: 如果有任何线程正在等待 *this，则取消阻塞其中一个线程。

```
void notify_all() noexcept;
```

8 效果: 取消阻塞所有正在等待 *this 的线程。

```
template <class Lock>
void wait(Lock& lock);
```

9 Note: 如果任何 wait 函数通过异常退出，则不确定 Lock 是否被持有。可以使用允许查询此情况的 Lock 类型，例如 unique_lock 包装器。

10 效果:

- 原子地调用 lock.unlock() 并在 *this 上阻塞。
- 当被取消阻塞时，调用 lock.lock()（可能会在锁上阻塞）并返回。

11 后置条件: lock 已由调用线程锁定。
12 抛出: 当需要异常时（30.2.2）抛出 system_error。
13 错误条件:

- 来自 lock.lock() 或 lock.unlock() 的等效错误条件。

```
template <class Lock, class Predicate>
void wait(Lock& lock, Predicate pred);
```

14 效果:

```
while (!pred())
    wait(lock);
```

```
template <class Lock, class Clock, class Duration>
cv_status wait_until(Lock& lock, const chrono::time_point<Clock, Duration>& abs_time);
```

15 效果:

- 原子地调用 lock.unlock() 并在 *this 上阻塞。
- 当被解锁时，调用 lock.lock()（可能会在锁上阻塞）并返回。
- 当通过 notify_one() 调用、通过 notify_all() 调用、由 abs_time 指定的绝对超时（30.2.4）过期或虚假唤醒时，该函数将取消阻塞。
- 如果函数通过异常退出，则在退出函数作用域之前应调用 lock.lock()。

16 后置条件: lock 已由调用线程锁定。
17 返回: 如果由 abs_time 指定的绝对超时（30.2.4）已过期，则返回 cv_status::timeout，否则返回 cv_status::no_timeout。
18 抛出: 当需要异常时（30.2.2）抛出 system_error。
19 错误条件:

- 来自 lock.lock() 或 lock.unlock() 的等效错误条件。

```
template <class Lock, class Rep, class Period>
cv_status wait_for(Lock& lock, const chrono::duration<Rep, Period>& rel_time);
```

20 效果: 等效于
return wait_until(lock, chrono::steady_clock::now() + rel_time);

21 返回: 如果由 rel_time 指定的相对超时（30.2.4）已过期，则返回 cv_status::timeout，否则返回 cv_status::no_timeout。
22 后置条件: lock 已由调用线程锁定。
23 抛出: 当需要异常时（30.2.2）抛出 system_error。
24 错误条件:

