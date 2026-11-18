+   — When unblocked, calls lock.lock() (possibly blocking on the lock), then returns.
+   — The function will unblock when signaled by a call to notify_one() or a call to notify_all(), or spuriously.
+   — If the function exits via an exception, lock.lock() shall be called prior to exiting the function scope.

11 Postcondition: lock.owns_lock() is true and lock.mutex() is locked by the calling thread.
12 Throws: system_error when an exception is required (30.2.2).
13 Error conditions:
— equivalent error condition from lock.lock() or lock.unlock().

```
template <class Predicate>
void wait(unique_lock<mutex>& lock, Predicate pred);
```

14 Requires: lock.owns_lock() is true and lock.mutex() is locked by the calling thread, and either
— no other thread is waiting on this condition_variable object or
— lock.mutex() returns the same value for each of the lock arguments supplied by all concurrently waiting (via wait or timed_wait) threads.
15 Effects:
while (!pred())
wait(lock);

16 Postcondition: lock.owns_lock() is true and lock.mutex() is locked by the calling thread.
17 Throws: std::system_error when an exception is required (30.2.2).
18 Error conditions:
— equivalent error condition from lock.lock() or lock.unlock().

```
template <class Clock, class Duration>
cv_status wait_until(unique_lock<mutex>& lock,
const chrono::time_point<Clock, Duration>& abs_time);
```

19 Requires: lock.owns_lock() is true and lock.mutex() is locked by the calling thread, and either
— no other thread is waiting on this condition_variable object or
— lock.mutex() returns the same value for each of the lock arguments supplied by all concurrently waiting (via wait, wait_for, or wait_until) threads.
20 Effects:
— Atomically calls lock.unlock() and blocks on *this.
— When unblocked, calls lock.lock() (possibly blocking on the lock), then returns.
— The function will unblock when signaled by a call to notify_one(), a call to notify_all(), expiration of the absolute timeout (30.2.4) specified by abs_time, or spuriously.
— If the function exits via an exception, lock.lock() shall be called prior to exiting the function scope.