
```cpp
}
int main() {

std::thread t1(task1);

std::thread t2(task2);

t1.join();

t2.join();

return 0;
}
```

Here, the call to `std::lock(mtx1, mtx2)` locks both `mtx1` and `mtx2` simultaneously. It handles the ordering of locks internally, so no thread can be left waiting indefinitely. After locking both mutexes with `std::lock`, we use `std::lock_guard` with the `std::adopt_lock` tag. This tells `lock_guard` that the mutexes are already locked, so it does not need to lock them again. This ensures that the mutexes will be automatically released when the `lock_guard` objects go out of scope.

## Sample Program: Avoid Race Condition using ‘std::unique_lock’

Another common issue in multithreaded programs is the race condition, where two or more threads attempt to modify shared data concurrently. We can avoid race conditions using `std::unique_lock`, which offers more flexibility than `std::lock_guard` because it allows manual locking and unlocking of the mutex.

For this, we will modify the earlier counter example to use `std::unique_lock` instead of

```cpp
#include <iostream>
#include <thread>
#include <mutex>
int counter = 0;
std::mutex mtx;
void increment() {
    for (int i = 0; i < 1000000; ++i) {
        std::unique_lock lock(mtx); // Lock the mutex
        ++counter;
    }
    // The lock can be explicitly unlocked or will unlock when going out of scope
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    t1.join();
    t2.join();
    std::cout << "Final counter value: " << counter << "\n";
    return 0;
}
```

In the above sample script, `std::unique_lock` offers more control over locking and unlocking the mutex, making it useful for situations where you need to lock and unlock the mutex multiple times within the same scope. However, improper use of mutexes can lead to deadlocks, where two or more threads wait indefinitely for each other to release resources.

## Tame Thread Communication with Condition Variables

When working with multiple threads, there are often situations where threads need to communicate with each other or wait for certain conditions to be met before proceeding. One of the most efficient ways to manage this is through condition variables. A condition variable allows a thread to sleep and wait for a specific condition to become true. Another thread can signal the waiting thread when the condition is met, allowing it to resume execution. This mechanism is essential for scenarios such as producer-consumer models, where one thread produces data and another consumes it.

In this section, we will explore how condition variables work, demonstrate how to use them effectively, and build a practical multithreaded example that leverages condition variables to design efficient waiting mechanisms and signaling between threads.

### How Condition Variables Work?

Condition variables work in conjunction with a mutex to control access to shared resources. Given below is the general process:

- A thread locks a mutex and checks whether a specific condition is true. If the condition is false, the thread calls `wait()` on the condition variable, which releases the mutex and puts the thread to sleep.
- Another thread modifies the shared data and calls `notify_one()` or `notify_all()` on the condition variable to signal waiting threads.
- The waiting thread wakes up, reacquires the mutex, and checks if the condition is now true. If it is, the thread proceeds; if not, it waits again.

The key advantage of condition variables is that they allow threads to sleep while waiting for a condition to change, rather than actively polling and consuming CPU resources.

### Sample Program: Using Condition Variable

To understand it practically, we will create a simple producer-consumer scenario, where the producer thread generates data, and the consumer thread waits for the data to be produced before consuming it.

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <queue>
#include <condition_variable>
#include <chrono>
std::queue<int> data_queue;
std::mutex mtx;
std::condition_variable cv;

bool done = false;

void producer() {
    for (int i = 0; i < 10; ++i) {
        std::unique_lock lock(mtx);

        data_queue.push(i); // Produce data

        std::cout << "Produced: " << i << "\n";

        lock.unlock();

        cv.notify_one(); // Notify the consumer

        std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate work
    }

    // Signal that production is done

    std::unique_lock lock(mtx);
    done = true;
    lock.unlock();
    cv.notify_one(); // Notify the consumer that production is finished
}

void consumer() {
    while (true) {
        std::unique_lock lock(mtx);
        cv.wait(lock, [] { return !data_queue.empty() || done; }); // Wait for data or done signal

        while (!data_queue.empty()) {
            int data = data_queue.front();
            data_queue.pop();
            std::cout << "Consumed: " << data << "\n";
        }

        if (done) break;
    }
}

int main() {
    std::thread prod(producer);
    std::thread cons(consumer);
    prod.join();
    cons.join();
    return 0;
}
```

In this program, we use a `std::queue` as the shared data structure for produced data. The `std::mutex` is used to synchronize the producer and consumer. The producer notifies the consumer when new data is available by calling `notify_one()`, and the consumer waits on the condition variable using `wait()`.

The `producer()` function generates numbers and pushes them to the queue. After adding data, it unlocks the mutex and notifies the consumer using `notify_one()`. After producing 10 items, it sets the `done` flag to true and notifies the consumer one last time to signal that production is finished.

The `consumer()` function waits for data using `wait()`. The `wait()` function releases the mutex and puts the thread to sleep until the condition variable is notified. Once data is available, the consumer processes it. When the `done` flag is set to true, the consumer stops waiting and finishes.

With this, it has illustrated how condition variables help threads wait for specific conditions without busy-waiting or consuming CPU resources. These condition variables become even more powerful in complex systems where multiple threads need to coordinate their actions. We will extend the producer-consumer example to a more advanced scenario where multiple producers and consumers work in parallel, but we want to ensure that the consumers do not consume data before it is fully produced.

In this case, we can use condition variables to efficiently manage the flow of communication between threads and prevent race conditions.

### Sample Program: Multiple Producers and Consumers with Condition Variables

In the above program, we will have two producer threads generating data and two consumer threads consuming data. The condition variable ensures that consumers wait until data is available, and producers notify the consumers when data is ready.

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <queue>
#include <condition_variable>
#include <chrono>
std::queue<int> data_queue;
std::mutex mtx;
std::condition_variable cv;

bool done = false;

int production_count = 0; // Track the number of produced items

// Producer function: Generates data and pushes it to the queue

void producer(int producer_id, int num_items) {
    for (int i = 0; i < num_items; ++i) {
        std::unique_lock lock(mtx);

        data_queue.push(i + (producer_id * 100)); // Distinguish producer data
        std::cout << "Producer " << producer_id << " produced: " << i + (producer_id * 100) << "\n";

        ++production_count;
        lock.unlock();

        cv.notify_one(); // Notify a consumer

        std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate work
    }

    // Signal that this producer is done producing

    std::unique_lock lock(mtx);
    done = true;
    cv.notify_all(); // Notify all consumers that production is finished
}

// Consumer function: Consumes data from the queue

void consumer(int consumer_id) {
    while (true) {
        std::unique_lock lock(mtx);
        cv.wait(lock, [] { return !data_queue.empty() || done; }); // Wait for data or done signal

        while (!data_queue.empty()) {
            int data = data_queue.front();
            data_queue.pop();
            std::cout << "Consumer " << consumer_id << " consumed: " << data << "\n";
        }

        if (done && data_queue.empty()) break; // Exit if done and no more data
    }
}
```
