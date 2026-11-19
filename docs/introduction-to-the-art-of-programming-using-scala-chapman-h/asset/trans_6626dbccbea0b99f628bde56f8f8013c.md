

代码顶部定义了一些用于读取信息的函数，然后读入所有数据。读取数据后，我们有数据的那些天会通过 distinct 调用去重后放入 days 中。

在遍历天数的循环中，变量 thisDay 获取正在考虑的那一天的所有乘车数据。这些数据用于构建 rides，其中包含当天我们有数据的唯一乘车记录。下一步是扩展它，得到一个名为 operatorRides 的序列，其中每个乘车记录都会复制若干次，复制次数等于该乘车记录所需的操作员数量。这是使用 flatMap 完成的，flatMap 使用一个函数，该函数返回一个由 fill 构建的适当大小的数组。

接着，另一个循环会遍历所有员工组合，其长度与所需的操作员数量匹配。选定的操作员会放入 choice 中。然后会对 operatorRides 进行排列，并检查操作员是否与该排列中的乘车记录匹配。这是使用 while 循环完成的，以便在找到任何匹配项时可以提前退出。如果找到匹配项，则会打印包含操作员名称的 choice 序列以及相关日期。

示例输入可在网站上找到。运行该程序处理示例输入的输出如下所示。该示例输入只有四个乘车记录和十名员工，但它确实展示了基本功能。

```
Fri : Mark, Amy, Madison, Kelsey, John, Jason
Fri : Mark, Amy, Madison, Kelsey, John, Kevin
Fri : Mark, Amy, Kelsey, John, Jason, Kevin
Fri : Mark, Madison, Kelsey, John, Jason, Jane
Fri : Mark, Madison, Kelsey, John, Kevin, Jane
Fri : Mark, Madison, Jason, John, Kevin, Jane
Sat : Mark, Amy, Madison, Amber, Kelsey, John, Jason, Kevin, Jane
Sat : Mark, Amy, Madison, Amber, Kelsey, John, Jason, Jim, Jane
Sat : Mark, Amy, Madison, Amber, Kelsey, John, Kevin, Jim, Jane
Sat : Mark, Amy, Madison, Kelsey, John, Jason, Kevin, Jim, Jane
Sat : Mark, Amy, Amber, Kelsey, John, Jason, Kevin, Jim, Jane
Sun : Mark, Madison, Amber, Kelsey, John, Jason, Kevin
Sun : Mark, Madison, Amber, Kelsey, John, Jason, Jim
Sun : Mark, Madison, Amber, Kelsey, John, Kevin, Jim
Sun : Mark, Madison, Kelsey, John, Jason, Kevin, Jim
Sun : Mark, Amber, Kelsey, John, Jason, Kevin, Jim
```

这个示例的一个重要方面是使用组合和排列来遍历各种可能性。我们将在第 15 章中探讨解决此类问题的更高效的替代方法。目前，这些方法使我们能够解决原本无法企及的复杂问题。

## 8.7 章末材料

### 8.7.1 问题解决方法

本章为你在编写任何给定代码行时提供了多种新的语法结构，形式为三种不同类型的循环。这些内容已添加到第 6 章中给出的内容之下。

- 1. 仅为了副作用而调用函数。

- 2. 声明某物：
  - 使用 `val` 或 `var` 声明变量。
  - 使用 `def` 声明函数。函数内部将包含可以引用上述任何规则的语句。

- 3. 为变量赋值。

- 4. 编写条件语句：
  - `if` 语句。
  - `match` 语句。

- 5. 编写循环语句：
  - 当你没有集合、不知道某事会发生多少次，也不需要将其用作表达式时，使用 `while` 循环。
  - 在可以考虑使用 `while` 循环但你知道它至少应执行一次的情况下，使用 `do-while` 循环。
  - 使用 `for` 循环遍历集合的元素或进行简单计数。

### 8.7.2 概念总结

- `while` 循环是一种前测试条件循环。它会重复循环体，直到条件检查返回 `false`。条件在循环体首次执行之前以及随后每次执行之前都会被检查。`while` 循环仅用作语句。它没有值，因此不能用作表达式。

- `do-while` 循环与 `while` 循环类似，只不过条件是在每次执行循环体后检查的。这意味着 `do-while` 循环的循环体至少会执行一次。

- 最常用的循环是 `for` 循环。Scala 的 `for` 循环是一种 for-each 循环，用于遍历集合的每个成员。它具有许多选项，赋予了它很大的灵活性和强大功能。

  - `for` 循环中的生成器由一个模式、接着是 `<-` 符号，然后是要遍历的集合组成。`<-` 符号应读作“in”。
  - 为了方便计数，有一个 `Range` 类型可以指定数值范围。方法 `to` 和 `until` 可以在数值类型上生成 `Range`。方法 `by` 可以调整步长。浮点 `Range` 需要指定步长。
  - `yield` 关键字可以放在 `for` 循环体之前，使其产生一个值，从而成为一个表达式。当 `for` 循环使用 `yield` 产生值时，它会生成一个与生成器正在遍历的集合类似的集合，其中包含循环体中表达式产生的值。
  - `for` 循环中生成器的左侧是一个模式。这允许你从集合的元素中提取值，例如元组的部分内容。此外，集合中不匹配模式的任何元素都会被跳过。
  - `if` 守卫可以放置在 `for` 循环中。在使用 `yield` 时这尤其有帮助，因为不通过条件检查的值不会在结果中产生输出。

- 你还可以在 for 循环的规范中放置变量声明。这有助于使代码更简短、更易读且更快。

- 集合上的类型参数本身也可以是其他集合。这允许在 Scala 中创建多维数组和列表。fill 和 tabulate 方法可以通过将适当数量的参数传递给第一个参数列表来生成这些集合。

- 测试是软件开发的重要组成部分。这里是指使用各种输入运行程序，以确保它不会失败并产生正确的输出。适当的测试应该覆盖代码的所有部分。通常不可能测试代码中的所有路径，尽管良好的覆盖率也是理想的。具有挑战性的测试用例通常包括边界值。

### 8.7.3 自主学习

将以下语句输入 REPL 并查看它们的作用。有些会产生错误。你应该尝试找出原因。尝试一些变体以确保你理解正在发生的事情。

```
scala> var i = 0
scala> while(i<20) {
  println(i)
  i += 2
}
scala> while(i<30) {
  println(i)
}
scala> do {
  println(i)
  i -= 1
} while(i>0)
scala> var resp = ""
scala> do {
  println("Go again? (Y/N)")
  resp = readLine()
} while(resp=="Y")
scala> 1 to 10
scala> 1 to 10 by 2
scala> 0.0 to 1.0 by 0.1
scala> for(i <- 1 to 10) println(i)
scala> for(i <- 1 to 10; yield i
scala> for(i <- 1 to 5; j <- 2 to 4) println(i+" "+j)
scala> val tuples = for(i <- 1 to 5; j <- 2 to 4) yield (i,j)
scala> for((n1,n2) <- tuples) yield n1*n2
scala> val twod = List.fill(6,4)(99)
scala> val mult = Array.tabulate(10,10)((i,j) => i*j)
scala> mult(3)(4)
scala> twod(1)
```

### 8.7.4 练习

这些练习中的许多与第 6 章中给出的练习相同。唯一的区别是，那些问题原本是要用递归来解决，而这些是要用循环来解决。

- 1. 使用循环编写 `isPrime`，返回一个 `Boolean` 值，指示一个数字是否为质数。

- 2. 使用循环编写一个函数，打印不超过某个值的 2 的幂。

- 3. 使用循环编写一个函数，打印不超过某个幂次的 2 的幂。

- 4. 使用循环编写一个函数，打印不超过 10 的乘法表。先尝试让它运行起来，然后再考虑如何让所有内容对齐。

- 5. 使用循环编写一个函数，返回一个数字的质因数 `List[Int]`。

- 6. 使用循环而不是递归重复练习 6（第 130 页）。

- 7. 编写代码，接受一个 `List[Int]` 并返回一个新列表，其中所有值都翻倍。分别使用 `while` 循环、不带 `yield` 的 `for` 循环和带 `yield` 的 `for` 循环来实现。

- 8. 这个问题类似于练习 8（第 170 页），你需要统计 `Array[Int]` 中偶数值的数量。区别在于，你现在需要分别使用 `while` 循环和 `for` 循环各完成一次。

- 9. 在进行实际密码学时，另一个重要问题是在模运算下求解线性方程。这听起来很复杂，但实际上只是求解以下方程的解：

  $$ax \equiv b \mod n$$

  其中已知 $a$、$b$ 和 $n$，要求 $x$。要找到此方程的解（可能有多个），你需要使用练习 12（第 130 页）中的扩展欧几里得算法。

  首先对 $a$ 和 $n$ 调用扩展欧几里得算法，将返回值放入 $d$、$x$ 和 $y$ 中。如果 $b$ 不能被 $d$ 整除，则无解。否则，令 $x_0 = x(b/d) \mod n$。解由 $(x_0 + i(n/d)) \mod n$ 给出，其中 $i \in [0, d - 1]$。

- 10. 尝试用以下不同方式编写处理字符串的函数：使用带索引的 while 循环、使用带索引的 for 循环、使用不带索引的 for 循环、使用 Range 和高阶方法但不使用循环、以及仅使用高阶方法。

  - 判断一个 `String` 是否为回文。
  - 统计字母出现的次数。
  - 删除字母的所有出现。
  - 替换字母的所有出现（不使用任何 `replace` 方法）。
  - 统计子字符串出现的次数。
  - 删除子字符串的所有出现。
  - 替换子字符串的所有出现（不使用任何 `replace` 方法）。

