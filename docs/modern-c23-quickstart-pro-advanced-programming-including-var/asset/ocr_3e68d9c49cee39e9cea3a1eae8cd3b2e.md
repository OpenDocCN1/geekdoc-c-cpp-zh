```
std::queue> task_queue; // Queue of tasks

std::mutex queue_mutex;         // Mutex to protect access to the
task queue

std::condition_variable cv;     // Condition variable to notify
workers of new tasks

std::atomic stop;               // Flag to indicate shutdown

// Worker thread function

void worker_thread();

};

// ThreadPool constructor: initializes worker threads

ThreadPool::ThreadPool(size_t num_threads) : stop(false) {

for (size_t i = 0; i < num_threads; ++i) {

workers.emplace_back(&ThreadPool::worker_thread, this);

}

}
```