

case class Apply[α,β](a: (α=>β), b:α) extends
Expr[α forSome { type α }]

如果我们将这些定义输入 Scala 解释器，就可以尝试这些定义：

```scala
scala> type β = α forSome {type α}
defined type alias β
```

```scala
scala> def id2(x : β) = 4
id2: (β)Int
```

```scala
scala> val y = Apply(id2, "help")
y: Apply[java.lang.String,Int] = Apply(<function>,help)
```

```scala
scala> println(y.a(y.b))
4
```

存在类型中出现在花括号内的部分称为 _绑定子句_。绑定子句可以包含多个类型声明，这些声明必须用分号分隔。此外，绑定子句还可以包含值声明。特别是，存在类型

```
α forSome { P; val x : λ; Q}
```

与以下内容完全等价：

```
β forSome { P; type t <: λ with Singleton; Q}
```

这里 t 是一个新名称，而 β 是通过将每个 x.type 的出现替换为 t 得到的。这里 a.type 是一个 _稳定_ 类型，即单例类型或符合 Singleton 的类型。

Singleton 类型是具有两个值的类型：null 和存储在变量 p 中的单个值。下面是一个简单的变量初始化：

```
var x : Singleton = 4
```

或者，我们可以定义一个具有 _单例_ 类型的变量，其初始化方式如下所示的语言解释器交互末尾所示：

```scala
scala> class X(var x : Int)
defined class X
```

```scala
scala> val a = new X(4)
a: X = X@1c71508
```

```scala
scala> a.x
res0: Int = 4

scala> var b : a.type = a
b: a.type = X@1c71508
```

## 3.6.11 类型投影

给定一个定义了某个类型 \(\alpha\) 的类 C，则表达式 C#\(\alpha\) 是引用该特定类型成员的一种方式。下面这个完全无用的示例演示了如何使用类型投影：

```scala
trait B {
type P
}

trait A extends B {
type Q
}

class C extends A {
type X1 = A#P
type X2 = A#Q
}
```

## 3.6.12 类型擦除

目前，Scala 与 JVM 之间存在差异：Scala 支持泛型类型，但不幸的是，当前版本的 JVM 不支持。5 这意味着泛型类型在编译期间存在，但由于刚才解释的原因，它们被省略在生成的字节码之外。这种现象称为类型擦除。JVM 的即将发布的新主要版本（代号 Da Vinci Machine，也称为多语言虚拟机 MLVM）将包括对动态语言编译的支持。因此，一旦 Scala 移植到 MLVM，类型擦除将不再是问题。另一方面，当一种语言在运行时可以访问有关泛型类型的信息时，我们说这些泛型类型是具体化的。由于类型擦除，Scala 的实现者设计了一种从泛型类型到非泛型类型的映射，以确保任何程序的正常功能。

5 如果你想知道类型与机器和机器代码有什么关系，请允许我们提醒你，JVM 是一个高级虚拟机。此外，即使对于 x86 架构等普通硬件，也可以定义一种类型汇编语言。事实上，Greg Morrisett [56] 及其同事已经定义并实现了一种类型汇编语言。

假设 α 表示一个泛型类型。那么 [[α]] 将表示其擦除。特别是，从泛型类型到非泛型类型的映射定义如下。

- 抽象类型的擦除是其上界的擦除。
- `Array[α]` 的擦除是 `Array[{α}]`。
- 其他每个参数化类型 `α[β, ..., ζ]` 的擦除是 `{α}`。
- `α with ζ₁ ... with ζₙ { ... }` 的擦除是 `{α}`。
- `α forSome { Ξ }` 的擦除是 `{α}`。

Scala 提供了一种基于 *清单* 的类型具体化方法。要使用此功能，必须添加类型为 `scala.reflect.Manifest[α]` 的隐式参数，其中 α 是方法定义中出现的泛型类型，并且应该被具体化。例如，这里是这种技术的一个简单用法：

```scala
scala> def name[α](implicit m: scala.reflect.Manifest[α]) =
     |   m.toString
name: [α](implicit scala.reflect.Manifest[α])java.lang.String

scala> name[Int=>Int]
res0: java.lang.String = scala.Function1[Int, Int]
```

此外，可以使用方法擦除，它返回一个对象，该对象对应于清单所代表的 Scala 类型的运行时擦除：

```scala
scala> def etype[α](implicit m: scala.reflect.Manifest[α]) =
     |   m.erasure
etype: [α](implicit scala.reflect.Manifest[α])java.lang.Class[_]

scala> etype[Int=>Int]
res1: java.lang.Class[_] = interface scala.Function1
```

此外，可以使用操作符 `<:<` 和 `>:` 来测试操作符左侧的清单所代表的类型是否是右侧清单所代表的类型的子类型/超类型。

## 3.7 名义类型和结构类型

与其给出名义类型和结构类型的正式描述，不如通过一个简单示例来展示它们的区别。考虑以下两个类定义：

```scala
class ClassA {
 private var name = "A"
 def getName = name
 def setName(y: String) =
 name = y
 }
```

```scala
class ClassB {
 private var name = "B"
 def getName = name
 def setName(y: String) =
 name = y
 }
```

乍一看，可以认为两个定义具有完全相同的结构，但它们引入了两个不同的类型，因为它们的名称不同。另一方面，有人会声称这两个类型是等价的，因为它们的结构相同。第一种观点符合名义类型，而第二种观点符合结构类型。Scala 尊重结构类型，因此这两个类属于同一类型。结构类型允许在值和函数声明中放宽类型要求。例如，以下定义了一个对象列表，这些对象至少有一个名为 getName 的方法，该方法简单地返回一个字符串：

```scala
val A = List[def getName: String](new ClassA, new ClassB)
```

同样，以下类型定义引入了一个具有名为 setName 的方法的新类类型：

```scala
type Setname = { def setName(y: String): Unit }
```

非常重要的一点是，类型是从函数定义的头部推断出来的。

结构类型的另一个方面是子类型。再次考虑以下类定义：

```scala
class ClassC {
 private var name = "Class C"
 private var backup = name
 def getName = name
 def setName(y: String) = name=y
 }
```

问题是 ClassC 是否是 ClassB 的子类。根据结构类型，答案是肯定的：是的，ClassC 是 ClassB 的子类。例如，以下代码

```scala
def FF(x:{ def getName: String }) = println(x.getName)
var A = new ClassC
FF(A)
```

将编译并打印消息 `Class C`。

## 3.8* 高阶多态

虽然可以定义多态的类、特质和方法，但仍不清楚是否可以拥有将类型作为参数并可能能够将类型作为结果返回的函数。换句话说，不清楚 Scala 是否提供设施，允许我们用户编写由数据类型（例如列表或树）参数化的程序。幸运的是，Scala 提供了数据泛型编程所需的所有设施，即编写由数据类型参数化的程序。换句话说，Scala 是一种提供高阶多态编程所需设施的语言。为了说明 Scala 的表达能力，我们将展示如何对海洛莫菲进行编码。但首先，我们需要解释什么是海洛莫菲以及其背后的一般思想。

海洛莫菲是递归函数，其调用树（即特定函数调用所涉及的各种调用的图形表示）与处理列表的函数的调用树同构。大致而言，当两个实体（例如，事物集合、调用树等）之间存在相似性，并且一个可以被当作另一个时，这两个实体是同构的。术语海洛莫菲（希腊语 ὕλο-hylo-，“物质” + 形态 Greek μορφή，morphē，“形式”）指的是起源于苏格拉底的哲学理论，该理论在概念上将实体识别为物质和形式。海洛莫菲可以被视为上溯构造（来自希腊语：ἀνά，向上，+ 形态）和下溯归约（来自希腊语： κατά，向下或根据，+ 形态）的组合，上溯构造将调用树构建为显式数据结构，下溯归约将数据结构归约为所需值。海洛莫菲递归函数的记法由 Erik Meijer、Maarten Fokkinga 和 Ross Paterson [51] 引入。

海洛莫菲背后的思想是能够将（函数式）程序表示为常见模式的实例，而不是每次解决特定问题时都重新发明轮子。毕竟，这就是设计模式背后的思想。因此，可以说海洛莫菲是一种函数式编程的设计模式。由于 Scala 既是面向对象的编程语言，也是函数式编程语言，海洛莫菲和设计模式都应该对 Scala 程序员很重要。为了对海洛莫菲进行实际说明，我们将借用 Jeremy Gibbons' [25] 对海洛莫菲的清晰说明中的示例（另请参见 [26]，以详细描述函数式编程中采用的各种技术和方法论）。Gibbons 更喜欢使用“折纸编程”这一术语（来自折纸（from oru，折叠，+ kami，纸），即日本折纸艺术），而不是海洛莫菲。

在下面的示例中，我们将使用列表来展示海洛莫菲可以实现什么。以下函数是下溯归约的典型示例：

```scala
def foldL[α, β](f: (α, β) => β)(e: β)(l: List[α]): β =
l match {
```

