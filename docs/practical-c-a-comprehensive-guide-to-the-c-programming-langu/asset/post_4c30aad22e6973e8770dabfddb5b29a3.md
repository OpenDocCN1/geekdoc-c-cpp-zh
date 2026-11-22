
```
// Create and populate the struct
Student data;
data.name = "Adam";
data.age = 22;
data.grade = 4.2;

// Pass the address of the struct as the argument
pthread_create(&thread_id, NULL, print_number, &data);

pthread_join(thread_id, NULL);

return 0;
}
```

In this example, the `thread_args` struct holds two integers. The `print_numbers` function casts its argument to a `thread_args *` and then accesses the fields of the struct. In the `main` function, we create a `thread_args` variable, set its fields, and then pass its address to `pthread_create`.

## Caution with Local Variables

When passing parameters to a thread function, be careful if the parameters are local variables. If the function that calls `pthread_create` (such as `main` in the above examples) returns before the thread has a chance to use the parameters, those variables may go out of scope and their values may be lost. To avoid this, you can dynamically allocate memory for the parameters, or ensure that the function doesn't return until the thread is done, for example by calling `pthread_join`.

In conclusion, passing parameters to thread functions in C is a powerful technique that allows each thread to have its own unique data or to share data between threads. By understanding how to use this technique, you can write more flexible and powerful multithreaded programs.

### 3.11.3 LOCKS, MUTEXES, SEMAPHORES, AND CONDITION VARIABLES

In concurrent programming, multiple threads or processes often need to access shared resources. This can lead to race conditions, where the behavior of the program depends on the relative timing of these accesses. To prevent race conditions and ensure that shared resources are accessed in a controlled and predictable manner, we use synchronization primitives such as locks, mutexes, semaphores, and condition variables. In this chapter, we will explore these concepts in detail.

## Locks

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

In this code, we first initialize a lock with `PTHREAD_MUTEX_INITIALIZER`. We then acquire the lock with `pthread_mutex_lock` before accessing shared resources, and release it with `pthread_mutex_unlock` afterwards.

## Mutexes

A mutex (short for "mutual exclusion") is similar to a lock. It provides mutual exclusion, ensuring that only one thread can access a critical section at a time. The terms "lock" and "mutex" are often used interchangeably, but some systems or libraries may provide additional features for mutexes, such as error checking, recursive locking, or priority inversion protection.

## Semaphores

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
// Access shared resources
sem_post(&sem);
}
```

In this code, we first initialize a semaphore with `sem_init`. The second argument is `0` to indicate that the semaphore is shared between threads of a process, and the third argument is `1` to set the initial value of the semaphore. We then use `sem_wait` to decrement the semaphore and `sem_post` to increment it.

## Condition Variables

A condition variable is a synchronization primitive that allows threads to wait until a certain condition is met. A thread can wait on a condition variable, and another thread can signal the condition variable to wake up one or more waiting threads. Condition variables are often used in conjunction with a mutex to protect the condition. Here's an example:

C:

```
#include <pthread.h>
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
int ready = 0;

void produce() {
    pthread_mutex_lock(&lock);
    ready = 1;
    pthread_cond_signal(&cond);
    pthread_mutex_unlock(&lock);
}

void consume() {
    pthread_mutex_lock(&lock);
    while (!ready) {
        pthread_cond_wait(&cond, &lock);
    } // Consume the resource
    ready = 0;
    pthread_mutex_unlock(&lock);
}
```

In this code, we first initialize a mutex and a condition variable. We then define a `produce` function that produces a resource, sets `ready` to `1`, and signals the condition variable. The `consume` function waits for `ready` to be `1`. If `ready` is `0`, it waits on the condition variable. When it's signaled by the `produce` function, it consumes the resource and sets `ready` back to `0`.

These are the basic synchronization primitives that you can use in C to control access to shared resources and synchronize threads. It's important to use them correctly to avoid issues such as deadlocks, where two or more threads are unable to proceed because each is waiting for the other to release a resource. Always remember to release any locks, mutexes, or semaphores that you acquire, and be careful when using condition variables to avoid spurious wakeups or missed signals.

## Deadlocks and Race Conditions

While using these synchronization primitives, it's crucial to be aware of potential pitfalls like deadlocks and race conditions. A deadlock occurs when two or more threads are unable to proceed because each is waiting for the other to release a resource. A race condition, on the other hand, happens when the behavior of a program depends on the relative timing of events, such as the order in which threads are scheduled.

To avoid deadlocks, one common strategy is to always acquire locks in a pre-defined order. If two threads need to acquire locks A and B, both should acquire them in the same order, either A then B or B then A.

Race conditions can be avoided by ensuring that shared data is always accessed in a mutually exclusive manner. This can be achieved by using locks, mutexes, semaphores, or other synchronization primitives to protect the shared data.

## Conclusion

In conclusion, locks, mutexes, semaphores, and condition variables are powerful tools for managing concurrency in C. They allow you to control access to shared resources and coordinate the execution of multiple threads or processes. By understanding these concepts and using them correctly, you can write concurrent programs that are efficient, correct, and free of race conditions and deadlocks.

### 3.11.4 AVOIDING DEADLOCKS AND RACE CONDITIONS

In this chapter, we will delve into practical examples of concurrent programming in C, focusing on strategies to avoid common pitfalls such as deadlocks and race conditions. We will demonstrate how to use synchronization primitives like locks and mutexes to ensure that shared data is accessed in a mutually exclusive manner, and how to avoid deadlocks by acquiring locks in a pre-defined order.

## Avoiding Race Conditions

Race conditions occur when the behavior of a program depends on the relative timing of events, such as the order in which threads are scheduled. To avoid race conditions, we can use locks or mutexes to ensure that shared data is accessed in a mutually exclusive manner. Here's an example:

C:

```
#include <pthread.h>
#include <stdio.h>

pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
int shared_data = 0;

void increment() {
    pthread_mutex_lock(&lock);
    shared_data++;
    printf("Incremented: %d\n", shared_data);
}
```
