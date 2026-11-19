

```
scala> lst.map(_*2)
res0: List[Int] = List(14, 8, 12, 6, 18, 2)
```

- partition(p: (A)=>Boolean) - 接受一个对元素进行操作并返回布尔值的函数。返回一个包含两个新集合的元组。第一个包含函数为 true 的元素，第二个是其余元素。

```
scala> lst.partition(_<5)
res0: (List[Int], List[Int]) = (List(4, 3, 1),List(7, 6, 9))
```

- takeWhile(p: (A)=>Boolean) - 接受一个对元素进行操作并返回布尔值的函数。返回一个新集合，包含开头处所有使该函数为 true 的元素。

```
scala> lst.takeWhile(_>3)
res0: List[Int] = List(7, 4, 6)
```

虽然第一组方法很简单直接，但这一组可能需要多加解释。我们将重点介绍 map 和 filter，因为它们在函数式编程世界中非常常见。假设我们有一个包含人名的列表或数组。这个列表可能很长，但为了示例代码，我们只使用少量几个，以便你能看到说明。名字采用人们通常书写的格式："first middle last"，其中中间名是可选的，或者可能有多个中间名。出于编程目的，我们希望它们采用 "last, first middle" 的格式，因为我们通常更关心姓氏。这里我们描述的是将一个函数应用于序列的每个元素，以得到一个包含修改后元素的新序列。这正是 map 方法为我们所做的。我们所要做的就是想出如何编写一个函数来完成该转换，然后就可以将其与 map 一起使用。我们想要进行的转换是：取名字中的最后一个单词，将其移到最前面，并在它和名之间加上逗号和空格。基本上，我们想在最后一个空格处拆分字符串。上面列出的方法本可以很好地完成这个任务，如果它们能作用于 String 的话。事实证明，它们可以。我们可以将 String 视为字符序列。因此，我们可以使用 lastIndexOf 找到最后一个空格，并使用 splitAt 生成两个字符串。我们可以在下面这个特定字符串中看到这一点。

```
scala> val name="Mark C. Lewis"
name: java.lang.String = Mark C. Lewis
scala> name.splitAt(name.lastIndexOf(' ')+1)
res45: (String, String) = (Mark C. ,Lewis)
```

现在我们只需要用逗号和空格将它们按相反顺序重新组合起来。

如果我们要频繁地这样重新组织名字，可以将这段代码放入一个独立的函数中。否则，我们可以使用函数字面量即时定义它。在本示例中，我们将采用后一种方法。

```
scala> val names=List("Mark C. Lewis","Jason C. Hughes",
"Glen R. Stewart","Jen Hogan")
names: List[java.lang.String] = List(Mark C. Lewis, Jason C. Hughes,
Glen R. Stewart, Jen Hogan)
```

```
scala> val lnames=names.map(n => {
|   val (rest,last)=n.splitAt(n.lastIndexOf(' ')+1)
|   last+", "+rest
| })
lnames: List[java.lang.String] = List(Lewis, Mark C. , Hughes, Jason C. , Stewart, Glen R. , Hogan, Jen )
```

使用 map 使我们能够以快速简洁的方式完成任务，而使用其他方法可能需要编写大量代码。

如果你有一长串这样的名字，可能想要做一些事情，比如找出所有姓氏以特定字母开头的人。例如，我们可能想找出所有姓氏以 'H' 开头的人。为此，我们将使用 filter 函数。filter 函数会筛选出满足某个条件的值，并给出一个只包含这些值的序列。

```
scala> lnames.filter(_.startsWith("H"))
res48: List[java.lang.String] = List(Hughes, Jason C. , Hogan, Jen )
```

得益于 filter 和 startsWith 方法，这是一个非常简单的一行代码。

上面未列出的一些其他方法需要多加解释，因此没有列出。如果你一直跟到这里，它们应该不难理解，因为它们与本章前面使用 operateNArray 和 operateNList 函数所做的完全一样。我们将从 reduce 方法开始，即 reduceLeft 和 reduceRight。这些方法接受一个对序列中两个元素进行操作并返回该类型值的函数。reduce 方法会像 operateNArray 和 operateNList 方法一样，反复将函数应用于连续元素。两者的区别在于操作是从左到右还是从右到左应用。如果操作满足交换律，例如加法或乘法，那么顺序不会影响结果，只可能影响效率。对于非交换操作，顺序可能很重要。下面是使用我们之前定义的 lst 变量的几个示例。

```
scala> lst.reduceLeft(_+_)
res49: Int = 30
scala> lst.reduceLeft(_*_)
res50: Int = 45360
scala> lst.reduceLeft(_-_)
res51: Int = -16
scala> lst.reduceRight(_-_)
res52: Int = 14
```

前两次调用做我们之前见过的事情，即求列表的和与积。最后两次使用差（不满足交换律），展示了 reduceLeft 和 reduceRight 结果的不同。reduceLeft 方法给出 (((((7-4)-6)-3)-(9-1))-1。reduceRight 方法给出 7 - (4 - (6 - (3 - (9 - 1)))).

在上一章中，我们编写了一个递归方法，可以使用用户输入执行这类操作。这与本章所做的不同之处在于，当用户终止递归时，我们必须传入一个额外的值。我们对该值没有做任何特殊处理，但这可能打开了其他可能性。reduce 操作必须对集合的元素类型对两个参数进行操作，因为这是在最深层嵌套应用中发生的情况。如果我们指定基础值，函数可以接受一个与序列中元素类型不同的参数，只要它也返回该类型。如果我们说序列具有类型 A，并且我们想要一个产生类型 B 的函数，那么该函数的形式为 (B, A) => B，并且我们提供一个类型 B 的第一个值。我们可以遍历序列，将此函数应用于每个 A 值，直到最后得到一个 B。

此功能由 foldLeft 和 foldRight 方法提供。这些方法使用我们尚未见过的东西，即柯里化（currying）。柯里化函数是接受一组参数并返回接受另一组参数的函数的函数。3 以下是使用普通 Scala 函数类型和函数字面量语法创建柯里化函数的简单示例：

```
scala> def add(x:Int):(Int)=>Int = (y:Int)=>x+y
add: (x: Int) => (Int => Int)

scala> val plus5=add(5)
plus5: (Int) => Int = <function1>

scala> plus5(6)
res54: Int = 11
```

第一个输入定义了一个名为 add 的函数，它接受一个整数并返回一个接受整数并返回整数的函数。add 函数是高阶函数，因为它返回一个函数。在第二行中，我们调用 add 并传入参数 5。我们将结果存储在名为 plus5 的变量中。请注意，plus5 实际上是一个接受整数并返回整数的函数。最后，我们调用 plus5 并传入值 6，得到 11。

这个示例展示了柯里化函数的含义。有时这种方法非常有用。因此，Scala 和许多其他语言提供了一种快捷方式。如果你定义一个函数并后跟多个参数列表，则该函数是柯里化的。因此，上面的内容可以改为这样输入。

```
scala> def add(x:Int)(y:Int) = x+y
add: (x: Int)(y: Int)Int

scala> val plus5=add(5)_
plus5: (Int) => Int = <function1>

scala> plus5(6)
res55: Int = 11
```

这里的一个重大区别是第二个参数列表位置的下划线。这告诉 Scala，你确实只想指定第一个参数。

这里介绍柯里化主题是因为 foldLeft 和 foldRight 方法是柯里化的。第一个参数列表接受第一次应用时使用的基础值。第二个列表是要应用的函数。类型 A 和 B 不必不同，因此我们可以使用 foldLeft 来对整数列表求和，如下所示。

```
scala> lst.foldLeft(0)(_+_)
res57: Int = 30
```

3 柯里化一词源自数学家和逻辑学家 Haskell·柯里 的名字。

