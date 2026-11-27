

![](img/3a80436c6ed064d58442279abe2557c6_153_0.png)

图 6—Any and Nothing

作为列表的输入参数。如你所料，你也可以对集合和映射使用相同的技术，不过顺序不会被保证。

```scala
val hobbits = Set("frodo", "samwise", "pippin")
hobbits: scala.collection.immutable.Set[java.lang.String] =
Set(frodo, samwise, pippin)
```

```scala
scala> hobbits.foreach(hobbit => println(hobbit))
frodo
samwise
pippin
```

```scala
scala> val hobbits = Map("frodo" -> "hobbit",
| "samwise" -> "hobbit", "pippin" -> "hobbit")
hobbits: scala.collection.immutable.Map[java.lang.String,java.lang.String] =
Map(frodo -> hobbit, samwise -> hobbit, pippin -> hobbit)
```

```scala
scala> hobbits.foreach(hobbit => println(hobbit))
(frodo,hobbit)
(samwise,hobbit)
(pippin,hobbit)
```

当然，映射会返回元组而不是元素。如你所记得，你可以这样访问元组的任一端：

```scala
scala> hobbits.foreach(hobbit => println(hobbit._1))
frodo
samwise
pippin
```

```scala
scala> hobbits.foreach(hobbit => println(hobbit._2))
hobbit
hobbit
hobbit
```

有了这些匿名函数，你可以做的远不止遍历。我将带你了解一些基础知识，然后介绍Scala将函数与集合结合使用的其他几种有趣方式。

## 更多列表方法

我将稍作偏离，介绍List上的几个更多方法。这些基本方法提供了你手动遍历或递归处理列表所需的功能。首先，以下是用于测试空状态或检查大小的方法：

```scala
scala> list
res23: List[java.lang.String] = List(frodo, samwise, pippin)
```

```scala
scala> list.isEmpty
res24: Boolean = false
```

```scala
scala> Nil.isEmpty
res25: Boolean = true
```

```scala
scala> list.length
res27: Int = 3
```

```scala
scala> list.size
res28: Int = 3
```

请注意，你可以使用length和size来检查列表的大小。另外，请记住Nil的实现是一个空列表。与Prolog一样，能够获取列表的头和尾以进行递归是很有用的。

```scala
scala> list.head
res34: java.lang.String = frodo
```

```scala
scala> list.tail
res35: List[java.lang.String] = List(samwise, pippin)
```

```scala
scala> list.last
res36: java.lang.String = pippin
```

```scala
scala> list.init
res37: List[java.lang.String] = List(frodo, samwise)
```

这里有个惊喜。你可以使用head和tail先递归头部，或者使用last和init先递归尾部。我们稍后会再深入递归。让我们用几个有趣的便捷方法来总结基础内容：

```scala
scala> list.reverse
res29: List[java.lang.String] = List(pippin, samwise, frodo)
```

```scala
scala> list.drop(1)
res30: List[java.lang.String] = List(samwise, pippin)
```

```scala
scala> list
res31: List[java.lang.String] = List(frodo, samwise, pippin)
```

```scala
scala> list.drop(2)
res32: List[java.lang.String] = List(pippin)
```

这些方法的作用大致如你所料。reverse返回顺序颠倒的列表，drop(n)返回移除前n个元素后的列表，且不修改原始列表。

## count、map、filter和其他方法

与Ruby一样，Scala有许多其他以各种方式操作列表的函数。你可以根据给定条件筛选列表，使用任何你想要的标准对列表进行排序，使用每个元素作为输入创建其他列表，并创建聚合值：

```scala
scala> val words = List("peg", "al", "bud", "kelly")
words: List[java.lang.String] = List(peg, al, bud, kelly)
```

```scala
scala> words.count(word => word.size > 2)
res43: Int = 3
```

```scala
scala> words.filter(word => word.size > 2)
res44: List[java.lang.String] = List(peg, bud, kelly)
```

```scala
scala> words.map(word => word.size)
res45: List[Int] = List(3, 2, 3, 5)
```

```scala
scala> words.forall(word => word.size > 1)
res46: Boolean = true
```

```scala
scala> words.exists(word => word.size > 4)
res47: Boolean = true
```

```scala
scala> words.exists(word => word.size > 5)
res48: Boolean = false
```

我们从一个Scala列表开始。然后，我们统计所有长度大于两的单词。count方法会调用代码块word => word.size > 2，对列表中的每个元素求值word.size > 2。count方法统计所有为真的表达式。

同样，words.filter(word => word.size > 2)返回所有长度大于两的单词列表，类似于Ruby的select。使用相同的模式，map构建列表中所有单词长度的列表，如果代码块对集合中所有项目都返回true，则forall返回true；如果代码块对集合中任何项目返回true，则exists返回true。

有时，你可以使用代码块来泛化一个功能，使其更强大。例如，你可能希望以传统方式排序：

```scala
scala> words.sort((s, t) => s.charAt(0).toLowerCase < t.charAt(0).toLowerCase)
res49: List[java.lang.String] = List(al, bud, kelly, peg)
```

这段代码使用一个接受两个参数s和t的代码块。使用sort，你可以以任何方式比较这两个参数。在前面的代码中，我们将字符转换为小写并进行比较。这将产生不区分大小写的搜索。我们也可以使用相同的方法按单词长度对列表进行排序：

```scala
scala> words.sort((s, t) => s.size < t.size)
res50: List[java.lang.String] = List(al, bud, peg, kelly)
```

通过使用代码块，我们可以根据任何想要的策略进行排序。让我们来看一个更复杂的示例，foldLeft。

## foldLeft

Scala中的foldLeft方法很像Ruby中的inject方法。你需要提供一个初始值和一个代码块。foldLeft会将数组的每个元素和另一个值传递给代码块。第二个值要么是

3. 在2.8.0版本中，sort已弃用。请改用sortWith。

4. 在2.8.0版本中，toLowerCase已弃用。请改用toLower。

5. 在2.8.0版本中，sort已弃用。请改用sortWith。

初始值（第一次调用时）或代码块的结果（后续调用时）。该方法有两个版本。第一个版本`/:`是一个运算符，形式为initialValue /: codeBlock。以下是该方法的实际应用：

```scala
scala> val list = List(1, 2, 3)
list: List[Int] = List(1, 2, 3)

scala> val sum = (0 /: list) {(sum, i) => sum + i}
sum: Int = 6
```

我们之前为Ruby演示过这个序列，但再看一遍可能对你有帮助。它的工作原理如下：

- 我们使用一个值和一个代码块调用该运算符。代码块接受两个参数sum和i。
- 最初，/:获取初始值0和列表的第一个元素1，并将它们传递给代码块。sum为0，i为1，0 + 1的结果为1。
- 接下来，/:获取代码块返回的结果1，并将其作为sum重新折叠回计算中。因此，sum为1；i是列表的下一个元素，即2；代码块的结果为3。
- 最后，/:获取代码块返回的结果3，并将其作为sum重新折叠回计算中。因此，sum为3；i是列表的下一个元素，即3；sum + i为6。

foldLeft的另一个版本的语法对你来说可能会显得奇怪。它使用一种称为柯里化的概念。函数式语言使用柯里化将具有多个参数的函数转换为多个具有各自参数列表的函数。我们将在第8章Haskell（第261页）中看到更多柯里化。只需理解，底层发生的是函数的组合，而不是单个函数。尽管机制和语法不同，结果完全相同：

```scala
scala> val list = List(1, 2, 3)
list: List[Int] = List(1, 2, 3)

scala> list.foldLeft(0)((sum, value) => sum + value)
res54: Int = 6
```

请注意，函数调用list.foldLeft(0)((sum, value) => sum + value)有两个参数列表。这就是我之前提到的柯里化概念。你将在本书中看到这种方法的其他语言版本。

