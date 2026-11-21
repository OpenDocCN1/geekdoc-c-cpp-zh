These synchronization mechanisms can ensure that only one thread accesses shared data at a time, preventing race conditions.

# Sample Program: Protecting Shared Data with a Mutex

We will start with a simple example to demonstrate the use of a mutex. Suppose we have two threads that increment a shared counter. Without proper synchronization, both threads may try to modify the counter at the same time, leading to incorrect results.

```
#include
#include
#include

int counter = 0; // Shared resource

std::mutex mtx; // Mutex to protect the shared resource

void increment() {
for (int i = 0; i < 1000000; ++i) {
```