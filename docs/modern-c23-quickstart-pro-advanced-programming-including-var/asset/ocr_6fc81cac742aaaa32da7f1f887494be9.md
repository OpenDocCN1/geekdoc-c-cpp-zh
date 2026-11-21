```
for (auto& future : futures) {
    std::cout << "Computed value: " << future.get() << "\n"; // Wait for
the result
}
return 0;
}
```

In the above program, the std::async function launches the compute_value() function asynchronously and returns a future associated with the result. By passing we explicitly request asynchronous execution (as opposed to deferred execution, which could happen if we used the default launch policy).

# Combining Futures, Promises, and Tasks

In more complex scenarios, futures, promises, and tasks can be combined to build sophisticated workflows where multiple asynchronous tasks depend on each other. For example, the result of one asynchronous task might be used as input for another task, and so on. This can be achieved by chaining futures or coordinating multiple tasks with promises.

We will extend our sample program to demonstrate a scenario where the result of one task is used to trigger the execution of another task: