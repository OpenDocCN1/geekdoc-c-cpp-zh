# 18.5 Mutexes and Locks

The defer_lock flag can, for example, be used to create one or multiple locks and lock them later:

```
```cpp
std::mutex m1;
std::mutex m2;

std::unique_lock<std::mutex> lockM1(m1, std::defer_lock);
std::unique_lock<std::mutex> lockM2(m2, std::defer_lock);

...

std::lock (m1, m2); // lock both mutexes (or none if not possible)
```
```

In addition, class unique_lock provides the ability to release() its mutex or to transfer the ownership of a mutex to another lock. See Section 18.5.2, page 1000, for details.

With both a lock_guard and a unique_lock, we can now implement a naive example, where one thread waits for another by polling a ready flag:

```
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
```