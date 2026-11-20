

```java
public class SharedBufferTest {
   public static void main(String[] args) throws InterruptedException {
      // create new thread pool
      ExecutorService executorService = Executors.newCachedThreadPool();

      // create UnsynchronizedBuffer to store ints
      Buffer sharedLocation = new UnsynchronizedBuffer();

      System.out.printf(
         "Action\t\tValue\tSum of Produced\t%s\n",
         "Sum of Consumed");
      System.out.printf("------\t\t-----\t---------------\t%s\n\n",
         "--------------");

      // execute the Producer and Consumer, giving them
      // access to the sharedLocation
      executorService.execute(new Producer(sharedLocation));
      executorService.execute(new Consumer(sharedLocation));

      executorService.shutdown(); // terminate app when tasks complete
      executorService.awaitTermination(1, TimeUnit.MINUTES);
   }
}
```

| Action | Value | Sum of Produced | Sum of Consumed |
| :--- | :--- | :--- | :--- |
| 操作 | 值 | 生产总和 | 消费总和 |
| 生产者写入 | 1 | 1 | |
| 生产者写入 | 2 | 3 | — 1 丢失 |
| 生产者写入 | 3 | 6 | — 2 丢失 |
| 消费者读取 | 3 | 3 | |
| 生产者写入 | 4 | 10 | |
| 消费者读取 | 4 | 7 | |
| 生产者写入 | 5 | 15 | |
| 生产者写入 | 6 | 21 | — 5 丢失 |
| 生产者写入 | 7 | 28 | — 6 丢失 |
| 消费者读取 | 7 | 14 | |
| 生产者写入 | 7 | 21 | — 7 再次读取 |
| 生产者写入 | 8 | 36 | |
| 消费者读取 | 8 | 29 | |
| 消费者读取 | 8 | 37 | — 8 再次读取 |
| 生产者写入 | 9 | 45 | |
| 生产者写入 | 10 | 55 | — 9 丢失 |
| 生产者完成生产 | | | |
| 终止消费者 | | | |
| 消费者读取 | 10 | 47 | |
| 消费者读取 | 10 | 57 | — 10 再次读取 |
| 消费者读取 | 10 | 67 | — 10 再次读取 |
| 消费者读取 | 10 | 77 | — 10 再次读取 |
| 消费者读取的值总计 77 | | | |
| 终止消费者 | | | |

图 23.13 | 两个线程操作未同步缓冲区的应用程序——输出中*斜体*文本为我们的注释，不属于程序输出的一部分。（注意：图 23.9–23.13 的示例不是线程安全的。）（第 2 部分，共 3 部分。）

| Action | Value | Sum of Produced | Sum of Consumed |
| :--- | :--- | :--- | :--- |
| 操作 | 值 | 生产总和 | 消费总和 |
| 消费者读取 | -1 | | -1 — 读取 -1 错误数据 |
| 生产者写入 | 1 | 1 | |
| 消费者读取 | 1 | | 0 |
| 消费者读取 | 1 | | 1 — 1 再次读取 |
| 消费者读取 | 1 | | 2 — 1 再次读取 |
| 消费者读取 | 1 | | 3 — 1 再次读取 |
| 消费者读取 | 1 | | 4 — 1 再次读取 |
| 生产者写入 | 2 | 3 | |
| 消费者读取 | 2 | | 6 |
| 生产者写入 | 3 | 6 | |
| 消费者读取 | 3 | | 9 |
| 生产者写入 | 4 | 10 | |
| 消费者读取 | 4 | | 13 |
| 生产者写入 | 5 | 15 | |
| 生产者写入 | 6 | 21 | — 5 丢失 |
| 消费者读取 | 6 | | 19 |
| 消费者读取的值总计 19 | | | |
| 终止消费者 | | | |
| 生产者写入 | 7 | 28 | — 7 从未被读取 |
| 生产者写入 | 8 | 36 | — 8 从未被读取 |
| 生产者写入 | 9 | 45 | — 9 从未被读取 |
| 生产者写入 | 10 | 55 | — 10 从未被读取 |
| 生产者完成生产 | | | |
| 终止生产者 | | | |

**图 23.13** | 两个线程操作未同步缓冲区的应用程序——输出中*斜体*文本为我们的注释，不属于程序输出的一部分。（注意：图 23.9–23.13 的示例不是线程安全的。）（第 3 部分，共 3 部分。）

请记住，生产者应首先执行，它生成的每个值都应由消费者恰好消费一次。然而，在图 23.13 的第一个输出中，请注意生产者在消费者读取其第一个值（3）之前写入了 1、2 和 3。因此，值 1 和 2 是 _丢失_。后来，5、6 和 9 是 _丢失_，而 7 和 8 是 _读取两次_，10 被读取了四次。因此，第一个输出产生了错误的总计 77，而不是正确的总计 55。（输出中生产者或消费者操作顺序不正确的行已高亮显示。）在第二个输出中，消费者在生产者写入任何值之前读取了值 -1。消费者在生产者写入值 2 之前读取了五次值 1。同时，5、7、8、9 和 10 都是 _丢失_——最后四个是因为消费者在生产者 _之前_ 终止。结果是消费者总计错误为 19。

> **错误预防提示 23.1**
> 并发线程对共享对象的访问必须受到仔细控制，否则程序可能产生错误结果。

为解决丢失和重复数据的问题，第 23.6 节展示了一个示例，其中我们使用 ArrayBlockingQueue（来自 java.util.concurrent 包）来同步对共享对象的访问，保证每个值都会且只会被处理一次。

## 23.6 生产者/消费者关系：ArrayBlockingQueue

同步生产者和消费者线程的最佳方法是使用 Java 的 java.util.concurrent 包中的类，这些类为您封装了同步。Java 包含类 ArrayBlockingQueue——一个完全实现的、线程安全的缓冲区类，实现了接口 BlockingQueue。该接口声明了方法 put 和 take。方法 put 在 BlockingQueue 尾部放置一个元素，如果队列已满则等待。方法 take 从 BlockingQueue 头部移除一个元素，如果队列为空则等待。这些方法使类 ArrayBlockingQueue 成为实现共享缓冲区的良好选择。因为方法 put 会阻塞，直到缓冲区有空间写入数据，而方法 take 会阻塞，直到有新数据可读，所以生产者必须先生成一个值，消费者只有在生产者写入值后才能正确消费，而生产者只有在消费者读取前一个（或第一个）值后，才能正确生成下一个值（第一个之后）。ArrayBlockingQueue 在数组中存储共享可变数据；数组的大小作为 ArrayBlockingQueue 的构造函数参数指定。ArrayBlockingQueue 的大小是固定的，不会扩展以容纳额外元素。

### 类 BlockingBuffer

图 23.14–23.15 演示了生产者和消费者访问 ArrayBlockingQueue。类 BlockingBuffer（图 23.14）使用存储 Integer 对象的 ArrayBlockingQueue 对象（第 6 行）。第 9 行创建 ArrayBlockingQueue 并向构造函数传递 1，以便该对象持有一个单一值来模仿图 23.12 中的 UnsynchronizedBuffer 示例。我们在第 23.8 节讨论多元素缓冲区。因为我们的 BlockingBuffer 类使用线程安全的 ArrayBlockingQueue 类来管理其所有共享状态（在此例中为共享缓冲区），所以 BlockingBuffer 本身是线程安全的，尽管我们自己没有实现同步。

```java
// Fig. 23.14: BlockingBuffer.java
// Creating a synchronized buffer using an ArrayBlockingQueue.
import java.util.concurrent.ArrayBlockingQueue;

public class BlockingBuffer implements Buffer {
   private final ArrayBlockingQueue<Integer> buffer; // shared buffer

   public BlockingBuffer() {
      buffer = new ArrayBlockingQueue<Integer>(1);
   }

   // place value into buffer
   @Override
   public void blockingPut(int value) throws InterruptedException {
      buffer.put(value); // place value in buffer
      System.out.printf("%s%d\n%s%d\n", "Producer writes ", value,
         "Buffer cells occupied: ", buffer.size());
   }

   // return value from buffer
   @Override
   public int blockingGet() throws InterruptedException {
      int readValue = buffer.take(); // remove value from buffer
      System.out.printf("%s%2d%s%d%n", "Consumer reads ",
         readValue, "Buffer cells occupied: ", buffer.size());
      return readValue;
   }
}
```

图 23.14 | 使用 ArrayBlockingQueue 创建同步缓冲区。（第 2 部分，共 2 部分）

BlockingBuffer 实现接口 Buffer（图 23.9）并使用类 Producer（图 23.10，已移除第 24 行）和 Consumer（图 23.11，已移除第 24 行）用于第 23.5 节的示例。这种方法演示了封装的同步——访问共享对象的线程不知道它们的缓冲区访问现在已同步。同步完全由 BlockingBuffer 的 blockingPut 和 blockingGet 方法处理，分别调用同步的 ArrayBlockingQueue 方法 put 和 take。因此，生产者和消费者 Runnables 仅通过调用共享对象的 blockingPut 和 blockingGet 方法即可正确同步。

方法 blockingPut（图 23.14）中的第 15 行调用 ArrayBlockingQueue 对象的 put 方法。如果有必要，此方法调用会阻塞，直到缓冲区有空间放置值。方法 blockingGet 调用 ArrayBlockingQueue 对象的 take 方法（第 23 行）。如果有必要，此方法调用会阻塞，直到缓冲区有可移除的元素。第 16–17 行和第 24–25 行使用 ArrayBlockingQueue 对象的 size 方法来显示当前 ArrayBlockingQueue 中的元素总数。

### 类 BlockingBufferTest

类 BlockingBufferTest（图 23.15）包含启动应用程序的 main 方法。第 11 行创建一个 ExecutorService，第 14 行创建一个 BlockingBuffer 对象并将其引用赋给 Buffer 变量 sharedLocation。第 16–17 行执行生产者和消费者 Runnables。第 19 行调用方法 shutdown，在线程完成执行生产者和消费者任务时结束应用程序，第 20 行等待计划任务完成。

```java
// Fig. 23.15: BlockingBufferTest.java
// Two threads manipulating a blocking buffer that properly
// implements the producer/consumer relationship.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class BlockingBufferTest {
   public static void main(String[] args) throws InterruptedException {
```

图 23.15 | 两个线程操作正确实现生产者/消费者关系的缓冲区。（第 1 部分，共 2 部分）

