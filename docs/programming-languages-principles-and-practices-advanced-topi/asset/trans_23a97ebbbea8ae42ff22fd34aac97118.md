

在定义信号量时需要解决的一个重要问题是，当调用 Signal 时，用于选择被挂起进程以继续执行的方法。可能性包括随机选择、使用先进先出策略，或使用某种优先级系统。这种选择对使用信号量的并发程序的行为有重大影响。

如所定义，信号量可以被视为一种抽象数据类型，并附加了一些要求。确实，信号量可以使用如图 13.7 (1) 所示的 Java 类定义来定义。

```
class Semaphore{
    private int count;
    public Semaphore(int initialCount){
        count = initialCount;
    }
    public synchronized void delay() throws InterruptedException{
        while (count <= 0) wait();
        count--;
    }
    public synchronized void signal(){
        count++;
        notify();
    }
}
```

图 13.7 信号量的简化 Java 代码

此代码使用 notify 调用而非 notifyAll，因为每个信号量的等待列表都在等待单一条件——即 count 应大于 0——因此一次只需唤醒一个等待线程。

### 13.4.1 使用信号量的有界缓冲区

我们可以编写一个使用信号量来强制执行同步和互斥的有界缓冲区类版本，如图 13.8 所示。（图 13.6 程序的其余部分可以保持完全相同。）关于此解决方案，我们注意到若干事项。

该解决方案使用三个信号量。第一个 mutEx，为更改 Buffer 私有状态的代码提供互斥。信号量 nonEmpty 和 nonFull 维护可用存储项数量的状态。请注意，所有 Java 同步机制——synchronized 方法、对 wait 和 notifyAll 的调用——现在已从 Buffer 代码本身中消失，因为它们由信号量间接提供。

(1) 此简化代码忽略了若干 Java 问题，特别是围绕中断的问题（由 delay 的 throws InterruptedException 声明指示）；参见练习 13.28。

```
class Buffer{
    private final char[] buf;
    private int start = -1;
    private int end = -1;
    private int size = 0;
    private Semaphore nonFull, nonEmpty, mutEx;

    public Buffer(int length) {
        buf = new char[length];
        nonFull = new Semaphore(length);
        nonEmpty = new Semaphore(0);
        mutEx = new Semaphore(1);
    }

    public boolean more() {
        return size > 0;
    }

    public void put(char ch) {
        try {
            nonFull.delay();
            mutEx.delay();
            end = (end+1) % buf.length;
            buf[end] = ch;
            size++;
            mutEx.signal();
            nonEmpty.signal();
        } catch (InterruptedException e)
            { Thread.currentThread().interrupt(); }
    }

    public char get() {
        try {
            nonEmpty.delay();
            mutEx.delay();
            start = (start+1) % buf.length;
            char ch = buf[start];
            size--;
            mutEx.signal();
            nonFull.signal();
            return ch;
        } catch (InterruptedException e)
            { Thread.currentThread().interrupt(); }
            return 0;
    }
}
```

### 13.4.2 信号量的困难

信号量的基本困难在于，尽管信号量本身受到保护，但没有防止程序员错误使用或滥用它们的保护。例如，如果程序员错误地编写：

```
Signal(S);
...
Delay(S);
```

那么被包围的代码不是临界区，任何进程都可以随意进入。另一方面，如果程序员编写：

```
Delay(S);
...
Delay(S);
```

那么进程可能会在第二个 Delay 处阻塞，永远无法恢复执行。使用信号量也可能导致死锁。典型示例由两个进程的以下代码表示，包含两个信号量 S1 和 S2：

```
Process 1: Delay(S1);
           Delay(S2);
           ...
           Signal(S1);
           Signal(S1);
Process 2: Delay(S1);
           Delay(S2);
           ...
           Signal(S1);
           Signal(S2);
```

如果进程 1 执行 Delay(S1) 的同时进程 2 执行 Delay(S2)，则每个进程都会阻塞并等待对方发出 Signal。已发生死锁。

为了消除使用信号量时的一些不安全性，发明了管程；参见第 13.5 节。

### 13.4.3 信号量的实现

通常，信号量是以某种形式的硬件支持来实现的。即使在单处理器系统上，这也并非完全是一件平凡的事情，因为操作系统可能在任何两条机器指令之间中断进程。在单处理器系统上实现信号量的一种常用方法是 TestAndSet 机器指令，它是一条单机器指令，用于测试内存位置，并在测试成功时同时递增或递减该位置。

假设这样的 TestAndSet 操作返回其位置参数的值，并在该参数 > 0 时递减其位置参数，我们可以使用以下代码模式实现 Signal 和 Delay：

```
Delay(S): while TestAndSet(S) <= 0 do {nothing};
Signal(S) : S = S + 1;
```

此实现会导致被阻塞的进程在 while 循环中忙等或自旋，直到另一个进程通过调用 Signal 使 S 再次变为正数。（以这种方式实现的信号量有时称为自旋锁。）它还未解决等待进程被重新激活的顺序：顺序可能是随机的，也可能是操作系统强加的某种顺序。在最坏的情况下，等待进程可能会被来自新进程的许多传入 Delay 调用抢占，尽管有足够数量的 Signal 调用，却永远无法执行。这种情况称为饥饿。饥饿通过使用公平的调度系统来防止——即，保证每个进程都将在有限时间内执行。一般来说，避免饥饿比避免死锁（本身也不平凡）要难得多的问题。例如，Java 和 Ada 都不会自动提供公平调度，尽管可以通过一些努力来实现。（参见注释和参考文献。）

现代共享内存系统通常提供不需要忙等的信号量设施。信号量是特殊的内存位置，一次只能由一个处理器访问，并且为每个信号量提供一个队列来存储等待它的进程。

## 13.5 管程

管程是一种语言构造，试图封装信号量的互斥和同步机制。其理念是，更结构化的构造将减少编程错误并提高代码的可读性和正确性。管程最初由 Per Brinch-Hansen 和 C. A. R. Hoare 在 20 世纪 70 年代初设计，已在 Concurrent Pascal 和 Mesa 语言中使用。它也是 Java 和 Ada95 的并发机制的基础，如您不久将看到。

管程是一种具有互斥附加属性的抽象数据类型机制。它封装共享数据及其上的操作。同一时间最多只有一个进程可以“在管程内部”——使用管程的任何操作。为了跟踪等待使用其操作的进程，管程有一个关联的等待队列，该队列以某种公平方式组织（以便进程不会在其他进程到达时永远在队列中等待）——例如，作为常规先进先出队列。

因此，管程可以被视为具有图 13.9 所示示意结构的语言实体。

| 共享变量声明 | 进程入口队列 |
| 操作声明 | |
| 初始化代码 | |

图 13.9 管程的结构

