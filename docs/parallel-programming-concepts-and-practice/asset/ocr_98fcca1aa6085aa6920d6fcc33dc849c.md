```
lock_guard(mutex);
// you cannot reuse pool after being stopped
if(stop_pool)
    throw std::runtime_error(
        "enqueue on stopped ThreadPool"
    );
// wrap the task in a generic void
// function void -> void
auto payload = [task(ptr) ] -> void {
    // basically call task
    task.ptr->operator()();
};
// append the task to the queue
tasks.emplace(payload);
}
// tell one thread to wake-up
cv.notify_one();
return future;
}
};
// this #endif belongs to the include guard in Lines 1-2
#endif
```

# Listing 4.27: Thread pool: enqueue tasks.

The enqueue function template is variadic, i.e. it accepts a function func with arbitrarily many arguments args. The third template parameter is used to determine the return value type of make_task which is std::future<Rtn> where Rtn is the return value type of func. Thus, you can use the same thread pool object to process tasks with distinct return value types.

First, we create a packaged task using our custom make_task factory and assign the associated future object to a variable future in Lines 139–140. Second, we wrap the packaged task with a shared pointer in Line 141 since we do not want to handle memory deallocation ourselves. Furthermore, a shared pointer guarantees persistence of the task object during its usage even if it leaves its corresponding scope of declaration. Third, we acquire a std::unique_lock to store a bulk task payload in the task queue tasks (Line 162). The lambda expression payload in Line 156 wraps the packaged task with a closure in order to allow for the storage of tasks with arbitrary return types. Note that enqueuing should not be allowed if the pool is already stopped (Line 149). Fourth, we release the lock and notify a thread to wake-up. Finally, we return the future associated to the packaged task.

At the very end, let us discuss the member variable active_threads. You might have noticed that we do not actually need to count the number of active threads since we do not exploit it anywhere in the scheduling logic. Hence, you could simply remove it and its corresponding helper functions before_task_hook and after_task_hook. However, we will see in the next chapter how the number