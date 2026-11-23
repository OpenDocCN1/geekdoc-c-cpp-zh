function, CalculateSum() in this case, in the promise, and automatically stores any exceptions thrown from the function in the promise.

```
int CalculateSum(int a, int b) { return a + b; }
```

```
int main()
{
 // Create a packaged task to run CalculateSum.
 packaged_task<int(int, int)> task(CalculateSum);
 // Get the future for the result of the packaged task.
 auto theFuture = task.get_future();
 // Create a thread, move the packaged task into it, and
 // execute the packaged task with the given arguments.
 thread theThread( std::move(task), 39, 3 );
 // Do some more work...
 // Get the result.
 int result = theFuture.get();
 cout << result << endl;
 // Make sure to join the thread.
 theThread.join();
}
```

# std::async

If you want to give the C++ runtime more control over whether or not a thread is created to calculate something, you can use std::async(). It accepts a function to be executed, and returns a future that you can use to retrieve the result. There are two ways in which async() can run your function:

+   - Run your function on a separate thread asynchronously
+   - Run your function on the calling thread synchronously at the time you call get() on the returned future

If you call async() without additional arguments, the runtime automatically chooses one of the two methods depending on factors such as the number of CPU cores in your system and the amount of concurrency already taking place. You can influence the runtime’s behavior by specifying a policy argument.

+   - launch::async: forces the runtime to execute the function asynchronously on a different thread.
+   - launch::deferred: forces the runtime to execute the function synchronously on the calling thread when get() is called.
+   - launch::async | launch::deferred: lets the runtime choose (= default behavior).

The following example demonstrates the use of async():