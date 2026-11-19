
它们完成了。如果没有任何产品处于正确状态，那么那个人需要等待直到有一个出现。

java.util.concurrent 中有两种不同的类型可以让你实现这种行为，BlockingQueue[A] 和 BlockingDeque[A]。这两种类型上的两个主要方法是 put 和 take。put 方法会添加一个新值。这些类型的一些实现会有有限的空间。如果没有空间添加新值，调用将阻塞直到释放出空间。take 方法会移除一个值。如果没有可用值，调用将阻塞直到有一个可用。

这两种类型都是抽象的。在 BlockingDeque 的情况下，有一个名为 LinkedBlockingDeque 的实现。对于 BlockingQueue 类型，有多种不同的实现：ArrayBlockingQueue、DelayQueue、LinkedBlockingQueue、LinkedTransferQueue、PriorityBlockingQueue 和 SynchronousQueue。我们将在第 24 章和第 25 章讨论队列的一般情况以及使用数组和链表的特定实现。在涵盖这些内容后，你可以考虑重新审视 BlockingQueue 的概念。

### 21.3.3.4 持票乘客

某些类型的工作受资源限制。如果你在盖房子，敲钉子的人数将受你拥有的锤子数量限制。如果你在飞机上运送乘客，座位数量是有限的。在计算机上，可能会限制你希望参与处理硬件相关活动（例如从网络读取）的线程数量。可能有一些特别占用内存的处理类型，你需要限制在任何给定时间执行它们的线程数量。对于这类情况，Semaphore 提供了一种方法来限制在给定时间可以访问某个代码区域的线程数量。与使用 synchronized 描述的监视器不同，Semaphore 比一次只允许一个线程进入更加灵活。

你可以使用 new Semaphore(permits) 实例化一个 Semaphore，其中 permits 是一个 Int，指定你拥有的资源数量。Semaphore 的主要方法是 acquire 和 release。acquire 方法会获取一个许可。如果没有可用许可，它将阻塞，直到另一个线程调用 release 来释放一个许可。还有一个 tryAcquire 方法，它返回一个 Boolean 且不阻塞。如果有可用许可，它会获取该许可并返回 true。否则，它只是返回 false。

### 21.3.3.5 其他线程安全类型

java.util.concurrent 中的各种类型用于在多线程应用程序中工作。这些类型都以 Concurrent 开头。如果你使用 Scala 库中的可变数据类型，可以混入适当的同步特质，但因为这会使所有方法都同步，所以并发版本可以提供更好的性能。

例如，如果你正在处理一个可变映射，Scala 库允许你执行以下操作。

```
val smap = new mutable.HashMap[String, Data] with
mutable.SynchronizedMap[String, Data]
```

这将为你提供一个可变映射，它使用 String 作为键，使用名为 Data 的某个类型作为值，其中所有方法都同步，因此可以安全地跨线程使用。或者，你可以使用 Java 库并像这样获取一个 ConcurrentHashMap。

```
val cmap = new ConcurrentHashMap[String, Data]
```

这个版本可能性能更好，但它将缺少你习惯在集合上拥有的大多数方法，例如 `map` 和 `filter`。它还将缺少使用索引语法获取和设置值的能力。相反，你将不得不显式调用 `get` 和 `put` 方法。

### 21.3.4 原子性 (java.util.concurrent.atomic)

`java.util.concurrent` 下有两个包。第一个是 `java.util.concurrent.atomic`。这个包包含许多不同的类，它们以原子方式提供存储和操作数据的方法。

回到 21.2.2 小节，我们研究了许多在多线程中进行计数的不同程序。在该节中考虑的解决方案之一是同步增量。这是必要的，因为看似简单的语句 `cnt += 1` 不是原子的，它可能会被中断，导致竞争条件。确实，如果不使用同步，对单个可变变量使用此语句必然会产生错误的结果。

在那种情况下使用同步的问题是，检查和锁定监视器有很多开销。atomic 包为我们提供了一种稍微轻量级的解决方案。`java.util.concurrent.atomic` 中的一个类是 `AtomicInteger`。这个类的实例存储一个单一的整数值。使用它们的优势是，它们提供了多种不同的方法来处理该值，这些方法以原子方式操作而无需进行完全同步。以下是使用 `AtomicInteger` 进行计数的代码。

```
import java.util.concurrent.atomic._
var cnt = new AtomicInteger(0)
val threads:Array[Thread] = Array.fill(100){
  new Thread {
    override def run {
      for(i <- 1 to 1000000) cnt.incrementAndGet()
    }
  }
}
threads.foreach(_.start)
threads.foreach(_.join)
println(cnt.get)
```

在有限的测试中，此代码的运行速度大约是完全同步版本的两倍。这仍然比使用多个计数器并在最后合并结果的版本慢得多，但有些情况下你确实需要一个单一的可变值。在这些情况下，像 `AtomicInteger` 这样的类型是理想的解决方案。

### 21.3.5 锁 (java.util.concurrent.locks)

`java.util.concurrent` 下的另一个包是 `java.util.concurrent.locks`。Locks 是为了解决使用 `synchronized` 的不足而添加的。当你使用 `synchronized` 时，你可以锁定一个监视器，并限制其他线程对一段代码或一个方法的访问。但是，你希望从一个方法调用开始限制访问，并且直到调用另一个方法才释放它的代码并不少见。使用 `synchronized` 没有简洁的方法来做到这一点，但使用 `Lock` 可以。Lock 是一个抽象类型，具有 `lock`、`unlock` 和 `tryLock` 方法。

它很像只有一个许可的 `Semaphore`。主要的具体子类称为 `ReentrantLock`，你可以通过调用 `new ReentrantLock` 来创建它。

## 21.4 并行集合

即使使用并发库，并行性也很难做好。出于这个原因，从 2.9 版本开始，Scala 添加了另一层，形式为并行集合。这些是基本操作并行执行的集合。它们不仅并行执行操作，而且编写方式使它们能够自动负载均衡。如果一个线程完成了自己的工作负载，它将从尚未完成的另一个线程窃取工作。出于这个原因，如果你的问题可以使用并行集合来解决，你可能应该使用它们。它们不仅更容易编写，而且可能比你花时间自己编写的任何东西都更高效。

并行集合的结构在很大程度上反映了普通集合的结构，带有一个 `scala.collection.parallel` 包，其中包含 `immutable` 和 `mutable` 类型的子包。并行集合不是我们迄今使用过的普通集合的子类型。相反，它们具有以 `Gen` 开头的共同超类型。原因在于，原始集合有一个隐式契约，即按顺序并在单个线程中遍历其元素。我们编写的大量代码不依赖于此，但有些代码依赖。通用类型明确表示它们不必保留该行为。

并行集合的名称以 `Par` 开头。我们以前使用过的并非所有类型都有并行等效类型。这是因为某些类型，例如 `List`，本质上是顺序的。如果你回想一下上一章，我们看到在 `LinearSeq` 类型下有一整套具有线性访问行为的类型。由于这个原因，这些类型都无法高效地并行实现。图 21.2 显示了并行集合的统一建模语言（UML）类图。

要将普通集合转换为并行集合，请在标准集合上调用 `par` 方法。要转换回来，请在并行集合上调用 `seq` 方法。对于具有并行等效类型的类型，这些调用是高效的。你可以在 O(1) 时间内将 `Range`、`Vector`、`Array`、`HashSet` 或 `HashMap` 从顺序转换为并行并转换回来。对于其他类型，转换效率较低，因为它必须构建一个全新的集合。考虑以下来自 REPL 的示例。

```scala
scala> 1 to 10
res0: scala.collection.parallel.immutable.ParRange = ParRange(1, 2, 3, 4, 5, 6, 7,
  8, 9, 10)

scala> Array(1,2,3,4) par
res1: scala.collection.parallel.mutable.ParArray[Int] = ParArray(1, 2, 3, 4)

scala> List(1,2,3,4) par
res2: scala.collection.parallel.immutable.ParSeq[Int] = ParVector(1, 2, 3, 4)
```

前两个调用只需将顺序版本包装在并行集合中即可。最后一个调用必须将 `List` 转换为 `ParVector`。在这种情况下选择 `ParVector` 是因为保持不可变性是主要考虑因素。
