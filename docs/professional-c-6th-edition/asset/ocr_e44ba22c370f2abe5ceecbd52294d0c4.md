```
```cpp
// Helper function to make it easy to use.
template <size_t N>
auto make_scoped_lock(array<mutex, N>& mutexes)
{
    return make_scoped_lock(mutexes, make_index_sequence<N>{});
}

int main()
{
    array<mutex, 4> mutexes;
    auto lockAll { make_scoped_lock(mutexes) };
}
```
```

# std::call_once

You can use std::call_once() in combination with std::once_flag to make sure a certain function or member function is called exactly one time, no matter how many threads try to call call_once() with the same once_flag. Only one call_once() invocation actually calls the given function. If the given function does not throw any exceptions, then this invocation is called the effective call_once() invocation. If the given function does throw an exception, the exception is propagated back to the caller, and another caller is selected to execute the function. The effective invocation on a specific once_flag instance finishes before all other call_once() invocations on the same once_flag. Other threads calling call_once() on the same once_flag block until the effective call is finished. Figure 27.4 illustrates this with three threads. Thread 1 performs the effective call_once() invocation, thread 2 blocks until the effective invocation is finished, and thread 3 doesn't block because the effective invocation from thread 1 has already finished.

![](bbox=[0.08, 0.54, 0.75, 0.66])

The following example demonstrates the use of call_once(). The example launches three threads running processingFunction() that use some shared resources. These shared resources are initialized by calling initializeSharedResources() once. To accomplish this, each thread calls call_once() with a global once_flag. The result is that only one thread effectively executes initializeSharedResources(), and exactly one time. While this call_once() call is in progress, other threads block until initializeSharedResources() returns.

```
```cpp
once_flag gOnceFlag;

void initializeSharedResources()
{
    // ... Initialize shared resources to be used by multiple threads.
    println("Shared resources initialized.*");
}
```
```