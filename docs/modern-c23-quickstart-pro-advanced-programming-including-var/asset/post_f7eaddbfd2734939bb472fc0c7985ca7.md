
```cpp
}
}
int main() {
    const int num_producers = 2;
    const int num_consumers = 2;
    const int items_per_producer = 5;
    // Create producer threads
    std::vector<std::thread> producers;
    for (int i = 0; i < num_producers; ++i) {
        producers.emplace_back(producer, i, items_per_producer);
    }
    // Create consumer threads
    std::vector<std::thread> consumers;
    for (int i = 0; i < num_consumers; ++i) {
        consumers.emplace_back(consumer, i);
    }

    // Wait for producers to finish
    for (auto& prod : producers) {
        prod.join();
    }

    // Wait for consumers to finish
    for (auto& cons : consumers) {
        cons.join();
    }

    std::cout << "All producers and consumers have finished.\n";
    return 0;
}
```

In this example, there are two producers, each generating five items. The producer() function pushes data to the queue and notifies the consumers using the condition variable. Each producer generates data that is distinct from the other to simulate different sources of data.

There are two consumers that wait for data to become available using the condition variable. Each consumer checks the condition variable and consumes the data when it is notified.

The consumers wait efficiently using the condition variable, which ensures that they do not consume CPU resources while waiting for data to be produced. They only wake up when data is available or when all producers have finished.

With the use of mutex and condition variable together, we ensure that access to the shared data_queue is thread-safe. The cv.wait() function automatically releases the mutex while the thread is waiting and reacquires it when the thread is notified.

The producer() function calls cv.notify_one() after adding data to the queue, which wakes up one of the waiting consumer threads. Once all data has been produced, the producers signal completion using cv.notify_all(), which wakes up all remaining consumers to finish their work.

The elimination of busy-waiting and reduction in CPU use is achieved by enabling threads to sleep while waiting for a condition to change. Here, we showed how to avoid race problems and efficiently manage shared resources in a producer-consumer scenario by synchronizing several threads using condition variables.

## Balance Load with Thread Pools

### Background

In multithreaded applications, managing the creation and destruction of threads can introduce significant overhead, especially when tasks are small or frequent. Every time a new thread is created, resources are allocated, and once the thread finishes its task, those resources are deallocated. In performance-critical applications, this overhead can negate the benefits of multithreading. To address this issue, thread pools provide an efficient way to reuse a fixed number of threads, reducing the cost associated with constantly creating and destroying threads.

A thread pool maintains a set of threads that are ready to execute tasks. Instead of creating a new thread for each task, tasks are submitted to a queue, and the available threads in the pool pick them up for execution. This model allows better control over resource utilization, ensures that CPU cores are fully utilized, and helps balance the workload across multiple threads, leading to optimized performance.

### Working of Thread Pool

A thread pool typically consists of the following components:

- A pool of threads: A fixed number of threads are created when the thread pool is initialized. These threads wait for tasks to be assigned to them.
- A task: Tasks (units of work) are submitted to the pool and placed in a queue. When a thread becomes available, it picks up a task from the queue and executes it.
- Task notification: A condition variable or other synchronization mechanism is used to notify threads when new tasks are available in the queue.
- Load balancing: The thread pool ensures that tasks are evenly distributed across threads, minimizing idle time and maximizing CPU utilization.

### Sample Program: Designing a Thread Pool

We will design a thread pool for our multithreaded application. The thread pool will consist of worker threads that continuously fetch and execute tasks from a shared task queue. Once all tasks are processed, the thread pool will shut down gracefully.

Given below is the code for a simple thread pool:

```cpp
#include
#include
#include

class ThreadPool {
public:
    ThreadPool(size_t num_threads);
    ~ThreadPool();

    // Add a new task to the thread pool
    void enqueue_task(std::function<void()> task);

    // Shutdown the thread pool
    void shutdown();

private:
    std::vector<std::thread> workers; // Pool of worker threads
    std::queue<std::function<void()>> task_queue; // Queue of tasks

    std::mutex queue_mutex;         // Mutex to protect access to the task queue
    std::condition_variable cv;     // Condition variable to notify workers of new tasks
    std::atomic<bool> stop;         // Flag to indicate shutdown

    // Worker thread function
    void worker_thread();
};

// ThreadPool constructor: initializes worker threads
ThreadPool::ThreadPool(size_t num_threads) : stop(false) {
    for (size_t i = 0; i < num_threads; ++i) {
        workers.emplace_back(&ThreadPool::worker_thread, this);
    }
}

// ThreadPool destructor: shuts down the pool and joins all threads
ThreadPool::~ThreadPool() {
    shutdown();
}

// Add a task to the task queue
void ThreadPool::enqueue_task(std::function<void()> task) {
    {
        std::unique_lock<std::mutex> lock(queue_mutex);
        task_queue.push(std::move(task)); // Add the task to the queue
    }

    cv.notify_one(); // Notify one worker thread
}

// Worker thread function: continuously fetch and execute tasks
void ThreadPool::worker_thread() {
    while (true) {
        std::function<void()> task;

        // Fetch the next task from the queue
        {
            std::unique_lock<std::mutex> lock(queue_mutex);

            cv.wait(lock, [this] { return stop || !task_queue.empty(); });

            if (stop && task_queue.empty()) return; // Exit if pool is stopped and no tasks are left

            task = std::move(task_queue.front());
            task_queue.pop();
        }

        // Execute the task
        task();
    }
}

// Shutdown the thread pool
void ThreadPool::shutdown() {
    {
        std::unique_lock<std::mutex> lock(queue_mutex);
        stop = true; // Set the stop flag to true
    }
    cv.notify_all(); // Notify all worker threads to finish
    for (std::thread &worker : workers) {
        if (worker.joinable()) {
            worker.join(); // Join each worker thread
        }
    }
}
```

In the above program, the ThreadPool constructor initializes the pool with the specified number of threads. Each worker thread runs the worker_thread() function, which continuously fetches tasks from the task queue.

The enqueue_task() function allows external code to submit tasks to the pool. The task is then pushed onto the queue, and one of the worker threads is notified to wake up and process the task.

Each worker thread continuously fetches tasks from the queue and executes them. If no tasks are available and the pool has not been stopped, the thread waits until a task is available. Once the stop flag is set, the worker threads stop fetching tasks and exit gracefully.

The shutdown() function sets the stop flag to true and notifies all worker threads to finish their tasks. Once all threads complete their current tasks, the thread pool is shut down.

### Sample Program: Implementing a Task for Thread Pool

Now, let us extend our producer-consumer scenario to use the thread pool. Here, we will have multiple tasks that simulate producers and consumers, and the thread pool will balance the load across multiple threads.

```cpp
#include
#include
#include
#include
#include
#include

// Global data structures
std::queue<int> data_queue;
std::mutex mtx;
std::condition_variable cv;
bool done = false;

// Task for producer: Generates data
void producer_task(int producer_id) {
    for (int i = 0; i < 5; ++i) {
        std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate work
        {
            std::unique_lock<std::mutex> lock(mtx);

            data_queue.push(i + producer_id * 100); // Produce data

            std::cout << "Producer " << producer_id << " produced: " << i + producer_id * 100 << "\n";
        }
        cv.notify_one(); // Notify one consumer
    }
}

{
    std::unique_lock<std::mutex> lock(mtx);

    done = true; // Signal that production is done
}
```
