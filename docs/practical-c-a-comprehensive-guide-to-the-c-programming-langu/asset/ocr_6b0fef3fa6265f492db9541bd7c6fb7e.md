# 3.11.3 LOCKS, MUTEXES, SEMAPHORES, AND CONDITION VARIABLES

In concurrent programming, multiple threads or processes often need to access shared resources. This can lead to race conditions, where the behavior of the program depends on the relative timing of these accesses. To prevent race conditions and ensure that shared resources are accessed in a controlled and predictable manner, we use synchronization primitives such as locks, mutexes, semaphores, and condition variables. In this chapter, we will explore these concepts in detail.

# Locks

A lock is a basic synchronization primitive that provides mutual exclusion. This means that only one thread can hold the lock at a time. Other threads that attempt to acquire the lock while it's held by another thread will be blocked until the lock is released. In C, you can use the POSIX threads (pthreads) library to work with locks. Here's a simple example:

C:

```
#include <pthread.h>
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
void critical_section() {
pthread_mutex_lock(&lock);
// Access shared resources
pthread_mutex_unlock(&lock);
}
```