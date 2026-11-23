A constructor accepting a reference to a mutex and a relative time. The constructor tries to get a lock on the mutex with the given relative timeout.

```
template <class Rep, class Period>
unique_lock(mutex_type& m, const chrono::duration<Rep, Period>& rel_time);
```

The unique_lock class also has the following methods: lock(), try_lock(), try_lock_for() and try_lock_until(), which behave as explained in the section on timed mutex classes earlier in this chapter. You can use the owns_lock() method to see if the lock has been acquired.

C++11 also has support for obtaining locks on multiple mutex objects at once. For this, you can use the generic lock() variant template function. Variadic template functions are discussed in Chapter 20.

```
template <class L1, class L2, class... L3> void lock(L1&, L2&, L3&...);
```

This generic function locks all the mutex objects in order. If one of the mutex lock calls throws an exception, unlock() is called on all locks that have already been obtained.

There is also a generic try_lock() function:

```
template <class L1, class L2, class... L3> int try_lock(L1&, L2&, L3&...);
```

try_lock() tries to obtain a lock on all the given mutex objects by calling try_lock() on each of them in sequence. It returns -1 if all calls to try_lock() succeed. If any try_lock() fails, unlock() is called on all locks that have already been obtained, and the return value is the zero-based index of the parameter position of the mutex on which try_lock() failed.

> When your threads need to acquire multiple locks at once, it is recommended to use the generic try_lock() or lock(), always using the same order for the mutex arguments. If you don't use the same order for the mutex arguments, deadlocks might occur.

The following example demonstrates how to use the generic lock() function. The process() function first creates two locks, one for each mutex, and gives an instance of std::defer_lock_t as argument to tell unique_lock not to acquire the lock during construction. The call to lock() will then acquire both locks:

```
mutex mtx1;
mutex mtx2;
void process()
{
    unique_lock<mutex> lock1(mtx1, defer_lock_t());
    unique_lock<mutex> lock2(mtx2, defer_lock_t());
    lock(lock1, lock2);
    // Locks acquired
}
```