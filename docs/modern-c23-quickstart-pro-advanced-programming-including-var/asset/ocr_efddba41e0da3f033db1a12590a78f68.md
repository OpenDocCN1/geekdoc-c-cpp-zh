```
#include
#include
#include
#include
```

```
// A function that performs the first computation asynchronously

int compute_initial(int value) {
    std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Simulate
some some work

    return value * value;
}
```

```
// A function that depends on the result of the first computation

int compute_final(int initial_result) {
    std::this_thread::sleep_for(std::chrono::milliseconds(50)); // Simulate
additional work
```