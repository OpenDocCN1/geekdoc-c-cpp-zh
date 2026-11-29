```
```cpp
    cout_mutex.lock();
    cout << "From thread " << name << ": " << a1 << a2 << a3;
    cout_mutex.unlock();
}
```
```

If all `threads` use `write()` we should get output from different `threads` properly separated. The snag is that every `thread` has to use a `mutex` as intended. The correspondence between a `mutex` and its resource is implicit. In the `cout_mutex` example, a `thread` using `cout` directly (bypassing `cout_mutex`) can corrupt output. The standard guarantees that the `cout` variable is protected against corruption, but there is no protection against output from different `threads` becoming interleaved.

Note that I locked the `mutex` only for the one statement that required the lock. To minimize contention and the chances of a `thread` becoming blocked, we try to minimize the time a lock is held by locking only where it is essential to do so. A section of code protected by a lock is called a *critical section*. To keep code fast and free of problems related to locking, we minimize the size of critical sections.

The standard-library `mutexes` provide *exclusive ownership semantics*. That is, a single `thread` (at a time) has exclusive access to the resource. There are other kinds of `mutexes`. For example, multiple-reader-single-writer `mutexes` are popular, but the standard library does not (yet) offer one. If you need a different kind of `mutex`, use one offered by a specific system or write it yourself.

# 42.3.1.1 `mutex` and `recursive_mutex`

Class `mutex` offers a simple set of operations:

| mutex (§iso.30.4.1.2.1) | |
|---|---|
| `mutex m;` | Default constructor: `m` is not owned by any thread; `constexpr`; `noexcept` |
| `m.~mutex()` | Destructor: undefined behavior if owned |
| `m.lock()` | Acquire `m`; block until ownership is acquired |
| `m.try_lock()` | Try to acquire `m`; did acquisition succeed? |
| `m.unlock()` | Release `m` |
| `native_handle_type nh=m.native_handle()` | An implementation-defined system mutex type `nh` is the system handle for the mutex `m` |

A `mutex` cannot be copied or moved. Think of a `mutex` as a resource, rather than a handle of a resource. In fact, a `mutex` is typically implemented as a handle to a system resource, but since that system resource cannot be shared, leaked, copied, or moved, it is usually a spurious complication to think of them as separate.

The basic uses of a `mutex` are very simple. For example:

```
```cpp
mutex cout_mutex; // initialized to "not owned by any thread"

void hello()
{
    cout_mutex.lock();
    cout << "Hello, ";
    cout_mutex.unlock();
}
```
```