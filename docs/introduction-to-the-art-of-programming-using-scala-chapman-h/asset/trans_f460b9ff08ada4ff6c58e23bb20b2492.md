

```scala
scala> res3(-10)
res6: Boolean = true
```

对集合进行此类操作不会返回特定位置的值。相反，它返回一个布尔值，告诉你指定的值是否在集合中。如果集合包含非 Int 类型的值，这同样适用。请参考以下示例。

```scala
scala> val strSet = Set("Mark","Jason","Kevin")
strSet: scala.collection.immutable.Set[java.lang.String] = Set(Mark, Jason, Kevin)
```

```scala
scala> strSet("Jason")
res7: Boolean = true
```

```scala
scala> strSet("Bill")
res8: Boolean = false
```

在这个示例中，集合包含字符串，"索引"是通过传入字符串来完成的。无论哪种情况，含义都是一样的。如果传入的参数在集合中，则返回值为 true，否则为 false。要了解这种工作原理，请查看 Scala API 中 Set 的某个版本。它们都有一个名为 A 的类型参数，并定义了以下方法。

```scala
def apply(elem: A): Boolean
```

请记住，apply 是一种特殊方法，当对象使用函数调用表示法时会被调用。因此，Scala 中的 f(5) 会被展开为 f.apply(5)。这里的 apply 接受一个参数 elem，其类型必须为 A。这是集合整体的类型，因此你必须传入集合所包含类型的对象。该方法随后会返回一个布尔值，告诉你该值是否在集合中。

## 20.2.1 遍历集合

除了之前用于 Set 和序列的标准高阶方法（如 map、filter 和 foreach）之外，Set 类型也非常适合与 for 循环一起使用。

```scala
scala> for(v <- res3) println(v)
1
2
-10
3
4
```

事实上，你不能真正使用 while 循环来遍历集合，因为无法按位置索引。此外，循环遍历集合值的顺序是不可预测的。它甚至不必与将集合转换为字符串以进行打印时显示的顺序相匹配。

## 20.2.2 可变与不可变

上面的示例展示了默认的不可变 Set 类型。与我们之前看到的 List 类型一样，不可变集合在创建后不会改变。当我们使用 + 运算符向集合添加元素时，会得到一个新集合，而原集合保持不变。我们可以通过调用原始集合来演示这一点。

```scala
scala> res0
res9: scala.collection.immutable.Set[Int] = Set(1, 2, 3)
```

所有已执行的操作都未以任何方式更改它。

如前所述，scala.collection.mutable 包中还有另一种 Set 类型。你可以使用完全限定名 scala.collection.mutable.Set 来访问此类型。但是，这样做不仅需要输入大量内容，还会使代码难以阅读。你可以导入 scala.collection.mutable.Set，然后将其简称为 Set。这种方法的问题是，你不再能轻松引用不可变 Set 类型。处理此问题的推荐样式是导入 scala.collection.mutable。Scala 中的包是真正嵌套的。因此，此导入将允许我们使用 mutable.Set 引用可变集合，使用 Set 引用不可变集合。

你可以对不可变集合执行的所有操作，在可变集合上也同样可用。上面我们在不可变集合上使用了 + 运算符，它在可变集合上同样适用。

```scala
scala> import scala.collection.mutable
import scala.collection.mutable
```

```scala
scala> val mset = mutable.Set(1, 2, 3)
mset: scala.collection.mutable.Set[Int] = Set(1, 2, 3)
```

```scala
scala> mset + 4
res10: scala.collection.mutable.Set[Int] = Set(1, 4, 2, 3)
```

```scala
scala> mset
res11: scala.collection.mutable.Set[Int] = Set(1, 2, 3)
```

这段代码展示了导入语句、导入后的可变集合声明，以及通过向旧集合添加元素来创建新集合的过程。仅使用 + 不会更改可变集合。可变集合与不可变版本的区别在于，它包含额外的运算符和方法。

为了演示这一点，我们将调用其中一个额外运算符。在可变集合上，我们可以使用 +=，就像对待声明为 var 的 Int 一样。

```scala
scala> mset += 4
res12: mset.type = Set(1, 4, 2, 3)
```

```scala
scala> mset
res13: scala.collection.mutable.Set[Int] = Set(1, 4, 2, 3)
```

从中可以看出，使用 += 实际上会更改原始集合。+= 不存在于不可变集合类型上。如果你尝试调用它，将会收到语法错误。可变集合上可变更集合的方法/运算符列表如下（针对 Set[A]）。

- `+= (elem : A)` - 将指定元素添加到集合中。
- `-= (elem : A)` - 从集合中移除指定元素。如果最初不存在，则不执行任何操作。
- `++=(xs : TraversableOnce[A])` - 将集合中的所有元素添加到集合中。TraversableOnce 类型是 Scala 集合中最基本的类型，因此可以与 Scala 中的任何集合一起使用。Traversable 继承自 TraversableOnce。
- `--=(xs : TraversableOnce[A])` - 从集合中移除 `xs` 中的所有元素。
- `add(elem : A) : Boolean` - 将指定元素添加到集合中。如果调用前不存在，则返回 true，否则返回 false。
- `clear():Unit` - 从集合中移除所有元素。
- `remove(elem : A) : Boolean` - 从集合中移除指定元素，如果存在可移除的元素则返回 true，否则返回 false。
- `retain(p : (A) => Boolean) : Unit` - 移除不满足谓词的所有元素。

可变集合也可以通过赋值进行更新。这基本上是我们之前使用 apply 时看到的"索引"操作的逆操作。索引是你在集合中调整的值，赋值要么为 true，要么为 false。要了解其工作原理，请参考以下示例。

```scala
scala> mset(7) = true

scala> mset(2) = false

scala> mset
res14: scala.collection.mutable.Set[Int] = Set(1, 4, 7, 3)
```

第一行将 7 添加到集合中，而第二行移除 2。之所以有效，是因为 `scala.collection.mutable.Set` 类型定义了一个如下所示的 `update` 方法。

```scala
def update(elem: A, included: Boolean): Unit
```

因此，行 `mset(7) = true` 会被展开为 `mset.update(7, true)`。

本节前面提到过，像 `map` 和 `filter` 这样的标准方法，在可变集合上的行为与在不可变集合上相同。这是非常有意为之。对于这种子类型上的相同操作，应始终具有相同的外观和显著效果。这减少了程序员犯低级错误的可能性。如果你想要变更集合，必须调用专门为此目的设计的方法。例如，你会调用 retain 而不是 filter。如果你意外地在不可变类型上尝试使用这些操作之一，代码将无法编译。如果同名操作具有不同的行为，程序员很容易引入逻辑错误，因为他/她认为对象是一种类型，而实际上是另一种类型，或者后来由程序员更改分配给变量的特定类型时会引入错误。

## 20.2.3 使用集合

为了了解 Set 类型的用途，我们将编写一个函数，用于列出文本文件中所有唯一的单词。该函数将文件名作为参数，并返回一个包含所有小写单词的 Set[String]。与任何重要的函数一样，这可以有多种实现方式。我们将大量使用 Scala 集合方法来完成。由于使用了集合方法，使用 Source 比使用 Scanner 更合理。以下是我们将使用的代码。

```scala
def uniqueWords(fileName:String):Set[String] = {
  val source = io.Source.fromFile(fileName)
  val words = source.getLines.toSeq.flatMap(_.split(" ")).

