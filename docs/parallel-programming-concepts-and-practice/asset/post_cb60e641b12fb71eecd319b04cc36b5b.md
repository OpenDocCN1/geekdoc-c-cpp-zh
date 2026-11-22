
## 5.1 LOCK-FREE PROGRAMMING (ATOMICS, COMPARE-AND-SWAP)

Up to this point, we have implemented algorithms that were either based on race condition-free access patterns such as dense matrix vector multiplication or alternatively resolved concurrent access to a shared resource by locking a mutex during a critical section as realized in our thread pool library. However, locks are slow: if we submit tons of lightweight jobs to our thread pool implementation from the previous chapter, we observe insufficient CPU utilization caused by the lock-based scheduling logic which effectively serializes the whole program. As a result, the impact of dynamic scheduling can only be neglected if the actual task takes reasonably more time to compute than the associated scheduling logic of the thread pool.

### ATOMIC COUNTING

A practical workaround for CPU underutilization caused by locks would be the redesign of algorithms to not rely on mutexes. Unfortunately, it is not always possible to rewrite an implementation to be completely free of race conditions. As an example, the task queue of our thread pool implementation is manipulated by all threads in parallel and thus we have to enforce sequential execution during the insertion and removal of jobs. However, we have already seen examples in this chapter (see Section 4.4), where a single counter variable is concurrently manipulated by all threads. Increment of an integer is a lightweight operation and thus it is unreasonable to acquire an expensive lock for such a basic instruction.

Addressing this issue, C++11 introduces atomic data types that can be safely manipulated in a concurrent context without acquiring time-consuming locks. Note that the name atomic refers to the ancient Greek assumption that atoms are indivisible. Modern processing units such as CPUs and CUDA-enabled GPUs feature efficient hardware-level instructions for the atomic manipulation of 32-bit and 64-bit integer types. Moreover, CPUs with x86_64 instruction set additionally provide support for atomic operations on data types consisting of 8, 16, or 128 bits. These hardware instructions allow for the atomic increment/decrement of a single variable, or the atomic exchange of two variables without interruption.

Let us verify the difference in execution time for the concurrent increment of a variable using both mutexes and atomics. Listing 5.1 shows the corresponding code fragment. The closure lock_count in Lines 16–24 realizes the traditional approach where the counter variable is manipulated within a locked scope in order to exclude race conditions. By contrast, the closure atomic_count in Lines 26–32 performs the concurrent increment using the atomic data type std::atomic<uint64_t>. Atomic types are defined in the atomic header file provided by C++11 (Line 5). Notably, the second closure looks more natural since it looks exactly like sequential code.

```
#include <iostream>
#include <cstdint>
#include <vector>
#include <thread>
#include <atomic> // atomic data types
#include <mutex>
#include "./../include/hpc.helpers.hpp"

int main() {
    std::mutex mutex;
    std::vector<std::thread> threads;
    const uint64_t num_threads = 10;
    const uint64_t num_iters = 100'000'000; // C++14 syntax

    auto lock_count = [
        [&] (volatile uint64_t& counter,
             const uint64_t id) -> void {
            for (uint64_t i = id; i < num_iters; i += num_threads) {
                std::lock_guard<std::mutex> lock_guard(mutex);
                (counter)++;
            }
        }
    ];

    auto atomic_count = [
        [&] (volatile std::atomic<uint64_t>* counter,
             const uint64_t id) -> void {
            for (uint64_t i = id; i < num_iters; i += num_threads)
                (counter)++;
        }
    ];

    TIMERSTART(mutex.multithreaded)
    uint64_t counter = 0;
    threads.clear();
    for (uint64_t id = 0; id < num_threads; id++)
        threads.emplace_back(lock_count, &counter, id);
    for (auto& thread : threads)
        thread.join();
    TIMERSTOP(mutex.multithreaded)

    TIMERSTART(atomic.multithreaded)
    std::atomic<uint64_t> atomic_counter(0);
    threads.clear();
    for (uint64_t id = 0; id < num_threads; id++)
        threads.emplace_back(atomic_count, &atomic_counter, id);
    for (auto& thread : threads)
        thread.join();
    TIMERSTOP(atomic.multithreaded)

    std::cout << counter << " " << atomic_counter << std::endl;
}
```

Listing 5.1: Counting without race conditions.

The code can be compiled on a C++14 compliant compiler using the `-atomic` flag:

```
g++ -O2 -std=c++14 -pthread -latomic \\
 atomic_count.cpp -o atomic_count
```

When executed on a Xeon E5-2683 v4 CPU with 10 threads we obtain the following execution times:

```
# elapsed time (mutex_multithreaded): 16.0775s
# elapsed time (atomic_multithreaded): 2.25695s
1000000000 1000000000
```

We can see that the use of atomics is approximately seven times more efficient than the traditional approach using mutexes and locks. Moreover, the atomic implementation is simpler in terms of code while computing the same result.

### NON-FUNDAMENTAL ATOMIC DATA TYPES

C++11 provides support for a wide range of generic integer data types being 8, 16, 32, or 64 bits wide [3]. Moreover, 128-bit atomics with hardware support on x86-64 architectures can be defined using structs of the same width. Interestingly, we can even wrap structs and objects of different length with `std::atomic<T>`. In this case, the compiler treats those objects formally as atomic but relies with their concurrent manipulation with expensive locks. Hence, the atomic interface allows for the unified and race condition-free treatment of objects within the scope of the same API. As a result, your code remains correct even if the underlying hardware does not support the corresponding data type.

Listing 5.2 shows how to define atomic structs of length 24, 32, 48, 64, 80, and 128 bits. Note that the member function `is_lock_free()` can be used to determine whether the manipulation of the corresponding data type is accomplished with atomics or mutexes.

```
1 #include <iostream>
2 #include <atomic>
3 
4 template <
5 typename x_value_t,
6 typename y_value_t,
7 typename z_value_t>
8 struct state {
9 
10 x_value_t x;
11 y_value_t y;
12 z_value_t z;
13 
14 // NOTE: no non-default constructor allowed
15 
16 };
17 
18 template <
19 typename R,
20 typename S,
21 typename T>
22 void status() { } // report size and if lock-free
typedef std::atomic<state_t<5, 5>> atomic_state_t;

std::cout << sizeof(atomic_state_t) << "\t"
<< atomic_state_t().is_lock_free() << std::endl;
}

int main () {
std::cout << "size:lock_free?" << std::endl;

// Let us have a look at the properties of distinct types
status<uint8_t, uint8_t, uint8_t>(); // 24 bit mutex
status<uint16_t, uint16_t, uint8_t>(); // 32 bit atomic
status<uint16_t, uint16_t, uint8_t>(); // 40 bit mutex
status<uint32_t, uint32_t, uint16_t>(); // 80 bit mutex
status<uint64_t, uint32_t, uint32_t>(); // 128 bit atomic
}
```

Listing 5.2: Overview of 128 bit atomic data types.

The output of the program reveals that the 32, 64, and 128 bit structs are atomics with hardware support, i.e. they are lock-free. The 24, 48, and 80 bit structs are not lock-free. In the latter case, the programmer has to decide whether to align the lock-based atomics in an appropriate manner such that they fit into a wider real atomic data type in order to benefit from hardware support. Alternatively, one could choose a more memory efficient implementation that uses expensive locks.

Finally, let us make an important remark: structs and objects that shall be wrapped by `std::atomic<>` are not allowed to have a constructor. By contrast, fundamental data types can be initialized as usual. If you have to perform an explicit initialization of the member variables you can still implement a custom member function that has to be invoked on the to be wrapped object before passing it to `std::atomic`:

```
// instantiate object, initialize it and
// subsequently declare atomic type
T my_object;
my_object.init(arguments); // you have to implement init!
std::atomic<T> my_atomic_object;

// the assignment operator is equivalent
// to: my_atomic_object.store(my_object)
my_atomic_object = my_object;

// access a member variable after loading atomically
std::cout << my_atomic_object.load().member << std::endl;
```

Conceptually, you should treat atomics as a chunk of consecutively stored bytes that can be loaded and stored without interruption. Note that the increment operator acting directly on the atomic is only provided for generic integer types.
