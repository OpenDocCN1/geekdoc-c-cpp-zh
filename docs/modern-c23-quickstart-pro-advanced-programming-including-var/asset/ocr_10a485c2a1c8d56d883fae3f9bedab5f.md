```
```cpp
#include
#include
#include

std::atomic shared_value(0);

void compare_and_swap_task() {
    int expected_value = 0;

    int new_value = 100;

    if (shared_value.compare_exchange_strong(expected_value,
    new_value)) {
        std::cout << "Thread successfully updated shared value to " <<
        shared_value.load() << "\n";
    } else {
        std::cout << "Thread failed to update shared value. Current value: "
        << shared_value.load() << "\n";
    }
```
```