```
```cpp
thread t1 (task,ref{mtx1},ref{mtx2});
thread t2 (task,ref{mtx2},ref{mtx1});
```
```

The **`ref()`** is the **`std::ref()`** reference wrapper from **`<functional>`** (§3.5.5). It is needed to pass a reference through a variadic template (the **`thread`** constructor; §42.2.2). A mutex cannot be copied or moved, so I must pass them by reference (or use a pointer).

Change the names from **`mtx1`** and **`mtx2`** to something that does not indicate order and separate the definitions of **`t1`** and **`t2`** from each other in the source text and it will no longer be obvious that there is a good chance that the program will eventually deadlock with **`t1`** owning **`mtx1`**, **`t2`** owning **`mtx2`**, and each trying to acquire its second mutex forever.


| **Locks** (§1so.30.4.2) | | |
| :--- | :--- | :--- |
| **`locks`** | is a sequence of one or more lockable objects **`lck1`**, **`lck2`**, **`lck3`**, ... | |
| **`x=try_lock(locks)`** | Try to acquire all members of **`locks`**; the locks are acquired in order; | |
| | **`x=-1`** if all locks were acquired; otherwise **`x=n`**, | |
| | where **`n`** is the lock that could not be acquired, and no locks are held | |
| **`lock(locks)`** | Acquire all members of **`locks`**; do not deadlock | |


The actual algorithm for **`try_lock()`** is unspecified, but one possibility would be:

```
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

```

Given **`lock()`**, the buggy **`task()`** can be simplified and corrected:

```
```cpp
void task(mutex& m1, mutex& m2)
{
    unique_lock lck1 {m1,defer_lock};
    unique_lock lck2 (m1,defer_lock);
    lock(lck1,lck2);
    // ... use resources ...
}
```
```

Note that applying **`lock()`** directly to the mutexes, **`lock(m1,m2)`**, rather than to the **`unique_locks`** would have left the programmer with the obligation to explicitly release **`m1`** and **`m2`**.