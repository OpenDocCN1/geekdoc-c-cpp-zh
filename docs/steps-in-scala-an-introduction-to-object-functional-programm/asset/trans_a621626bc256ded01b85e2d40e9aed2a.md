

Clinger [14] 和 Gul Agha [3]。Agha 指出，"actors 发展的早期先驱是 SIMULA 中的对象概念" [3, p. 9]，这意味着 actors 是使用面向对象编程语言编写并发应用程序的最自然选择。因此，将 actors 引入 Scala 编程语言是一个明智的决定。

Actors 是相互通信的计算代理，并发运行。每个 actor 都有一个唯一的邮件地址和一个足够大的邮箱，消息按到达顺序出现。此外，每个 actor 都由其行为来描述，该行为是针对传入通信所要采取的行动的函数。在最简单的情况下，我们可以通过调用 scala.actor 包的 actor 方法来构建一个 actor。事实上，我们在第 6.9 节中已经使用此过程构建了一个 actor。我们在那里没有说的是，一旦 actor 被构建，它就会开始运行，仿佛启动了一个新线程。作为第一个示例，图 7.8 展示了如何仅使用 actors 重写图 7.1 中所示的示例：请注意，数字字面量 "2" 之所以存在，是因为否则 Scala 会抱怨

```
import scala.actors.Actor._
object actorsExample {
  def main(args: Array[String]) {
    var max = 100
    var PrintProgressPlus = actor {
      var mark = '+'
      var i = 0
      while (i <= max) {
        print(i + mark)
        i += 1
        Thread.sleep(40)
      }
    }
    var PrintProgressTimes = actor {
      var mark = '*'
      var i = 0
      while (i <= max) {
        print(i + mark)
        i += 1
        Thread.sleep(100)
      }
    }
    2
  }
}
```

块必须以结果表达式结束，而不是定义。请记住，花括号界定了一个块表达式，该表达式必须以不是定义或声明的内容结束。或者，我们可以定义一个继承自 trait Actor 的类：

```
import scala.actors._
class PrintProgressMark(val mark: Char,
    val delay :Int) extends Actor {
  private var mark_ = mark
  private var delay_ = delay
  private var i = 0
  private val max = 100
  def act: Unit = {
    while (i <= max) {
      print(mark_)
      i += 1
      Thread.sleep(delay_)
    }
  }
}
```

trait Actor 的方法 act 被定义为抽象方法，这就是为什么每个继承自 class Actor 的类都必须实现它。可以使用方法 start 来启动 actor。因此，以下代码展示了如何创建并启动类 PrintProgressMark 的实例：

```
new PrintProgressMark('+', 40).start
```

现在让我们看看如何将在第 7.2 节中介绍的基于线程的动画小程序“翻译”成基于 actor 的动画小程序。首先，object ui 不得继承 trait Runnable。接下来，我们需要定义一个“全局”变量，它将扮演动画线程的角色：

```
var T : Actor = null
```

我们需要做的最后一件事是按如下方式重新定义方法 start：

```
override def start() =
  if (T == null) {
    T = Actor.actor {
      while ( T != null ) {
        if (currentX == 0)
          dir = 1
        else if (currentX == dotBx)
          dir = -1
        canvas.repaint
        currentX += dir * interval
        Thread.sleep(20)
      }
    }
  }
```

换句话说，方法 run 的代码变成了方法 Actor.actor 的参数。方法 stop 保持不变！

目前为止展示的简单示例并未体现 actors 的真正能力。尽管如此，我们还是包含了它们，以展示如何构建和启动 actors。在本章剩余部分，我们将讨论 actors 的真正能力。

## 7.5 使用 actors 进行消息传递

交互式 actor 的标准示例是 actor 接收消息（通常是字符串）并仅打印它们。以下与 Scala 解释器的交互展示了如何定义和使用这样的 actor：

```
scala> import scala.actors.Actor._
import scala.actors.Actor._

scala> val lousyActor = actor {
| receive {
| case msg => println("I got \""+msg+"\"")
| }
| }

lousyActor: scala.actors.Actor = scala.actors.Actor$$
anon$10107dcb

scala> lousyActor ! "Are you sure?"
I got "Are you sure?"
```

方法 receive 是最典型的消息处理程序，它以偏函数作为参数。该函数接受任何类型的参数。方法 ! 异步地向调用 actor 发送消息。

假设我们想创建另一个能够处理多种不同类型对象的 actor。例如，函数 isNum（参见第 106 页）可以作为构建此类 actor 的基础。让我们尝试编写此 actor：

```
val lousyActor = actor {
receive {
case i : Int => println("got the Int "+i)
case l : Long => println("got the Long "+l)
case f : Float => println("got the Float "+f)
case d : Double => println("got the Double "+d)
case x => println("can't handle \""+x+"\"")
}
}
```

如果我们尝试以下命令

- lousyActor ! 3
- lousyActor ! 4L
- lousyActor ! 3.2
- lousyActor ! 4.8D
- lousyActor ! "help me!"
- lousyActor ! 6

那么我们的应用程序将打印 *收到 Int 3* 然后终止！出现这种行为的原因是 actor 被编程为接收一条消息后即退出。因此，我们需要重新编程它，使其能够反复接收和处理消息。特别是，我们可以使用方法 `loop`，它以 actor 的主体作为参数并将其放入无限循环中。让我们看看如何重新编程我们的 actor：

```
val lousyActor = actor {
loop {
... same as above ...
}
}
```

如果我们尝试之前的命令，将得到所有预期的响应，但程序不会终止，因为它会永远等待。因此，我们需要决定 actor 何时停止。在我们的情况中，每当发送非数字时都可以停止。这可以通过定义一个布尔变量来控制循环来轻松实现：

```
var done = false
val lousyActor = actor {
loopWhile ( ! done ) {
receive {
... same as above ...
case x => println("can't handle \""+x+"\"")
}
}
```

```
println("Aborting...")
done = true
}
}
```

在这里，我们使用了方法 loopWhile，它以布尔表达式和一系列命令作为参数。如预期，该方法会在布尔表达式为真时执行这些命令。运行新代码后可以发现，这个新版本的 actor 将完全忽略表达式 lousyActor ! 6。不幸的是，这是修复之前问题所要付出的代价。另一方面，我们可以告知 actor 某条消息是最后一条，因此在处理完它后，actor 必须终止。由于我们基本上要发送相同的消息，我们所要做的就是发送更复杂的消息实例，这些消息将包含之前的消息和一个终止提示。换句话说，我们将发送如下所示的“结构化”消息：

```
lousyActor ! new Tuple2[Any, Boolean](4L, false)
```

以下代码展示了我们应如何重写 actor，以便能够处理这些新类型的消息：

```
val lousyActor = actor {
  var done = false
  loopWhile ( ! done) {
    receive {
      case (i : Int, b : Boolean) =>
        println("got the Int " + i)
        done = b
        .........
      case (x, b : Boolean) =>
        println("don't know what to do with \""+x+"\"")
        done = b
    }
  }
}
```

执行此程序时，它将处理所有情况，然后才会停止。

方法 ! 不是唯一可用于发送消息的方法。方法 !! 发送一条消息并立即返回 class Future 的一个实例，该实例表示回复的值。Future[T] 是一个抽象类，具有三个抽象方法：isSet、apply 和 respond，它们继承自 class Responder。此外，方法 !! 可以将消息加上一个偏函数作为参数，该偏函数与返回的 Future 配合，可用于对 actor 返回的内容进行后处理。为了明确我们的意思，请考虑我们对 lousy actor 的以下重新定义：

```
var done = false
val lousyActor = actor {
  loopWhile( ! done ) {
    react {
      case i : Int =>
        println("got the Int "+i)
        reply(0)
      ................
      case None => println("I must quit!")
      done = true
      case x =>
        println("don't know what to do with \""+x+"\"")
        reply(1)
    }
  }
}
```

另外，请考虑以下偏函数定义：

```
val R : PartialFunction[Any,Unit] = {
  case 0 => println("proceeding")
  case 1 => lousyActor ! None
}
```

以下是接下来的命令

```
var x = lousyActor !! (3, R)
x.apply
x = lousyActor !! (4L, R)
x.apply
x = lousyActor !! (3.2F, R)
x.apply
x = lousyActor !! (4.8D, R)
x.apply
x = lousyActor !! ("help me!!", R)
x.apply
lousyActor ! 6
```

