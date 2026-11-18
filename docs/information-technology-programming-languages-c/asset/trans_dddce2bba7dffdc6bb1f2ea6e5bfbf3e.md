

```cpp
template <class Clock, class Duration>
bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
void unlock();

// Shared ownership
void lock_shared(); // blocking
bool try_lock_shared();

template <class Rep, class Period>
bool try_lock_shared_for(const chrono::duration<Rep, Period>& rel_time);
template <class Clock, class Duration>
bool try_lock_shared_until(const chrono::time_point<Clock, Duration>& abs_time);
void unlock_shared();
};
```

- 1 类 shared_timed_mutex 提供具有共享所有权语义的非递归互斥量。

- 2 类 shared_timed_mutex 应满足所有共享定时互斥量要求（33.4.3.5）。它应为标准布局类（第 12 章）。

- 3 如果出现以下情况，程序的行为未定义：

- (3.1) 它销毁由任何线程拥有的 shared_timed_mutex 对象，
- (3.2) 线程尝试递归获取 shared_timed_mutex 的任何所有权，或
- (3.3) 线程在持有 shared_timed_mutex 的任何所有权时终止。

## 33.4.4 锁

- 1 锁是一个持有可锁定对象引用的对象，并在销毁锁期间（例如离开块作用域时）可能解锁该可锁定对象。执行代理可以使用锁以异常安全的方式帮助管理可锁定对象的所有权。如果锁当前正在为执行代理管理可锁定对象的所有权，则称该锁拥有该可锁定对象。锁不管理其引用的可锁定对象的生命周期。[注：锁旨在在正常和异常情况下都减轻解锁可锁定对象的负担。——注结束]

- 2 某些锁构造函数采用标记类型，用于描述在锁构造期间应对可锁定对象执行的操作。

```cpp
namespace std {
struct defer_lock_t { }; // do not acquire ownership of the mutex
struct try_to_lock_t { }; // try to acquire ownership of the mutex
struct adopt_lock_t { }; // without blocking
// assume the calling thread has already
// obtained mutex ownership and manage it

inline constexpr defer_lock_t defer_lock { };
inline constexpr try_to_lock_t try_to_lock { };
inline constexpr adopt_lock_t adopt_lock { };
}
```

### 33.4.4.1 类模板 lock_guard

```cpp
namespace std {
template <class Mutex> class lock_guard {
public:
using mutex_type = Mutex;

explicit lock_guard(mutex_type& m);
lock_guard(mutex_type& m, adopt_lock_t);
~lock_guard();

lock_guard(const lock_guard&) = delete;
lock_guard& operator=(const lock_guard&) = delete;

private:
mutex_type& pm; // exposition only
};
template<class Mutex> lock_guard(lock_guard<Mutex&>) -> lock_guard<Mutex>;
}
```

1 类型 lock_guard 的对象在作用域内控制可锁定对象的所有权。lock_guard 对象在其整个生命周期内（6.8）保持对可锁定对象的所有权。如果 pm 引用的可锁定对象在 lock_guard 对象的整个生命周期内不存在，则程序的行为未定义。提供的 Mutex 类型应满足 BasicLockable 要求（33.2.5.2）。

- explicit lock_guard(mutex_type& m);
- 要求：如果 mutex_type 不是递归互斥量，则调用线程不拥有互斥量 m。
- 效果：仿佛调用了 m.lock()。
- 后置条件：&pm == &m
- lock_guard(mutex_type& m, adopt_lock_t);
- 要求：调用线程拥有互斥量 m。
- 后置条件：&pm == &m
- 抛出：无。
- ~lock_guard();
- 效果：仿佛调用了 pm.unlock()。

### 33.4.4.2 类模板 scoped_lock [thread.lock.scoped]

```cpp
namespace std {
template<class... MutexTypes>
class scoped_lock {
public:
using mutex_type = Mutex; // If MutexTypes... consists of the single type Mutex

explicit scoped_lock(MutexTypes&... m);
explicit scoped_lock(MutexTypes&... m, adopt_lock_t);
~scoped_lock();

scoped_lock(const scoped_lock&) = delete;
scoped_lock& operator=(const scoped_lock&) = delete;

private:
tuple<MutexTypes&...> pm; // exposition only
};
template<class... MutexTypes>
scoped_lock(scoped_lock<MutexTypes...>) -> scoped_lock<MutexTypes...>;
}
```

1 类型 scoped_lock 的对象在作用域内控制可锁定对象的所有权。scoped_lock 对象在其整个生命周期内（6.8）保持对可锁定对象的所有权。如果 pm 引用的可锁定对象在 scoped_lock 对象的整个生命周期内不存在，则程序的行为未定义。当 sizeof...(MutexTypes) 为 1 时，提供的 Mutex 类型应满足 BasicLockable 要求（33.2.5.2）。否则，每个互斥量类型应满足 Lockable 要求（33.2.5.3）。

```
explicit scoped_lock(MutexTypes&... m);
```

要求：如果 MutexTypes 类型不是递归互斥量，则调用线程不拥有 m 中的相应互斥量元素。

效果：使用 tie(m...) 初始化 pm。然后如果 sizeof...(MutexTypes) 为 0，无效果。否则如果 sizeof...(MutexTypes) 为 1，则 m.lock(...)。否则，lock(m...)。

```
explicit scoped_lock(MutexTypes&... m, adopt_lock_t);
```

要求：调用线程拥有 m 中的所有互斥量。

效果：使用 tie(m...) 初始化 pm。

抛出：无。

```
~scoped_lock();
```

效果：对于 [0, sizeof...(MutexTypes)) 中的所有 i，get<i>(pm).unlock()。

### 33.4.4.3 类模板 unique_lock [thread.lock.unique]

```cpp
namespace std {
template <class Mutex>
class unique_lock {
public:
using mutex_type = Mutex;

// 33.4.4.3.1, construct/copy/destroy
unique_lock() noexcept;
explicit unique_lock(mutex_type& m);
unique_lock(mutex_type& m, defer_lock_t) noexcept;
unique_lock(mutex_type& m, try_to_lock_t);
unique_lock(mutex_type& m, adopt_lock_t);
template <class Clock, class Duration>
unique_lock(mutex_type& m, const chrono::time_point<Clock, Duration>& abs_time);
template <class Rep, class Period>
unique_lock(mutex_type& m, const chrono::duration<Rep, Period>& rel_time);
~unique_lock();

unique_lock(const unique_lock&) = delete;
unique_lock& operator=(const unique_lock&) = delete;

unique_lock(unique_lock&& u) noexcept;
unique_lock& operator=(unique_lock&& u);

// 33.4.4.3.2, locking
void lock();
bool try_lock();

template <class Rep, class Period>
bool try_lock_for(const chrono::duration<Rep, Period>& rel_time);
template <class Clock, class Duration>
bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
void unlock();
// 33.4.4.3.3, modifiers
void swap(unique_lock& u) noexcept;
mutex_type* release() noexcept;
// 33.4.4.4, observers
bool owns_lock() const noexcept;
explicit operator bool () const noexcept;
mutex_type* mutex() const noexcept;
private:
mutex_type* pm; // exposition only
bool owns; // exposition only
};
template<class Mutex> unique_lock(unique_lock<Mutex>) -> unique_lock<Mutex>;
template <class Mutex>
void swap(unique_lock<Mutex>& x, unique_lock<Mutex>& y) noexcept;
}
```

1 类型 unique_lock 的对象在作用域内控制可锁定对象的所有权。可锁定对象的所有权可以在构造时或构造后获取，并在获取后转移给另一个 unique_lock 对象。unique_lock 类型的对象不可复制但可移动。如果包含的指针 pm 不为空且 pm 指向的可锁定对象在 unique_lock 对象的剩余整个生命周期（6.8）内不存在，则程序的行为未定义。提供的 Mutex 类型应满足 BasicLockable 要求（33.2.5.2）。

2 [注：unique_lock<Mutex> 满足 BasicLockable 要求。如果 Mutex 满足 Lockable 要求（33.2.5.3），则 unique_lock<Mutex> 也满足 Lockable 要求；如果 Mutex 满足 TimedLockable 要求（33.2.5.4），则 unique_lock<Mutex> 也满足 TimedLockable 要求。——注结束]

### 33.4.4.3.1 unique_lock 构造函数、析构函数和赋值 [thread.lock.unique.cons]

```
unique_lock() noexcept;
```

- 1 效果：构造一个 unique_lock 类型的对象。
- 2 后置条件：pm == 0 且 owns == false。

```
explicit unique_lock(mutex_type& m);
```

- 3 要求：如果 mutex_type 不是递归互斥量，则调用线程不拥有该互斥量。
- 4 效果：构造一个 unique_lock 类型的对象并调用 m.lock()。
- 5 后置条件：pm == addressof(m) 且 owns == true。

```
unique_lock(mutex_type& m, defer_lock_t) noexcept;
```

- 6 效果：构造一个 unique_lock 类型的对象。
- 7 后置条件：pm == addressof(m) 且 owns == false。

