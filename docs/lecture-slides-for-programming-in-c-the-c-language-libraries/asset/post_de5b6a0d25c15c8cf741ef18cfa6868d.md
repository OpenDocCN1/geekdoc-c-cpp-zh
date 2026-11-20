
- future (i.e., future and shared_future) objects created by async function have slightly different behavior than future objects created in other ways

- in case of future object created by async function: if future object is *last* future object referencing its shared state, destructor for future object will *block* until result associated with future object becomes ready

```cpp
#include <future>
#include <iostream>

double computeValue() {
    return 42.0;
}

int main() {
    // invoke computeValue function asynchronously in
    // separate thread
    auto f = std::async(std::launch::async, computeValue);
    std::cout << f.get() << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <future>
#include <stdexcept>

double squareRoot(double x) {
    if (x < 0.0) {
        throw std::domain_error(
            "square root of negative number");
    }

    return std::sqrt(x);
}

int main() {
    std::vector<double> values{1.0, 2.0, -1.0};
    std::vector<std::future<double>> results;
    for (auto x : values) {
        results.push_back(std::async(squareRoot, x));
    }

    for (auto& x : results) {
        try {
            std::cout << x.get() << '\n';
        } catch (const std::domain_error&) {
            std::cout << "error\n";
        }
    }
}
```

std::packaged_task template class provides wrapper for callable entity (e.g., function or functor) that makes return value available via future

declaration:

```
template <class R, class... Args>
class packaged_task<R(Args...)>;
```

template parameters R and Args specify return type and arguments for callable entity

similar to std::function except return value of wrapped function made available via future

packaged task often used as thread function

movable but *not copyable*

get_future member retrieves future associated with packaged task

get_future can be called *only once*

### Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct object |
| destructor | destroy object |
| operator= | move assignment |

### Other Functions

| Name | Description |
|---|---|
| valid | check if task object currently associated with shared state |
| swap | swap two task objects |
| get_future | get future associated with promised result |
| operator() | invoke function |
| make_ready_at_thread_exit | invoke function ensuring result ready only once current thread exits |
| reset | reset shared state, abandoning any previously stored result |

```cpp
#include <iostream>
#include <thread>
#include <future>
#include <utility>
#include <chrono>

int getMeaningOfLife() {
    // Let the suspense build before providing the answer.
    std::this_thread::sleep_for(std::chrono::milliseconds(
        1000));
    // Return the answer.
    return 42;
}

int main() {
    std::packaged_task<int()> pt(getMeaningOfLife);
    // Save the future.
    auto f = pt.get_future();
    // Start a thread running the task and detach the thread.
    std::thread t(std::move(pt));
    t.detach();
    // Get the result via the future.
    int result = f.get();
    std::cout << "The meaning of life is " << result << '\n';
}
```

```cpp
#include <iostream>
#include <cmath>
#include <thread>
#include <future>

double power(double x, double y) {
    return std::pow(x, y);
}

int main() {
    // invoke task in main thread
    std::packaged_task<double(double, double)> task(power);
    task(0.5, 2.0);
    std::cout << task.get_future().get() << '\n';
    // reset shared state
    task.reset();
    // invoke task in new thread
    auto f = task.get_future();
    std::thread t(std::move(task), 2.0, 0.5);
    t.detach();
    std::cout << f.get() << '\n';
}
```

## Section 3.5.9

### Atomics

- To avoid data races when sharing data between threads, it is often necessary to employ *synchronization* (e.g., by using mutexes).

- Atomic types are another mechanism for providing synchronized access to data.

- An operation that is indivisible is said to be *atomic* (i.e., no parts of any other operations can interleave with any part of an atomic operation).

- Most processors support atomic memory operations via special machine instructions.

- Atomic memory operations cannot result in torn reads or torn writes.

- The standard library offers the following types in order to provide support for atomic memory operations:
  - `std::atomic_flag`
  - `std::atomic`

- These types provide a uniform interface for accessing the atomic memory operations of the underlying hardware.

- An atomic type provides guarantees regarding:
  1. atomicity; and
  2. ordering.

- An ordering guarantee specifies the manner in which memory operations can become visible to threads.

- Several memory ordering schemes are supported by atomic types.

- The default memory order is sequentially consistent (`std::memory_order_seq_cst`).

- Initially, only this default will be considered.

`std::atomic_flag` provides flag with basic atomic operations

flag can be in one of two states: set (i.e., true) or clear (i.e., false)

two operations for flag:

test and set: set state to true and query previous state

clear: set state to false

default constructor initializes flag to *unspecified* state

*not movable* and *not copyable*

implementation-defined macro `ATOMIC_FLAG_INIT` can be used to set flag to clear state in (static or automatic) initialization using statement of the form "std::atomic_flag f = ATOMIC_FLAG_INIT;"

guaranteed to be *lock free*

intended to be used as building block for higher-level synchronization primitives, such as spinlock mutex

### Member Functions

| Member Name | Description |
|---|---|
| constructor | constructs object |
| clear | atomically sets flag to false |
| test_and_set | atomically sets flag to true and obtains its previous value |

### Example: Suboptimal Spinlock Mutex

```cpp
#include <iostream>
#include <thread>
#include <atomic>
#include <mutex>

class SpinLockMutex {
public:
    SpinLockMutex() {f_.clear();}
    void lock() {while (f_.test_and_set()) {}}
    void unlock() {f_.clear();}
private:
    std::atomic_flag f_; // true if thread holds mutex
};

SpinLockMutex m;
unsigned long long counter = 0;

void doWork() {
    for (unsigned long long i = 0; i < 100000ULL; ++i)
        {std::lock_guard lock(m); ++counter;}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

default memory order is suboptimal (and will be revisited later)

### Example: One-Time Wait

```cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <chrono>

// notReady flag initially not set
std::atomic_flag notReady = ATOMIC_FLAG_INIT;
int result = 0;

int main() {
    notReady.test_and_set(); // indicate result not ready
    std::thread producer([]() {
        std::this_thread::sleep_for(std::chrono::seconds(1));
        result = -42;
        notReady.clear(); // indicate result ready
    });
    std::thread consumer([]() {
        // loop until result ready
        while (notReady.test_and_set()) {}
        std::cout << result << '\n';
    });
    producer.join();
    consumer.join();
}
```

This is *not* a particularly good use of atomic_flag.

### The std::atomic Template Class

- std::atomic class provides types with atomic operations

- declaration:

```
template <class T> struct atomic;
```

- provides object of type T with atomic operations

- has partial specializations for integral types and pointer types

- full specializations for all fundamental types

- in order to use class type for T, T must be trivially copyable and bitwise equality comparable

- not required to be lock free

- on most popular platforms atomic is lock free when T is built-in type

- not move constructible and not copy constructible

- assignable but assignment operator returns value not reference

- most operations have memory order argument

- default memory order is SC (std::memory_order_seq_cst)
