
第 46 行将 occupied 设置为 false 以指示缓冲区现在为空（即，Consumer 无法读取该值，但 Producer 可以将另一个值放入缓冲区），第 48 行调用方法 displayState 以指示消费者正在读取，第 50 行调用方法 notifyAll。如果有任何线程正在等待此 SynchronizedBuffer 对象的锁，它们将进入可运行状态，并现在可以尝试重新获取锁。方法 notifyAll 立即返回，然后方法 get 将缓冲区的值返回给其调用者。当方法 get 返回时，SynchronizedBuffer 对象的锁会被隐式释放。

> **错误预防提示 26.3**
> 始终在测试任务正在等待的条件的循环中调用方法 wait。有可能在条件满足之前，线程会通过定时等待或另一个线程调用 notifyAll 而重新进入可运行状态。再次测试条件可确保线程在被过早通知时不会错误地执行。

### 测试类 SynchronizedBuffer

类 SharedBufferTest2（图 26.17）与类 SharedBufferTest（图 26.13）类似。SharedBufferTest2 包含方法 main（第 8–24 行），用于启动应用程序。第 11 行创建一个 ExecutorService 来运行 Producer 和 Consumer 任务。第 14 行创建一个 SynchronizedBuffer 对象，并将其引用赋给 Buffer 变量 sharedLocation。该对象存储将在 Producer 和 Consumer 之间共享的数据。第 16–17 行显示输出的列标题。第 20–21 行执行一个 Producer 和一个 Consumer。最后，第 23 行调用方法 shutdown，在 Producer 和 Consumer 完成任务时结束应用程序。当方法 main 结束时（第 24 行），主执行线程终止。

```java
// Fig. 26.17: SharedBufferTest2.java
// Two threads correctly manipulating a synchronized buffer.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class SharedBufferTest2
{
   public static void main( String[] args )
   {
      // create a newCachedThreadPool
      ExecutorService application = Executors.newCachedThreadPool();

      // create SynchronizedBuffer to store ints
      Buffer sharedLocation = new SynchronizedBuffer();

      System.out.printf( "%-40s%s\t\t%s\n%-40s%s\n\n", "Operation",
         "Buffer", "Occupied", "----------", "------\t\t--------" );

      // execute the Producer and Consumer tasks
      application.execute( new Producer( sharedLocation ) );
      application.execute( new Consumer( sharedLocation ) );
   }
}
```

图 26.17 两个线程正确操作同步缓冲区。（第 1 部分，共 3 部分。）

```java
application.shutdown();
} // end main
} // end class SharedBufferTest2
```

| 操作 | 缓冲区 | 已占用 |
|---|---|---|
| 消费者尝试读取。<br>缓冲区为空。消费者等待。 | -1 | false |
| 生产者写入 1 | 1 | true |
| 消费者读取 1 | 1 | false |
| 消费者尝试读取。<br>缓冲区为空。消费者等待。 | 1 | false |
| 生产者写入 2 | 2 | true |
| 消费者读取 2 | 2 | false |
| 生产者写入 3 | 3 | true |
| 消费者读取 3 | 3 | false |
| 生产者写入 4 | 4 | true |
| 生产者尝试写入。<br>缓冲区已满。生产者等待。 | 4 | true |
| 消费者读取 4 | 4 | false |
| 生产者写入 5 | 5 | true |
| 消费者读取 5 | 5 | false |
| 生产者写入 6 | 6 | true |
| 生产者尝试写入。<br>缓冲区已满。生产者等待。 | 6 | true |
| 消费者读取 6 | 6 | false |
| 生产者写入 7 | 7 | true |
| 生产者尝试写入。<br>缓冲区已满。生产者等待。 | 7 | true |
| 消费者读取 7 | 7 | false |
| 生产者写入 8 | 8 | true |
| 消费者读取 8 | 8 | false |
| 消费者尝试读取。<br>缓冲区为空。消费者等待。 | 8 | false |
| 生产者写入 9 | 9 | true |
| 消费者读取 9 | 9 | false |
| 消费者尝试读取。<br>缓冲区为空。消费者等待。 | 9 | false |
| 生产者写入 10 | 10 | true |
| 消费者读取 10 | 10 | false |

生产者已完成生产
正在终止生产者
消费者读取的值总计为 55
正在终止消费者

图 26.17 两个线程正确操作同步缓冲区。（第 3 部分，共 3 部分。）

研究图 26.17 中的输出。请注意，每个生成的整数都被消费恰好一次——没有值丢失，也没有值被多次消费。同步确保只有在缓冲区为空时 Producer 才生成一个值，且只有在缓冲区已满时 Consumer 才消费一个值。Producer 始终先执行，如果自 Consumer 上次消费以来 Producer 未生成，则 Consumer 等待；如果 Consumer 尚未消费 Producer 最近生成的值，则 Producer 等待。多次执行此程序以确认每个生成的整数都被消费恰好一次。在示例输出中，请注意高亮显示的行，这些行指示 Producer 和 Consumer 必须等待何时执行各自的任务。

## 26.8 生产者/消费者关系：有界缓冲区

第 26.7 节中的程序使用线程同步来保证两个线程正确操作共享缓冲区中的数据。但是，该应用程序可能无法达到最佳性能。如果两个线程以不同速度运行，其中一个线程将花费更多（或大部分）时间等待。例如，在第 26.7 节的程序中，我们在两个线程之间共享一个单个整数变量。如果 Producer 线程生成值的速度快于 Consumer 能够消费它们的速度，那么 Producer 线程将等待 Consumer，因为缓冲区中没有其他位置可以放置下一个值。同样，如果 Consumer 消费值的速度快于 Producer 生成它们的速度，Consumer 将等待，直到 Producer 将下一个值放入共享缓冲区。即使我们有以相对相同速度运行的线程，这些线程也可能在一段时间内偶尔变得“不同步”，导致其中一个线程等待另一个线程。我们不能对并发线程的相对速度做出假设——与操作系统、网络、用户和其他组件发生的交互可能导致线程以不同且不断变化的速度运行。当这种情况发生时，线程会等待。当线程过度等待时，程序会变得效率更低，交互式程序会变得响应更慢，应用程序会遭受更长的延迟。

### 有界缓冲区

为了最大限度地减少共享资源且以相同平均速度运行的线程的等待时间，我们可以实现一个有界缓冲区，它提供固定数量的缓冲区单元，Producer 可以将值放入其中，Consumer 可以从中检索这些值。（事实上，我们在第 26.6 节中已经使用 ArrayBlockingQueue 类做到了这一点。）如果 Producer 暂时生成值的速度快于 Consumer 能够消费它们的速度，Producer 可以将其他值写入额外的缓冲区单元（如果有可用单元）。此功能使 Producer 能够执行其任务，即使 Consumer 尚未准备好检索当前正在生成的值。同样，如果 Consumer 消费值的速度快于 Producer 生成新值的速度，Consumer 可以从缓冲区中读取其他值（如果有）。这使 Consumer 能够保持忙碌，即使 Producer 尚未准备好生成其他值。

即使是有界缓冲区，如果 Producer 和 Consumer 始终以不同速度运行，也是不合适的。如果 Consumer 始终比 Producer 执行得更快，那么包含一个位置的缓冲区就足够了。其他位置只会浪费内存。如果 Producer 始终执行得更快，只有具有“无限”数量位置的缓冲区才能吸收额外的生产。但是，如果 Producer 和 Consumer 以大约相同的平均速度执行，有界缓冲区有助于平滑任一线程执行中偶尔加速或减速的影响。

使用有界缓冲区的关键在于为以大约相同速度运行的 Producer 和 Consumer 提供足够的缓冲区位置来处理预期的“额外”生产。如果在一段时间内，我们确定 Producer 经常生成的值比 Consumer 能够消费的多多达三个，我们可以提供至少三个单元的缓冲区来处理额外的生产。缓冲区太小会导致等待时间更长；缓冲区太大会浪费内存。

**性能提示 26.3** 即使使用有界缓冲区，生产者线程也可能填满缓冲区，这将迫使生产者等待，直到消费者消费了一个值以释放缓冲区中的一个元素。同样，如果在任何给定时间缓冲区为空，消费者线程必须等待，直到生产者生成另一个值。使用有界缓冲区的关键是优化缓冲区大小，以最大限度地减少线程等待时间，同时不浪费空间。

### 使用 ArrayBlockingQueue 的有界缓冲区

实现有界缓冲区的最简单方法是为缓冲区使用 ArrayBlockingQueue，这样所有同步细节都会为你处理。可以通过修改第 26.6 节的示例，将有界缓冲区所需的大小传递给 ArrayBlockingQueue 构造函数来实现这一点。与其用不同的大小重复我们之前的 ArrayBlockingQueue 示例，我们不如提供一个示例，说明如何自己构建有界缓冲区。同样，使用 ArrayBlockingQueue 会产生更易于维护且性能更好的代码。在练习 26.11 中，我们要求你使用第 26.9 节中介绍的 Java Concurrency API 技术重新实现本节的示例。

### 将自己的有界缓冲区实现为循环缓冲区

图 26.18 和图 26.19 中的程序演示了一个 Producer 和一个 Consumer 如何带有同步地访问有界缓冲区。同样，我们重用接口 Buffer 和类
