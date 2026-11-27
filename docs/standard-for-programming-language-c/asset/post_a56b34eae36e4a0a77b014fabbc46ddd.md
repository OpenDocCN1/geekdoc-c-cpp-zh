
```
// global flag, regular function
void init();
std::once_flag flag;

void f() {
    std::call_once(flag, init);
}

// function static, function object
struct initializer {
    void operator()() {};
};

void g() {
    static std::once_flag flag2;
    std::call_once(flag2, initializer());
}

// object flag, member function
class information {
    std::once_flag verified;
    void verify();
public:
    void verify() { std::call_once(verified, &information::verify, *this); }
};

// end example
```

## 30.5 Condition variables [thread.condition]

- 1 Condition variables provide synchronization primitives used to block a thread until notified by some other thread that some condition is met or until a system time is reached. Class condition_variable provides a condition variable that can only wait on an object of type unique_lock<mutex>, allowing maximum efficiency on some platforms. Class condition_variable_any provides a general condition variable that can wait on objects of user-supplied lock types.

- 2 Condition variables permit concurrent invocation of the wait, wait_for, wait_until, notify_one and notify_all member functions.

- 3 The execution of notify_one and notify_all shall be atomic. The execution of wait, wait_for, and wait_until shall be performed in three atomic parts:
  - 1. the release of the mutex and entry into the waiting state;
  - 2. the unblocking of the wait; and
  - 3. the reacquisition of the lock.

- 4 The implementation shall behave as if all executions of notify_one, notify_all, and each part of the wait, wait_for, and wait_until executions are executed in a single unspecified total order consistent with the “happens before” order.

- 5 Condition variable construction and destruction need not be synchronized.

## 30.5.1 Header <condition_variable> synopsis [condition_variable.syn]

```
namespace std {
    class condition_variable;
    class condition_variable_any;
}
```

```
void notify_all_at_thread_exit(condition_variable& cond, unique_lock<mutex> lk);

enum class cv_status { no_timeout, timeout };
}
```

## 30.5.2 Non-member functions

```
void notify_all_at_thread_exit(condition_variable& cond, unique_lock<mutex> lk);
```

- 1 Requires: lk is locked by the calling thread and either
  - (1.1) — no other thread is waiting on cond, or
  - (1.2) — lk.mutex() returns the same value for each of the lock arguments supplied by all concurrently waiting (via wait, wait_for, or wait_until) threads.

- 2 Effects: Transfers ownership of the lock associated with lk into internal storage and schedules cond to be notified when the current thread exits, after all objects of thread storage duration associated with the current thread have been destroyed. This notification shall be as if:
  lk.unlock();
  cond.notify_all();

- 3 Synchronization: The implied lk.unlock() call is sequenced after the destruction of all objects with thread storage duration associated with the current thread.

- 4 [ Note: The supplied lock will be held until the thread exits, and care must be taken to ensure that this does not cause deadlock due to lock ordering issues. After calling notify_all_at_thread_exit it is recommended that the thread should be exited as soon as possible, and that no blocking or time-consuming tasks are run on that thread. — end note ]

- 5 [ Note: It is the user's responsibility to ensure that waiting threads do not erroneously assume that the thread has finished if they experience spurious wakeups. This typically requires that the condition being waited for is satisfied while holding the lock on lk, and that this lock is not released and reacquired prior to calling notify_all_at_thread_exit. — end note ]

## 30.5.3 Class condition_variable

```
namespace std {
class condition_variable {
public:
condition_variable();
~condition_variable();
condition_variable(const condition_variable&) = delete;
condition_variable& operator=(const condition_variable&) = delete;
void notify_one() noexcept;
void notify_all() noexcept;
void wait(unique_lock<mutex>& lock);
template <class Predicate>
void wait(unique_lock<mutex>& lock, Predicate pred);
template <class Clock, class Duration>
cv_status wait_until(unique_lock<mutex>& lock,
const chrono::time_point<Clock, Duration>& abs_time);
template <class Clock, class Duration, class Predicate>
bool wait_until(unique_lock<mutex>& lock,
const chrono::time_point<Clock, Duration>& abs_time,
Predicate pred);
}
```

- 1) The class condition_variable shall be a standard-layout class (Clause 9).

```
condition_variable();
```

- 2) Effects: Constructs an object of type condition_variable.

- 3) Throws: system_error when an exception is required (30.2.2).

- 4) Error conditions:
  - (4.1) — resource_unavailable_try_again — if some non-memory resource limitation prevents initialization.

```
~condition_variable();
```

- 5) Requires: There shall be no thread blocked on *this. [Note: That is, all threads shall have been notified; they may subsequently block on the lock specified in the wait. This relaxes the usual rules, which would have required all wait calls to happen before destruction. Only the notification to unblock the wait must happen before destruction. The user must take care to ensure that no threads wait on *this once the destructor has been started, especially when the waiting threads are calling the wait functions in a loop or using the overloads of wait, wait_for, or wait_until that take a predicate. —end note]

- 6) Effects: Destroys the object.

```
void notify_one() noexcept;
```

- 7) Effects: If any threads are blocked waiting for *this, unblocks one of those threads.

```
void notify_all() noexcept;
```

- 8) Effects: Unblocks all threads that are blocked waiting for *this.

```
void wait(unique_lock<mutex>& lock);
```

- 9) Requires: lock.owns_lock() is true and lock.mutex() is locked by the calling thread, and either
  - (9.1) — no other thread is waiting on this condition_variable object or
  - (9.2) — lock.mutex() returns the same value for each of the lock arguments supplied by all concurrently waiting (via wait, wait_for, or wait_until) threads.

- 10) Effects:
  - (10.1) — Atomically calls lock.unlock() and blocks on *this.
  - (10.2) — When unblocked, calls lock.lock() (possibly blocking on the lock), then returns.
  - (10.3) — The function will unblock when signaled by a call to notify_one() or a call to notify_all(), or spuriously.

Remarks: If the function fails to meet the postcondition, terminate() shall be called (15.5.1). [Note: This can happen if the re-locking of the mutex throws an exception. — end note]
Postconditions: lock.owns_lock() is true and lock.mutex() is locked by the calling thread.
Throws: Nothing.

```
template <class Predicate>
void wait(unique_lock<mutex>& lock, Predicate pred);
```

Requires: lock.owns_lock() is true and lock.mutex() is locked by the calling thread, and either
  - no other thread is waiting on this condition_variable object or
  - lock.mutex() returns the same value for each of the lock arguments supplied by all concurrently waiting (via wait, wait_for, or wait_until) threads.

Effects: Equivalent to:
while (!pred())
wait(lock);

Remarks: If the function fails to meet the postcondition, terminate() shall be called (15.5.1). [Note: This can happen if the re-locking of the mutex throws an exception. — end note]

Postconditions: lock.owns_lock() is true and lock.mutex() is locked by the calling thread.

Throws: Any exception thrown by pred.

```
template <class Clock, class Duration>
cv_status wait_until(unique_lock<mutex>& lock,
const chrono::time_point<Clock, Duration>& abs_time);
```

Requires: lock.owns_lock() is true and lock.mutex() is locked by the calling thread, and either
  - no other thread is waiting on this condition_variable object or
  - lock.mutex() returns the same value for each of the lock arguments supplied by all concurrently waiting (via wait, wait_for, or wait_until) threads.

Effects:
  - Atomically calls lock.unlock() and blocks on *this.
  - When unblocked, calls lock.lock() (possibly blocking on the lock), then returns.
  - The function will unblock when signaled by a call to notify_one(), a call to notify_all(), expiration of the absolute timeout (30.2.4) specified by abs_time, or spuriously.
  - If the function exits via an exception, lock.lock() shall be called prior to exiting the function.

Remarks: If the function fails to meet the postcondition, terminate() shall be called (15.5.1). [Note: This can happen if the re-locking of the mutex throws an exception. — end note]

Postconditions: lock.owns_lock() is true and lock.mutex() is locked by the calling thread.

Returns: cv_status::timeout if the absolute timeout (30.2.4) specified by abs_time expired, otherwise
cv_status::no_timeout.

Throws: Timeout-related exceptions (30.2.4).

```
template <class Rep, class Period>
cv_status wait_for(unique_lock<mutex>& lock,
const chrono::duration<Rep, Period>& rel_time);
```

Requires: lock.owns_lock() is true and lock.mutex() is locked by the calling thread, and either
  - no other thread is waiting on this condition_variable object or
