The waiting thread wakes up, reacquires the mutex, and checks if the condition is now true. If it is, the thread proceeds; if not, it waits again.

The key advantage of condition variables is that they allow threads to sleep while waiting for a condition to change, rather than actively polling and consuming CPU resources.

# Sample Program: Using Condition Variable

To understand it practically, we will create a simple producer-consumer scenario, where the producer thread generates data, and the consumer thread waits for the data to be produced before consuming it.

```
#include
#include
#include
#include
#include
std::queue data_queue;
std::mutex mtx;
```