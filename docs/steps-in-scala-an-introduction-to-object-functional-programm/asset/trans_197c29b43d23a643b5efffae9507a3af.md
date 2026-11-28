

```scala
trait BaseD[T <: BaseD[T]] {
  def eval: Int
}

class NumD[T <: BaseD[T]](value: Int) extends BaseD[T] {
  def eval = value
}

class PlusD[T <: BaseD[T]](a: T, b: T) extends BaseD[T] {
  def eval = a.eval + b.eval
}
```

图 12.5 面向表达式问题的泛型、以数据为中心的基础定义。

如前面介绍的 F-边界要求。NumD 和 PlusD 的相应具体实现是完全类型安全的扩展。

```scala
class ReprNumD[T <: ReprD[T]](value: Int)
  extends NumD[T](value) with ReprD[T] {
  def repr = value.toString
}
```

```scala
class ReprPlusD[T <: ReprD[T]](a: T, b: T)
  extends PlusD[T](a, b) with ReprD[T] {
  def repr = a.repr + " + " + b.repr
}
```

## 修复边界

采用这种方法时需要考虑的一点是，F-边界要求使得我们的类在实现上不完整。为了为我们的数据创建实例，我们需要将边界固定为某个具体的东西。以一种相当非正式的方式，形式如下的 F-边界

```scala
type F[type T <: F[T]]
```

类似于不动点方程

```scala
x = f(x).
```

与方程的情况类似，我们寻找固定类型，换句话说，我们寻找边界中类型的“不动点”，以便可以使用该数据类型的非泛型版本。这是通过子类化实现的：

```scala
trait FRepD
  extends FRepD[FRepD]

class FRepNumD(value: Int)
  extends FRepNumD[FRepD](value)

class FRepPlusD(a: FRepD, b: FRepD)
  extends FRepPlusD[FRepD](a, b)
```

请注意，再次，Scala 提供主构造函数的设计决策使我们免除了额外的按键和不必要的冗长。在 Java 中，我们将不得不为构造函数提供实现，并在其中发出超类构造函数调用。

## 12.7 带抽象类型的面向对象分解

虽然大多数面向对象语言允许定义抽象或“虚拟”操作，但 Scala 更进一步，允许我们声明抽象类型。这些是类或 trait 主体中给出的、未被精确指定的类型：它们的精确定义可以完全未指定，也可以被约束。我们可以在表达式问题的上下文中利用这种方案，但我们必须决定抽象什么：数据类型还是操作类型？在本节中，我们将处理一种抽象数据的面向对象分解，该分解最初由 Odersky 和 Matthias Zenger [60] 提出。

现在，抽象类型需要一个封闭类型，由于我们正在建模带有操作的小型表达式语言，我们这样开始：

```scala
trait BaseLang {
  type Data <: BaseD

  trait BaseD {
    def eval: Int
  }

  class NumD(value: Int) extends BaseD {
    def eval = value
  }
}
```

在这些基础定义中，我们可以看到数据类型 Data 未指定，但被约束为始终是 trait BaseD 的子类型。虽然 Data 在这里没有在其他地方使用，但我们预计，当涉及用新操作扩展我们的基础语言时，它将是关键思想。

### 添加新数据

如易见，我们的方法不基于访问者。因此，可以毫不费力地定义新数据。我们本可以将 PlusD 包含在 BaseLang 中，但提供带有额外数据的新小型语言很容易：

```scala
trait PlusLang extends BaseLang {
  class PlusD(a: Data, b: Data) extends BaseD {
    def eval = a.eval + b.eval
  }
}
```

新语言 PlusLang 通过数据加法的表示丰富了 BaseLang。在 PlusLang 的范围内，抽象类型 Data 没有进一步的细化，因此它保留了基础语言的约束。BaseLang 作为 BaseD 的子类型。按定义，PlusLang 拥有 BaseLang 的所有数据，因此也拥有其操作。

迄今为止的方法中存在一个担忧，即，由于我们将一切都基于顶层 trait，因此没有具体的东西可以实例化和直接使用。实际上，主要问题是抽象类型 Data 需要被设为某个已知的东西。例如，如果我们只是尝试通过定义一个对象来使 PlusLang 具体化

```scala
object PlusLang extends PlusLang {
  val n1: Data = new NumD(1)
}
```

错误是不可避免的

```
found   : NumD
required: Data
val n1: Data = new NumD(1)
              ^
one error found
```

为了纠正这种情况，我们将 Data 设为等于 BaseD

```scala
object PlusLang extends PlusLang {
  type Data = BaseD
  val n1: Data = new NumD(1)
}
```

现在我们可以毫无问题地使用新创建的对象。之前拯救我们的只是我们给 n1 的有意类型。事实上，如果我们尝试在没有 n1 不可变值的情况下编译

```scala
object PlusLang extends PlusLang
```

编译器不会给出任何警告或错误，但不幸的是，我们已使该对象对于我们的目的来说无法使用。原因正是类型 Data 未被赋予已知值（在此例中为 BaseD）。与解释器的一次会话进一步说明了这一点：

```scala
scala> import PlusLang._
scala> val (n1, n2) = (new NumD(1), new NumD(2))
scala> val n3 = new PlusD(n1, n2)
<console>:8: error: type mismatch;
 found   : NumD
 required: Data
 val n3 = new PlusD(n1, n2)
         ^
<console>:8: error: type mismatch;
 found   : NumD
 required: Data
 val n3 = new PlusD(n1, n2)
         ^
```

因此，教训是我们不能忘记修复数据类型。

### 添加新操作

下一步是引入一个新操作。由于操作内置于数据类型中，我们将不得不创建一种新语言，其基础类型包含新操作。此外，我们必须用新操作“修补”基础语言中已定义的类型：

```scala
trait ReprLang extends BaseLang {
  type Data <: BaseD
}

trait BaseD extends super.BaseD {
  def repr: String
}

class NumD(value: Int) extends super.NumD(value) with BaseD {
  def repr = value.toString
}
```

我们已显式声明 BaseD 扩展 super.BaseD。原因是，在 Scala 中，新定义只是遮蔽之前的定义，而重写不是默认选项。为此，在 ReprPlusLang 中需要 super 限定符来访问 BaseLang 中同名的 trait BaseD。除此之外，丰富的 BaseD 包含新的 repr 操作，NumD 也是如此。

定义新操作后，我们可以混合多种语言以创建所需功能的变体。例如，如果我们需要一种同时支持 repr 操作和 PlusD 数据的语言，可以混合 PlusLang 和 ReprLang：

```scala
trait ReprPlusLang extends PlusLang with ReprLang {
    class PlusD(a: Data, b: Data) extends super.PlusD(a, b)
        with BaseD {
        def repr = a.repr + " + " + b.repr
    }
}
```

然后立即使用它

```scala
object FixedReprPlusLang extends ReprPlusLang {
    type Data = BaseD

    val n1: Data = new NumD(10)
    val n2: Data = new NumD(13)
    val n3: Data = new PlusD(n1, n2)
}
...
scala> println(FixedReprPlusLang.n3.repr)
res0: String = 10 + 13
```

在 ReprPlusLang 内部，Data 类型指的是 ReprLang 的 trait BaseD，因此参数 a 和 b 已经包含 repr 方法。

### 练习 12.5

迄今为止，我们的操作返回原始类型，例如 Int 和 String。设计一个非破坏性的 negate 操作，其签名如下

```scala
def negate: Data
```

其中 Data 是先前使用的抽象类型。请注意，要求是 negate 不仅返回一个 Int，而是返回我们小型语言的一个表达式。例如，NumD 实例预期返回另一个 NumD 实例，其底层 Int 值被取反。

## 12.8 带抽象类型的以操作为中心的分解

我们现在转向双重方法，再次利用基于 trait 的表达式语言中的抽象类型成员，这些语言被扩展以提供额外功能。我们的基础语言在图 12.6 中定义。扩展

```scala
trait BaseLang {
  type Operation <: BaseOp
  trait BaseE {
    def perform(op: Operation)
  }
  trait BaseOp {
    def computeNum(data: NumB)
  }
  class NumB(val value: Int) extends BaseE {
    def perform(op: Operation) {
      op.computeNum(this)
    }
  }
  class EvalOp extends BaseOp {
    this: Operation =>
    var result: Option[Int] = None
    def apply(data: BaseE) = {
      data.perform(this) // this is Operation
      result.get
    }
    def computeNum(data: NumB) {
      this.result = Some(data.value)
    }
  }
  def newEvalOp(): EvalOp with Operation
  object eval {
    def apply(data: BaseE) = newEvalOp()(data)
  }
}
```

图 12.6 带抽象类型成员的以操作为中心的 ExP 分解的基础语言。

