

## 高阶函数

函数字面量如果不是因为有了高阶函数，在 Scala 或任何其他编程语言中都只不过是一种新奇事物。高阶函数是对其他函数进行操作的函数。这意味着我们要么将其他函数传入它，要么它返回一个函数。高阶函数是函数式编程概念，一开始可能难以理解，但我们将在接下来的章节中了解它们如何有用。

作为这里高阶函数的示例，我们将使用组合的概念。如果我们有两个函数 f(x) 和 g(x)，那么 f 与 g 的组合是 f(g(x))。我们可以编写一个 Scala 函数来实现这一点，如下所示

```scala
scala> def compose(f:Double => Double,g:Double => Double):Double => Double =
| x => f(g(x))
compose: (f: (Double) => Double,g: (Double) => Double)(Double) => Double
```

请注意，我们使用箭头来编写函数类型本身。我们可以使用 def 构建的函数或函数字面量来调用它。这里我们将使用以下两个使用 def 定义的函数。

```scala
scala> def plus5(x:Double):Double = x+5
plus5: (x: Double)Double
scala> def square(x:Double):Double = x*x
square: (x: Double)Double
```

现在我们想使用 compose 从这两个函数构建新函数，然后查看我们的新函数的工作情况。

```scala
scala> val h=compose(plus5,square)
h: (Double) => Double = <function1>
scala> val j=compose(square,plus5)
j: (Double) => Double = <function1>
scala> h(3)
res0: Double = 14.0
scala> j(3)
res1: Double = 64.0
```

函数 h(x) = x^2 + 5，而 j(x) = (x + 5)^2。您可以看到，当我们用参数 3 调用它们时，分别得到 14 和 64 的值，这与预期一致。

这里编写的 compose 函数有一个局限性，即它仅适用于接受 Double 并返回 Double 的常规数学风格函数。我们将在第 19 章中学习如何使其更通用，以便这些函数可以返回其他类型。组合函数的类型唯一真正限制是 g 的输出类型应与 f 的输入类型匹配。

## 5.7 类型声明

Scala 提供了一种机制，允许您为类型提供替代名称。当与我们稍后在本书中将介绍的抽象等概念结合使用时，这可以提供强大的功能。然而，目前，它可以用于为您常用的元组类型提供简短而有意义的名称。

类型声明的语法以关键字 type 开头。随后是您想要使用的名称。与其他名称一样，您应该选择对您有意义的名称，以便在阅读代码时，这个名称能帮助其更有意义。与 var、val 和 def 不同，类型名称的一般风格是以大写字母开头。您可能已经注意到，我们迄今遇到的所有类型的名称，如 Int 和 Double，都以大写字母开头。这是一种风格选择，而不是 Scala 强制执行的内容，但强烈建议您遵循它。名称后面是等号，然后是您要赋予新名称的类型。

作为示例，如果您打算编写大量处理 3D 向量的函数，您可能会在脚本顶部放入类似以下的内容。

```scala
type Vect = (Double, Double, Double)
```

在代码的其余部分，您可以引用类型 Vect，而不必键入 (Double, Double, Double)。这不会改变您与元组的交互方式。您仍将使用 _1、_2 和 _3 方法，或使用带有元组模式的 val 来从 Vect 中获取值。

甚至可以使用类型声明为标准类型（如 Int）赋予不同名称，如下所示。

```scala
type Counter = Int
```

如果您在程序中需要的地方仔细使用 Counter 类型，您可以轻松更改正在使用的整数类型的大小。如果您发现计数器需要超过 Int.MaxValue，可以切换到使用 Long。另一方面，如果计数器始终很小且您需要节省内存，可以考虑降级到 Short。这种用法在 Scala 中不常见，但在 C 语言编写库时使用得非常多，以便轻松修改类型以适应正在编译的平台。

## 5.8 把各部分组合在一起

在上一章中，我们还编写了用于计算主题公园门票费用的条件代码。这也是一个很好的函数示例。以下是将其转换为函数后的代码。

```scala
def entryCost(age:Int, cooler:Boolean, waterPark:Boolean): Double = {
(if(age<13 || age>65) 20 else 35) +
(if(cooler) 5 else 0) +
(if(waterPark) 10 else 0
}
```

计算所需的信息被传入，该函数仅对数据进行计算并返回一个数字。

现在我们可以将这些代码片段组合起来，编写一个脚本，告诉您最多四名成员（包括购买餐食）的团队费用。我们假设整个团队要么带冷却箱，要么不带，要么都去水上乐园，要么都不去，并且他们都点某种套餐。以下代码可以与 entryCost 和 itemCost 函数一起放入脚本中。

```scala
def individualCost(cooler:Boolean, waterPark:Boolean): Double = {
  println("What is the person's age?")
  val age = readInt()
  println("What size combo are they ordering?")
  val size = readLine()
  entryCost(age,cooler,waterPark)+itemCost("Combo",size)
}

println("How many people are in your group? (1-4)")
val numPeople = readInt()
if(numPeople<1 || numPeople>4) {
  println("This script can not handle "+numPeople+" people.")
} else {
  println("Is the group bringing a cooler? (Y/N)")
  val cooler = readLine()=="Y"
  println("Will they be going to the water park? (Y/N)")
  val waterPark = readLine()=="Y"
  val totalCost = individualCost(cooler,waterPark) +
    (if(numPeople>=1) individualCost(cooler,waterPark) else 0) +
    (if(numPeople>=2) individualCost(cooler,waterPark) else 0) +
    (if(numPeople>=3) individualCost(cooler,waterPark) else 0)
  println("The group cost is $"+totalCost+".")
}
```

请注意，此代码不在函数中。编写脚本时，函数声明只是声明函数。您需要在函数之外有代码来使事情发生，通常是通过调用一个或多个声明的函数。

此脚本确实有一个显著的局限性。它仅适用于 1-4 人。我们还没有能力让一段代码发生任意次数。我们将在下一章中学习如何做到这一点。

## 运行 Scala 程序的方式（旁注）

学生偶尔会遇到的一件事是弄清楚他们应该如何运行 Scala 程序。有三种不同的方法可以运行 Scala。其中两种您已经见过：REPL 和脚本。第三种，编译为应用程序，将在本书下半部分介绍。要使用 REPL，您在命令行中输入 scala 且不带要执行的文件。要运行脚本，您在命令行中输入 scala 并给出一个以 .scala 结尾的文件名。起初，这两种方法可能看起来完全不同。但是，REPL 有一个 :load 命令，您可以使用它从 Scala 文件加载代码。使用此方法，可以将脚本文件加载到 REPL 中。有时这很方便，但您需要了解这两种方法之间的区别。

当将文件作为脚本运行时，用户看到的唯一内容是打印出的值。如果您的文件不包含打印语句，屏幕上将不会显示任何内容，用户会觉得它没有工作。如果文件中只有声明（以 val、var 或 def 开头的语句），脚本实际上什么也不做。您需要有使用这些声明的语句，它们在脚本中才有意义。

将文件加载到 REPL 中时情况并非如此。在这种情况下，每个声明都会以打印声明类型和值的行形式显示反馈。如果您在文件中声明了函数，在文件加载后可以在 REPL 中调用它们。出于这个原因，加载到 REPL 中的文件不一定需要在末尾调用函数的语句，而且通常不包含用于显示输出的打印语句。

基本上，REPL 让您能够“玩转”代码。使用脚本只是运行它并按其说明执行。您应该向教师询问此事，但很有可能，您提交用于评分的任何代码都应以脚本形式呈现，该脚本包括演示脚本功能并提示用户输入的调用。在这种情况下，您在处理程序时可以在 REPL 中使用 :load 选项，但在提交之前，请确保它作为脚本运行正常并按您的意愿工作。

## 5.9 本章结束材料

### 5.9.1 解决问题的方法

本章学习的内容为我们解决问题的方法增加了显著的灵活性。当您考虑为任何特定代码行编写什么时，它还增加了许多可以考虑的选项。您现在可以编写函数。从技术上讲，函数声明可以放在任何地方，包括在其他函数内部。最好让它们具有某种逻辑组织。在文本中，我们倾向于将顶级函数放在一起，放在脚本顶部。

我们还在本章中了解了仅为了副作用而调用的函数。从技术上讲，这以前是我们列表的一部分，形式为 print 和 println 的调用。我们现在知道，这些是一般选项类的特殊情况。基于我们所学的内容，以下是任何有效代码行可能正在做的事情的修订列表。

- 1. 仅为了副作用调用函数。以前 print 或 println 是我们唯一拥有的示例，但现在我们可以更通用。
- 2. 声明某物：
  - 使用 val 或 var 的变量。
  - 使用 def 的函数。函数内部的语句可以引用这些规则中的任何一种。
- 3. 将值赋给变量。

5. 还有我们稍后将学习的其他类型的声明，但这三点涵盖了我们目前所知道的内容。

