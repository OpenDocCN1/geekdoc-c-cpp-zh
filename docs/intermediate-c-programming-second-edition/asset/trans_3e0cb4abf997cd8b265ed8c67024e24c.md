

线程可以指定哪些操作必须是原子的。一个原子操作称为*临界区*。在前面的示例中，临界区应包含读取或写入变量的代码。如果线程轮流对变量进行原子递增和递减，那么该值将始终保持为零。因此，问题变成了如何确保线程轮流执行临界区。一次只能有一个线程启动临界区。在临界区开始后，在其结束之前，没有其他线程可以进入临界区。换句话说，线程必须同步。*同步*限制了线程操作如何交错。这是通过使用互斥锁（也称为mutex锁或简称*mutex*）来实现的。

考虑共享图书馆学习室的类比，规则如下：(1) 房间有一把锁，只有一把钥匙。(2) 在学生进入房间之前，学生必须从图书馆的前台获取钥匙。(3) 只有一名学生可以进入房间，并且必须将钥匙留在房间内。(4) 学生进入房间后，必须立即锁门。(5) 当学生离开房间时，门被解锁，钥匙被归还到图书馆的前台。(6) 如果学生想在没有钥匙的情况下使用房间，学生必须等待。

互斥锁配有一对lock和unlock语句。这对语句之间的代码是*临界区*。互斥锁类似于图书馆学习室的锁：(1) 每个临界区都有一把锁，操作系统保管钥匙。(2) 在线程进入临界区之前，线程必须从操作系统获取钥匙。(3) 只有一个线程可以进入临界区。线程在运行临界区中的代码时保留钥匙。(4) 线程进入临界区后，操作系统锁定临界区，没有其他线程可以进入。(5) 当线程离开临界区时，线程解锁临界区并将钥匙归还给操作系统。(6) 如果线程想在没有钥匙的情况下进入临界区，则线程必须等待。

以下示例展示了如何使用临界区。

```c
// CH22:sync.c
// mutex lock protects a shared variable
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#define NUMBER_THREAD 16
typedef struct
{
    int *intptr;    // pointer to shared memory
    pthread_mutex_t *mlock; // lock of the critical section
} ThreadData;
void *tfunc(void *tharg)
{
    ThreadData *td = (ThreadData *)tharg;
    int *intptr = td->intptr;
    pthread_mutex_t *mlock = td->mlock;
    while (1)
    {
        int rtv;
        rtv = pthread_mutex_lock(mlock); // lock
        // beginning critical section
        if (rtv != 0)
        {
            printf("mutex_lock fail\n");
            return NULL;
        }
        (*intptr)--;
        (*intptr)--;
        if ((*intptr) == 0)
        {
            printf("value is %d\n", *intptr);
            return NULL;
        }
        // end critical section
        rtv = pthread_mutex_unlock(&m_lock); // unlock
        if (rtv != 0)
        {
            printf("mutex_unlock fail\n");
            return NULL;
        }
        return NULL;
    }
}
int main(int argc, char *argv[])
{
    pthread_mutex_t m_lock; // create the lock
    pthread_mutex_init(&m_lock, NULL); // initialize the lock
    int val = 0;
    ThreadData tharg;
    tharg.intptr = &val; // share memory address
    tharg.mlock = &m_lock; // all threads share the same lock
    pthread_t tid[NUMBER_THREAD];
    int rtv; // return value of pthread_create
    int ind;
    for (ind = 0; ind < NUMBER_THREAD; ind++)
    {
        rtv = pthread_create(&tid[ind], NULL, tfunc, (void *)&tharg);
        if (rtv != 0)
        {
            printf("pthread_create() fail %d\n", rtv);
            return EXIT_FAILURE;
        }
    }
    for (ind = 0; ind < NUMBER_THREAD; ind++)
    {
        rtv = pthread_join(tid[ind], NULL);
        if (rtv != 0)
        {
            printf("pthread_join() fail %d\n", rtv);
            return EXIT_FAILURE;
        }
    }
    pthread_mutex_destroy(&m_lock);
    return EXIT_SUCCESS;
}
```

该程序有一个名为**ThreadData**的结构体，包含两个指针：一个用于整数的地址（即共享内存），另一个用于互斥锁的地址（即锁）。为了使临界区按预期工作，所有线程都必须尝试锁定和解锁同一个互斥锁（相当于同一个学习室）。在**ThreadData**的第51行传递了一个指向互斥锁的指针。如果每个线程都有自己的互斥锁，那么这相当于图书馆中有多个学习室；结果，线程可以同时运行。临界区包括读取和写入共享变量的代码。每个线程在进入**while**块后立即通过调用`pthread_mutex_lock`获取钥匙。如果线程无法锁定互斥锁（因为另一个线程在临界区中），则该线程将在`pthread_mutex_lock`处等待，直到它能够获取钥匙。钥匙通过在**while**块末尾调用`pthread_mutex_unlock`归还给操作系统。

主函数创建一个由所有线程共享的单个**ThreadData**对象。在调用`pthread_mutex_lock`或`pthread_mutex_unlock`之前，必须通过调用`pthread_mutex_init`初始化锁。这在主函数中完成。这个程序的输出是什么？没有输出。`tfunc`中的`if`条件永远不会为真，也不会打印任何内容。这意味着所有线程都会无限期运行。

本章介绍了使用线程进行并行编程。编写正确的多线程程序可能具有挑战性，为此开发更好的工具和编程语言是一个持续的研究课题。编写多线程程序时，识别临界区并使其原子化非常重要。如果不这样做，可能会导致令人惊讶的结果。

## 22.6 Amdahl定律

典型的多线程程序从一个线程（主线程，通常是计算的顺序部分）开始。在创建更多线程之前，这个线程可能会先做一些工作（例如，从顺序文件读取数据）。然后，创建多个线程并行计算结果，前提是有多个执行核心（在现代CPU上是合理的假设）。多个线程的结果随后合并为最终结果。如果程序以这种方式结构化，那么存在一个明显的问题：初始化和最终化步骤是顺序的，并可能成为瓶颈。

考虑以下场景。一个顺序（单线程）程序需要100秒。该程序在拥有无限数量核心的计算机上运行。初始化和最终化步骤占执行时间的1%（即1秒）。剩余99%的执行时间在两个线程之间分配。两个线程方案的性能提升是多少？新的执行时间是1 + 99/2 = 50.5秒，减少了49.5秒（几乎是原始100秒的一半）。假设99%的执行时间在三个线程之间分配。执行时间变为1 + 99/3 = 34秒。当使用99个线程时，执行时间是多少？它是1 + 99/99 = 2秒。990个线程呢？它是1 + 99/990 = 1.1秒。将线程数量从99个增加到990个后，执行时间仅减少了0.9秒。这被称为*递减回报*。如果程序使用无限数量的线程，执行时间仍然大于一秒。初始化和最终化步骤看似只占单线程程序总执行时间的一小部分（1%）。随着使用的线程越来越多，初始化和最终化步骤在总执行时间中所占比例越来越大。

这种情况的数学模型称为Amdahl定律。该模型指出，增加更多线程会有递减回报。为了进一步减少执行时间，有必要减少在初始化和最终化上花费的时间。我们现在来看看Amdahl定律背后的理论。

### 22.6.1 加速比与效率

我们希望利用并行性更快地计算出答案。快多少？为了理解这一点，我们在理解并行性的好处时引入两个重要主题：

我们定义加速比为

\( S = \frac{T_1}{T_n} \)

其中 \( T_1 \) 定义为单处理器上问题的顺序算法的执行时间，\( T_n \) 定义为 \( n \) 个处理器上并行算法的执行时间。请注意以下几点：

- \( T_n \) 应该小于 \( T_1 \)，因为并行算法应该比顺序算法运行得更快。
- \( S \) 的值越大越好。
- \( T_1 \) 应该是最佳可能顺序算法的运行时间，但一般来说，最佳可能算法是一个未知量。因此，\( T_1 \) 通常只是并行程序的一个顺序运行版本。
- 我们定义线性加速比为：

\( S = \frac{T_1}{T_n} = n \)

我们预期加速比不可能比线性更好（更大），实际上应该更小。如果顺序程序的全部工作可以均匀分配给 \( n \) 个处理器，它们都可以在 \( 1/n \) 的时间内完成。但工作不太可能被均匀分配；程序往往包含顺序部分，例如初始化或从顺序文件读取数据/将结果写入顺序文件。如果顺序部分只能在单台机器上完成，那么只有其余部分可以并行运行。我们将在讨论Amdahl定律时更详细地探讨这一点。即使程序可以均匀分配给 \( n \) 个处理器，处理器可能也需要相互协调工作，这将需要超出顺序程序的额外指令执行。因此，\( T_n \) 可能是大于 \( T_1 \) 的某个值的 \( \frac{1}{n} \)。

此外，\( T_1 \) 应该是已知最好的顺序算法。如果并行算法在单台机器上运行得更快，那么它将是一个更好的顺序算法，因此你会使用它。所以你可以期望算法 \( T_1 \) 至少和算法 \( T_n \) 一样好。你不能指望通过算法差异来实现即使是线性加速比的任何帮助。

然而，在实践中，有时会观察到超线性加速比。这有几个原因：

\( S > n \)

