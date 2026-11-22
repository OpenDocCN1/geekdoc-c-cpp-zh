```
27 std::atomic<uint32_t> active_threads; // now atomic
28 const uint32_t capacity;
```

# Listing 5.8: Initial portion of our work-sharing thread pool.

The modifications are simple: we include the atomic header in Line 10, rewrite the variable active_threads to be atomic in Line 27, and finally add another condition variable in Line 23.

At this point, we need to ensure that we correctly signal the wait_and_stop() method of the pool when all tasks have finished their computation. To achieve that we check after each successful execution of a task if the task queue is empty, and moreover if there no tasks being executed by running threads. Listing 5.9 shows the necessary modifications in the function after_task_hook(). Note that the whole function is already enclosed by a lock and thus we do not need to acquire another one.

```
1 // will be executed after execution of a task
2 void after_task_hook() {
3 active_threads.-
4
5 // this synchronization step is new
6 if (active_threads == 0 && tasks.empty()) {
7 stop_pool = true;
8 cv_wait.notify_one();
9 }
10 }
```

# Listing 5.9: Modifications of hook after task execution.

The implementation of wait_and_stop() is straightforward: we perform a conditional wait on the condition variable cv_wait (see Listing 5.10). The method is blocking the master thread until all tasks have finished. This step is important in order to avoid that we immediately reach the end of the main function which would result in the calling of the destructor of the pool.

```
1 // public member function
2 void wait_and_stop() {
3
4 // wait for pool being set to stop
5 std::unique_lock<std::mutex>
6 unique_lock(mutex);
7
8 auto predicate = [&] () -> bool {
9 return stop_pool;
10 };
11
12 cv_wait.wait(unique_lock, predicate);
13 }
```

# Listing 5.10: New function for thread pool synchronization.

Finally, we have to implement the spawn method which delegates works to other idling threads. Listing 5.11 shows the corresponding code fragment.

```
1 // public member function template
2 template <
```