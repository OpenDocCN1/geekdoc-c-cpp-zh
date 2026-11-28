

case Nil => e
case x::xs => f(x, foldL(f)(e)(xs))
}

请注意，虽然我们使用列表，但此定义适用于任何其他同构数据结构。此外，此函数的作用与 foldr 运算符完全相同。下一个函数是同构变换（anamorphism）的典型示例：

```
def unfoldLa[α,β](f: β => Option[Tuple2[α,β]])
    (u: β):List[α] =
  f(u) match {
    case None => Nil
    case Some((x,v)) => x::(unfoldLa(f)(v))
  }
```

此函数也可以写作如下形式：

```
def unfoldL[α,β](p: β => Boolean)
    (f: β => α)(g: β => β)
    (b: β):List[α] =
  if (p(b))
    Nil
  else
    (f(b))::(unfoldL(p)(f)(g)(g(b)))
```

## 练习 3.17 使用 unfoldLa 给出 unfoldL 的定义。

让我们先看一个展示这些函数威力的示例。以下函数为列表实现了插入排序算法：

```
def isort[α](l: List[α])
    (implicit orderer: α => Ordered[α]): List[α] =
  foldL(insert[α])(Nil)(l)
```

函数 insert 的定义如下：

```
def insert[α](y: α, xs: List[α])
    (implicit orderer: α => Ordered[α]):List[α] =
  xs match {
    case Nil => List(y)
    case x::xss => if (y < x)
      y::x::xss
    else
      x::(insert(y,xss))
  }
```

隐式参数用于描述 α 的排序方式。因此，以下命令会给出预期结果，因为对于许多简单类型都有预定义的 orderer 方法：

```
val L = List(3,9,5,7,4,1,2,6)
val L2 = isort[Int](L)
```

执行这两个命令后，列表 L2 将包含列表 L 按升序排列的元素。作为第二个示例，让我们看看如何实现冒泡排序。首先，我们需要定义以下函数：

```
def step[α](x: α, y: Option[Tuple2[α,List[α]]])
    (implicit orderer: α => Ordered[α]) :
    Option[Tuple2[α,List[α]]] =
    y match {
      case None => Some((x,Nil))
      case Some((z,zs)) => if (x < z)
        Some(x,z::zs)
      else
        Some((z,x::zs))
    }
```

函数 bubble 用于将元素放置在正确的位置：

```
def bubble[α](l: List[α])
    (implicit orderer: α => Ordered[α]) :
    Option[Tuple2[α,List[α]]] =
    foldL(step[α])(None)(l)
```

函数 bsort 可用于使用冒泡排序算法对列表进行排序：

```
def bsort[α](l: List[α])
    (implicit orderer: α => Ordered[α]) : List[α] =
    unfoldL(bubble[α])(l)
```

以下命令创建一个新列表，其中包含使用冒泡排序对列表 L 排序后的元素：

```
var L3 = bsort[Int](L)
```

如上所述，如果我们组合 fold 和 unfold 函数，就会得到一个同构变换（hylomorphism）。同构变换的一个简单示例是计算某个整数 n 的阶乘的函数：

```
def fact(n: Int) =
foldL( (_ :Int) * (_ :Int) )( 1 )
( unfoldL( (_ :Int) == 0 )( id )( pred )( n ) )
```

在实际源文件中，第二行和第三行必须出现在同一物理行上，否则语言处理器会“发现”错误。此外，函数 id 返回其参数，函数 pred 如果参数等于零则返回其参数，如果大于零则返回其参数减一。

## 练习 3.18 使用函数 fact 计算 5 的阶乘。

我们可以使用类似于列表的数据结构来对自然数进行编码。事实上，我们将按照朱塞佩·佩亚诺（Giuseppe Peano）定义的佩亚诺算术来对数字进行编码。在这种算术中，所有数字都用常数零和后继函数来表示。因此，1 是零的后继，2 是 1 的后继或零的后继的后继。为了完成我们的任务，我们需要编写相应的 fold 和 unfold 函数。但与为每个不同的数据结构编写此类函数相比，可以编写一个可用于任何可能情况的折叠函数和一个展开函数。这就是数据泛型编程的精髓。在进入真正的通用解决方案之前，让我们看看如何对自然数进行编码以及如何编写相应的 fold 函数。我们从数据类型定义开始：

```
trait Nat
object Zero extends Nat {
override def toString = "Zero"
}
case class S(n:Nat) extends Nat
```

例如，数字 3 可以编码为 S(S(S(Zero)))。以下函数是自然数的 fold 函数：

```
def foldN[α](z : α)(s: α => α)(n: Nat): α =
n match {
case Zero => z
case S(a) => s(foldN(z)(s)(a))
}
```

## 练习 3.19 定义一个简单的函数 succ，它接受一个自然数并返回其后继。

现在我们可以按如下方式定义自然数的加法：

```
def add(n: Nat, m: Nat): Nat = foldN[Nat](n)(succ)(m)
```

例如，以下代码

```
var w1 = S(S(S(Zero)))
var w2 = S(S(S(S(Zero))))
println(add(w1, w2))
```

将打印 S(S(S(S(S(S(Zero))))))。虽然为自然数的 unfold 函数实现两个读取器很简单，但我们将实现这两个函数作为读者的练习。

很明显，fold 函数的两个版本非常相似（因为它们是 unfold 函数的相应形式）。事实上，可以说它们几乎相同，因此，人们不禁要问是否可以编写非常通用的 fold 和 unfold 函数，适用于任何类型的相关数据类型。这一及其他类似想法类似于高阶多态。显然，存在不同形式的多态。在简单类型论中，可以使用类型构造子（如 →（用于函数）、×（用于元组）等）从原子类型（例如，Int 是原子类型）构建类型。在一阶多态类型论中，也可以使用类型变量 α、β、γ... 来构建类型。在二阶多态类型论中，可以抽象类型变量，如以下函数定义所示：

```
def id[α](x : α) = x
```

在高阶多态类型论中，可以创建种的函数和元组。从数学上讲，可以说如果类型是集合，那么种就是这些集合的一个范畴，而各种高阶类型的（构造子）是这个范畴中的内函子（有关范畴是什么的解释，请参见第 3.13 节）。更简单地说，如果类型是集合，那么所有这些类型的集合就是一个种。如果我们将所有这些类型视为集合的元素，然后定义一个从这个集合到其自身的“函数”（例如，取反或两个整数相加分别是从整数或整数对到整数的函数），那么我们实际上就在定义一个高阶类型。虽然可以构建种的集合，但从实际角度来看，这是没有人考虑过的事情。

虽然 Scala 不直接支持种，但 Adrian Moors、Frank Piessens 和 Wouter Joosen 是最早描述 Scala 中数据泛型编程库的人 [55]。事实上，他们将一个用 Haskell 编写的库翻译成了 Scala。毫不奇怪，生成的库在精神上更符合面向对象编程的哲学，而非函数式编程。尽管如此，后来 Bruno Oliveira 和 Jeremy Gibbons 提出了一个版本的

```
def id[α](x: α) = x

case class Fix[F[_], α](out: F[α, Fix[F, α]])

trait BiFunctor[F[_, _]] {
  def bimap[α, β, γ, δ] :
    (α => β) => (γ => δ) => F[α, γ] => F[β, δ]

  def fmap2[α, β, γ] : (β => γ) => F[α, β] => F[α, γ] =
    bimap[id(α)]
}

def cata[α, β, F[_, _]] (f : F[α, β] => β)
  (t : Fix[F, α])
  (implicit ft : BiFunctor[F]) : β =
    f(ft.fmap2(cata[α, β, F](x) ∘ t.out))

def ana[α, β, F[_, _]] (f : β => F[α, β])
  (x : β) :
  (implicit ft : BiFunctor[F]) : Fix[F, α] =
    Fix[F, α](ft.fmap2(ana[α, β, F](f))(f(x)))

def hylo[α, β, γ, F[_, _]] (f : α => F[γ, α])
  (g : F[β, γ] => β)
  (x : α) :
  (implicit ft : BiFunctor[F]) : β =
    g(ft.fmap2(hylo[α, β, γ, F](f) ∘ g)(x))

def build[α, F[_, _]] (f : def apply[β] : (F[α, β] => β) => β) =
    f.apply[Fix[F, α]]
```

### 图 3.9 Scala 中数据泛型编程的一个“库”

读者应注意，由于 Scala 不支持高阶类型，因此通过将方法封装在对象中对其进行了编码。

图 3.10 展示了如何使用此库对列表进行编码。列表的形状由 case 类层次结构描述。对象 biList 定义了一个处理列表结构的方法。以下函数可用于对列表元素求和：

