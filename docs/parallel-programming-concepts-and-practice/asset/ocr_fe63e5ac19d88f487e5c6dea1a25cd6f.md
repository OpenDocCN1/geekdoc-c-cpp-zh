held (Line 97). In contrast, moving the task execution in the scope of the lock would result in implicit serialization of the to be processed jobs. Fourth, we execute the helper function after_task_hook in a locked scope to ensure the race condition-freedecrement of the variable active_threads. Finally, we spawn capacity many threads and store them in the vector threads. The destructor in Listing 4.26 performs the necessary steps to stop the thread pool.

```
~ThreadPool() {
    { // acquire a scoped lock

    std::lock_guard<std::mutex>
    lock_guard(mutex_);

    // and subsequently alter
    // the global state to stop
    stop_pool = true;
    } // here we release the lock

    // signal all threads
    cv.notify_all();

    // finally join all threads
    for (auto& thread : threads)
    thread.join();
}
```

Listing 4.26: Thread pool: destructor.

First, we acquire a scoped lock in Line 114 in order to allow for the safe manipulation of the shared global state stop_pool which we now set to true. Second, we notify all threads in the pool to wake-up. The corresponding logic in the constructor handles whether to stop the threads immediately or to process the remaining tasks in the queue before termination. Finally, we enforce a global barrier by joining all threads. Consequently, the destructor terminates if all threads have performed the return statement in Line 88. At the very end, we have to implement the enqueue function template in Listing 4.27.

```
template <
    typename Func,
    typename ... Args,
    typename Rtmn=typename std::result_of<Func(Args...)>::type>
auto enqueue(
    Func&& f,
    Args&& ... args) -> std::future<Rtmn> {
    // create the task, get the future
    // and wrap task in a shared pointer
    auto task = make_task(func, args...);
    auto future = task.get_future();
    auto task_ptr = std::make_shared<decltype(task)>
    (std::move(task));

    { // lock the scope
    std::lock_guard<std::mutex>
```