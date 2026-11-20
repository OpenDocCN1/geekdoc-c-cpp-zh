```
```cpp
std::atomic_bool cancelFlag(false);

int cancellableTask() {
    int sum = 0;
    for (int i = 0; i < 100000; ++i) {
        if (cancelFlag.load(std::memory_order_relaxed)) {
        // Cleanup and exit if cancellation has been requested.
            return -1;
        }
        sum += i;
        // Perform periodic checks at suitably tuned intervals.
    }
    return sum;
}
```
```

```
```cpp
int main() {
    std::future<int> fut = std::async(std::launch::async, cancellableTask);
    // Simulate external cancellation request.
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
    cancelFlag.store(true, std::memory_order_relaxed);
    int result = fut.get();
    std::cout << "Cancellable task result: " << result << std::endl;
    return 0;
}
```
```

Within such designs, periodic checks for cancellation must be balanced against overall performance requirements to avoid unnecessary overhead.

Other best practices in concurrent C++ design emphasize consistent use of RAII for resource management, ensuring that locks, threads, and resources are correctly and promptly cleaned up during exceptions or when operations complete. Moreover, profiling concurrent systems is critical; advanced techniques rely on thread sanitizers, specialized logging frameworks, and hardware performance counters to pinpoint contention hotspots, false sharing issues, and inefficient task distribution strategies.

Immutability where possible is another cornerstone of sound concurrent design. Immutable objects naturally avoid many concurrency pitfalls, as they do not require synchronization when shared across threads. When combined with copy-on-write techniques, immutability can yield both safety and performance benefits. Conversely, mutable shared state, when necessary, should be minimized and encapsulated within well-defined synchronization boundaries.