
![](img/54b594caaf7430c479dc1b5dd490a4e6_830_0.png)

FIGURE 22-1

Of course, it's not always possible to split the problem into parts that can be executed independently of each other in parallel. But often it can be parallelized at least partially, resulting in a performance increase.

A difficult part in multithreaded programming is to parallelize your algorithm, which is highly dependent on the type of your algorithm. Other difficult parts are preventing race conditions and deadlocks. These will be discussed in the following section.

## Race Conditions and Deadlocks

Race conditions can occur when multiple threads want to read/write to a shared memory location. For example, suppose you have a shared variable and one thread increments this value while another thread decrements it. Incrementing and decrementing the value means that the current value needs to be retrieved from memory, incremented or decremented, and stored back in memory. On older architectures, for example PDP-11 and VAX, this used to be implemented with an INC processor instruction which was atomic. On multicore x86 processors, the INC instruction is not atomic anymore, meaning that the CPU could execute other instructions in the middle of this operation, which might cause the code to retrieve a wrong value.

The following table shows the result when the increment is finished executing before the decrement starts, and assumes that the initial value is 1:

| THREAD 1 (INCREMENT) | THREAD 2 (DECREMENT) |
| :--- | :--- |
| load value (value = 1) | |
| increment value (value = 2) | |
| store value (value = 2) | |
| | load value (value = 2) |
| | decrement value (value = 1) |
| | store value (value = 1) |

The final value stored in memory is 1. When the decrement thread is finished before the increment thread starts, the final value is also 1, as seen in the following table:

| THREAD 1 (INCREMENT) | THREAD 2 (DECREMENT) |
|---|---|
| | load value (value = 1) |
| | decrement value (value = 0) |
| | store value (value = 0) |
| load value (value = 0) | |
| increment value (value = 1) | |
| store value (value = 1) | |

However, when the instructions get interleaved on the CPU, the result is different:

| THREAD 1 (INCREMENT) | THREAD 2 (DECREMENT) |
|---|---|
| load value (value = 1) | |
| increment value (value = 2) | |
| | load value (value = 1) |
| | decrement value (value = 0) |
| store value (value = 2) | |
| | store value (value = 0) |

The final result in this case is 0. In other words, the effect of the increment operation is lost. This is a race condition.

> To prevent race conditions try to design your programs so that multiple threads do not need to read or write to shared memory locations. You can also use a synchronization method as described in the Mutual Exclusion section later in this chapter, or if possible, use atomic operations described in the next section.

If you opt to solve the race condition by using a synchronization method such as mutual exclusion, you might run into another common problem with multithreaded programming: deadlocks. Deadlocks are threads blocking indefinitely because they are waiting to acquire access to resources currently locked by other blocked threads.

For example, suppose you have two threads and two resources, A and B. Both threads require a lock on both resources, but they acquire the locks in different order. The following table shows this situation in pseudo code:

| THREAD 1 | THREAD 2 |
|---|---|
| Lock A | Lock B |
| Lock B | Lock A |
| // ... compute | // ... compute |
| Release B | Release A |
| Release A | Release B |

Now, imagine that the code in the two threads is executed in the following order:

- Thread 1: Lock A
- Thread 2: Lock B
- Thread 1: Lock B (waits, because lock held by Thread 2)
- Thread 2: Lock A (waits, because lock held by Thread 1)

Both threads are now waiting indefinitely, a deadlock situation. Figure 22-2 shows a graphical representation of this deadlock situation. Thread 1 is holding a lock on resource A and is waiting to get a lock on resource B. Thread 2 is holding a lock on resource B and is waiting to get a lock on resource A.

In this graphical representation, you see a cycle that depicts the deadlock situation. Both threads will wait indefinitely, unless you include mechanisms in your program to break these kinds of deadlocks. One possible solution is to try for a certain time to acquire a lock on a resource. If the lock could not be obtained within a certain time interval, the thread stops waiting and possibly releases other locks it is currently holding. The thread might then sleep for a little bit and try again later to acquire all the resources it needs. This method might give other threads the opportunity to acquire necessary locks and continue execution. Whether this method works or not depends heavily on your specific deadlock case.

![](img/54b594caaf7430c479dc1b5dd490a4e6_832_0.png)

Instead of using a workaround as described in the previous paragraph, you should try to avoid any possible deadlock situation altogether. If you need to acquire multiple locks, the recommended way is to use the standard std::lock() or std::try_lock() methods described later in the section on mutual exclusion. These methods will obtain or try to obtain a lock on several resources, doing their best to prevent deadlocks.

## ATOMIC OPERATIONS LIBRARY

C++11 introduces atomic types on which atomic operations can be applied. These allow atomic accesses, which means that concurrent reading and writing without additional synchronization is allowed. Reads will never result in undefined behavior.

The increment race condition example given in the previous section can be solved by using an atomic type. For example, the following code is not thread-safe and can show race condition behavior as explained earlier:

```cpp
int counter = 0; // Global variable
...
++counter; // Executed in multiple threads
```

To make this thread-safe without explicitly using any locks, use an atomic type:

```cpp
atomic<int> counter(0); // Global variable
...
++counter; // Executed in multiple threads
```

You need to include the `<atomic>` header to use these atomic types. The standard defines the following named integral atomic types:

| NAMED ATOMIC TYPE | EQUIVALENT ATOMIC TYPE | INTEGRAL TYPE |
|---|---|---|
| atomic_char | atomic<char> | char |
| atomic_schar | atomic<signed char> | signed char |
| atomic_uchar | atomic<unsigned char> | unsigned char |
| atomic_short | atomic<short> | short |
| atomic_ushort | atomic<unsigned short> | unsigned short |
| atomic_int | atomic<int> | int |
| atomic_uint | atomic<unsigned int> | unsigned int |
| atomic_long | atomic<long> | long |
| atomic_ulong | atomic<unsigned long> | unsigned long |
| atomic_llong | atomic<long long> | long long |
| atomic_ullong | atomic<unsigned long long> | unsigned long long |
| atomic_char16_t | atomic<char16_t> | char16_t |
| atomic_char32_t | atomic<char32_t> | char32_t |
| atomic_wchar_t | atomic<wchar_t> | wchar_t |

## Atomic Type Example

This section explains why you should use atomic types. Suppose you have a function called `func()` that increments an integer given as a reference parameter in a loop:

```cpp
void func(int& counter)
{
    for (int i = 0; i < 10000; ++i) {
        ++counter;
    }
}
```

Code snippet from atomic/inc_func_non_atomic.cpp

Now, you would like to run several threads in parallel, all executing this `func()` function. By implementing this naively without atomic types, you introduce a race condition. The following `main()` function launches several threads with the `std::thread` class defined in the `<thread>` header file. The constructor of the thread class requires a pointer to a function to execute in the new thread, and the arguments for the function. After having launched 10 threads, the `main()` function waits for all threads to finish, by calling `join()` on each thread. The details of how to use `std::thread` and `join()` are not important at this point and are discussed later in this chapter.

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <functional>
int main()
{
    int counter = 0;
    std::vector<std::thread> threads;
    for (int i = 0; i < 10; ++i) {
        threads.push_back(std::thread(func, std::ref(counter)));
    }
    for (auto& t : threads) {
        t.join();
    }
    std::cout << "Result = " << counter << std::endl;
    return 0;
}
```

Code snippet from atomic/inc_func_non_atomic.cpp

Since `func()` increments the integer 10,000 times, and `main()` launches 10 background threads, each of which executes `func()`, the expected result is 100,000. If you execute this program several times, you might get the following output:

```
Result = 86044
Result = 100000
Result = 99726
Result = 90780
Result = 100000
```
