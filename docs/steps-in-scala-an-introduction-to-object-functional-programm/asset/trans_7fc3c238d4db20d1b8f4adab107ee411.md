

```
match {
  case Nil => throw new EmptyList()
  case List(x) => x
  case x::xs => last(xs)
}
```

虽然这个解决方案展示了如何解决问题，但当有人想要获取字符串或字符列表的最后一个元素时，它仍然无法使用——必须重写此函数以能够处理字符串或字符。这意味着该解决方案不够通用。为了对此问题提供一个务实的解决方案，我们必须为将要使用的每种可能的列表类型编写类似的函数。不幸的是，不可能编写一个无限的函数集，这意味着该解决方案也不够通用。一个更好的解决方案是定义一个能够处理每种可能类型的列表的函数。换句话说，我们寻找的是一个真正的多态函数。但是，如何在Scala中实现这样一个真正的多态函数呢？我们可以使用参数多态或*泛型*。与其定义一个接受整数列表的函数，不如定义一个接受某种泛型类型λ的对象列表的函数。以下是沿着这些思路定义的函数：

```
def last[λ] (l : List[λ]) : λ =
  l match {
    case Nil => throw new EmptyList()
    case List(x) => x
    case x::xs => last(xs)
  }
```

此定义与之前的不同之处在于，在函数名称后紧跟着一个用方括号括起来的泛型类型名称，随后该名称被用于指定返回类型和参数类型。当使用适当参数（即某物的列表而非某物的数组）调用此特定函数时，该泛型类型会立即被实例化。在以下示例中，我们定义了两种不同类型的列表，并使用相同的函数来计算它们的最后一个元素：

```
scala> val l = List(1,2,3,4,5)
l: List[Int] = List(1, 2, 3, 4, 5)

scala> last(l)
res0: Int = 5

scala> val ll = List("a", "b", "c", "d", "e")
ll: List[java.lang.String] = List(a, b, c, d, e)
```

```
class Stack [γ] {
  private var S = List[γ]()
  def push(elem : γ) {
    S = elem :: S
  }
  def pop () : γ =
    if (S.isEmpty)
      throw new EmptyList()
    else {
      val q = S.head
      S = S.tail
      return q
    }
  override def toString =
    S.mkString("[", ",", "]")
}
```

图 3.8 使用列表实现的栈的泛型实现。

```
scala> last(ll)
res1: java.lang.String = e
```

泛型更有趣的应用是定义新的类和/或特质。例如，在第1.1节中，我们展示了一个泛型栈的简化版本。图3.8显示了一个更易读且略好一些的泛型栈定义。这里我们选择使用列表而不是数组，因为列表支持实现栈所需的基本操作。如第1章所述，γ是一个类型参数，在创建此类的新实例时必须对其进行实例化。这正是下面所示的新栈被实例化的原因：

```
var x = new Stack[Int](3)
```

如果省略[Int]部分，语言处理器会报告发生了类型不匹配。

### 练习 3.12 队列是一个有序列表，插入在一端进行（称为尾部），删除在另一端进行（称为头部）。定义一个实现队列的泛型类。

所提出的解决方案依赖于另一个基本数据结构，并且包含许多破坏性应用（即，它不是函数式的）。如果能够定义一个纯函数式栈结构，那该多好？以下规范展示了这种纯函数式结构的基本属性：

```
datatype Stack[γ] = EmptyStack | StackC[γ](γ, Stack[γ])
```

定义这种结构的一种简单方法是使用定义规范各个部分的样例类。但是，在这种情况下，我们要求所有基本栈操作函数都定义为方法。

样例类是隐式定义代数数据类型的便捷工具，但它们也是普通类。因此，它们可以拥有（私有）字段和/或方法。以下抽象类定义包括三个抽象方法的定义，即尚未初始化的方法。非抽象类必须正确定义抽象方法和字段。push方法应该将一个元素插入栈中，而pop方法应该从栈中删除最顶部的元素。top方法应该返回栈顶元素的副本：

```
abstract class Stack[Y] {
  def push(x : Y) : Stack[Y]
  def pop : Stack[Y]
  def top : Y
  def IsEmpty : Boolean
}
```

显然，抽象类定义是一个精简的定义。与树的情况一样，空栈将由一个对象而不是子类来建模。在以下定义中，只有push函数被重新定义以执行有意义的操作，因为将元素压入空栈是有意义的，而从空栈删除元素或打印空栈的顶部元素则没有意义。

```
case object EmptyStack extends Stack[Any] {
  def push(x: Any) = new StackC(x,this)
  def pop: Stack[Any] =
    throw new NoSuchElementException("stack underflow")
  def top:Any =
    throw new NoSuchElementException("top of empty stack")
  def IsEmpty : Boolean = true
}
```

前一个类定义中使用的异常是一个标准Java异常，可以在任何Scala程序中使用。空栈是Stack[Any]的子类型，因为我们希望这个值表示任何可能类型的空栈。令人惊讶的是，最容易的部分是定义描述实际操作的类：

```
case class StackC[Y](e: Y, s: Stack[Y]) extends Stack[Y] {
  def this(e : Y) = this(e,
  EmptyStack.asInstanceOf[Stack[Y]])
  def push(x : Y) = new StackC[Y](x, this)
  def pop = s
  def top = e.asInstanceOf[Y]
  def IsEmpty : Boolean = false
}
```

现在我们已经定义了函数式数据结构，让我们来玩玩它。读者可以将上面给出的定义输入到源文件中，然后追加以下代码片段：

```
val q0 = new StackC[Int](5)
val q1 = StackC(3,StackC(4,q0))
println("q1 = " + q1)
val q2 = q1.pop
println("q2 = " + q2)
val q3 = q2.pop
println("q3 = " + q3)
println("q3 = " + q3)
val q4 = q3.push(9)
println("q4 = " + q4)
var x = 7 + q4.top
println("x = " + x)
val s1 = new StackC[String]("a")
val s2 = s1.push("b")
println("s2 = " + s2)
```

当最终文件被送入语言处理器时，计算机屏幕上将打印以下输出：

```
q1 = StackC(3,StackC(4,StackC(5,EmptyStack)))
q2 = StackC(4,StackC(5,EmptyStack))
q3 = StackC(5,EmptyStack)
q4 = StackC(9,StackC(5,EmptyStack))
x = 16
s2 = StackC(b,StackC(a,EmptyStack))
```

迄今为止，我们已使用抽象类来定义特定类集合类型层次结构中的最顶层类型。但是，使用特质而不是抽象类是有意义的。例如，以下是如何将抽象类Stack[Y]重写为特质：

```
trait Stack[Y] {
def push(x: Y):Stack[Y]
def pop:Stack[Y]
def top:Y
def IsEmpty:Boolean
}
```

### 练习 3.13 使用以下数据类型规范定义纯函数式队列：

```
datatype Queue δ = Queue List[δ] List[δ]
```

## 3.6.5 关于隐式参数的更多内容

假设我们被要求编写一个可以对任何列表的元素求和的泛型函数。实现此功能的函数是理解如何将两个具有列表元素类型的对象相加，并且知道加法的单位元素是什么（即，哪个元素不影响加法，就像0不影响整数加法一样）的函数。显然，实现这样的函数是困难的，甚至不可能，主要因为我们无法覆盖所有可能的情况。然而，一个更好的解决方案是接受一个包含列表元素类型相关信息的隐式参数。事实上，Odersky及其同事[58]向我们展示了如何在Scala中实现此函数，在本节的其余部分我们将描述它。第一步涉及定义一个抽象地定义单位元素和加法执行方式的泛型类型：

```
trait Monoid[α] {
	val unit :α
	def add(x:α, y:α):α
}
```

显然，当将这种抽象行为与具体类或模块混合时，需要使其成员具体化。这意味着我们“特化”泛型类型α，然后初始化特质的成员。因此，如果我们想要定义一个描述字符串如何相加以及字符串加法的单位元素是什么的模块，我们需要如下定义：

```
implicit object strMonoid extends Monoid[String] {
	val unit = ""
	def add (x: String, y: String) = x.concat(y)
}
```

