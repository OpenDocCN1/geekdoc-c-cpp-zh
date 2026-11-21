

Resource buffer[BUFFSIZE];
int in = 0, out = 0;
semaphore slotsAvail(BUFFSIZE); // counts how many buffer slots are free
semaphore resAvail(0); // counts how many buffer slots are taken
mutex lock; // by default initialized open

class Producer {
public:
    void operator() () {
        while (1) {
            Resource item = produce();
            slotsAvail.acquire(); // wait for an empty slot in the buffer
            lock.lock();
            buffer[in] = item; // store the item
            in = (in + 1) % BUFFSIZE; // update the in index safely
            lock.unlock();
            resAvail.release(); // signal resource availability
        }
    }
};

class Consumer {
public:
    void operator() () {
        while (1) {
            resAvail.acquire(); // wait for an available item
            lock.lock();
            Resource item = buffer[out]; // take the item out
            out = (out + 1) % BUFFSIZE; // update the out index
            lock.unlock();
            slotsAvail.release(); // signal for a new empty slot
            consume(item);
        }
    }
};

将清单 3.11 和 3.12 并排比较会引发一些问题：

- Q: resCount 计数器怎么样了？它是一个共享变量，却未受互斥锁保护。相反，它被完全移除了！
- A: 它被移除是因为它曾服务的忙等循环不再需要。如果要在代码中保留该计数器，则需要一个互斥锁。

- Q: 是否可以用一个信号量替换 resAvail 和 slotsAvail 计数信号量？应该是 resAvail + slotsAvail - BUFFSIZE。
- A: 在顺序程序中，resAvail + slotsAvail - BUFFSIZE 始终成立。然而，当一个或两个线程（各一种类型）正在与缓冲区交互时，实际可能出现以下情况：

resAvail + slotsAvail - BUFFSIZE-1

or even

resAvail + slotsAvail - BUFFSIZE-2.

阻止消除这些信号量的额外原因是，它们起到了信号作用，用于唤醒等待槽位或资源的线程。⁵

- Q: 我们能否用一个互斥锁替换两个互斥锁？它们似乎只是锁定缓冲区。
- A: 这是可能的，但效率低下，因为这将迫使生产者等待消费者更新 out 索引，反之亦然。然而，如果每种线程类型只有一个实例，则可以消除一个或两个互斥锁。因此，如果只有一个生产者，可以消除 11（及其相关逻辑）；如果只有一个消费者，可以消除 12。表 3.2 总结了此次讨论。

```
class Producer {
public:
    void operator() () {
        while (1) {
            Resource item = produce();
            slotsAvail.acquire(); // wait for an empty slot in the buffer
            lock.lock();
            int tmpIn = in;
            in = (in + 1) % BUFFSIZE; // update the in index safely
            lock.unlock();
            buffer[tmpIn] = item; // store the item
            resAvail.release(); // signal resource availability
        }
    }
};

class Consumer {
public:
    void operator() () {
        while (1) {
            resAvail.acquire(); // wait for an available item
            lock.lock();
            int tmpOut = out;
            out = (out + 1) % BUFFSIZE; // update the out index
            lock.unlock();
            Resource item = buffer[tmpOut]; // take the item out
            slotsAvail.release(); // signal for a new empty slot
            consume(item);
        }
    }
};
```

- A: 这种方法确实通过缩短临界区持续时间提供了更好的性能。然而，有两种场景（虽然远但存在）它不起作用。其中一种场景如图 3.11 所示。当 Prod1 在第 5 行之后被中断，在实际放置一个项目之前，Prod2 可以进入，放置一个项目，并触发消费者从 Prod1 预留但尚未初始化的位置提取项目。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_115_0.png)

图 3.11 显示一种场景的序列图，该场景表明在临界区之外插入和/或提取缓冲区项目是错误的。图的右侧显示了执行每个所示语句后最重要的共享变量的值。

有人可能会争论说，关于清单 3.11，通过将缓冲区设为一个正规类，并用互斥锁保护其方法，可以进一步提高代码的简洁性。这将把同步问题交给缓冲区本身，使线程完全不了解任何并发问题。这是一个公正的评论，将在第 3.9 节中进一步探讨。

## 3.7.2 处理终止

在共享内存和分布式应用程序中，程序终止是一个重大问题。通常需要评估一个复杂条件，而该条件

表 3.2 解决生产者-消费者问题所需信号量的数量和类型摘要。

| 消费者 \\ 生产者 | 1 | N |
| :--- | :--- | :--- |
| 1 | 2 个用于信号的计数信号量 | 2 个计数信号量和 1 个用于生产者的二元信号量 |
| M | 2 个计数信号量和 1 个用于消费者的二元信号量 | 2 个计数信号量和 2 个二元信号量 |

使得继续执行变得不必要。此条件通常在本地评估（例如，在密码破解程序中查找匹配的哈希值，或 GUI 线程响应退出按钮的按下），并传播到其他线程。本节将介绍两种可用于促进正确多线程程序终止的方法。

两种建议的解决方案都有两个关键要素：

- 终止信号——无论采取何种形式——都应传达给所有线程。
- 线程应能在合理时间内检测到它。

这两种解决方案是在生产者-消费者问题的背景下介绍的，但可以调整以适应其他情况。唯一的真正限制是，每个线程都应定期检查终止条件是否已满足。

### 3.7.2.1 使用共享数据项进行终止

使用共享数据项进行终止似乎是一种简单的方法，但有几个注意事项！当代 CPU 设计使用多级缓存来加速对主内存的访问。这些缓存采用的一致性模型可能不严格，即共享变量的缓存副本在其中一个副本被修改后可能不会立即失效和更新。大多数缓存一致性实现遵循弱一致性，这意味着同步变量（例如信号量）具有全局一致的状态，但普通数据上的读写操作可能以任何顺序出现在程序的线程中。

因此，为了能够正确支持基于标志的终止，我们必须使用原子数据类型（在第 3.8 节中介绍），或使用 volatile 关键字强制编译器避免缓存标志的副本。

在生产者-消费者问题的背景下，有两种设计方案，取决于线程是否需要执行固定或可变次数的迭代。我们区分两种情况：

- (a) 迭代次数事先已知。在这种情况下，可以为每种类型的线程使用一个计数信号量，将它们的无限 while(1) 循环替换为 while(sem_try_acquire()) 语句。try_acquire 方法是 acquire 方法的非阻塞版本，如果信号量递减成功则返回 true，否则返回 false。生成的代码如清单 3.13 所示，其中包含为生产者和消费者线程纳入类模板的可工作代码。

清单 3.13：带有固定迭代次数的 n 生产者和 m 消费者问题的通用解决方案。为简洁起见，仅显示更重要的部分。

```
// File : terminProdCons.cpp
//
#include "semaphore.h"

const int BUFFSIZE = 100;

template <typename T>
class Producer {
private:
    int ID;
    static semaphore * slotsAvail;
    static semaphore * resAvail;
    static mutex lock;
    static semaphore * numProducts;
    static T * buffer;
    static int ins;
public:
    static T (*produce)();
    static void initClass(int numP, semaphore *s, semaphore *a, T *b, T (*prod)());
    Producer(int ID) : ID(ID) {};
    void operator()() {
    };
};
//
template <typename T> void Producer<T>::initClass(int numP, semaphore *s, semaphore *a, T *b, T (*prod)()) {
    numProducts = new semaphore(numP);
    slotsAvail = s;
    resAvail = a;
    buffer = b;
    produce = prod;
}
//
template <typename T>
void Producer<T>::operator()() {
    while (numProducts->try_acquire()) {
    T item = (*produce)(); // wait for an empty slot in the
    slotsAvail->acquire();
    lock.lock();
```
