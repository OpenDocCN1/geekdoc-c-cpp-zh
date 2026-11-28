

使用密封类的真正巨大好处在于，编译器能够检测某些匹配表达式是否存在问题。例如，请考虑以下函数：

```scala
def printRoot(t: BinTree): Unit =
  t match {
    case Node(x, l, r) => println(x)
  }
```

如果此函数包含在定义二叉树的文件中，则编译器将生成以下警告消息：

> (tree.scala 片段):70: 警告：匹配不是穷尽的！
> 缺少组合 EmptyTree
> ...

然而，如果我们在将二叉树定义为非密封类层次结构的文件中定义相同的函数，则编译器根本不会产生任何警告。不幸的是，没有什么是完美无缺的，这也适用于密封类。在我们绝对确定所有情况都已覆盖的情况下，Scala 会警告特定匹配表达式中可能未覆盖的情况。解决此问题的方法是使用如下所示的 @unchecked 注解：

```scala
(t : @unchecked) match {
  case Node(x, l, r) => println(x)
}
```

此注解的含义是关闭对随后模式的穷尽性检查。

### 3.2.3 可选值

如果在 Scala 解释器中输入表达式 3/0，解释器将打印除以零错误消息。然而，当程序依赖语言运行时系统来检测罕见和异常错误时，这表明程序设计不佳。更好的方法是使用异常，但另一种方法是使用可选值。通常，可选值可以是 None 或 Some(v)，其中 v 是某个类型 T 的值，而 None 和 Some(v) 的类型均为 Option[T]。以下是一个计算两个整数 a 和 b 之商的函数定义：

```scala
def div(a: Int, b: Int): Option[Int] =
  if (b == 0)
    None
  else
    Some(a / b)
```

可选值的另一种常见用法是在定义获取哈希表中特定键对应值的方法时。特别是，如果没有值对应某个键，方法 get 返回 None；如果值 v 对应键 k，则返回 Some(v)：

```scala
scala> val A = Map("Greece" -> "Athens", "Italy" -> "Rome")
A: scala.collection.immutable.Map[java.lang.String,java.lang.String]
= Map(Greece -> Athens, Italy -> Rome)

scala> A.get("Athens")
res3: Option[java.lang.String] = None

scala> A.get("Greece")
res4: Option[java.lang.String] = Some(Athens)
```

一旦定义了产生可选值的函数，下一个问题是如何使用这些值？“显而易见”的答案是：使用模式匹配。以下是打印函数 div 结果的方法：

```scala
div(3, 0) match {
  case Some(x) => println(x)
  case None => println("Problems")
}
```

在这种情况下，结果将是单词 Problems，而表达式

```scala
div(25, 5) match {
  case Some(x) => println(x)
  case None => println("Problems")
}
```

将打印数字 5。

## 3.3 特性与混入组合

如第 2.6 节所述，任何类都可以继承任何其他类。但是，没有类可以从多个类继承方法和字段。这通常称为单继承。另一方面，当一个类可以从多个类继承方法和字段时，我们称之为多继承。显然，单继承过于限制，不过，多继承可能是一个有问题的特性，因为它会增加生成程序的复杂性（即缺乏简单性），而继承类的顺序可能会影响新子类的特性和行为。解决多继承问题的同时避免单继承缺点的一种更清晰的方法是混入组合。但混入组合究竟是什么？

首先，混入组合² 通过混入特性³ 成为可能，特性是一个定义多个方法和/或字段但不打算独立存在的类。另一方面，特性可以混入类中。换句话说，可以使用多个特性来扩展类的行为。为了说明特性的有用性，我们将借用在 [23] 中提出的一个示例（为完整起见，请注意此示例最初在 [24] 中描述）。假设我们正在实现一个迷宫冒险游戏（例如《毁灭战士》或《雷神之锤》）。玩家通过虚拟门将虚拟角色从一个虚拟房间移动到另一个虚拟房间。显然，如果游戏虚拟世界中的所有位置都完全相同，游戏将不有趣，不过，构成虚拟世界的所有类似组件（墙壁、门、地板、天花板等）共享许多属性，尽管它们可能具有不同的行为。例如，有多种门——开放的门、锁着的门、魔法门、电子门等。实现这些不同种类门的一种天真方法是将每种不同的门实现为基本类的不同子类。例如，图 3.3 中的代码展示了如何实现一个描述锁门的类和一个描述矮门的类。不幸的是，这种设计方法并不使定义一个既矮又锁着的门的类变得简单——必须定义一个新类。特性通过允许用户定义可以与现有类的行为混合的行为来解决这个问题，从而使定义一个描述锁着且矮的门的类变得容易。例如，图 3.4 中的代码确切地展示了如何定义一些行为以及如何混入它们。请注意，在此示例中，围绕一些空白的花括号表示没有定义其他行为。显然可以省略它们，但我们包含它们只是为了强调这一点。另外，图 3.3 和 3.4 中的两个定义都假设我们已经定义了一个描述人的类。为完整起见，可以假设人是由以下简单类描述的：

```scala
class Person(val height: Int, val name: String, val key: Int) {
  def hasKey(checkKey: Int) = key == checkKey
}
```

如上所述，特性是定义无法独立存在的行为的一种机制，不过，特性是一种基于以下观察的机制：“对象（类型）可能是多个组件抽象的综合，能够完成其组件的工作及更多”[17, p. 2]。在 Scala 中，特性通过特性声明引入。图 3.4 中的代码展示了如何定义和使用

2 混入组合最初作为一种编程模式在 Flavors [54] 编程语言中引入，并通过 CLOS [43] 编程语言广泛可用。

3 似乎特性是一个相对古老的想法，最初用于在 Xerox Star 8010 工作站上运行的“Star WS”软件（一种文本编辑软件）的构建中 [17]。

```scala
class LockedDoor extends Door {
  def canOpen(p: Person): Boolean =
    if (!p.hasItem(theKey)) {
      println("You don't have the key")
      return false
    }
    println("Using key...")
    return super.canOpen(p)
}
class ShortDoor extends Door {
  def canOpen(p: Person): Boolean = {
    if (p.height > 1) {
      println("You are too tall")
      return false
    }
    println("Ducking into door...")
    return super.canOpen(p)
  }
}
```

图 3.3 单继承使得创建描述既锁着又矮的门的类成为不可能。

特性。显然，特性的定义以关键字 `trait` 开头，后跟特性的名称。此外，一个或多个特性可以 `extend` 特定特性的行为。当使用特性描述的行为扩展类的行为时，应使用关键字 `with` 后跟特性的名称。如果一个特性扩展另一个特性描述的行为，则应使用关键字 `extends` 来指定。此外，如果多个特性扩展另一个特性的行为，第一个由关键字 `extends` 修饰，其余均由关键字 `with` 修饰。让我们看一个简单示例。考虑第 2.6 节中定义的类 `Lemon`。假设我们定义以下几乎平凡的特性：

```scala
trait gustation {
  var taste = "sour"
  def has_taste(): String = {
    return taste
  }
  def set_taste(newtaste: String) = {
    taste = newtaste
  }
}
```

