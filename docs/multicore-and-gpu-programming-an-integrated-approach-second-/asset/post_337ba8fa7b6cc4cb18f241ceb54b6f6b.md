
```cpp
if (currState == UNLOCKED)
    if (lockState.compare_exchange_weak(currState, WRITERIN))
    {
        return;
        this_thread::yield();
    }
}

// RWLock::unlock()
void RWLock::unlock()
{
    while (true)
    {
        int currState = lockState.load();
        if (currState == WRITERIN)
        {
            if (lockState.compare_exchange_weak(currState, UNLOCKED))
                return;
        }
        else
        {
            if (lockState.compare_exchange_weak(currState, currState - 1))
                return;
        }
    }
}
```

The key points of Listing 3.24 are:

- An atomic integer (lockState defined on line 10) is used to keep track of the lock's state. The value of lockState can be one of the following:
  - Zero: represented by the UNLOCKED symbolic constant, declared at line 4.
  - Negative: represented by the WRITERIN symbolic constant, which corresponds to a writer holding the lock.
  - Positive: corresponds to the number of readers holding the lock.
- The same while-compare_exchange_weak loop structure as shown in Listing 3.23 is used wherever we need to change the state of the lock. The only difference is that we are now having multiple states instead of just two, which also means that some extra checking is necessary before a compare-and-exchange is attempted. For example, in the lockRead() method, we need to check that the lock is not owned by a writer (line 29) before trying to increment lockState. Similarly, in lockWrite() we need to make sure that the lock is UNLOCKED before trying to acquire it.
- Just a single unlock() method is required, as the value of lockState is enough to determine what change needs to be performed (line 57 for writers and line 62 for readers).

Using our new `RWLock` is as simple as:

```cpp
// File: atomic_rw_lock.cpp

void Reader::operator()() // reader thread
{
    l->lockRead();
    //--> reader critical section
    printf("Reader %i runs critical section\n", ID);
    l->unlock();
}

void Writer::operator()() // writer thread
{
    l->lockWrite();
    // writer critical section
    printf("Writer %i runs critical section\n", ID);
    l->unlock();
}
```

Compiling and running the above program requires linking against the `atomic` library in GCC and Clang:

```bash
$ g++ atomic_rw_lock.cpp -pthread -latomic -o atomic_rw_lock
$ ./atomic_rw_lock 5 20
```

Our `atomic<int>`-based solution can work well enough in circumstances of low contention, i.e., the threads will not waste much time waiting in the while loops. Otherwise a lock-based solution would be more efficient.

### 3.8.1 Memory ordering

The atomic methods listed above include in their signature one or more optional parameters that have to do with "memory ordering". Memory ordering is concerned with interthread coordination, i.e., how memory operations performed in one thread are perceived by other threads, or, in other words, how modifications to shared variables are communicated to the threads that access them. These settings have no effect on the operations conducted within one thread, in the sense that one thread is always up-to-date with the changes it has performed.

To understand why this is an issue that a programmer has to be concerned with, we have to understand the root of the problem: the existence of multi-level disjoint caches and register files in use by modern microprocessors. At any point in time, multiple copies of a variable/memory location may exist across those caches and/or registers (on different cores). The proper thing to do is to somehow make sure that all the copies stay consistent, i.e., are identical throughout the lifetime of a program and its threads. However, cache coherency protocols (see also Section 8.12.2) can be expensive, forcing CPU cores to wait while changes are propagated across all cores.

The alternative is to have inconsistent copies, but construct the program logic so that such differences can be tolerated without influencing the correctness of the program. This is where "memory ordering" comes into play. We can specify alternative ways of handling change propagation to other threads, based on the operation performed on an atomic variable. This way a programmer can fine-tune what kind of mechanism is sufficient while incurring the minimum amount of overhead.

The C++11 standard established the following memory orderings:

- memory_order_relaxed: there are no synchronization or ordering constraints imposed on other threads' reads or writes.
- memory_order_acquire: used in a load operation, to make sure that all writes in other threads to the concerned atomic variable are visible in the current thread.
- memory_order_consume: this is identical in functionality to memory_order_acquire, but it may be more efficient in certain hardware platforms. The gain in performance is achieved by having data dependencies that ensure change propagation from other threads, instead of requiring a memory fence operation to ensure all changes become available.
- memory_order_release: used in a store operation to ensure that the changes from the current thread become visible in other threads that acquire/read the same atomic variable.
- memory_order_acq_rel: used in read-modify-write operation (e.g., compare_exchange_), where both an acquire operation is performed for the read part and a release operation is performed for the write part. Hence changes from other threads become visible before the read, and the change from the current thread becomes visible to other threads after the write.
- memory_order_seq_cst: short for "sequentially consistent," i.e., a load operation performs an acquire and a write operation performs a release. This is the most strict ordering, and it is the default one in order to ensure program correctness.

These settings can be used to establish three different modes of operation:

1. Relaxed: using the memory_order_relaxed setting, the changes are not forcefully propagated to the other cores, allowing each thread to see different values and value sequences of a variable. This is akin to maintaining a linear list of values for each variable/memory location. Each thread can "see/read" from the list when trying to read the variable, either the last value was written (existing in its cache) or any of the values that were subsequently written to that variable by other threads (signifying that change in the value reached its CPU cache).
2. Acquire-release: by using memory_order_acquire and memory_order_release, changes are propagated between pairs of threads. The thread that does the writing needs to use memory_order_release, and the thread that does the reading needs to use memory_order_acquire. memory_order_acq_rel and memory_order_consume belong to this mode as well, utilized by methods other than store and load.
3. Sequentially consistent: using memory_order_seq_cst all threads see the same values of a variable by forcing change propagation. This is the default operation, but it can be costly on architectures that do not have proper hardware support for memory consistency.

To better appreciate what all the above mean, the following example illustrates the kind of behavior relaxed ordering can produce:

### Listing 3.25: An illustration of relaxed memory ordering operation.

```cpp
// Listing 3.25: relaxed.cpp

#include <cassert>

...
atomic<bool> x, y;

void thr1() {
    x.store(true, memory_order_relaxed);
    y.store(true, memory_order_relaxed);
}

void thr2() {
    bool temp = false;
    while (!temp)
        temp = y.load(memory_order_relaxed);
    assert(x.load(memory_order_relaxed) == true);
}

int main(int argc, char *argv) {
    thread t1(thr1);
    thread t2(thr2);
    t1.join();
    t2.join();
    return 0;
}
```

The thread executing thr2() above performs a busy-waiting loop until the change to atomic Boolean y from thr1() is detected. It then proceeds to verify that the x atomic Boolean is also true (line 17). It is possible for the above code to trigger the assert function, abnormally terminating the program, despite having the x variable set prior to y in thr1(). The reason is of course the use of the relaxed memory ordering in all atomic variable operations. To compile and test the above code, one needs to type (more on why optimization is required to follow):

```bash
$ g++ relaxed.cpp -o relaxed -pthread -latomic -O2
$ ./relaxed
```

Unfortunately, getting the assertion to fail requires an architecture that does not offer strong memory consistency, which is not the case for the x86-64 architecture.

To prevent triggering the assertion while avoiding the overhead of sequential consistency, we could have:
