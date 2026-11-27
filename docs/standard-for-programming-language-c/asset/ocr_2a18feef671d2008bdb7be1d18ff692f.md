```
namespace std {
class shared_mutex;
class shared_timed_mutex;
template <class Mutex> class shared_lock;
template <class Mutex>
void swap(shared_lock<Mutex>& x, shared_lock<Mutex>& y) noexcept;
}
```

# 30.4.3 Mutex requirements

# 30.4.3.1 In general

1 A mutex object facilitates protection against data races and allows safe synchronization of data between execution agents (30.2.5). An execution agent _owns_ a mutex from the time it successfully calls one of the lock functions until it calls unlock. Mutexes can be either recursive or non-recursive, and can grant simultaneous ownership to one or many execution agents. Both recursive and non-recursive mutexes are supplied.

# 30.4.3.2 Mutex types

1 The mutex types are the standard library types mutex, recursive_mutex, timed_mutex, recursive_timed_mutex, shared_mutex, and shared_timed_mutex. They shall meet the requirements set out in this section. In this description, m denotes an object of a mutex type.

2 The mutex types shall meet the Lockable requirements (30.2.5.3).

3 The mutex types shall be DefaultConstructible and Destructible. If initialization of an object of a mutex type fails, an exception of type system_error shall be thrown. The mutex types shall not be copyable or movable.

4 The error conditions for error codes, if any, reported by member functions of the mutex types shall be:

+   (4.1) — resource_unavailable_try_again — if any native handle type manipulated is not available.
+   (4.2) — operation_not_permitted — if the thread does not have the privilege to perform the operation.
+   (4.3) — invalid_argument — if any native handle type manipulated as part of mutex construction is incorrect.

5 The implementation shall provide lock and unlock operations, as described below. For purposes of determining the existence of a data race, these behave as atomic operations (1.10). The lock and unlock operations on a single mutex shall appear to occur in a single total order. [Note: This can be viewed as the modification order (1.10) of the mutex. — end note] [Note: Construction and destruction of an object of a mutex type need not be thread-safe; other synchronization should be used to ensure that mutex objects are initialized and visible to other threads. — end note]

6 The expression m.lock() shall be well-formed and have the following semantics:

+   7 Requires: If m is of type mutex, timed_mutex, shared_mutex, or shared_timed_mutex, the calling thread does not own the mutex.
+   8 Effects: Blocks the calling thread until ownership of the mutex can be obtained for the calling thread.
+   9 Postconditions: The calling thread owns the mutex.
+   10 Return type: void.
+   11 Synchronization: Prior unlock() operations on the same object shall synchronize with (1.10) this operation.
+   12 Throws: system_error when an exception is required (30.2.2).
+   13 Error conditions:

+   (13.1) — operation_not_permitted — if the thread does not have the privilege to perform the operation.
+   (13.2) — resource_deadlock_would_occur — if the implementation detects that a deadlock would occur.