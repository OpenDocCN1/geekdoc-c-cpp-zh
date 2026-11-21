```
}
```

In the above program,

The ThreadPool constructor initializes the pool with the specified number of threads. Each worker thread runs the worker_thread() function, which continuously fetches tasks from the task queue.

The enqueue_task() function allows external code to submit tasks to the pool. The task is then pushed onto the queue, and one of the worker threads is notified to wake up and process the task.

Each worker thread continuously fetches tasks from the queue and executes them. If no tasks are available and the pool has not been stopped, the thread waits until a task is available. Once the stop flag is set to the worker threads stop fetching tasks and exit gracefully.

The shutdown() function sets the stop flag to true and notifies all worker threads to finish their tasks. Once all threads complete their current tasks, the thread pool is shut down.

# Sample Program: Implementing a Task for Thread Pool

Now, let us extend our producer-consumer scenario to use the thread pool. Here, we will have multiple tasks that simulate producers and consumers, and the thread pool will balance the load across multiple threads.

```
#include
```