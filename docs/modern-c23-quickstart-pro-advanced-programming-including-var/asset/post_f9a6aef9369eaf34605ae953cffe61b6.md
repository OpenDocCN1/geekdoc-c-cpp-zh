
Instead of directly managing threads, modern C++ provides higher-level abstractions like std::async and std::future to handle asynchronous tasks. These abstractions allow the runtime to manage thread execution efficiently without requiring explicit thread management.

## Load Balancing

If one thread finishes much earlier than others, some CPU cores may remain idle, reducing the overall efficiency of the program. Techniques like dynamic scheduling or adaptive partitioning can help balance the workload dynamically.

## Sample Program: Dynamic Thread Spawning with std::async

We can also use std::async to handle tasks asynchronously without manually creating and managing threads. The following example demonstrates the same parallel summation task using

```cpp
#include <iostream>
#include <vector>
#include <numeric>
#include <future> // For std::async and std::future

// Function for each thread to sum a portion of the array
int partial_sum(const std::vector<int>& data, size_t start, size_t end) {
    return std::accumulate(data.begin() + start, data.begin() + end, 0);
}

int main() {
    const size_t num_elements = 1000;
    const size_t num_threads = 4;

    // Generate an array of numbers
    std::vector<int> data(num_elements);

    for (size_t i = 0; i < num_elements; ++i) {
        data[i] = i + 1; // Fill with numbers 1 to 1000
    }

    // Create futures to handle the partial sums
    std::vector<std::future<int>> futures;

    size_t block_size = num_elements / num_threads;

    // Spawn tasks asynchronously to calculate partial sums

    for (size_t i = 0; i < num_threads; ++i) {
        size_t start = i * block_size;
        size_t end = (i == num_threads - 1) ? num_elements : (i + 1) * block_size;
        futures.push_back(std::async(std::launch::async, partial_sum,
                                     std::cref(data), start, end));
    }

    // Sum the results from each future

    int total_sum = 0;

    for (auto& future : futures) {
        total_sum += future.get(); // Wait for each task to complete
    }

    std::cout << "Total sum: " << total_sum << "\n";

    return 0;
}
```

In this section, we demonstrated how to create, manage, and synchronize threads to achieve parallel execution, significantly improving performance in data-parallel tasks. Additionally, we explored advanced thread management techniques, such as task-based parallelism using std::async and dynamic thread spawning, which allow for more flexible and efficient multithreaded programming.

## Unlock Parallelism with Mutexes and Locks

In multithreaded programming, one of the critical challenges is ensuring that multiple threads can access shared resources safely. When multiple threads attempt to modify or read shared data concurrently, it can lead to race conditions or data corruption, which can cause unpredictable and incorrect behavior. While mutexes and locks are powerful tools to ensure thread safety, improper use can lead to problems like deadlocks, where two or more threads are stuck waiting for each other to release resources, causing the program to hang indefinitely. In this section, we will explore how to use mutexes and locks effectively, and demonstrate practical techniques to avoid common pitfalls, such as deadlocks and race conditions.

## What are Mutexes and Locks?

A mutex is a synchronization primitive that prevents multiple threads from accessing shared resources simultaneously. When a thread locks a mutex, it gains exclusive access to the shared resource, and no other thread can acquire the same lock until the mutex is released.

A lock is a more general concept that represents the ownership of a mutex. C++ offers several types of locks, such as:

- Automatically acquires a mutex when it is created and releases it when it goes out of scope.
- More flexible than allowing manual locking and unlocking of the mutex.

These synchronization mechanisms can ensure that only one thread accesses shared data at a time, preventing race conditions.

## Sample Program: Protecting Shared Data with a Mutex

We will start with a simple example to demonstrate the use of a mutex. Suppose we have two threads that increment a shared counter. Without proper synchronization, both threads may try to modify the counter at the same time, leading to incorrect results.

```cpp
#include <iostream>
#include <thread>
#include <mutex>

int counter = 0; // Shared resource

std::mutex mtx; // Mutex to protect the shared resource

void increment() {
    for (int i = 0; i < 1000000; ++i) {
        std::lock_guard<std::mutex> lock(mtx); // Lock the mutex to prevent race conditions
        ++counter;
    }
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

The counter variable is shared between both threads, and mtx is a mutex that will control access to the counter.

Inside the increment() function, we use std::lock_guard to acquire the mutex before modifying the counter. This ensures that only one thread can increment the counter at a time. The lock is automatically released when the lock_guard goes out of scope, which happens at the end of each loop iteration.

The join() calls ensure that both threads finish their execution before the program exits. In the above sample script, using a mutex prevents race conditions, ensuring that the final value of the counter is correct.

## Sample Program: Avoiding Deadlock with Multiple Mutexes

In more complex programs, threads may need to acquire multiple locks to access different shared resources. If two threads try to lock resources in different orders, it can lead to a deadlock, where both threads are waiting for the other to release a resource, and neither can proceed.

Now for this, we will consider an example where two shared resources are protected by two mutexes. Check the following sample program demonstrating a potential deadlock situation:

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <chrono>

std::mutex mtx1;
std::mutex mtx2;

void task1() {
    std::lock_guard<std::mutex> lock1(mtx1); // Lock mtx1 first
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work
    std::lock_guard<std::mutex> lock2(mtx2); // Lock mtx2 next
    std::cout << "Task 1 acquired both locks.\n";
}

void task2() {
    std::lock_guard<std::mutex> lock2(mtx2); // Lock mtx2 first
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate some work
    std::lock_guard<std::mutex> lock1(mtx1); // Lock mtx1 next
    std::cout << "Task 2 acquired both locks.\n";
}

int main() {
    std::thread t1(task1);
    std::thread t2(task2);

    t1.join();
    t2.join();

    return 0;
}
```

In the above program, we lock mtx1 first and then mtx2 in task1(). And in task2() we do the opposite: we lock mtx2 first and then mtx1. If task1() locks mtx1 and task2() locks mtx2 at the same time, both threads will be waiting for the other to release the second lock, resulting in a deadlock.

The call to std::this_thread::sleep_for() simulates a delay between acquiring the first and second locks, making the deadlock scenario more likely. Now, to prevent deadlock, we must ensure that all threads acquire locks in the same order.

## Avoiding Deadlock with std::lock()

C++ provides std::lock() to safely lock multiple mutexes in a deadlock-free manner. It attempts to lock all the given mutexes simultaneously, ensuring that no thread will get stuck waiting for a resource held by another thread.

Given below is how we can modify the previous example to avoid deadlock using std::lock():

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx1;
std::mutex mtx2;

void task1() {
    // Lock both mutexes in a deadlock-free manner
    std::lock(mtx1, mtx2);

    // Use std::lock_guard to manage both locks
    std::lock_guard<std::mutex> lock1(mtx1, std::adopt_lock);
    std::lock_guard<std::mutex> lock2(mtx2, std::adopt_lock);

    std::cout << "Task 1 acquired both locks.\n";
}

void task2() {
    // Lock both mutexes in a deadlock-free manner
    std::lock(mtx1, mtx2);

    // Use std::lock_guard to manage both locks
    std::lock_guard<std::mutex> lock1(mtx1, std::adopt_lock);
    std::lock_guard<std::mutex> lock2(mtx2, std::adopt_lock);

    std::cout << "Task 2 acquired both locks.\n";
}
```
