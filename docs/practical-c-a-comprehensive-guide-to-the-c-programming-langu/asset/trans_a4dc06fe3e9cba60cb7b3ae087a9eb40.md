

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

在此示例中，`thread_args` 结构体包含两个整数。`print_numbers` 函数将其参数强制转换为 `thread_args *`，然后访问结构体的字段。在 `main` 函数中，我们创建一个 `thread_args` 变量，设置其字段，然后将其地址传递给 `pthread_create`。

## 局部变量注意事项

向线程函数传递参数时，如果参数是局部变量，请务必小心。如果调用 `pthread_create` 的函数（如上述示例中的 `main`）在线程有机会使用参数之前返回，这些变量可能会超出作用域，其值可能会丢失。为避免这种情况，您可以为参数动态分配内存，或确保函数在线程完成之前不返回，例如通过调用 `pthread_join`。

总之，在 C 中向线程函数传递参数是一种强大的技术，它允许每个线程拥有自己的唯一数据，或在线程之间共享数据。通过了解如何使用此技术，您可以编写更灵活、更强大的多线程程序。

### 3.11.3 锁、互斥量、信号量和条件变量

在并发编程中，多个线程或进程通常需要访问共享资源。这可能导致竞态条件，即程序的行为取决于这些访问的相对时序。为防止竞态条件，并确保以受控且可预测的方式访问共享资源，我们使用锁、互斥量、信号量和条件变量等同步原语。在本章中，我们将详细探讨这些概念。

## 锁

锁是一种基本的同步原语，提供互斥。这意味着同一时间只有一个线程可以持有锁。其他试图在锁被另一个线程持有时获取锁的线程将被阻塞，直到锁被释放。在 C 中，您可以使用 POSIX 线程（pthreads）库来处理锁。下面是一个简单示例：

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

在此代码中，我们首先使用 `PTHREAD_MUTEX_INITIALIZER` 初始化一个锁。然后在访问共享资源之前使用 `pthread_mutex_lock` 获取锁，之后使用 `pthread_mutex_unlock` 释放锁。

## 互斥量

互斥量（“mutual exclusion”的缩写）与锁类似。它提供互斥，确保同一时间只有一个线程可以访问临界区。“锁”和“互斥量”这两个术语经常混用，但某些系统或库可能为互斥量提供额外功能，例如错误检查、递归锁定或优先级反转保护。

## 信号量

信号量是一种更高级的同步原语，可用于控制对资源多个实例的访问或同步多个线程。信号量维护可用资源的计数。线程可以使用“wait”操作递减计数，或使用“signal”操作递增计数。如果线程在计数为零时执行 wait 操作，该线程将被阻塞，直到另一个线程执行 signal 操作。下面是使用 POSIX 信号量库的示例：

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

在此代码中，我们首先使用 `sem_init` 初始化一个信号量。第二个参数是 `0`，表示信号量在进程的线程之间共享，第三个参数是 `1`，用于设置信号量的初始值。然后我们使用 `sem_wait` 递减信号量，使用 `sem_post` 递增信号量。

## 条件变量

条件变量是一种同步原语，允许线程等待直到满足某个条件。一个线程可以在条件变量上等待，另一个线程可以发送信号给条件变量以唤醒一个或多个等待的线程。条件变量通常与互斥量配合使用以保护条件。下面是一个示例：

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

在此代码中，我们首先初始化一个互斥量和一个条件变量。然后我们定义一个 `produce` 函数，用于生成资源，将 `ready` 设置为 `1`，并发送信号给条件变量。`consume` 函数等待 `ready` 为 `1`。如果 `ready` 为 `0`，它会在条件变量上等待。当被 `produce` 函数发送信号后，它会消耗资源并将 `ready` 重新设置为 `0`。

这些是您可以在 C 中用于控制对共享资源的访问和同步线程的基本同步原语。正确使用它们非常重要，以避免死锁等问题，即两个或多个线程无法继续，因为每个线程都在等待另一个线程释放资源。请务必记住释放您获取的任何锁、互斥量或信号量，并在使用条件变量时小心，以避免虚假唤醒或错过信号。

## 死锁和竞态条件

在使用这些同步原语时，必须意识到死锁和竞态条件等潜在陷阱。当两个或多个线程无法继续，因为每个线程都在等待另一个线程释放资源时，就会发生死锁。另一方面，当程序的行为取决于事件的相对时序（例如线程调度的顺序）时，就会发生竞态条件。

为避免死锁，一种常见策略是始终按预定义顺序获取锁。如果两个线程需要获取锁 A 和 B，两者都应以相同顺序获取，即先 A 后 B 或先 B 后 A。

可以通过确保始终以互斥方式访问共享数据来避免竞态条件。这可以通过使用锁、互斥量、信号量或其他同步原语来保护共享数据来实现。

## 结论

总之，锁、互斥量、信号量和条件变量是管理 C 中并发的强大工具。它们允许您控制对共享资源的访问并协调多个线程或进程的执行。通过理解这些概念并正确使用它们，您可以编写高效、正确且无竞态条件和死锁的并发程序。

### 3.11.4 避免死锁和竞态条件

在本章中，我们将深入探讨 C 中并发编程的实际示例，重点介绍避免死锁和竞态条件等常见陷阱的策略。我们将演示如何使用锁和互斥量等同步原语来确保以互斥方式访问共享数据，以及如何通过按预定义顺序获取锁来避免死锁。

## 避免竞态条件

当程序的行为取决于事件的相对时序（例如线程调度的顺序）时，就会发生竞态条件。为避免竞态条件，我们可以使用锁或互斥量来确保以互斥方式访问共享数据。下面是一个示例：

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

