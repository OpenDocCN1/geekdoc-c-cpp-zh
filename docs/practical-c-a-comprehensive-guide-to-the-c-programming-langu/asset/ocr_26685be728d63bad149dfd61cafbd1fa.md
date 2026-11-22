```
}
```

In this code, we first initialize a lock with `PTHREAD_MUTEX_INITIALIZER`. We then acquire the lock with `pthread_mutex_lock` before accessing shared resources, and release it with `pthread_mutex_unlock` afterwards.

# Mutexes

A mutex (short for "mutual exclusion") is similar to a lock. It provides mutual exclusion, ensuring that only one thread can access a critical section at a time. The terms "lock" and "mutex" are often used interchangeably, but some systems or libraries may provide additional features for mutexes, such as error checking, recursive locking, or priority inversion protection.

# Semaphores

A semaphore is a more advanced synchronization primitive that can be used to control access to multiple instances of a resource or to synchronize multiple threads. A semaphore maintains a count of available resources. Threads can decrement the count with a "wait" operation or increment the count with a "signal" operation. If a thread performs a wait operation while the count is zero, the thread will be blocked until another thread performs a signal operation. Here's an example using the POSIX semaphores library:

C:

```
#include <semaphore.h>
sem_t sem;
void init() {
    sem_init(&sem, 0, 1);
}
void critical_section() {
    sem_wait(&sem);
```