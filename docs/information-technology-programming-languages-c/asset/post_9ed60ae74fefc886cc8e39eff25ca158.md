
A thread that owns a recursive_timed_mutex object may acquire additional levels of ownership by calling lock(), try_lock(), try_lock_for(), or try_lock_until() on that object. It is unspecified how many levels of ownership may be acquired by a single thread. If a thread has already acquired the maximum level of ownership for a recursive_timed_mutex object, additional calls to try_lock(), try_lock_for(), or try_lock_until() shall fail, and additional calls to lock() shall throw an exception of type system_error. A thread shall call unlock() once for each level of ownership acquired by calls to lock(), try_lock(), try_lock_for(), and try_lock_until(). Only when all levels of ownership have been released may ownership of the object be acquired by another thread.

The behavior of a program is undefined if:

- (4.1) — it destroys a recursive_timed_mutex object owned by any thread, or
- (4.2) — a thread terminates while owning a recursive_timed_mutex object.

## 33.4.3.4 Shared mutex types [thread.sharedmutex.requirements]

1 The standard library types shared_mutex and shared_timed_mutex are shared mutex types. Shared mutex types shall meet the requirements of mutex types (33.4.3.2), and additionally shall meet the requirements set out below. In this description, m denotes an object of a shared mutex type.

2 In addition to the exclusive lock ownership mode specified in 33.4.3.2, shared mutex types provide a shared lock ownership mode. Multiple execution agents can simultaneously hold a shared lock ownership of a shared mutex type. But no execution agent shall hold a shared lock while another execution agent holds an exclusive lock on the same shared mutex type, and vice-versa. The maximum number of execution agents which can share a shared lock on a single shared mutex type is unspecified, but shall be at least 10000. If more than the maximum number of execution agents attempt to obtain a shared lock, the excess execution agents shall block until the number of shared locks are reduced below the maximum amount by other execution agents releasing their shared lock.

3 The expression m.lock_shared() shall be well-formed and have the following semantics:

- 4 Requires: The calling thread has no ownership of the mutex.
- 5 Effects: Blocks the calling thread until shared ownership of the mutex can be obtained for the calling thread. If an exception is thrown then a shared lock shall not have been acquired for the current thread.
- 6 Postconditions: The calling thread has a shared lock on the mutex.
- 7 Return type: void.
- 8 Synchronization: Prior unlock() operations on the same object shall synchronize with (4.7) this operation.
- 9 Throws: system_error when an exception is required (33.2.2).
- 10 Error conditions:
  - (10.1) — operation_not_permitted — if the thread does not have the privilege to perform the operation.
  - (10.2) — resource_deadlock_would_occur — if the implementation detects that a deadlock would occur.

11 The expression m.unlock_shared() shall be well-formed and have the following semantics:

- 12 Requires: The calling thread shall hold a shared lock on the mutex.
- 13 Effects: Releases a shared lock on the mutex held by the calling thread.
- 14 Return type: void.
- 15 Synchronization: This operation synchronizes with (4.7) subsequent lock() operations that obtain ownership on the same object.
- 16 Throws: Nothing.

The expression m.try_lock_shared() shall be well-formed and have the following semantics:
Requires: The calling thread has no ownership of the mutex.
Effects: Attempts to obtain shared ownership of the mutex for the calling thread without blocking. If shared ownership is not obtained, there is no effect and try_lock_shared() immediately returns. An implementation may fail to obtain the lock even if it is not held by any other thread.
Return type: bool.
Returns: true if the shared ownership lock was acquired, false otherwise.
Synchronization: If try_lock_shared() returns true, prior unlock() operations on the same object synchronize with (4.7) this operation.
Throws: Nothing.

### 33.4.3.4.1 Class shared_mutex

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

The class shared_mutex provides a non-recursive mutex with shared ownership semantics.

The class shared_mutex shall satisfy all of the shared mutex requirements (33.4.3.4). It shall be a standard-layout class (Clause 12).

The behavior of a program is undefined if:

- (3.1) — it destroys a shared_mutex object owned by any thread,
- (3.2) — a thread attempts to recursively gain any ownership of a shared_mutex, or
- (3.3) — a thread terminates while possessing any ownership of a shared_mutex.

shared_mutex may be a synonym for shared_timed_mutex.

## 33.4.3.5 Shared timed mutex types

The standard library type shared_timed_mutex is a shared timed mutex type. Shared timed mutex types shall meet the requirements of timed mutex types (33.4.3.3), shared mutex types (33.4.3.4), and additionally shall meet the requirements set out below. In this description, m denotes an object of a shared timed mutex type, rel_type denotes an object of an instantiation of duration (23.17.5), and abs_time denotes an object of an instantiation of time_point (23.17.6).

The expression m.try_lock_shared_for(rel_time) shall be well-formed and have the following semantics:
Requires: The calling thread has no ownership of the mutex.
Effects: Attempts to obtain shared lock ownership for the calling thread within the relative timeout (33.2.4) specified by rel_time. If the time specified by rel_time is less than or equal to rel_time.zero(), the function attempts to obtain ownership without blocking (as if by calling try_lock_shared()). The function shall return within the timeout specified by rel_time only if it has obtained shared ownership of the mutex object. [Note: As with try_lock(), there is no guarantee that ownership will be obtained if the lock is available, but implementations are expected to make a strong effort to do so. — end note] If an exception is thrown then a shared lock shall not have been acquired for the current thread.
Return type: bool.
Returns: true if the shared lock was acquired, false otherwise.
Synchronization: If try_lock_shared_for() returns true, prior unlock() operations on the same object synchronize with (4.7) this operation.
Throws: Timeout-related exceptions (33.2.4).

The expression m.try_lock_shared_until(abs_time) shall be well-formed and have the following semantics:
Requires: The calling thread has no ownership of the mutex.
Effects: The function attempts to obtain shared ownership of the mutex. If abs_time has already passed, the function attempts to obtain shared ownership without blocking (as if by calling try_lock_shared()). The function shall return before the absolute timeout (33.2.4) specified by abs_time only if it has obtained shared ownership of the mutex object. [Note: As with try_lock(), there is no guarantee that ownership will be obtained if the lock is available. — end note] If an exception is thrown then a shared lock shall not have been acquired for the current thread.
Return type: bool.
Returns: true if the shared lock was acquired, false otherwise.
Synchronization: If try_lock_shared_until() returns true, prior unlock() operations on the same object synchronize with (4.7) this operation.
Throws: Timeout-related exceptions (33.2.4).

### 33.4.3.5.1 Class shared_timed_mutex [thread.sharedtimedmutex.class]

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
