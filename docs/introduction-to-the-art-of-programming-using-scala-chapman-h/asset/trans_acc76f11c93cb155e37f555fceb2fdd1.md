

- 有一些基本方法，它们接受普通值作为参数，并返回值、集合的部分或事物发生的位置。
- 集合的真正威力在于高阶方法。你将使用的主要方法是 map、filter 和 foreach。
- 有一些方法会返回集合的各个部分，包括排列和组合等组合可能性。

- 你可以通过在类型后加上星号，使函数的最后一个参数接受可变数量的参数（var args）。给该参数的名称充当一个序列。要将真实序列作为 var args 参数传递给函数，请在其后跟上 :_* 来告诉 Scala 你希望将其视为某种类型的 * 参数。
- 当两个变量引用内存中的同一个对象时，我们称它们为别名。
- 可变对象可能会对别名造成问题，因为可以使用任何别名对对象进行更改，并且这些更改会反映在所有别名中。
- 默认情况下，Scala 中的参数按值传递。引用的值被传递到函数中。这会自动创建对象的别名。如果你想在将可变对象传递给函数时保护它免受意外更改，则需要创建防御性副本。
- Scala 还允许按名传递参数。这些参数不传递值，而是传递一段称为 thunk 的代码，该代码在每次使用参数时都会被求值。

## 7.12.3 自定学习

将以下语句输入 REPL 并查看它们的作用。尝试一些变体以确保你理解正在发生的事情。其中一些语句旨在失败。你应该明白原因。

```
scala> val arr = Array(1, 2, 3)
scala> arr(0)
scala> arr(1)
scala> arr(0) = 5
scala> arr.mkString(" ")
scala> val lst = List(2, 3, 5, 7, 11, 13, 17)
scala> lst.head
scala> lst.tail
scala> val bigArr = new Array[String](100)
scala> bigArr(0) = "A string"
scala> bigArr(1) = "Another string"
scala> bigArr(0).length
scala> bigArr(2).length
scala> val lst2 = 1 :: 2 :: 3 :: 4 :: 5 :: Nil
scala> lst2.zipWithIndex
scala> lst2.zipWithIndex
scala> val arr3 = Array.fill(5)(readLine())
scala> val lst3 = List.tabulate(20)(i => i*i)
scala> def printList(list:List[Int]) = lst match {
case h :: t =>
println(h)
printList(t)
case Nil =>
}
scala> printList(lst3)
scala> lst3.mkString(" ")
scala> lst3.map(i => math.sqrt(i))
scala> arr3.map(s => s.length)
scala> bigArr.filter(s => s == null)
scala> arr.permutations.foreach(println)
scala> lst.sliding(4)
scala> def printWords(copies: Int, words: String*) {
    words.foreach(w => println(copies*w))
}
scala> printWords(3, "Hi")
scala> printWords(2, "This", "is", "a", "test")
scala> val numWords = lst.map(_.toString)
scala> printWords(4, numWords)
scala> printWords(4, numWords: _*)
scala> val arralias = arr
scala> arralias.mkString("")
scala> arralias(0) = 0
scala> arralias(0) == 42
scala> arr.mkString("")
scala> def alterArray(a: Array[Int]) {
    a(0) = 99
    a(1) = 98
    a(2) = 97
}
scala> alterArray(arr)
scala> arr.mkString("")
scala> def getIndex[A](index: Int, a: Array[A]): Option[A] =
    if(index < a.length) Some(a(index)) else None
}
scala> getIndex(1, arr)
scala> getIndex(4, arr)
scala> lst.find(_ == 5)
scala> lst.find(_ == 99)
scala> def recursiveWhile(cond: => Boolean)(body: => Unit) {
    if(cond) {
        body
        recursiveWhile(cond)(body)
    }
}
scala> var i = 0
scala> recursiveWhile(i < 10) {
    println(i)
    i += 1
}
```

## 7.12.4 练习

- 1. 尽可能想出多种方法来创建一个包含值 1-10 的 `Array[Int]`。全部写出来测试它们是否有效。前两种应该很简单。如果你努力，根据目前所学内容，你应该能想出至少三种其他方法。

- 2. 尽可能想出多种方法来创建一个包含值 1-10 的 `List[Int]`。全部写出来测试它们是否有效。前两种应该很简单。如果你努力，根据目前所学内容，你应该能想出至少三种其他方法。

- 3. 创建一个包含 'a' 到 'z' 的 `List[Char]`，而无需输入所有字符。（使用 `toChar` 来实现。）

- 4. 给定两个长度相同的 `Array[Double]` 值，编写一个函数，返回逐元素求和。这是一个新数组，其中每个元素是两个输入数组在该位置上的值之和。因此，如果你有 `Array(1,2,3)` 和 `Array(4,5,6)`，你将得到 `Array(5,7,9)`。

- 5. 编写一个函数，生成一系列素数。你可以使用为练习 9（第 130 页）编写的 `isPrime` 函数。该函数应接受一个参数，指定列表中需要多少个素数。

- 6. 编写一个函数，接受若干个值，并返回去掉最大值和最小值后的平均值。

- 7. 编写一个函数，接受若干个成绩，并返回去掉最低两个成绩后的平均值。确保该函数在较小的输入集合上也能表现合理。

- 8. 编写几个版本的代码，接受一个 `Array[Int]` 并返回数组中偶数的个数。每个版本将使用不同的技术。要在较大的数组上测试，可以使用 `Array.fill(100)(util.Random.nextInt(100))` 创建一个数组。
  - (a) 使用递归函数。
  - (b) 使用 count 高阶方法。
  - (c) 结合常规方法使用 filter 高阶方法。
  - (d) 结合常规方法使用 map 高阶方法。

- 9. 编写一个 `getAndClear` 的版本，它使用 `List` 并完全删除指定索引处的值。

- 10. 你可以将 `String` 视为 `Char` 的序列，并在此处为 `List` 和 `Array` 介绍的所有方法都用于它。使用此方法，你会使用什么代码来完成以下操作？对于所有这些，假设 `str` 是用户通过 `readLine()` 提供的 `String`。
  - (a) 获取一个去掉所有空格的 `String` 版本。
  - (b) 获取一个去掉所有元音的 `String` 版本。
  - (c) 分离出 `String` 的第一个单词。编写代码，给你一个 `(String, String)`，其中第一个元素是 `str` 中第一个空格之前的所有内容，第二个元素是其他所有内容。
  - (d) 转换为一个序列，其中包含 `str` 中每个字符的整数值。
  - (e) 编写代码，接受一个 `Int` 序列（如你刚刚创建的那个），并返回一个 `String`。（注意，如果你得到一个 `Char` 序列，可以使用 `mkString` 从中获取一个简单的 `String`。）

## 7.12.5 项目

- 1. 我们可以将一般多项式表示为

A_n x^n + A_{n-1} x^{n-1} + A_{n-2} x^{n-2} + ... + A_2 x^2 + A_1 x + A_0

其中 A 值是不同项的系数。你可以将一系列 Double 视为多项式，方法是说索引 n 处的值是 A_n 的值。使用此表示，Array(1,0,0,0,2,0) 将表示 2x^2 + 1。请注意，查看数组时的顺序与多项式中看到的顺序相反。

使用此多项式表示，编写执行两个多项式加法和减法的函数。你可以假设传入的数组长度相同。还要编写返回多项式导数和不定积分的函数。请注意，不定积分需要一个额外的参数来指定常数项的值。

为了帮助你学习，尝试同时使用带索引的递归和序列上的标准方法来编写这些函数。对于前一种选项，尝试也使用 Lists 并使用 :: 在递归中构建 Lists。对于后一种选项，编写加法和减法时的提示是考虑使用 zip 方法。

如果你想要额外挑战，尝试编写乘法。这是一个困得多的问题，但如果你能同时使用递归和内置方法来完成，你应该对自己的理解感到满意。

- 2. 这个项目要求你实现一种简单的加密和解密形式。你应该编写至少两个名为 encrypt 和 decrypt 的函数。

我们使用的加密形式是偏移加密，即简单地偏移字母表中的字母。如果你选择偏移量为 1，那么如果原始消息中有一个 'a'，加密消息中将有一个 'b'。作为初步尝试，编写这些函数，使它们对所有字符添加或减去指定的偏移量。（注意，对 Char 进行算术运算时会得到一个 Int。使用 toChar 方法来获取该类型。所以 ('a'+1).toChar 将给你 'b'。）你的两个方法都将接受一个 String 和一个 Int，并返回一个 String。传入的 Int 是要应用于字符的偏移量。

这种方法很简单，但在某些情况下会产生非字母，例如对 'z' 进行偏移时。改进你的函数，使它们跳过任何非字母字符，并循环回绕，这样如果偏移量超过 'z' 就会回到 'a'。你还必须处理大写字母。（注意，Char 类型具有 isLetter、isUpper 和 isLower 方法，可以帮助你完成此操作。你也可以对 Char 类型进行比较和数学运算。）

如果你想要额外挑战，并想让别人更难破解你的代码，请修改你的方法，使它们接受一个额外的 Int，并在该间隔的间隔处插入随机字符。因此，如果值为 5，你将在消息中的每第五个字符之间插入一个额外的随机字符。你可以使用表达式 ('a'+util.Random.nextInt(26)).toChar 生成一个随机字母字符。

对于整个问题，请记住你可以将 Strings 视为序列。因此，你可以像使用 Array[Char] 一样使用它们，只是它们不可变。

- 3. 在这个项目中，你将进行一些简单的数据分析。如果你访问本书网站并查看本章的页面，你会找到一个用于此练习的文本文件，其中包含一些值。它是 2010 年 2 月 7 日圣安东尼奥（San Antonio, TX）的天气数据。

