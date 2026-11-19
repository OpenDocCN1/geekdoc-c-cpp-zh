

事实上，我们在上一节展示的脚本存在竞态条件的可能性，因为两个线程都在访问 `answered` 和 `timeout`，并且至少有一个在写入每个变量。尽管你可能多次运行脚本而从未见过这种情况，但有可能在一次运行中回答问题、收到响应，并被告知时间已到。要了解这一点，请将线程想象成箭头，并想象你在最后一秒倒计时的同时按下回车键。因此，行 `if (!answered)` 和 `if (!timeout)` 同时执行。这意味着两个值仍然是 `false`，程序可以进入这两个 `if` 语句。

希望你能看到这两个示例都可能导致问题。然而，它们都需要特定的时序才能让错误显现。这并不使它们变得不公正，只是使它们难以演示。确实，这种类型的错误是最难诊断和修复的之一，因为它非常罕见且难以复现。如果你想具体看到竞态条件导致的问题，以下代码将为你演示。

```
var cnt = 0
val threads = Array.fill(100){
new Thread {
override def run() {
for(i <- 1 to 1000000) cnt += 1
}
}
}
threads.foreach(_.start)
threads.foreach(_.join)
println(cnt)
```

这段代码有一个从零开始的计数器，然后创建并启动100个线程，每个线程都包含一个计数到一百万的 `for` 循环，并在计数时将其加到计数器上。最后，打印计数器。

在启动和打印之间，有一行代码会对所有线程调用 `join`。该方法旨在阻塞，直到被调用的线程完成。线程完成后，它继续执行。如果从代码中省略这一行，打印语句可能，而且很可能会在仍有线程向计数器添加值时发生。在这里使用 `join` 只是确保在打印之前所有线程都已完成。

仅看这段代码，应该清楚我们期望最后一行打印出一亿。然而，如果你运行它，你会发现它永远不会。即使在只有一个内核的机器上运行，最终打印结果也会少于一亿。这是因为在单核机器上，线程不能精确同时执行，而是相互切换。

3 从技术上讲它可能发生，但这种情况发生的概率微乎其微。

### 21.2.1.2 死锁

防止线程在存在可变状态时出现竞态条件的方法是锁定代码的关键部分，以便在任何给定时间只有一个线程可以处于这些关键区域中。有时，你需要让一些线程等待其他线程完成，然后再继续执行进一步的任务。例如，在所有挖掘工作完成且所有人都出来之前，你可能不应该开始往沟里注水。

使一个线程能够暂停并等待另一个线程完成某项操作是至关重要的。然而，这也可能导致一种称为死锁的情况，即不同的线程相互等待，结果是它们都无法继续。请考虑以下伪代码示例。

```
var l1 = new Lock
var l2 = new Lock

def processA {
  l1.lock {
    do stuff A
    l2.lock {
      do more stuff A
    }
  }
}

def processB {
  l2.lock {
    do stuff B
    l1.lock {
      do more stuff B
    }
  }
}
```

现在想象一下，一个线程调用 processA，而第二个线程调用 processB。processA 一启动，就会锁定 l1 并执行一些工作。同样，processB 会锁定 l2 然后执行一些工作。在释放它们持有的锁之前，它们会尝试获取尚未拥有的锁。这可能导致死锁，因为 processA 在 processB 完成之前无法获取 l2 的锁，而 processB 在 processA 完成之前无法获取 l1 的锁。结果是它们会永远相互等待，代码简单地停止。你可能会争辩说这是一个人为构造的示例，你永远不会在实际代码中放置这种交替锁。但实际上，内部锁可能位于由外部锁调用的某个函数/方法中，因此这种交替锁结构在代码中根本不会显而易见。

4 此处显示的语法不是正确的 Scala 代码。我们将在后续章节中看到这种事情应该如何真正完成。

### 21.2.2 同步

处理竞态条件的第一种方法是同步。当一段代码被同步时，意味着当该块执行时，它首先会检查指定对象上的监视器。如果监视器未锁定，该线程会获取监视器上的锁并执行主体。如果监视器被另一个线程锁定，该线程会阻塞，直到该线程释放锁。这是通过调用 AnyRef 中的 synchronized 方法完成的。该方法具有以下签名。

```
def synchronized[T](body: => T): T
```

请注意，主体是按名传递的，返回类型是参数化类型。这使得你可以编写任何你通常会在 synchronized 调用之后作为主体编写的代码。由于它定义在 AnyRef 中，你可以在任何类、对象或特质声明内调用它，并且通常不需要指定调用它的对象。不过，你必须小心记住它是在哪个对象上调用的，因为那将是监视器被锁定的对象，使用错误的对象可能导致结果不正确。

作为第一个示例，让我们看看如何修复银行账户类以使其同步，这样我们就不必担心存款和取款同时发生。

```
/**
 * A class that represents a bank account. The balance is stored as an Int
 * representing a number of cents.
 */
class BankAccount(private var bal:Int = 0) {
  def balance:Int = bal

  def deposit(amount:Int) = synchronized {
    assert(amount>0)
    val oldBalance = balance
    val newBalance = oldBalance+amount
    bal = newBalance
  }

  def withdraw(amount:Int) = synchronized {
    assert(amount>0 && amount<=bal)
    val oldBalance = balance
    val newBalance = oldBalance-amount
    bal = newBalance
  }
}
```

如你所见，我们在这里所做的只是在 `deposit` 和 `withdraw` 的完整方法周围添加了 synchronized 调用。添加了等号，因为我们不再使用返回 Unit 的方法的简写语法。对于该示例，仅需这些即可。

你可能会好奇，为什么我们之前编写的使用 `if` 检查变量然后自动设置它的代码不起作用，而同步却有效。其原因是，对监视器上的锁进行检查和设置是一个原子操作。什么是原子操作？单词 atom 的希腊词根意为不可分割。这个名称被赋予粒子，因为当时人们相信它们是物质的最小组成部分，无法再分割。虽然这在自然界的原子中并不完全正确，但在计算机上的原子操作中却是正确的。在这种替代意义上，当我们说它不可分割时，我们的意思是它不能被中断。一旦原子操作开始，在它完成之前，没有其他东西可以接管。`if` 后跟设置的问题在于它不是原子操作，并且在该线程读取值、查看它并设置它之间，变量的值可能会被另一个线程更改。

那么，在多个线程中对计数器进行递增的示例呢？根据我们所看到的，你的第一次尝试可能是这样的。

```
var cnt = 0
val threads = Array.fill(100){
  new Thread {
    override def run {
      for(i <- 1 to 1000000) synchronized {cnt += 1}
    }
  }
}
threads.foreach(_.start)
threads.foreach(_.join)
println(cnt)
```

这只不过是将递增操作放入同步块中。不幸的是，这不起作用。这是我们必须指定正在同步的对象的情况之一。由于我们没有指定方法被调用的对象，这意味着它是在“当前”对象上调用的。在这里，那就是正在创建的 Thread 对象。毕竟，这发生在我们正在创建的线程的 run 方法中。这还不够好，因为每个线程都有自己的监视器，因此这并不能真正防止不同线程同时访问 cnt。

为了做到这一点，我们需要让所有线程在同一个对象上同步。最明显的候选对象就是 cnt 本身。毕竟，我们想要防止的是两个线程同时尝试递增该变量。然而，这行不通，因为 Int 不是 AnyRef 的子类型。如果你回顾第453页的图19.1，你会发现 Int 属于 AnyVal。因此，它没有可调用的 synchronized 方法。在脚本形式中，我们唯一拥有的其他对象是 threads，所以我们将使用它。

```
var cnt = 0
val threads: Array[Thread] = Array.fill(100){
  new Thread {
    override def run {
      for(i <- 1 to 1000000) threads.synchronized { cnt += 1 }
    }
  }
}
threads.foreach(_.start)
threads.foreach(_.join)
println(cnt)
```

请注意，由于此版本在 threads 的声明中使用了 threads，因此它变成了递归定义。出于这个原因，类型必须与名称一起指定。这是适用于方法和函数的相同限制。我们只是以前在 val 或 var 中从未遇到过它。

通常你不会在脚本中编写多线程代码。毕竟，脚本旨在用于小型程序，而多线程最适合加速大型程序。出于这个原因，看看这会是什么样子是值得的。下面的代码显示了将相同的脚本移动到对象的 main 方法中。

```
object ThreadCounting {
  def main(args: Array[String]) {
    var cnt = 0
    val threads = Array.fill(100){
      new Thread {
        override def run {
          for(i <- 1 to 1000000) ThreadCounting.synchronized { cnt += 1 }
        }
      }
    }
    threads.foreach(_.start)
    threads.foreach(_.join)
    println(cnt)
  }
}

