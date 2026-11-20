

```text
Producer writes 4 (buffer cells occupied: 1)
buffer cells:   4   2   3
---------------
R       W

Producer writes 5 (buffer cells occupied: 2)
buffer cells:   4   5   3
---------------
R       W

Consumer reads 4 (buffer cells occupied: 1)
buffer cells:   4   5   3
---------------
R       W

Producer writes 6 (buffer cells occupied: 2)
buffer cells:   4   5   6
---------------
W       R

Producer writes 7 (buffer cells occupied: 3)
buffer cells:   7   5   6
---------------
WR

Consumer reads 5 (buffer cells occupied: 2)
buffer cells:   7   5   6
---------------
W       R

Producer writes 8 (buffer cells occupied: 3)
buffer cells:   7   8   6
---------------
WR

Consumer reads 6 (buffer cells occupied: 2)
buffer cells:   7   8   6
---------------
R       W

Consumer reads 7 (buffer cells occupied: 1)
buffer cells:   7   8   6
---------------
R       W

Producer writes 9 (buffer cells occupied: 2)
buffer cells:   7   8   9
---------------
W       R

Consumer reads 8 (buffer cells occupied: 1)
buffer cells:   7   8   9
---------------
W       R

Consumer reads 9 (buffer cells occupied: 0)
buffer cells:
7 8 9
--
WR
Producer writes 10 (buffer cells occupied: 1)
buffer cells:
10 8 9
--
R W
Producer done producing
Terminating Producer
Consumer reads 10 (buffer cells occupied: 0)
buffer cells:
10 8 9
--
WR
Consumer read values totaling: 55
Terminating Consumer
```

图 23.19 | 生产者和消费者线程正确操作循环缓冲区。（第 4 部分，共 4 部分。）

每次生产者写入一个值或消费者读取一个值时，程序都会输出一条消息，指示执行的操作（读取或写入）、缓冲区的内容以及 writeIndex 和 readIndex 的位置。在图 23.19 的输出中，生产者首先写入值 1。缓冲区的第一个单元格包含值 1，其他两个单元格包含值 -1（我们用于输出目的的默认值）。写索引更新到第二个单元格，而读索引保持在第一个单元格。接下来，消费者读取 1。缓冲区包含相同的值，但读索引已更新到第二个单元格。然后消费者尝试再次读取，但缓冲区为空，消费者被迫等待。在该程序的这次执行中，只有一次需要任何一个线程等待。

## 23.9（高级）生产者/消费者关系：Lock 和 Condition 接口

虽然 synchronized 关键字满足了大多数基本线程同步需求，但 Java 提供了其他工具来协助开发并发程序。在本节中，我们将讨论 Lock 和 Condition 接口。这些接口能让你对线程同步进行更精确的控制，但使用起来更复杂。只有最资深的程序员才应该使用这些接口。

### Lock 接口和 ReentrantLock 类

任何对象都可以包含对实现 Lock 接口（java.util.concurrent.locks 包）的对象的引用。线程调用 Lock 的 lock 方法（类似于进入 synchronized 块）来获取锁。一旦某个线程获得了 Lock，Lock 对象就不会允许另一个线程获取该锁，直到第一个线程释放锁（通过调用 Lock 的 unlock 方法——类似于退出 synchronized 块）。如果多个线程同时尝试对同一个 Lock 对象调用 lock 方法，则只有一个线程可以获得锁——所有其他线程都会处于该锁的等待状态。当线程调用 unlock 方法时，对象上的锁被释放，正在尝试获取该对象的等待线程将继续执行。

> **错误预防提示 23.4** 将对 Lock 方法 unlock 的调用放在 finally 块中。如果抛出异常，仍然必须调用 unlock，否则可能会发生死锁。

ReentrantLock 类（java.util.concurrent.locks 包）是 Lock 接口的基本实现。ReentrantLock 的构造函数接受一个 boolean 参数，用于指定锁是否具有公平性策略。如果参数为 true，ReentrantLock 的公平性策略是“等待时间最长的线程将在锁可用时获取锁”。这种公平性策略保证了无限期推迟（也称为饥饿）不会发生。如果公平性策略参数设置为 false，则无法保证哪个等待线程会在锁可用时获取锁。

> **软件工程观察 23.6** 使用带有公平性策略的 ReentrantLock 可以避免无限期推迟。

> **性能提示 23.5** 在大多数情况下，非公平锁更可取，因为使用公平锁可能会降低程序性能。

### Condition 对象和 Condition 接口

如果拥有锁的线程确定在某个条件满足之前无法继续其任务，则该线程可以在条件对象上等待。使用 Lock 对象可以让你显式声明线程可能需要等待的条件对象。例如，在生产者/消费者关系中，生产者可以在一个对象上等待，消费者可以在另一个对象上等待。使用 synchronized 关键字和对象的内置监视器锁时，这是不可能的。

Condition 对象与特定的 Lock 关联，并通过调用 Lock 的 newCondition 方法创建，该方法返回实现 Condition 接口（java.util.concurrent.locks 包）的对象。要在 Condition 上等待，线程可以调用其 await 方法（类似于 Object 方法 wait）。这会立即释放关联的 Lock，并将线程置于该 Condition 的等待状态。然后其他线程可以尝试获取该 Lock。

当可运行线程完成任务并确定等待线程现在可以继续时，可运行线程可以调用 Condition 方法 signal（类似于 Object 方法 notify）以允许该 Condition 等待状态中的线程返回到可运行状态。此时，从等待状态转换到可运行状态的线程可以尝试重新获取 Lock。即使它能够重新获取 Lock，该线程此时仍可能无法执行其任务——在这种情况下，线程可以调用 Condition 的 await 方法来释放 Lock 并重新进入等待状态。如果线程调用 Condition 方法 signalAll()（类似于 Object 方法 notifyAll()），则所有等待该条件的线程都将转换到可运行状态，并有资格重新获取 Lock。只有其中一个线程可以获取该对象上的 Lock——其他线程将等待，直到 Lock 再次可用。如果 Lock 具有公平性策略，则等待时间最长的线程获取 Lock。当线程使用完共享对象后，必须调用 unlock 方法来释放锁。

> **错误预防提示 23.5**
> 当多个线程使用锁操作共享对象时，请确保如果一个线程调用 await 方法进入条件对象的等待状态，则另一个线程最终会调用 Condition 方法 signal 将等待该条件对象的线程转换回可运行状态。如果多个线程可能正在等待条件对象，另一个线程可以调用 Condition 方法 signalAll() 作为保障，以确保所有等待线程都有另一次执行任务的机会。如果不这样做，可能会发生饥饿。

> **常见编程错误 23.2**
> 如果线程在未获取该 Condition 对象锁的情况下，对从 ReentrantLock 创建的 Condition 对象发出 await、signal 或 signalAll()，则会发生 IllegalMonitorStateException。

### Lock 和 Condition 与 synchronized 关键字的对比

在某些应用程序中，使用 Lock 和 Condition 对象可能优于使用 synchronized 关键字。Lock 允许你中断等待线程或指定获取锁的等待超时，而使用 synchronized 关键字则无法做到这一点。此外，锁不受限于在同一代码块中获取和释放（这是 synchronized 关键字的情况）。Condition 对象允许你指定多个线程可以等待的条件。因此，可以通过在该 Condition 对象上调用 signal 或 signalAll() 来指示等待线程某个特定条件对象现在为 true。使用 synchronized 时，无法显式声明线程正在等待的条件，因此也无法通知等待某个条件的线程可以继续，而无需同时通知等待任何其他条件的线程。使用 Lock 和 Condition 对象还有其他可能的优势，但通常最好使用 synchronized 关键字，除非你的应用程序需要高级同步功能。

> **软件工程观察 23.7**
> 将 Lock 和 Condition 视为 synchronized 的高级版本。Lock 和 Condition 支持定时等待、可中断等待以及每个 Lock 的多个 Condition 队列——如果你不需要这些功能中的任何一个，则不需要 Lock 和 Condition。

> **错误预防提示 23.6**
> 使用 Lock 和 Condition 接口容易出错——无法保证会调用 unlock，而 synchronized 语句中的监视器在语句执行完成后始终会被释放。当然，如果将 unlock 放在 finally 块中，就可以保证会调用它，如我们在图 23.20 中所做的那样。

