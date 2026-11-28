

```
case BinOp("+", BinOp("*", Num(n), e),
           BinOp("*", Num(m), e)) =>
  BinOp("*", Num(n+m), simplify(e))
...
case BinOp("+", BinOp("-", _, Num(2)),
           BinOp("-", Fun("cos", _), Num(2)) => 1
...
case BinOp(op, L, R) => BinOp(op, simplify(L),
                            simplify(R))
}
```

### 练习 13.5 完成上述代码。

## 13.5.3 表达式的美化打印

虽然表达式 BinOp(*,Num(2.0),x) 比表达式

```
BinOp(+,BinOp(*,Num(2.0),x),Num(0.0))
```

更易读，但我们确信读者更希望在计算机屏幕上看到类似 2*x 的内容。因此，定义一个美化打印表达式的函数几乎是必不可少的。编写美化打印程序的最简单方法是为每种表达式类型生成字符串表示，并在某些情况下用括号括起子表达式：

```
def pretty_printer1(e: Expr) = e match {
  case Chi        => "x"
  case Num(n)     => n.toString
  case UnOp(op, e) => op + "(" + pretty(e) + ")"
  case BinOp(op, a, b) => "(" + pretty(a) + ")" +
                      op + " (" + pretty + ")"
  case Fun(name, e) => name + "(" + pretty(e) + ")"
}
```

让我们测试一下我们的美化打印程序。字符串 x * (2 + x) 将由以下表达式表示：

```
BinOp("*", Chi, BinOp("+", Num(2), Chi))
```

将此表达式输入刚刚定义的函数，我们将得到以下字符串，该字符串将被 pretty 转换为

```
(x) * ((2.0) + (x))
```

不幸的是，这一点也不美观！对于复杂表达式，结果将充斥着括号。解决这个问题的一种方法是考虑所涉及的各种运算符的优先级。首先，让我们定义一个计算各种运算符优先级的函数：

```
def binPrec(op: String) =
  op match {
    case "+" => 1
    case "-" => 1
    case "*" => 2
    case "/" => 2
    case "%" => 3
    case _ => error("Unknown binary operator: " + op)
  }
```

显而易见，返回值越大，运算符的优先级越高。一元运算符单独处理：

```
def unPrec = 4
```

现在可以使用这些函数来计算表达式的优先级，该优先级等于表达式运算符的优先级。但是，由于变量、函数和数字不涉及运算符，我们假设这些符号的行为类似于一元运算符。因此，我们的函数应定义如下：

```
def precedence(e: Expr) =
  e match {
    case BinOp(op, _, _) => binPrec(op)
    case _ => unPrec
  }
```

接下来，我们需要使用这些函数来决定在打印时是否必须将子表达式括在括号内。想法非常简单——我们计算子表达式的优先级，如果其优先级小于运算符的优先级，则将子表达式括在括号内。以下函数为二元运算符实现了这一想法：

```
def combineBinary(op: String, a: Expr, b: Expr) = {
  val aPrec = precedence(a)
  val bPrec = precedence(b)
  val opPrec = binPrec(op)
  var aStr = pretty_printer(a)
  var bStr = pretty_printer(b)
  if (aPrec < opPrec)
    aStr = "(" + aStr + ")"
  if (bPrec < opPrec)
    bStr = "(" + bStr + ")"
  aStr + " " + op + " " + bStr
}
```

以下函数为一元运算符实现了相同的想法：

```
def combineUnary(op: String, e: Expr) = {
  val eStr = pretty(e)
  op +
  if (precedence(e) < unPrec)
    "(" + eStr + ")"
  else
    eStr
}
```

现在，定义函数 pretty_printer 很简单：

```
def pretty_printer(e: Expr) =
  e match {
    case Num(x) => x.toString
    case Chi => "x"
    case BinOp(o,l,r) => combineBinary(o,l,r)
    case UnOp(o,u) => combineUnary(o,u)
    case Fun(n,e) => n + "(" + pretty_printer(e) + ")"
  }
```

读者可能已经注意到，我们通过将任务分解为更小的子任务并先解决子任务来解决美化打印问题。完整的解决方案然后是较小解决方案的综合。可以说，这是分治编程方法论的典型示例。

### 练习 13.6 修改表达式的定义，使每种表达式类型定义其优先级。例如，可以重新定义 Expr 如下：

```
sealed abstract class Expr {
  def precedence: Int
}
```

## 13.6 综合运用

既然我们已经解决了所有相关的子问题（我们假设读者已经构建了练习 13.2 的解析器），我们可以继续完成我们的编程项目。同样，我们需要使用一些标准 Java 类来处理输入：

```
// Expr class hierarchy
// Parser and function definitions
import java.io.BufferedReader, InputStreamReader
val input = new BufferedReader(
  new InputStreamReader(System.in))
var line = input.readLine
while(line != null) {
  var result = SymbComp.parseAll(SymbComp.expr, line)
  if ( result.successful ) {
    var parseTree = result.get
    var der = simplify(D(parseTree))
    println(pretty_print(der))
  }
  line = input.readLine
}
```

字段 System.in 是类 java.io.InputStream 的实例，对应于标准输入。InputStreamReader 是从字节流到字符流的一种方式：它读取字节并使用指定的字符集（默认情况下为 Unicode 字符集）将其解码为字符。最后，BufferedReader 可以从字符输入流读取文本，同时能够缓冲输入，以便高效地读取字符和整行。

### 练习 13.7 使用以下惯用法处理输入：

```
import scala.io._
import java.lang._
for (line <- Source.fromInputStream(System.in).getLines) {
  Process input
}
```

方法 fromInputStream 从类 java.io.InputStream 的实例创建一个迭代器。

## 13.7 多变量函数

假设我们想要扩展我们的系统，以便能够计算偏导数。首先，我们需要用更灵活的东西替换 `Chi` 的定义。特别是，我们需要定义一个可参数化的类，如下所示：

```
abstract class Expr
case class Var(name: String) extends Expr
. . . . . . . . . . . . . . . . . . . . .
```

显然，我们需要重写函数 D 的定义以反映这一变化。此外，函数 D 需要有一个第二个参数，该参数将对应于它对其第一个参数求导的变量。代码中的最后一个更改涉及类 Var 的处理。一般来说，如果 x 和 y 是独立变量，那么 y 对 x 的偏导数为零，x 对 x 的偏导数等于一，或者更简洁地说

\(\frac{\partial y}{\partial x} = 0 \text{ and } \frac{\partial x}{\partial x} = 1.\)

以下骨架代码展示了我们如何实施上述更改。

```
def D(g: Expr, x: String) : Expr = g match {
  case Num(_) => Num(0)
  case Var(y) => if y==x then Num(1) else Num(0)
  case UnOp("-", u) => UnOp("-", D(u,x))
  case BinOp("+", u, v) => BinOp("+", D(u,x), D(v,x))
  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
  case _ => print("Can't handle this function!\n")
}
```

### 练习 13.8 实现前一个函数定义中缺失的情况。

如果我们想要先对 x 然后对 y 计算某个函数 f(x,y) 的偏导数，我们需要使用类似以下的表达式：

```
D( D( F, "x" ), "y" )
```

## 13.8 总结与进一步阅读

在本章中，我们使用 Scala 的功能来设计和实现一个简单的代数系统。采用的求导方法很简单，可能对一些读者来说相当熟悉。事实上，在教授 Prolog 和/或函数式编程语言的编程课程中，通常以这种方式进行。

符号计算是一个独立的领域。数学家们已经找到了以符号和数值方式对函数求导的特别优美的方法，其中一种方法基于双数。双数类似于复数，即 $(a, b) = a + bd$，区别在于双单位 $d$（虚数单位 $i$ 的类比）具有属性 $d^2 = 0$，而不是通常的属性 $i^2 = -1$。双数的基本算术如下：

```
$(a_1, b_1) + (a_2, b_2) = (a_1 + a_2, b_1 + b_2)$
$(a_1, b_1) - (a_2, b_2) = (a_1 - a_2, b_1 - b_2)$
$(a_1, b_1) * (a_2, b_2) = (a_1 a_2, a_1 b_2 + b_1 a_2)$
$(a_1, b_1) / (a_2, b_2) = \left( \frac{a_1}{a_2}, \frac{a_1 b_2 - b_1 a_2}{a_2^2} \right)$.
```

$d^2 = 0$ 这一事实意味着 $d'' = 0, \forall n > 1$，因此在 $f(x + d)$ 的泰勒级数展开中，其中 $f$ 是一个函数，无穷多项无法幸存，从而留下 $f(x + d) = f(x) + f'(x)d$，其中 $f'(x)$ 是 $f$ 对 $x$ 的导数，即 $df/dx$。这是一个显著的属性：这意味着仅通过代数，我们就可以计算函数的导数！

### 练习 13.9 在 Scala 中定义双数并实现如上定义的算术。然后编写一个多项式求导算法，考虑上述属性。任何多项式的 Maclaurin 级数都是多项式本身，因此我们可以符号地生成其导数。

我们的主要符号操作集中在求导上，但人们可能期望计算机代数系统也能处理积分。不幸的是，与精确的求导规则相反，积分并不享有如此通用的处理。尽管如此，可以精确积分的已知函数集并不小。

符号操作的领域非常广阔。读者欢迎查阅该领域的任何通用教科书以获取更多详细信息（例如，参见 [29]）。此外，我们推荐已故曼努埃尔·布龙斯坦对符号积分领域的出色概述 [10]。

