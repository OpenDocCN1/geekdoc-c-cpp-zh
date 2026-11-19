

有了这个结构，同步可以在 ThreadCounting 对象上进行。如果 ThreadCounting 是一个类或特质，你本可以执行 ThreadCounting.this.synchronized。

到此你可能会好奇，为什么不把所有东西都同步起来以避免竞态条件。原因是同步会带来执行速度的开销。在监视器上检查和设置锁需要真实的时间。此外，它会阻止多个线程运行。如果你真的把所有东西都同步了，程序很可能会运行得非常慢，大部分时间只有一个线程处于活动状态，并且很容易发生死锁。相反，你必须小心如何同步事物。

如果你尝试了本节中的不同程序，你可能会发现，通过同步得出正确答案的程序运行得更慢。在为本书测试它们时，发现它们完成所需的时间大约是不使用同步时的10倍。如何解决这个问题？尽量不要共享可变状态。在这个例子中，更好的做法是为每个线程设置一个变量并对其递增，最后将所有结果相加。下面是一个这样做的解决方案。

```
class CountThread extends Thread {
  var cnt = 0
  override def run () {
    for(i <- 1 to 1000000) cnt += 1
  }
}
val threads = Array.fill(100) (new CountThread)
threads.foreach(_.start)
threads.foreach(_.join)
var cnt = threads.view.map(_.cnt).sum
println(cnt)
```

请注意，在这个版本中，我们不得不定义一个 Thread 的子类。这使我们可以访问 cnt 字段。java.lang.Thread 类没有名为 cnt 的成员，因此我们需要一个具有该成员的新类型。这段代码的运行速度与之前没有同步的版本非常接近，并且能得到正确答案。

关于这段代码最后需要注意的是，它使用了视图。这是一个在第197页作为高级主题介绍的话题。这里使用它是因为我们关心计时结果，而且不让 map 创建一个全新的集合会稍微高效一些。

## 21.2.3 等待/通知

同步方法可以帮助你防止竞态条件，但通常不足以协调不同线程的行为。在基本线程库中，这是通过 wait、notify 和 notifyAll 完成的。更高级的工具已在下面将讨论的库中引入，但了解底层工作原理有一定好处，因此我们将简要讨论这些内容。

与同步方法一样，wait、notify 和 notifyAll 是 AnyRef 中的方法，可以在该类型的任何对象上调用。wait 方法正是说明它的名字所暗示的意思，它导致当前线程停止执行并等待某事。那件事就是由另一个线程中的 notify 或 notifyAll 调用将其唤醒。

通常不鼓励使用 notify，因为你无法控制它会唤醒哪个线程。这往往会导致死锁。

所有这些调用都要求当前线程持有被调用方法所在对象的监视器锁。此外，notify 和 notifyAll 只会唤醒在同一个对象上等待的线程。你通常会在同步块中看到这些调用。wait 调用会释放该监视器上的锁。当线程重新唤醒时，它会重新获取该锁。

要了解这如何工作，请考虑这个示例，其中有多个不同的线程使用 wait 依次计数，任何给定时间最多只有一个线程处于活动状态。

```
object WaitCounting {
  def main(args:Array[String]) {
    val numThreads = 3
    val threads = Array.tabulate(numThreads)(i => new Thread {
      override def run () {
        println("Start " +i)
        for(j <- 1 to 5) {
          WaitCounting.synchronized {
            WaitCounting.wait()
            println("i : "+j)
            WaitCounting.notify()
          }
        }
      }
    })
    threads.foreach(_.start)
    Thread.sleep(1000)
    println("First notify.")
    synchronized { notify() }
  }
}
```

每个线程都有一个计数到5的for循环。在循环中，代码对其所在的对象进行同步并调用wait。一旦线程被另一个线程唤醒，它将打印线程号和循环中的数字，然后通知其他线程。之后它立即重新进入睡眠，因为下一次循环会导致另一次wait调用。线程构建完成后启动它们，主线程休眠一秒钟，然后再调用notify。

sleep调用确保在第一次notify调用之前，所有线程都有时间启动并调用wait。如果省略此操作，第一次notify调用可能会在线程启动之前发生。更严格的方法是设置一个计数器，每个线程启动时递增。

每次notify调用都会唤醒在WaitCounting对象上等待的单个线程，因此这就像多米诺骨牌一样，打印操作会按照notify碰巧唤醒它们的顺序在线程之间传递。无法预测哪个线程会被唤醒是一个问题。真正的问题是，在后续开发中，可能有其他线程开始在这个同一个对象上等待，而该线程可能不遵循先打印再调用notify的相同规则。这可能导致死锁。在这个示例中，如果你在notify调用后的底部简单添加以下行，就可以创建死锁。

```
synchronized { wait() }
```

这会造成问题，因为现在当其他线程之一调用notify时，它会唤醒主线程而不是打印线程之一。不过主线程在唤醒后不做任何事情，因此我们会剩下一些永远保持睡眠状态的打印线程。

notify缺乏可预测性，导致了不应使用它的标准规则。推荐的做法是让所有wait调用出现在检查某个条件的while循环中，并且始终使用notifyAll。

```
object WaitCountingSafe {
  val numThreads = 3
  def main(args: Array[String]) {
    var handOff = Array.fill(numThreads)(false)
    val threads = Array.tabulate(numThreads)(i => new Thread {
      override def run = {
        println("Start " + i)
        for(j <- 1 to 5) {
          WaitCountingSafe.synchronized {
            while(!handOff(i)) {
              WaitCountingSafe.wait()
            }
          }
          handOff(i) = false
          println(i + " : " + j)
          handOff(((i+1)%numThreads)) = true
          WaitCountingSafe.notifyAll()
        }
      }
    })
    threads.foreach(_.start)
    Thread.sleep(1000)
    println("First notify. ")
    handOff(0) = true
    synchronized { notifyAll() }
  }
}
```

现在每个线程都有自己的布尔标志，告诉它另一个线程是否已将控制权交给它。如果该标志不是true，线程将重新进入等待。这样我们就重新控制了标志并降低了死锁的可能性。确实，在代码末尾添加相同的wait调用根本不会造成任何问题。

## 21.2.4 其他线程方法

Thread有许多其他值得了解的方法。我们已经见过sleep方法，它会使线程停止处理指定的毫秒数。与sleep类似的是yield方法。调用Thread.yield会使当前线程放弃控制权，以便如果另一个线程正在等待，它可以接管。此调用中需要反引号，因为“yield”是Scala中的关键字。你将它与for循环一起使用，使其成为一个表达式。使用反引号允许Scala将标记解释为普通标记，即使它们是语言的一部分的关键字。

dumpStack方法将打印当前堆栈跟踪。如果你在某个方法中遇到问题，不确定是哪一系列调用导致你到达那里，这会很有帮助。你也可以使用Thread.currentThread()来获取表示当前线程的Thread对象的引用。

如果你有一个自己创建或通过调用获得的Thread对象

