

```scala
Download scala/kids.scala
import scala.actors._
import scala.actors.Actor._

case object Poke
case object Feed

class Kid() extends Actor {
  def act() {
    loop {
      react {
        case Poke => {
          println("Ow...")
          println("Quit it...")
        }
        case Feed => {
          println("Gurgle...")
          println("Burp...")
        }
      }
    }
  }
}

val bart = new Kid().start
val lisa = new Kid().start
println("Ready to poke and feed...")
bart ! Poke
lisa ! Poke
bart ! Feed
lisa ! Feed
```

在这个程序中，我们创建了两个名为 Poke 和 Feed 的空的、平凡的单例对象。它们什么都不做。它们仅仅充当消息。程序的核心是 Kid 类。Kid 是一个 actor，这意味着它将从线程池中运行并在队列中获取消息。它将处理每条消息并继续处理下一条。我们启动一个简单的循环。其中包含一个 react 构造。react 接收 actor 的消息。模式匹配让我们匹配适当的消息，该消息始终是 Poke 或 Feed。

脚本的其余部分创建了一对孩子，并通过向他们发送 Poke 或 Feed 消息来操纵它们。你可以这样运行它：

```
bash$ scala code/scala/kids.scala
Ready to poke and feed...
Ow...
Quit it...
Ow...
Quit it...
Gurgle...
Burp...
Gurgle...
Burp...
```

我多次运行该应用程序以证明它确实是并发的。请注意顺序不同。使用 actors 时，你还可以使用超时进行响应（receiveWithin），如果在指定时间内未收到消息，则会超时。此外，你可以使用 receive（它会阻塞线程）和 receiveWithin（它会带超时阻塞线程）。

## 并发实战

由于模拟辛普森一家的市场有限，让我们做一些更健壮的事情。在这个名为 size 的应用程序中，我们正在计算网页的大小。我们访问几个页面，然后计算大小。由于有大量的等待时间，我们希望使用 actors 并发获取所有页面。先看看整体程序，然后我们将查看一些单独的部分：

```
Download scala/sizer.scala
import scala.io._
import scala.actors._
import Actor._

object PageLoader {
  def getPageSize(url : String) = Source.fromURL(url).mkString.length
}

val urls = List("http://www.amazon.com/",
                "http://www.twitter.com/",
                "http://www.google.com/",
                "http://www.cnn.com/" )
def timeMethod(method: () => Unit) = {
  val start = System.nanoTime
  method()
  val end = System.nanoTime
  println("Method took " + (end - start)/1000000000.0 + " seconds.")
}
```

```
def getPageSizeSequentially() = {
  for(url <- urls) {
    println("Size for " + url + ": " + PageLoader.getPageSize(url))
  }
}
```

```
def getPageSizeConcurrently() = {
  val caller = self

  for(url <- urls) {
    actor { caller ! (url, PageLoader.getPageSize(url)) }
  }

  for(i <- 1 to urls.size) {
    receive {
      case (url, size) =>
        println("Size for " + url + ": " + size)
    }
  }
}
```

```
println("Sequential run:")
timeMethod { getPageSizeSequentially }

println("Concurrent run")
timeMethod { getPageSizeConcurrently }
```

那么，让我们从顶部开始。我们进行一些基本导入以加载 actors 和 io 库，以便我们可以进行并发和 HTTP 请求。接下来，给定一个 URL，我们将计算页面的大小：

```
object PageLoader {
  def getPageSize(url : String) = Source.fromURL(url).mkString.length
}
```

接下来，我们创建一个包含几个 URL 的 val。之后，我们构建一个方法来计时每个 Web 请求：

```
def timeMethod(method: () => Unit) = {
  val start = System.nanoTime
  method()
  val end = System.nanoTime
  println("Method took " + (end - start)/1000000000.0 + " seconds.")
}
```

然后，我们使用两种不同的方法进行 Web 请求。第一种是顺序执行，我们在 for 循环中遍历每个请求。

```
def getPageSizeSequentially() = {
  for(url <- urls) {
    println("Size for " + url + ": " + PageLoader.getPageSize(url))
  }
}
```

以下是异步执行的方法：

```
def getPageSizeConcurrently() = {
  val caller = self
  for(url <- urls) {
    actor { caller ! (url, PageLoader.getPageSize(url)) }
  }
  for(i <- 1 to urls.size) {
    receive {
      case (url, size) =>
        println("Size for " + url + ": " + size)
    }
  }
}
```

在这个 actor 中，我们知道我们将接收一组固定的消息。在 for 循环中，我们发送四个异步请求。这几乎是即时发生的。接下来，我们只是使用 receive 接收四条消息。这个方法是实际工作发生的地方。最后，我们准备好运行调用测试的脚本了：

```
println("Sequential run:")
timeMethod { getPageSizeSequentially }

println("Concurrent run:")
timeMethod { getPageSizeConcurrently }
```

以下是输出：

```
>> scala sizer.scala
Sequential run:
Size for http://www.amazon.com/: 81002
Size for http://www.twitter.com/: 43640
Size for http://www.google.com/: 8076
Size for http://www.cnn.com/: 100739
Method took 6.707612 seconds.
Concurrent run
Size for http://www.google.com/: 8076
Size for http://www.cnn.com/: 100739
Size for http://www.amazon.com/: 84600
Size for http://www.twitter.com/: 44158
Method took 3.969936 seconds.
```

如预期，并发循环更快。这是 Scala 中一个有趣问题的概述。让我们回顾一下我们学到的内容。

## 第 3 天我们学到的内容

第 3 天虽然篇幅不长，但内容密集。我们构建了几个不同的并发程序，并使用 actors 进行了直接的 XML 处理、分布式消息传递、模式匹配和正则表达式。

在本章过程中，我们学习了四个相互构建的基本构造。首先，我们学习了如何在 Scala 中直接使用 XML。我们可以使用类似 XQuery 的语法查询单个元素或属性。

然后，我们介绍了 Scala 版本的模式匹配。起初，它看起来像一个简单的 case 语句，但随着我们引入守卫、类型和正则表达式，其力量变得显而易见。

接下来，我们转向并发。我们使用了 actor 概念。Actors 是为并发构建的对象。它们通常有一个围绕 react 或 receive 方法的循环语句，该方法负责接收排队到对象中的消息。最后，我们有一个内部模式匹配。我们使用原始类作为消息。它们小巧、轻量、健壮且易于操作。如果我们需要消息中的参数，可以像在 sizer 应用程序中处理 URL 那样，只需在类定义中添加裸属性即可。

与本书中的所有语言一样，Scala 远比你在这里看到的更强大。与 Java 类的交互远比我向你展示的更深入，我仅仅触及了柯里化等复杂概念的表面。但如果你选择进一步探索，你已经有了良好的基础。

## 第 3 天自学

现在，你已经看到了 Scala 提供的一些高级功能。现在，你可以亲自尝试一下 Scala 的功能了。一如既往，这些练习更具挑战性。

- 对于 sizer 程序，如果你不为想要跟踪的每个链接创建一个新的 actor，会发生什么？这会对应用程序的性能产生什么影响？

- 获取 sizer 应用程序并添加一条消息来计算页面上的链接数量。

- 奖励问题：让 sizer 跟踪给定页面上的链接，并加载它们。例如，"google.com" 的 sizer 将计算 Google 及其链接的所有页面的大小。

## 5.5 总结 Scala

迄今为止，我们比其他语言更全面地介绍了 Scala，因为 Scala 强烈支持两种编程范式。面向对象特性牢固地将 Scala 定位为 Java 的替代品。与 Ruby 和 Io 不同，Scala 具有静态类型策略。在语法上，Scala 从 Java 借用了许多元素，包括花括号和构造函数用法。

Scala 还为函数式概念和不可变变量提供了强大的支持。该语言高度关注并发和 XML，适合当前在 Java 语言中实现的各种企业应用程序。

Scala 的函数式功能超出了本章所涵盖的内容。我没有涵盖柯里化、完整闭包、多参数列表或异常处理等构造，但它们都是值得的概念，增加了 Scala 的强大和灵活性。

让我们来看看 Scala 的一些核心优势和劣势。

### 核心优势

Scala 的大部分优势都集中在一个与 Java 环境集成良好的高级编程范式以及一些核心设计良好的功能上。特别是，actors、模式匹配和 XML 集成是重要且设计良好的。让我们直接进入列表。

### 并发

Scala 对并发的处理代表了并发编程的重大进步。Actor 模型和线程池是受欢迎的改进，而无需可变状态即可设计应用程序的能力绝对是巨大的。

你在 Io 和现在 Scala 中看到的 Actor 范式对开发人员来说易于理解，并受到学术界的广泛研究。Java 和 Ruby 都可以在这方面有所改进。

