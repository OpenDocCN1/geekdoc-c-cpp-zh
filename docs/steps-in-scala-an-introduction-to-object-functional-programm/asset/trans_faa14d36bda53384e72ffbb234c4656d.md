

图 6.42 显示了一个类的定义，该类提供了使刚才展示的代码有意义所需的功能。类 java.awt.AlphaComposite 用于使 Graphics2D 生成的图形透明。

**练习 6.22** 通过允许以下形式的表达式，使图 6.42 中的代码更具功能性：

```
val blueCircle = blueCircle translate(-100, 0)
```

## 并发编程

当今的计算机拥有多核处理器（即，连接了两个或多个处理器的集成电路），原则上允许并发执行计算机指令。换句话说，当今的计算机能够同时执行两个或多个任务。并发编程是指设计和实现由相互作用的计算进程组成的程序，这些进程应当并行执行。此外，并发编程不仅是软件开发的下一步逻辑步骤，也是下一步必要步骤。因此，所有现代编程语言都必须提供构造和库，以便简化并发程序的构建。Scala 允许用户使用线程、邮箱或参与者来设计和实现并发程序。不幸的是，使用线程进行编程是一项繁琐的任务，因此，Scala 中的并发应用程序通常使用参与者编程模型实现。

### 7.1 使用线程编程：概述

大致而言，进程是加载到内存中并正在执行的程序。线程，也称为轻量级进程，是处理器利用的基本单位。进程可能包含多个线程，而传统进程仅包含一个线程。线程可以有效地通信，但由于它们共享进程的资源（例如，内存和打开的文件），它们的通信并非没有问题。每个 Scala 程序至少有一个线程，而其他几个“系统”线程负责处理 GUI 应用程序、输入和输出等事件。每个应用程序的主线程可以用于创建其他线程，如下面所示。

线程可以通过创建要么扩展类 Thread、要么混入特质 Runnable 的类的实例来构建。两者都属于包 java.lang。类 Thread 定义方法 run，在最一般的情况下，什么也不做

```scala
class PrintProgressMark(val mark: Char,
val delay: Int) extends Thread {
private var mark_ = mark
private var delay_ = delay
private var i = 0
private val max = 100
override def run(): Unit = {
try {
while (i <= max) {
print(mark_)
i += 1
Thread.sleep(delay_)
}
} catch {
case ex : InterruptedException => return
}
}
}

object threadExample {
def main(args: Array[String]) {
new PrintProgressMark('+', 40).start
new PrintProgressMark('*', 100).start
}
}
```

图 7.1 通过扩展类 Thread 创建线程应用程序。

并立即退出。图 7.1 展示了如何通过扩展类 Thread 来构建线程类。这是一个两线程程序，以不同速率打印一百次符号“+”和“*”，并基于在 [6] 中展示的 Java 程序。

每个线程都是通过构建 Thread 对象，或者在此例中，构建 Thread 子类的对象来创建的。当线程准备好运行时，应调用方法 start。在我们的例子中，Thread 对象立即准备好运行。方法 sleep 挂起线程执行特定的时间量。时间以毫秒或毫秒加纳秒表示。换句话说，此时间采用一个或两个参数。在第一种情况下，参数是以毫秒表示的时间间隔，而在第二种情况下，它是以纳秒表示的时间间隔（毫秒加纳秒）。方法 sleep 可能抛出 InterruptedException 异常，这就是我们必须使用 try 命令的原因。当此程序运行时，其输出将如下所示：

> ********************************************************************...*

请注意，每有一个“*”，后面要么跟两个“+”符号，要么跟三个“+”符号。

```scala
class PrintProgressMark(val mark: Char,
                        val delay: Int) extends Runnable {
  private var mark_ = mark
  private var delay_ = delay
  private var i = 0
  private val max = 100
  override def run(): Unit = {
    try {
      while (i <= max) {
        print(mark_)
        i += 1
        Thread.sleep(delay_)
      }
    } catch {
      case ex : InterruptedException => return
    }
  }
}

object threadExample2 {
  def main(args: Array[String]) {
    var plus = new PrintProgressMark('+', 40)
    var asterisk = new PrintProgressMark('*', 100)
    new Thread(plus).start
    new Thread(asterisk).start
  }
}
```

图 7.2 使用特质 Runnable 创建线程应用程序。

**练习 7.1** 修改代码，使第一个线程等待 33 毫秒，然后编译并运行生成的代码。你观察到了什么？

图 7.2 中的代码展示了如何将图 7.1 中显示的代码转换为使用特质 Runnable 的等价代码。很明显，类的主体未被修改，但现在我们必须使用不同的命令序列来启动每个线程。特别是，我们首先创建两个 PrintProgressMark 类的实例，然后分配新的 Thread 对象。一般来说，表达式

```
new Thread(Runnable target)
```

从混入特质 Runnable 的类的实例创建一个新线程。此外，可以通过将字符串变量作为此类构造函数的第二个参数来命名线程。

在迄今展示的两个示例中，两个线程不相互作用。事实上，即使添加一个、两个或更多线程，也不会改变我们应用程序的本质。然而，如果两个或多个线程必须共享某些资源，事情就会变得非常有趣。例如，我们应该如何处理共享内存单元的两个或多个线程？换句话说，我们如何确保内存单元不会被同时访问，以防止数据损坏？这一及其他类似问题使得同步的需求变得至关重要。

为了展示同步的工作原理，我们将展示一个相对简单的示例——两个不断更新内存单元的线程，类似于第 2.3 节中展示的单元¹。特别是，假设我们定义两个线程，第一个线程将单元的内容减半，而第二个线程将同一单元的内容加倍。那么问题是，我们如何防止两个线程同时修改单元的值？答案如图 7.3 所示。

```scala
class cell (protected var contents : Int){
  private var ReadyToRead = true
  private var ReadyToWrite = false
  private var lock = new AnyRef

  def get() : Int = {
    lock.synchronized {
      while ( !ReadyToRead ) lock.wait
      ReadyToRead = false
      ReadyToWrite = true
      lock.notifyAll
      contents
    }
  }

  def set(n: Int) : Unit = {
    lock.synchronized {
      while ( !ReadyToWrite ) lock.wait
      ReadyToWrite = false
      ReadyToRead = true
      contents = n
      lock.notifyAll
    }
  }
}
```

图 7.3 存储单元的“同步”版本。

为了解释这些方法的工作原理，我们需要先说明一些关于同步的一般情况。首先，每个方法都必须获取对象的锁，以确保其内容一次只由一个线程访问。类 AnyRef 定义了方法 synchronized，应使用它来获取对象的锁。可以通过将方法的代码替换为对

¹ 类似的示例由 Ted Neward 在其题为“探索 Scala 并发”的文章中展示，该文章是他“忙碌的 Java 开发人员 Scala 指南”系列文章的一部分。这些文章包含在 IBM developerWorks 网页 Java 技术部分的技术库章节中。事实上，本文及其配套文章“深入探索 Scala 并发”是极佳的补充阅读材料。

