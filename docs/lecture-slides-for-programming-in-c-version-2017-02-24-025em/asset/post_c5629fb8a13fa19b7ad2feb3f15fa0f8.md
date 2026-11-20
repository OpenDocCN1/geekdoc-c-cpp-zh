
## The std::condition_variable Class

- `std::condition_variable` class provides condition variable
- *not movable* and *not copyable*
- `wait`, `wait_for`, and `wait_until` member functions used to wait for condition
- `notify_one` and `notify_all` used to signal waiting thread(s) of condition
- must re-check condition when awakening from `wait` since:
  - spurious awakenings are permitted
  - between time thread is signalled and time it awakens and locks `mutex`, another thread could cause condition to change
- concurrent invocation is allowed for `notify_one`, `notify_all`, `wait`, `wait_for`, `wait_until`
- each of `wait`, `wait_for`, and `wait_until` atomically releases `mutex` and blocks
- `notify_one` and `notify_all` are atomic

## Member Types

| Name | Description |
|---|---|
| `native_handle_type` | system-dependent handle type for underlying condition variable entity |

## Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct object |
| destructor | destroy object |
| `operator= [deleted]` | not movable or copyable |

## Notification and Waiting Member Functions

| Name | Description |
|---|---|
| notify_one | notify one waiting thread |
| notify_all | notify all waiting threads |
| wait | blocks current thread until notified |
| wait_for | blocks current thread until notified or specified duration passed |
| wait_until | blocks current thread until notified or specified time point reached |

## Native Handle Member Functions

| Name | Description |
|---|---|
| native_handle | get native handle associated with condition variable |

## Example: Condition Variable (IntStack)

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <mutex>
#include <condition_variable>

class IntStack {
public:
    IntStack() {};
    IntStack(const IntStack&) = delete;
    IntStack operator=(const IntStack&) = delete;
    int pop() {
        std::unique_lock<std::mutex> lock(m_);
        c_.wait(lock, [this]() { return !v_.empty(); });
        int x = v_.back();
        v_.pop_back();
        return x;
    }

    void push(int x) {
        std::lock_guard<std::mutex> lock(m_);
        v_.push_back(x);
        c_.notify_one();
    }

private:
    std::vector<int> v_;
    mutable std::mutex m_;
    mutable std::condition_variable c_; // not empty
};

constexpr int numIters = 1000;
IntStack s;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < numIters; ++i) s.push(2 * i + 1);
    });
    std::thread t2([]() {
        for (int i = 0; i < numIters; ++i) std::cout << s.pop() << '\n';
    });
    t1.join(); t2.join();
}
```

- with `std::condition_variable` class, `std::unique_lock<std::mutex>` class must be used for wait operation
- `std::condition_variable_any` class allows any mutex type (meeting certain basic requirements) to be used
- interface of `std::condition_variable_any` class similar to that of `std::condition_variable` class
- prefer `condition_variable` to `condition_variable_any` since former may be more efficient

## Section 3.4.8

## Promises and Futures

## Promises and Futures

- promise and future together form *one-time* communication channel for passing result (i.e., value or exception) of computation from one thread to same or another thread
- **promise**: object associated with promised result (i.e., value or exception) to be produced
- **future**: object through which promised result later made available
- **shared state**: holds promised result for access through future object (shared by promise object and corresponding future object)
- producer of result uses promise object to store result in shared state
- consumer uses future object (corresponding to promise) to retrieve result from shared state

![](img/c86dde5803a22b036ed54d757bc4f205_804_0.png)

- promises and futures useful in both single-threaded and multithreaded programs
- in single-threaded programs, might be used to propagate exception to another part of program
- in multithreaded program, often need arises to do some computation asynchronously and then later get result when ready
- requires synchronization between threads producing and consuming result
- thread consuming result must wait until result is available
- must avoid data races when accessing result shared between threads
- this type of synchronization can be accomplished via promise and future

## The std::promise Template Class

- std::promise provides access to promise-future shared state for writing result
- declaration:
  - `template <class T> class promise;`
- T is type of result associated with promise (which can be void)
- movable but *not copyable*
- set_value member function sets result to particular value
- set_exception member function sets result to exception
- can set result *only once*
- get_future member function retrieves future associated with promise
- get_future may be called *only once*
- if promise object is destroyed before its associated result is set, `std::future_error` exception will be thrown if attempt made to retrieve result from corresponding `future` object

## Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct object |
| destructor | destroy object |
| operator= | move assignment |

## Other Functions

| Name | Description |
|---|---|
| swap | swap two promise objects |
| get_future | get future associated with promised result |
| set_value | set result to specified value |
| set_value_at_thread_exit | set result to specified value while delivering notification only at thread exit |
| set_exception | set result to specified exception |
| set_exception_at_thread_exit | set result to specified exception while delivering notification only at thread exit |

- `std::future` provides access to promise-future shared state for reading result
- declaration:
  ```
  template <class T> class future;
  ```
- T is type of result associated with future (which can be `void`)
- movable but *not copyable*
- `get` member function retrieves result, blocking if result not yet available
- `get` may be called *only once*
- `wait` member function waits for result to become available without actually retrieving result

## Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct object |
| destructor | destroy object |
| operator= | move assignment |

## Other Functions

| Name | Description |
|---|---|
| share | transfer shared state to shared_future object |
| get | get result |
| valid | check if future object refers to shared state |
| wait | wait for result to become available |
| wait_for | wait for result to become available or time duration to expire |
| wait_until | wait for result to become available or time point to be reached |

```cpp
#include <future>
#include <thread>
#include <iostream>
#include <utility>

double computeValue() {
    return 42.0;
}

void produce(std::promise<double> p) {
    // write result to promise
    p.set_value(computeValue());
}

int main() {
    std::promise<double> p;
    auto f = p.get_future(); // save future before move
    std::thread producer(produce, std::move(p));
    std::cout << f.get() << '\n';
    producer.join();
}
```

std::shared_future similar to future except object can be copied

shared_future object can be obtained by using share member function of future class to transfer contents of future object into shared_future object

shared_future is *copyable* (unlike future)

allows multiple threads to wait for same result (associated with shared_future object)

get member can be called multiple times
