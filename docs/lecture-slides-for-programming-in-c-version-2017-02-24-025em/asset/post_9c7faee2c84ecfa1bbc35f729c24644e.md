
- From a programmability standpoint, SC is extremely desirable, as it allows one to reason easily about the behavior of a multithreaded program.
- Unfortunately, as we saw earlier, SC precludes almost all useful compiler optimizations and hardware optimizations.
- As it turns out, if we drop the requirement that all memory operations be atomic and then restrict programs to be data-race free, SC can be provided while still allowing most compiler and hardware optimizations.
- This observation is the motivation behind the so-called SC-DRF memory model.
- The sequential-consistency for data-race free programs (SC-DRF) model provides SC only for programs that are data-race free.
- The data-race free constraint is not overly burdensome, since data races will likely result in bugs anyhow.
- Several programming languages have used SC-DRF as the basis for their memory model, including C++, C, and Java.

- The C++ programming language employs, at its default memory model, the *SC-DRF* model.
- Again, with the SC-DRF model, a program behaves as if its execution is sequentially consistent, provided that the program is data-race free.
- Support is also provided for other (more relaxed) memory models.
- For certain memory accesses, it is possible to override the default (i.e., SC-DRF) memory model, if desired.
- The execution of a program that is not data-race free results in *undefined behavior*.

## Section 3.4.4

### Thread Management

- `std::thread` class provides means to create new thread of execution, wait for thread to complete, and perform other operations to manage and query state of thread
- thread object may or may not be associated with thread (of execution)
- thread object that is associated with thread said to be joinable
- default constructor creates thread object that is unjoinable
- can also construct thread object by providing callable entity (e.g., function or functor) and arguments (if any), resulting in new thread invoking callable entity
- thread function provided with copies of arguments so must use reference wrapper class like `std::reference_wrapper` for reference semantics
- thread class is movable but not copyable
- each thread object has ID
- IDs of joinable thread objects are unique
- all unjoinable thread objects have same ID, distinct from ID of every joinable thread object

- join operation waits for thread object's thread to complete execution and results in object becoming unjoinable
- detach operation dissociates thread from thread object (allowing thread to continue to execute independently) and results in object becoming unjoinable
- using thread object as source for move operation results in object becoming unjoinable
- if thread object joinable when destructor called, exception is thrown
- hardware_concurrency member function returns number of hardware threads that can run simultaneously (or zero if not well defined)
- thread creation and join operations establishes synchronizes-with relationship (to be discussed later)

### Member Types

| Member Name | Description |
|---|---|
| id | thread ID type |
| native_handle_type | system-dependent handle type for underlying thread entity |

### Construction, Destruction, and Assignment

| Member Name | Description |
|---|---|
| constructor | construct thread (overloaded) |
| destructor | destroy thread |
| operator= | move assign thread |

### Member Functions

| Member Name | Description |
|---|---|
| joinable | check if thread joinable |
| get_id | get ID of thread |
| native_handle | get native handle for thread |
| hardware_concurrency (static) | get number of concurrent threads supported by hardware |
| join | wait for thread to finish executing |
| detach | permit thread to execute independently |
| swap | swap threads |

```cpp
#include <iostream>
#include <thread>

void hello()
{
    std::cout << "Hello World!\n";
}

int main()
{
    std::thread t(hello);
    t.join();
}
```

```cpp
#include <iostream>
#include <thread>

int main()
{
    std::thread t([](){
        std::cout << "Hello World!\n";
    });
    t.join();
}
```

```cpp
#include <iostream>
#include <thread>

void doWork(int i, int j)
{
    std::cout << i << ' ' << j << '\n';
}

int main()
{
    int i = 42;
    std::thread t1(doWork, i, 1);
    t1.join();
}
```

### Example: Thread-Function Argument Passing (Reference Semantics)

```cpp
#include <iostream>
#include <vector>
#include <functional>
#include <thread>

void doWork(const std::vector<int>& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector<int> v{1, 2, 3, 4};

    // copy semantics
    std::thread t1(doWork, v);
    t1.join();

    // reference semantics
    std::thread t2(doWork, std::ref(v));
    t2.join();
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>
#include <thread>

void doWork(std::vector<int>&& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector<int> v{1, 2, 3, 4};

    // move semantics
    std::thread t1(doWork, std::move(v));
    t1.join();
}
```

```cpp
#include <thread>
#include <iostream>
#include <utility>

// Return a thread that prints a greeting message.
std::thread makeThread() {
    return std::thread([](){
        std::cout << "Hello World!\n";
    });
}

// Return the same thread that was passed as an argument.
std::thread identity(std::thread t) {
    return t;
}

int main() {
    std::thread t1(makeThread());
    std::thread t2(std::move(t1));
    t1 = std::move(t2);
    t1 = identity(std::move(t1));
    t1.join();
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <chrono>
#include <thread>
#include <numeric>

void threadFunc(const std::vector<int>* v) {
    std::cout << std::accumulate(v->begin(), v->end(), 0)
         << '\n';
}

void startThread() {
    std::vector<int> v(1000000, 1);
    std::thread t(threadFunc, &v);
    t.detach();
    // v is destroyed here but detached thread
    // may still be using v
}

int main() {
    startThread();
    // Give the thread started by startThread
    // sufficient time to complete its work.
    std::this_thread::sleep_for(std::chrono::seconds(5));
}
```

| Name | Description |
| :--- | :--- |
| `get_id` | get ID of current thread |
| `yield` | suggest rescheduling current thread so as to allow other threads to run |
| `sleep_for` | blocks execution of current thread for at least specified duration |
| `sleep_until` | blocks execution of current thread until specified time reached |

```cpp
#include <thread>
#include <iostream>

// main thread ID
std::thread::id mainThread;

void func() {
    if (std::this_thread::get_id() == mainThread) {
        std::cout << "called by main thread\n";
    } else {
        std::cout << "called by secondary thread\n";
    }
}

int main() {
    mainThread = std::this_thread::get_id();
    std::thread t([](){
        // call func from secondary thread
        func();
    });
    // call func from main thread
    func();
    t.join();
}
```

### Thread Local Storage

- thread storage duration: object initialized before first use in thread and,
  if constructed, destroyed on thread exit
- each thread has its own instance of object
- only objects declared thread_local have this storage duration
- thread_local implies static for variable of block scope
- thread_local can appear together with static or extern to adjust linkage
- example:

```cpp
thread_local int counter = 0;
static thread_local int x = 0;
thread_local int y;

void func() {
    thread_local int counter = 0;
    // equivalent to:
    // static thread_local int counter = 0;
}
```
