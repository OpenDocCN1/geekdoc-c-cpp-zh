
```cpp
std::queue<int> queue;
std::mutex queueMutex;
std::condition_variable queueCondVar;

void provider (int val)
{
// // push different values (val to val+5 with timeouts of val milliseconds into the queue
for (int i=0; i<6; ++i) {
{
std::lock_guard<std::mutex> lg(queueMutex);
queue.push(val++);
} // release lock
queueCondVar.notify_one();
std::this_thread::sleep_for(std::chrono::milliseconds(val));
}
}

void consumer (int num)
{
// // pop values if available (num identifies the consumer)
while (true) {
int val;
{
std::unique_lock<std::mutex> ul(queueMutex);
queueCondVar.wait(ul, []{ return !queue.empty(); });
val = queue.front();
queue.pop();
} // release lock
std::cout << "consumer " << num << ": " << val << std::endl;
}
}

int main()
{
// // start three providers for values 100+, 300+, and 500+
auto p1 = std::async(std::launch::async, provider, 100);
auto p2 = std::async(std::launch::async, provider, 300);
auto p3 = std::async(std::launch::async, provider, 500);

// // start two consumers printing the values
auto c1 = std::async(std::launch::async, consumer, 1);
auto c2 = std::async(std::launch::async, consumer, 2);
}
```

Here, we have a global queue (see Section 12.2, page 638) currently used and protected by a mutex and a condition variable:

```cpp
std::queue<int> queue;
std::mutex queueMutex;
std::condition_variable queueCondVar;
```

The mutex ensures that reads and writes are atomic, and the condition variable is to signal and wake up processing threads when new values are available.

Now, three threads provide data by pushing it into the queue:

```cpp
{
  std::lock_guard<std::mutex> lg(queueMutex);
  queue.push(val + i);
} // release lock
queueCondVar.notify_one();
```

With `notify_one()`, they wake up one of the waiting threads to process the next value. Note again that this call does not have to be part of the protected section, so we close the block where the lock guard is declared before.

The threads waiting for new values to process operate as follows:

```cpp
int val;
{
  std::unique_lock<std::mutex> ul(queueMutex);
  queueCondVar.wait(ul, []{ return !queue.empty(); });
  val = queue.front();
  queue.pop();
} // release lock
```

Here, according to the interface of a queue (see Section 12.2, page 638), we need three calls to get the next value out of the queue: `empty()` checks whether a value is available. Calling `empty()` is the double-check to deal with spurious wakeups in `wait()`. `front()` queries the next value, and `pop()` removes it. All three are inside the protected region of the unique `ul`. However, the processing of the value returned by `front()` happens afterward to minimize the lock duration.

A possible output of this program is:

```
consumer 1: 300
consumer 2: 100
consumer 1: 500
consumer 1: 101
consumer 2: 102
consumer 1: 301
consumer 2: 103
consumer 1: 104
consumer 1: 105
consumer 2: 501
consumer 1: 302
consumer 2: 303
consumer 1: 502
consumer 2: 304
consumer 1: 503
consumer 2: 305
consumer 1: 505
consumer 2: 504
consumer 1: 504
consumer 2: 505
```

Note that the output of the two consumers is not synchronized, so characters might interleave. Note also that the order in which concurrent waiting threads are notified is not defined.

In the same way, you can call `notify_all()` if multiple consumers will have to process the same data. A typical example would be an event-driven system, where an event has to get published to all registered consumers.

Also note that for condition variables, you have the interface of waiting for a maximum amount of time: `wait_for()` waits for a duration of time, whereas `wait_until()` waits until a timeout has arrived.

## 18.6.4 Condition Variables in Detail

The header file `<condition_variable>` provides two classes for condition variables, class `condition_variable` and class `condition_variable_any`.

### Class condition_variable

As introduced in Section 18.6, page 1003, class `std::condition_variable` is provided by the C++ standard library to be able to wake up one or multiple threads waiting for a specific condition (something necessary prepared or performed or some necessary data provided). Multiple threads can wait for the same condition variable. When a condition is fulfilled, a thread can notify one or all of the waiting threads.

Due to spurious wakeups, notifying a thread is not enough when a condition is fulfilled. Waiting threads have and need to use the ability to double-check that the condition holds after a wakeup.

Table 18.10 lists the interface the C++ standard library provides for class `condition_variable` in detail. Class `condition_variable_any` provides the same interface except `native_handle()` and `notify_all_at_thread_exit()`.

If it can't create a condition variable, the constructor might throw a `std::system_error` exception (see Section 4.3.1, page 43) with the error code `resource_unavailable_try_again`, which is equivalent to the POSIX errno `EAGAIN` (see Section 4.3.2, page 45). Copies and assignments are not allowed.

| Operation | Effect |
| :--- | :--- |
| `condvar cv` | Default constructor; creates a condition variable |
| `cv.~condvar()` | Destroys the condition variable |
| `cv.notify_one()` | Wakes up one of the waiting threads, if any |
| `cv.notify_all()` | Wakes up all waiting threads |
| `cv.wait(ul)` | Waits for notification, using the unique lock `ul` |
| `cv.wait(ul, pred)` | Waits for notification, using the unique lock `ul`, until `pred` yields true after a wakeup |
| `cv.wait_for(ul, duration)` | Waits for a notification, using the unique lock `ul`, for `duration` |
| `cv.wait_for(ul, duration, pred)` | Waits for a notification, using the unique lock `ul`, for `duration` or until `pred` yields true after a wakeup |
| `cv.wait_until(ul, timepoint)` | Waits for a notification, using the unique lock `ul`, until `timepoint` |
| `cv.wait_until(ul, timepoint, pred)` | Waits for a notification, using the unique lock `ul`, until `timepoint` or until `pred` yields true after a wakeup |
| `cv.native_handle()` | Returns a platform-specific type |
| `notify_all_at_thread_exit(cv, ul)` | Wakes up all waiting threads of `cv`, using the unique lock `ul`, at the end of the calling thread |

Table 18.10. Operations of Class condition_variable

Notifications are automatically synchronized so that concurrent calls of `notify_one()` and `notify_all()` cause no trouble.

All threads waiting for a condition variable have to use the same mutex, which has to be locked by a `unique_lock` when one of the `wait()` members is called. Otherwise, undefined behavior occurs.

Note that consumers of a condition variable always operate on mutexes that are usually locked. Only the waiting functions temporarily unlock the mutex performing the following three atomic steps:

- 1. Unlocking the mutex and entering the waiting state
- 2. Unblocking the wait
- 3. Locking the mutex again

This implies that predicates passed to waiting functions are always called under the lock, so they may safely access the object(s) protected by the mutex. 24 The calls to lock and unlock the mutex might throw the corresponding exceptions (see Section 18.5.2, page 1000).

Called without the predicate, both `wait_for()` and `wait_until()` return the following enumeration class (see Section 3.1.13, page 32) values:

- `std::cv_status::timeout` if the absolute timeout happened
- `std::cv_status::no_timeout` if a notification happened

Called with a predicate as third argument, `wait_for()` and `wait_until()` return the result of the predicate (whether the condition holds).

The global function `notify_all_at_thread_exit(cv, l)` is provided to call `notify_all()` when the calling thread exits. For this, it temporarily locks the corresponding lock `l`, which must use the same mutex all waiting threads use. To avoid deadlocks, the thread should be exited directly after calling `notify_all_at_thread_exit()`. Thus, this call is only to cleanup before notifying waiting threads, and this cleanup should never block.25

### Class condition_variable_any

Besides class `std::condition_variable`, the C++ standard library also provides a class `std::condition_variable_any`, which does not require using an object of class `std::unique_lock` as lock. As the C++ standard library notes: “If a lock type other than one of the standard mutex types or a `unique_lock` wrapper for a standard mutex type is used with `condition_variable_any`, the user must ensure that any necessary synchronization is in place with respect to the predicate associated with the `condition_variable_any` instance.” In fact, the object has to fulfill the so-called BasicLockable requirements, which require providing synchronized `lock()` and `unlock()` member functions.
