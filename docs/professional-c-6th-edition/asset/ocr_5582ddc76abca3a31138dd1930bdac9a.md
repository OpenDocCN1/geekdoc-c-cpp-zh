```
```cpp
int main()
{
    // Create a promise to pass to the thread.
    promise<int> myPromise;
    // Get the future of the promise.
    auto theFuture = myPromise.get_future();
    // Launch the thread and move the promise into it.
    jthread theThread { doWork, move(myPromise) };

    // Do some more work...

    // Get the result.
    int result = theFuture.get();
    print("Result: {}", result);
}
```
```

> NOTE This code is just for demonstration purposes. It starts the calculation in a new thread and then calls get() on the future, which blocks until the result is calculated. This sounds like an expensive function call. In real-world applications, you can use futures by periodically checking if there is a result available or not (using wait_for() as discussed earlier) or by using a synchronization mechanism such as a condition variable. When the result is not yet available, you can do something else in the meantime, instead of blocking.

# std::packaged_task

A std::packaged_task makes it easier to work with promises than explicitly using std::promise, as in the previous section. The following code demonstrates this. It creates a packaged_task to execute calculateSum(). The future is retrieved from the packaged task by calling get_future(). A thread is launched, and the packaged_task is moved into it. A packaged_task, like a std::promise, is move-only. After the thread is launched, get() is called on the retrieved future to get the result. This blocks until the result is available.

calculateSum() does not store anything explicitly in any kind of promise. A packaged_task automatically creates a promise, and automatically stores the result of the callable—calculateSum() in this case—in the promise, no matter whether that result is a value or a thrown exception.

```
```cpp
int calculateSum(int a, int b) { return a + b; }

int main()
{
    // Create a packaged task to run calculateSum.
    packaged_task calculateSumTask { calculateSum };

    // Get the future for the result of the packaged task.
    auto theFuture = task.get_future();

    // Create a thread, move the packaged task into it, and
    // execute the packaged task with the given arguments.
    jthread theThread { move(task), 39, 3 };

    // Do some more work...
}
```
```