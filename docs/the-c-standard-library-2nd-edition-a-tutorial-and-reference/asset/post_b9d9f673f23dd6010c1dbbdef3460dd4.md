
When we introduce a public member function that might call other public member functions, this can become complicated:

```
void createTableAndInsertData (...)
{
    std::lock_guard<std::mutex> lg(dbMutex);
    ...
    createTable(...); // ERROR: deadlock because dbMutex is locked again
}
```

Calling createTableAndInsertData() will result in a deadlock because after locking dbMutex, the call of createTable() will try to lock dbMutex again, which will block until the lock of dbMutex is available, which will never happen because createTableAndInsertData() will block until createTable() is done.

The C++ standard library permits the second attempt to throw a std::system_error (see Section 4.3.1, page 43) with the error code resource_deadlock_would_occur (see Section 4.3.2, page 45) if the platform detects such a deadlock. But this is not required and is often not the case.

By using a recursive_mutex, this behavior is no problem. This mutex allows multiple locks by the same thread and releases the lock when the last corresponding unlock() call is called:

```
class DatabaseAccess
{
private:
    std::recursive_mutex dbMutex;
    // state of database access
public:
    void insertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
    }
    void insertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
    }
    void createTableAndInsertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
        createTable(...); // OK: no deadlock
    }
    ...
};
```

## Tried and Timed Locks

Sometimes a program wants to acquire a lock but doesn't want to block (forever) if this is not possible. For this situation, mutexes provide a `try_lock()` member function that *tries* to acquire a lock. If it succeeds, it returns true; if not, false.

To still be able to use a `lock_guard` so that any exit from the current scope unlocks the mutex, you can pass an additional argument `adopt_lock` to its constructor:

```
std::mutex m;

// try to acquire a lock and do other stuff while this isn't possible
while (m.try_lock() == false) {
    doSomeOtherStuff();
}
std::lock_guard<std::mutex> lg(m, std::adopt_lock);
...
```

Note that `try_lock()` might fail spuriously. That is, it might fail (return false) even if the lock is not taken.20

To wait only for a particular amount of time, you can use a timed mutex. The special mutex classes `std::timed_mutex` and `std::recursive_timed_mutex` additionally allow calling `try_lock_for()` or `try_lock_until()` to wait for at most a specified duration of time or until a specified point in time has arrived. This, for example, might help if you have real-time requirements or want to avoid possible deadlock situations. For example:

```
std::timed_mutex m;

// try for one second to acquire a lock
if (m.try_lock_for(std::chrono::seconds(1))) {
    std::lock_guard<std::timed_mutex> lg(m, std::adopt_lock);
    ...
} else {
    couldNotGetTheLock();
}
```

Note that `try_lock_for()` and `try_lock_until()` usually will differ when dealing with system-time adjustments (see Section 5.7.5, page 160, for details).

## Dealing with Multiple Locks

Usually a thread should lock only one mutex at a time. However, it is sometimes necessary to lock more than one mutex (for example, to transfer data from one protected resource to another). In that case, dealing with the lock mechanisms introduced so far can become complicated and risky. You might get the first but not the second lock, or deadlock situations may occur if you lock the same locks in a different order.

The C++ standard library, therefore, provides convenience functions to try to lock multiple mutexes. For example:

```
std::mutex m1;
std::mutex m2;
...
{
    std::lock(m1, m2); // lock both mutexes (or none if not possible)
    std::lock_guard<std::mutex> lockM1(m1, std::adopt_lock);
    std::lock_guard<std::mutex> lockM2(m2, std::adopt_lock);
    ...
} // automatically unlock all mutexes
```

The global std::lock() locks all mutexes passed as arguments, blocking until all mutexes are locked or until an exception is thrown. In the latter case, it unlocks mutexes already successfully locked. As usual, after successful locking, you can and should use a lock guard initialized with adopt_lock as second argument to ensure that, in any case, the mutexes are unlocked when leaving the scope. Note that this lock() provides a deadlock-avoidance mechanism, which, however, means that the order of locking inside a multiple lock is undefined.

In the same way, you can try to acquire multiple locks without blocking if not all locks are available. The global std::try_lock() returns -1 if all locks were possible. If not, the return value is the zero-based index of the first failed lock. In that case, all succeeded locks are unlocked again. For example:

```
std::mutex m1;
std::mutex m2;

int idx = std::try_lock(m1, m2); // try to lock both mutexes
if (idx < 0) { // both locks succeeded
    std::lock_guard<std::mutex> lockM1(m1, std::adopt_lock);
    std::lock_guard<std::mutex> lockM2(m2, std::adopt_lock);
    ...
} // automatically unlock all mutexes
else { // idx has zero-based index of first failed lock
    std::cerr << "could not lock mutex " << idx+1 << std::endl;
}
```

Note that this try_lock() does not provide a deadlock-avoidance mechanism. Instead, it guarantees that the locks are tried in the order of the passed arguments.

Note also that calling try_lock() or try_lock() without adopting the locks by a guard is usually not what was intended. Although the code looks like it creates locks that are released automatically when leaving the scope, this is not the case. The mutexes will remain locked:

```
std::mutex m1;
std::mutex m2;
...
{
std::lock(m1, m2); // lock both mutexes (or none if possible)
// no lock adopted
...
}
... // OOPS: mutexes are still locked !!!
```

20 This behavior is provided for memory-ordering reasons but is not widely known. Thanks to Hans Boehm and Bartosz Milewski for pointing it out.

## Class unique_lock

Besides class lock_guard<>, the C++ standard library provides class unique_lock<>, which is a lot more flexible when dealing with locks for mutexes. Class unique_lock<> provides the same interface as class lock_guard<>, plus the ability to program explicitly when and how to lock or unlock its mutex. Thus, this lock object may or may not have a mutex locked (also known as owning a mutex). This differs from a lock_guard<>, which always has an object locked throughout its lifetime.21 In addition, for unique locks you can query whether the mutex is currently locked by calling owns_lock() or operator bool().

The major advantage of this class style is that when the mutex is locked at destruction time, the destructor automatically calls unlock() for it. If no mutex is locked, the destructor does nothing.

Compared to class lock_guard, class unique_lock provides the following supplementary constructors:

- You can pass try_to_lock for a nonblocking attempt to lock a mutex:
    std::unique_lock<std::mutex> lock(mutex, std::try_to_lock);
    ...
    if (lock) { // if lock was successful
      ...
    }

- You can pass a duration or timepoint to the constructor to try to lock for a specific period of time:
    std::unique_lock<std::timed_mutex> lock(mutex,
      std::chrono::seconds(1));
    ...

- You can pass defer_lock to initialize the lock without locking the mutex (yet):
    std::unique_lock<std::mutex> lock(mutex, std::defer_lock);
    ...
    lock.lock(); // or (timed) try_lock()
    ...

21 The name unique lock explains where this behavior comes from. As with unique pointers (see Section 5.2.5, page 98), you can move locks between scopes, but it is guaranteed that only one lock at a time owns a mutex.

## 18.5 Mutexes and Locks

The defer_lock flag can, for example, be used to create one or multiple locks and lock them later:

```cpp
std::mutex m1;
std::mutex m2;

std::unique_lock<std::mutex> lockM1(m1, std::defer_lock);
std::unique_lock<std::mutex> lockM2(m2, std::defer_lock);

...

std::lock(m1, m2); // lock both mutexes (or none if not possible)
```

In addition, class unique_lock provides the ability to release() its mutex or to transfer the ownership of a mutex to another lock. See Section 18.5.2, page 1000, for details.

With both a lock_guard and a unique_lock, we can now implement a naive example, where one thread waits for another by polling a ready flag:

```cpp
#include <mutex>

bool readyFlag;
std::mutex readyFlagMutex;

void thread1()
{
    // do something thread2 needs as preparation
    ...

    std::lock_guard<std::mutex> lg(readyFlagMutex);
    readyFlag = true;
}

void thread2()
{
    // wait until readyFlag is true (thread1 is done)
    {
        std::unique_lock<std::mutex> ul(readyFlagMutex);
        while (!readyFlag) {
            ul.unlock();
            std::this_thread::yield(); // hint to reschedule to the next thread
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            ul.lock();
        }
    } // release lock

    // do whatever shall happen after thread1 has prepared things
    ...
}
```
