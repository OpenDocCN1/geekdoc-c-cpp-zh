
Such an object is called a *lockable object*. The obvious lockable object is of a standard-library `mutex` type, but users can define their own.

A **lock_guard** is a very simple class with no interesting operations. All it does is RAII for a `mutex`. To get an object that provides RAII and operations on a contained `mutex`, we use a **unique_lock**:

| unique_lock<> (since 30.4.2) | m is a lockable object |
|---|---|
| `unique_lock lck {};` | Default constructor: `lck` does not hold a mutex; `noexcept` |
| `unique_lock lck {m};` | `lck` acquires `m`; `explicit` |
| `unique_lock lck {m,defer_lock_t};` | `lck` holds `m` but does not acquire it |
| `unique_lock lck {m,try_to_lock_t};` | `lck` holds `m` and does a `m.try_lock()`; if the try succeeds `lck` owns `m`; otherwise not |
| `unique_lock lck {m,adopt_lock_t};` | `lck` holds `m`; assume that the current thread has already acquired `m` |
| `unique_lock lck {m,tp};` | `lck` holds `m` and calls `m.try_lock_until(tp)`; if the try succeeds, `lck` owns `m`; otherwise not |
| `unique_lock lck {m,d};` | `lck` holds `m` and calls `m.try_lock_for(d)`; if the try succeeds, `lck` owns `m`; otherwise not |
| `unique_lock lck {lck2};` | Move constructor: `lck` holds the mutex (if any) held by `lck2`; `lck2` does not hold a mutex |
| `lck.~unique_lock()` | Destructor: calls `unlock()` for the mutex held (if any) |
| `lck2=move(lck)` | Move assignment: `lck` holds the mutex (if any) held by `lck2`; `lck2` does not hold a mutex |
| `lck.lock()` | `m.lock()` |
| `lck.try_lock()` | `m.try_lock()`; did acquisition succeed? |
| `lck.try_lock_for(d)` | `m.try_lock_for(d)`; did acquisition succeed? |
| `lck.try_lock_until(tp)` | `m.try_lock_until(tp)`; did acquisition succeed? |
| `lck.unlock()` | `m.unlock()` |
| `lck.swap(lck2)` | Exchange the lockable objects of `lck` and `lck2`; `noexcept` |
| `pm=lck.release()` | `lck` no longer owns `*pm`; `noexcept` |
| `lck.owns_lock()` | Does `lck` own a lockable object? `noexcept` |
| `bool b {lck};` | Conversion to bool: `b=lck.owns_lock()`; `explicit`; `noexcept` |
| `pm=lck.mutex()` | `*pm` is the owned lockable object, if any; otherwise `pm=nullptr`; `noexcept` |
| `swap(lck,lck2)` | `lck.swap(lck2)`; `noexcept` |

Obviously, the timed operations are only allowed if the contained mutex is a `timed_mutex` or a `recursive_timed_mutex`.

For example:

```cpp
mutex mtx;
timed_mutex mtx2;

void use1()
{
    unique_lock<defer_lock_t,mutex> lck1 (mtx);
    unique_lock<defer_lock_t,timed_mutex> lck2 (mtx2);

    lck1.try_lock_for(milliseconds(2));    // error: mutex does not have member try_lock_for()

    lck2.try_lock_for(milliseconds(2));    // OK
    lck2.try_lock_until(steady_clock::now()+milliseconds(2));
    // ...
}
```

If you give a duration or a time_point as a second argument to a unique_lock, the constructor will execute the appropriate try operation. The owns_lock() operations allow us to check whether such an acquisition succeeded. For example:

```cpp
timed_mutex mtx2;

void use2()
{
    unique_lock<timed_mutex> lck2 {mtx2,milliseconds(2)};
    if (lck2.owns_lock()) {
        // acquisition succeeded:
        // ..., do something ...
    }
    else {
        // timeout:
        // ..., do something else ...
    }
}
```

### 42.3.2 Multiple Locks

It is fairly common to want to acquire multiple resources to do some task. Unfortunately, acquiring two locks implies the opportunity of deadlock. For example:

```cpp
mutex mtx1;    // protects one resource
mutex mtx2;    // protects another resource

void task(mutex& m1, mutex& m2)
{
    unique_lock<mutex> lck1 (m1);
    unique_lock<mutex> lck2 (m2);
    // ... use resources ...
}

thread t1 (task,ref{mtx1},ref{mtx2});
thread t2 (task,ref{mtx2},ref{mtx1});
```

The **`ref()`** is the **`std::ref()`** reference wrapper from **`<functional>`** (§3.5.5). It is needed to pass a reference through a variadic template (the **`thread`** constructor; §42.2.2). A mutex cannot be copied or moved, so I must pass them by reference (or use a pointer).

Change the names from **`mtx1`** and **`mtx2`** to something that does not indicate order and separate the definitions of **`t1`** and **`t2`** from each other in the source text and it will no longer be obvious that there is a good chance that the program will eventually deadlock with **`t1`** owning **`mtx1`**, **`t2`** owning **`mtx2`**, and each trying to acquire its second mutex forever.

| **Locks** (§1so.30.4.2) | |
| :--- | :--- |
| **`locks`** | is a sequence of one or more lockable objects **`lck1`**, **`lck2`**, **`lck3`**, ... |
| **`x=try_lock(locks)`** | Try to acquire all members of **`locks`**; the locks are acquired in order; **`x=-1`** if all locks were acquired; otherwise **`x=n`**, where **`n`** is the lock that could not be acquired, and no locks are held |
| **`lock(locks)`** | Acquire all members of **`locks`**; do not deadlock |

The actual algorithm for **`try_lock()`** is unspecified, but one possibility would be:

```cpp
template <typename M1, typename... Mx>
int try_lock(M1& mtx, Mx& ...tail...)
{
    if (mtx.try_lock()) {
        int n = try_lock(tail...);
        if (n == -1) return -1;     // all locks acquired
        mtx.unlock();               // back out
        return n+1;
    }
    return 1;                       // couldn't acquire mtx
}

template <typename M1>
int try_lock(M1& mtx)
{
    return (mtx.try_lock() ? -1 : 0);
}
```

Given **`lock()`**, the buggy **`task()`** can be simplified and corrected:

```cpp
void task(mutex& m1, mutex& m2)
{
    unique_lock lck1 {m1,defer_lock};
    unique_lock lck2 (m2,defer_lock);
    lock(lck1,lck2);
    // ... use resources ...
}
```

Note that applying **`lock()`** directly to the mutexes, **`lock(m1,m2)`**, rather than to the **`unique_locks`** would have left the programmer with the obligation to explicitly release **`m1`** and **`m2`**.

### 42.3.3 call_once()

We often want to initialize an object without getting into a race condition. The type `once_flag` and the function `call_once()` offer a low-level, efficient, and simple tool for that.

| **call_once() ($1\$so.30.4.2)** | |
|---|---|
| `once_flag fl {};` | Default constructor: `fl` has not been used |
| `call_once(fl, f, args)` | Call `f(args)` if `fl` hasn't yet been used |

For example:

```cpp
class X {
 public:
  X();
  // ...
 private:
  // ...
  static once_flag static_flag;
  static Y static_data_for_class_X;
  static void init();
};
X::X()
 {
  call_once(static_flag,init());
 }
```

One way to think about `call_once()` is as a way to simply modify preconcurrency code that relies on initialized `static` data.

Run-time initialization of a local `static` variable is implemented by `call_once()` or by a mechanism very similar to `call_once()`. Consider:

```cpp
Color& default_color()   // user code
 {
  static Color def { read_from_environment("background color") };
  return def;
 }
```

This may be implemented as

```cpp
Color& default_color()   // generated code
 {
  static Color def;
  static flag __def;
  call_once(__def,read_from_environment,"background color");
  return def;
 }
```

I use the double underscore prefix ($6.3.3) to emphasize that this latter version represents compiler-generated code.

### 42.3.4 Condition Variables

Condition variables are used to manage communication among `threads`. A `thread` can wait (block) on a `condition_variable` until some event, such as reaching a specific time or another `thread` completing, occurs.

| condition_variable (§iso.30.5) | |
|---|---|
| `lck` must be a `unique_lock<mutex>` | |
| `condition_variable cv {};` | Default constructor: throw a `system_error` if some system resource cannot be obtained |
| `~condition_variable()` | Destructor: no `thread` may be waiting and not notified |
| `cv.notify_one()` | Unblock one waiting `thread` (if any); `noexcept` |
| `cv.notify_all()` | Unblock all waiting threads; `noexcept` |
| `cv.wait(lck)` | `lck` must be owned by the calling `thread`; atomically calls `lck.unlock()` and blocks; unblocks if notified or "spuriously"; when unblocked calls `lck.lock()` |
| `cv.wait(lck,pred)` | `lck` must be owned by the calling `thread`; `while (!pred()) wait(lck);` |
| `cv.wait_until(lck,tp)` | `lck` must be owned by the calling `thread`; atomically calls `lck.unlock()` and blocks; unblocks if notified or timed out at `tp`; when unblocked calls `lck.lock()`; `x` is timeout if it timed out; otherwise `x==no_timeout` |
| `b=cv.wait_until(lck,tp,pred)` | `while (!pred()) if (wait_until(lck,tp)==cv_status::timeout) b=pred();` |
| `x=cv.wait_for(lck,d)` | `x=cv.wait_until(lck,steady_clock::now()+d)` |
| `b=cv.wait_for(lck,d,pred)` | `b=cv.wait_until(lck,steady_clock::now()+d,move(pred))` |
| `native_handle_type` | See §iso.30.2.3 |
| `nh=cv.native_handle()` | `nh` is the system handle for `cv` |

A `condition_variable` may (or may not) rely on system resources, so a constructor may fail for lack of such a resource. However, like a `mutex`, a `condition_variable` cannot be copied or moved, so it is best to think of a `condition_variable` as a resource in itself, rather than as a handle.

When a `condition_variable` is destroyed, all waiting `threads` (if any) must be notified (i.e., told to wake up) or they may wait forever.

The status returned by `wait_until()` and `wait_for()` is defined as:

```cpp
enum class cv_status { no_timeout, timeout };
```

A `condition_variable`'s `unique_lock` is used by the `wait` functions to prevent wake-ups being lost due to contention on the `unique_lock`'s list of waiting `threads`.

The "plain" `wait(lck)` is a low-level operation that should be used with extra care and usually in the implementation of some higher-level abstraction. It can wake up "spuriously." That is, the system may decide to resume `wait()`'s `thread` even though no other `thread` has notified it!
