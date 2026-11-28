

## 10.5 布尔逻辑

使用我们这个小型库提供的功能，可以轻松定义匹配查询，例如匹配所有 `.scala` 文件。但如果我们想要表达更复杂的场景，比如下面这些，该怎么办？

- 匹配 .scala 或 .jar 文件。
- 匹配名称不以 Test 开头的 .scala 文件。

本质上，我们要求的是可组合的匹配。显然，出现的模式是布尔表达式，这种模式在编程中无处不在。因此，我们需要在匹配层面提供对布尔表达式的支持，这意味着要扩展 `Matcher[T]`。

到目前为止，`Matcher[T]` 只有一个方法，即 `matches`。新定义如图 10.6 所示。请注意我们如何通过 `outer =>` 构造使用显式自我声明。这样做的原因是，能够从由方法 `&&` 和 `||` 即时创建的新 `Matcher` 实例内部，清晰且无歧义地引用封闭的 `Matcher` 实例。显然，方法 `&&` 是布尔 AND 运算符，方法 `||` 是布尔 OR 运算符。特殊语法 `unary_!` 是为了正确地告诉 Scala 编译器我们想要一个一元运算符，因为方法 `!` 表示布尔 NOT。与 `!` 相反，我们说 `&&` 和 `||` 都是二元运算符。

```scala
package scalabook.file.matcher

trait Matcher[T] { outer =>
  def matches(t: T): Boolean

  def &&(other: Matcher[T]) = new Matcher[T] {
    def matches(t: T) =
      outer.matches(t) && other.matches(t)
  }

  def ||(other: Matcher[T]) = new Matcher[T] {
    def matches(t: T) =
      outer.matches(t) || other.matches(t)
  }

  def unary_! = new Matcher[T] {
    def matches(t: T) = !outer.matches(t)
  }
}
```

图 10.6 扩展的匹配器定义，提供对布尔组合的支持。

现在，让我们开始回答本节开头提出的场景。有了新工具，编程看起来越来越像是一种乐趣。首先，当前文件夹下所有的 .scala 或 .jar 文件怎么样？

```scala
scala> cwd * ("*.scala" || "*.jar")
res6: Iterable[scalabook.file.NativeFile] =
  Array(./test-1.jar, ./test-2.jar, ./test.scala)
```

其次，我们是否有任何名称不以 test 开头的 .scala 文件？

```scala
scala> cwd * ("*.scala" && !"test*")
res7: Iterable[scalabook.file.NativeFile] = Array()
```

答案是否定的。

如果我们知道通常会处理特定类型的文件，那么以 Scala vals 形式提供的几个助记符快捷方式会很方便：

```scala
scala> val WithScalaExtension: FileMatcher = "*.scala"
WithScalaExtension: VFileWithStar.FileMatcher = *.scala

scala> val WithJarExtension: FileMatcher = "*.jar"
WithJarExtension: VFileWithStar.FileMatcher = *.jar

scala> cwd * (WithScalaExtension || WithJarExtension)
res8: Iterable[scalabook.file.NativeFile] =
  Array(./test-1.jar, ./test-2.jar, ./test.scala)
```

这里的手动类型注解是为了帮助编译器选择从 String 到文件通用 Matcher 类型的隐式转换，这正是 FileMatcher 所代表的含义。我们通过已导入作用域的 VFileWithStar 知道，唯一的此类隐式转换是 glob2Matcher。

### 10.5.1 减少冗余

快速查看图 10.6 就会发现，两个二元运算符的定义中存在一些冗余。确实，它们的结构完全相同，唯一的区别在于使用了 Scala 内置运算符 && 和 ||。可以轻松抽象掉这种共同结构，从而得到更紧凑、更赏心悦目的定义，如图 10.7 所示。

```scala
package scalabook.file.matcher

trait Matcher[T] { outer =>
  def matches(t: T): Boolean

  def binop(other: Matcher[T],
            op: (Boolean, Boolean) => Boolean) =
    new Matcher[T] {
      def matches(t: T) =
        op(outer.matches(t), other.matches(t))
    }

  def &&(other: Matcher[T]) = binop(other, _ && _)

  def ||(other: Matcher[T]) = binop(other, _ || _)

  def unary_! = new Matcher[T] {
    def matches(t: T) = !outer.matches(t)
  }
}
```

图 10.7 匹配器的替代、更简洁的定义。

事实上，这种情况有助于我们朝着更面向对象-函数式的路径迈出一小步。我们拥有的是对象，希望通过它们的布尔组合将其视为值。面向对象特性（匹配器是类的实例）和函数式特性（可组合的布尔值）在设计上如此精巧地交织在一起，以至于沿着同一条面向对象-函数式轨道的实现似乎是不可避免的。

然而，实现在这方面的成功程度并不容易轻易断定。诚然，我们正处于面向对象-函数式时代的开端，随着我们的经验以及积累的研究和创造性思维不断增长，我们将能够更准确地判断。至少，经过验证的面向对象-函数式模式会出现。请注意，面向对象设计模式花了很多年才被明确识别为如此，并在企业计算周期中得到遵循。

回到手头的问题和图 10.7，二元布尔关系的共同结构由方法 binop 抽象出来。`_ && _` 和 `_ || _` 表达式的简洁性很有吸引力，尽管有人可能会认为，从实际角度来看，我们并没有获得太多，因为只有两个关系利用了新语法。

问题 10.3 你能明确给出 `_ && _` 偏函数的类型吗？

练习 10.3 目前，图 10.7 仅为 && 和 || 利用了 binop 定义。请借助 binop 设计一个一元 ! 的实现。

练习 10.4 既然这种方法的函数式特性已经显现，人们可能会想直接在我们的类型层次结构中对其进行编码。由于 Matcher[T] 基本上通过其 matches 方法，将类型 T 的值作为输入并输出类型 Boolean 的值，因此可以将 Matcher[T] 定义为

```scala
trait Matcher[T] extends (T => Boolean)
```

这等同于

```scala
trait Matcher[T] extends Function1[T, Boolean]
```

探索这种建模方式。

## 10.6 层次结构中的任意层级

回顾图 10.4 以及从那时起的实现，我们观察到我们尚未突破一层文件夹的限制。我们的匹配始终只在层次结构中向下一层文件夹，而不会更深，而这一限制正是 VFileWithStar 的星号（*）运算符所做的。我们为 VFileWithStar 增加了一个双星号（**）运算符，它会下降到层次结构的所有层级并返回匹配的文件：

```scala
// continued
class VFileWithStar[T <: VFile[T]](file: T) {
  def **(matcher: FileMatcher): Iterable[T] = {
    def deep(f: T): Iterable[T] =
      f.children ++ f.children.flatMap(deep(_))

    deep(file) filter matcher.matches
  }
}
```

主要工作由方法 deep 完成。它负责遍历所有层级的层次结构，这是通过利用 flatMap 实现的。flatMap 背后的想法是收集所有结果，并将它们展平到一个类似原始结构的容器中。因此，对于每个文件，我们获取其子项，然后对它们递归获取子项并连接结果。其余工作，即返回展平的文件 Iterable，是在 flatMap 内部完成的。

不过，上述方法有一个问题。请注意，根据 ** 的最后一行，我们先收集所有文件，然后再进行过滤。对于包含大量文件和文件夹的目录结构，这会非常耗费内存，浪费那些随后会被过滤掉的资源。以牺牲清晰度为代价，我们可能可以修补代码，在遍历操作过程中更早地进行更具选择性的处理。

练习 10.5 实现上述功能，以节省内存资源。提示：你必须小心不要过早拒绝文件夹，因此需要对它们进行一些特殊处理。使用 scala.Stream 是否有利，以便构建的列表是惰性的？探索有无流的可能替代方案。

