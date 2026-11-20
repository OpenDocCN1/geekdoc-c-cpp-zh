

```
Producer writes 4	4	true
Consumer reads 4	4	false
Consumer tries to read.
Buffer empty. Consumer waits.	4	false
Producer writes 5	5	true
Consumer reads 5	5	false
Consumer tries to read.
Buffer empty. Consumer waits.	5	false
Producer writes 6	6	true
Consumer reads 6	6	false
Producer writes 7	7	true
Consumer reads 7	7	false
Producer writes 8	8	true
Consumer reads 8	8	false
Producer writes 9	9	true
Consumer reads 9	9	false
Producer writes 10	10	true
Producer done producing
Terminating Producer
Consumer reads 10	10	false
Consumer read values totaling 55
Terminating Consumer
```

图 26.21 | 两个线程操作同步缓冲区。（第 2 部分，共 2 部分。）

## 26.10 并发集合概览

在第 20 章中，我们介绍了 Java Collections API 中的各种集合。我们还提到，可以获取这些集合的同步版本，以便一次只允许一个线程访问可能在多个线程之间共享的集合。java.util.concurrent 包中的集合专门为在多个线程之间共享集合的程序而设计和优化。

图 26.22 列出了 java.util.concurrent 包中的许多并发集合。有关这些集合的更多信息，请访问

```
download.oracle.com/javase/6/docs/api/java/util/concurrent/
package-summary.html
```

有关 Java SE 7 中新增的其他并发集合的信息，请访问 download.java.net/jdk/docs/api/java/util/concurrent/package-summary.html

| 集合 | 描述 |
| :--- | :--- |
| ArrayBlockingQueue | 固定大小的队列，支持生产者/消费者关系——可能有多个生产者和消费者。 |
| ConcurrentHashMap | 基于哈希的映射，允许任意数量的读取器线程和有限数量的写入器线程。 |
| ConcurrentLinkedQueue | 可动态增长的队列的并发链表实现。 |
| ConcurrentSkipListMap | 按键排序的并发映射。 |
| ConcurrentSkipListSet | 排序的并发集。 |
| CopyOnWriteArrayList | 线程安全的 ArrayList。每个修改集合的操作首先会创建内容的新副本。当集合的遍历频率远高于集合内容的修改频率时使用。 |
| CopyOnWriteArraySet | 使用 CopyOnWriteArrayList 实现的集。 |
| DelayQueue | 包含 Delayed 对象的可变大小队列。只有在对象的延迟过期后才能移除该对象。 |
| LinkedBlockingDeque | 作为链表实现的可选固定大小的双端阻塞队列。 |
| LinkedBlockingQueue | 作为链表实现的可选固定大小的阻塞队列。 |
| PriorityBlockingQueue | 可变长度的基于优先级的阻塞队列（类似于 PriorityQueue）。 |
| SynchronousQueue | 没有内部容量的阻塞队列实现。一个线程的每个插入操作必须等待另一个线程的移除操作，反之亦然。 |
| *Java SE 7 中新增的并发集合* | |
| ConcurrentLinkedDeque | 双端队列的并发链表实现。 |
| LinkedTransferQueue | 接口 TransferQueue 的链表实现。每个生产者可以选择等待消费者获取正在插入的元素（通过方法 transfer），或简单地将元素放入队列（通过方法 put）。还提供重载方法 tryTransfer，以立即将元素传输给等待的消费者，或在指定的超时期间内完成传输。如果传输无法完成，则元素不会被放入队列。通常用于在线程之间传递消息的应用程序。 |

## 26.11 带 GUI 的多线程

Swing 应用程序为多线程编程带来了一组独特的挑战。所有 Swing 应用程序都有一个单线程，称为 **事件分派线程**，用于处理与应用程序 GUI 组件的交互。典型的交互包括更新 GUI 组件或处理用户操作（例如鼠标单击）。所有需要与应用程序 GUI 交互的任务都放置在 **事件队列** 中，并由事件分派线程顺序执行。

Swing GUI 组件不是 **线程安全** 的——多个线程操作它们可能导致错误结果。与本章介绍的其他示例不同，GUI 应用程序中的线程安全不是通过同步线程操作来实现的，而是通过确保 Swing 组件仅从单个 **线程**——即事件分派线程——访问来实现的。这种技术称为 **线程封闭**。仅允许一个线程访问非线程安全对象，消除了多个线程并发访问这些对象导致损坏的可能性。

通常，在事件分派线程上按顺序执行简单计算并与 GUI 组件操作配合就足够了。如果应用程序必须响应用户界面交互执行耗时的计算，那么在线程被该计算占用期间，事件分派线程无法处理事件队列中的其他任务。这会导致 GUI 组件无响应。最好在单独的线程中处理长时间运行的计算，从而释放事件分派线程以继续管理其他 GUI 交互。当然，要根据计算结果更新 GUI，必须从事件分派线程而非执行计算的工作线程更新 GUI。

### 类 SwingWorker

类 **SwingWorker**（在 javax.swing 包中）在工作线程中执行长时间运行的计算，并根据计算结果从事件分派线程更新 Swing 组件。**SwingWorker** 实现 **Runnable** 接口，这意味着 **SwingWorker** 对象可以安排在单独的线程中执行。SwingWorker 类提供多种方法，以简化在工作线程中执行计算并使结果可用于在 GUI 中显示。图 26.23 描述了一些常用的 SwingWorker 方法。

| 方法 | 描述 |
|---|---|
| doInBackground | 定义长时间运行的计算，并在工作线程中调用。 |
| done | 当 doInBackground 返回时，在事件分派线程上执行。 |
| execute | 安排 SwingWorker 对象在工作线程中执行。 |
| get | 等待计算完成，然后返回计算结果（即 doInBackground 的返回值）。 |
| publish | 将 doInBackground 方法的中间结果发送到 process 方法，以便在事件分派线程上处理。 |
| process | 从 `publish` 方法接收中间结果，并在事件分派线程上处理这些结果。 |
| setProgress | 设置进度属性，以通知事件分派线程上的任何属性变更监听器进度条更新。 |

图 26.23 | 常用的 SwingWorker 方法。

### 26.11.1 在工作线程中执行计算

在下一个示例中，用户输入一个数字 $n$，程序获取第 $n$ 个斐波那契数，我们使用第 18.4 节讨论的递归算法进行计算。由于该算法对于较大的值耗时较长，我们使用 `SwingWorker` 对象在工作线程中执行计算。GUI 还提供一组独立的组件，每次单击按钮即可获取序列中的下一个斐波那契数，起始为 `fibonacci(1)`。这组组件直接在事件分派线程中执行其短时间计算。该程序能够生成最多第 92 个斐波那契数——后续值超出了 `long` 可表示的范围。请回顾，可以使用类 `BigInteger` 表示任意大的整数值。

类 `BackgroundCalculator`（图 26.24）在 *工作线程* 中执行递归斐波那契计算。该类扩展 `SwingWorker`（第 8 行），重写方法 `doInBackground` 和 `done`。方法 `doInBackground`（第 21–24 行）在工作线程中计算第 $n$ 个斐波那契数并返回结果。方法 `done`（第 27–43 行）在 `JLabel` 中显示结果。

```
// Fig. 26.24: BackgroundCalculator.java
// SwingWorker subclass for calculating Fibonacci numbers
// in a background thread.
import javax.swing.SwingWorker;
import javafx.application.Platform;
import java.util.concurrent.ExecutionException;

public class BackgroundCalculator extends SwingWorker<Long, Object>
{
   private final int n; // Fibonacci number to calculate
   private final JLabel resultLabel; // JLabel to display the result

   // constructor
   public BackgroundCalculator( int number, JLabel label )
   {
      n = number;
      resultLabel = label;
   } // end BackgroundCalculator constructor
```

图 26.24 | 在后台线程中计算斐波那契数的 SwingWorker 子类。（第 1 部分，共 2 部分。）

