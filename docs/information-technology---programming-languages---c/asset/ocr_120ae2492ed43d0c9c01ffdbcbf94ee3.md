# 30.4.2.2.2 unique_lock locking
[thread.lock.unique.locking]

```
void lock();
```

1 Effects: pm->lock()
2 Postcondition: owns == true
3 Throws: Any exception thrown by pm->lock(). system_error if an exception is required (30.2.2). system_error with an error condition of operation_not_permitted if pm is 0. system_error with an error condition of resource_deadlock_would_occur if on entry owns is true.

```
bool try_lock();
```

4 Requires: The supplied Mutex shall meet the Lockable requirements (30.2.5.3).
5 Effects: pm->try_lock()
6 Returns: The value returned by the call to try_lock().
7 Postcondition: owns == res, where res is the value returned by the call to try_lock().
8 Throws: Any exception thrown by pm->try_lock(). system_error if an exception is required (30.2.2). system_error with an error condition of operation_not_permitted if pm is 0. system_error with an error condition of resource_deadlock_would_occur if on entry owns is true.

```
template <class Clock, class Duration>
bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
```

9 Requires: The supplied Mutex type shall meet the TimedLockable requirements (30.2.5.4).
10 Effects: pm->try_lock_until(abs_time).
11 Returns: The value returned by the call to try_lock_until(abs_time).
12 Postcondition: owns == res, where res is the value returned by the call to try_lock_until(abs_time).
13 Throws: Any exception thrown by pm->try_lock_until(). system_error if an exception is required (30.2.2). system_error with an error condition of operation_not_permitted if pm is 0. system_error with an error condition of resource_deadlock_would_occur if on entry owns is true.

```
template <class Rep, class Period>
bool try_lock_for(const chrono::duration<Rep, Period>& rel_time);
```

14 Requires: The supplied Mutex type shall meet the TimedLockable requirements (30.2.5.4).
15 Effects: pm->try_lock_for(rel_time).
16 Returns: The value returned by the call to try_lock_until(rel_time).
17 Postcondition: owns == res, where res is the value returned by the call to try_lock_for(rel_time).
18 Throws: Any exception thrown by pm->try_lock_for(). system_error if an exception is required (30.2.2). system_error with an error condition of operation_not_permitted if pm is 0. system_error with an error condition of resource_deadlock_would_occur if on entry owns is true.

```
void unlock();
```

19 Effects: pm->unlock()
20 Postcondition: owns == false

§ 30.4.2.2.2