
这些。try 命令用于包围潜在危险的命令（即输入命令），并伴随一个 catch 子句，其中包含在发生错误时执行的回退代码。在纯面向对象环境中，即使是错误也是对象，当它们发生时会发送由相应结构捕获的消息。目前，错误将被识别为类 `Exception` 的特殊情况。新异常可以定义如下：

```
class DivisionByZero extends Exception
```

异常通过 throw 命令发送。例如，函数定义展示了一个简单示例，演示如何抛出异常：

```
def div(x: Int, y: Int) : Int = 
 if (y == 0) 
 throw new DivisionByZero() 
 else 
 x / y
```

细心的读者可能已经注意到，`if` 表达式要么产生一个异常，要么产生一个整数。显然，这是不正确的，因为 `if` 表达式在两种情况下都应该产生一个整数值。然而，异常的类型是 `Nothing`，它是每种其他 Scala 类型的子类型。因此，整个表达式是 _类型正确_（即，不违反 Scala 的类型规则）。

如前所述，`try` 命令用于求值 _危险代码_。如果代码触发运行时错误，则执行将转移到 `catch` 子句。显而易见，有不同种类的错误需要不同的处理方式。出于这个原因，Scala 提供了一种 _模式匹配_ 形式，即一种结构，可以用它指定若干不同的情况，由 Scala 实现逐一检查。目前，只需说不同的情况涉及类似的对象即可。各种模式通过关键字 `case` 引入。在下面的代码中，`try` 命令中的命令触发一个运行时错误，该错误在 `catch` 子句中处理：

```
try { 
 println(div(3,0)) 
 } catch { 
 case e: DivisionByZero => 
 println("Impossible operation: Division by zero!") 
 }
```

符号 `=>` 用于将模式与匹配该模式时应执行的操作分开，可以用符号 `=` 替换（即 Unicode 字符 \u21D2）。

## 2.5 基本内置控制结构

尽管迄今介绍的控制结构从理论角度来看已经足够，¹ 但仍有一些其他结构非常方便。这些结构允许程序员指定如何立即停止重复结构的执行。由于这些结构在函数式编程世界中没有立足之地，Scala 的设计者认为它们应该从语言中排除。但这并不会使语言的表达能力降低。恰恰相反，可以使用布尔变量来控制控制流。在某些情况下这可能显得 *不自然*，尽管如此，它有助于程序员编写更好、更易读的代码。现在让我们来解决查找交互式提供的不定数量值中的最大值的问题。下面的代码解决了这个问题：

```
var max   = 0
var EOF   = false
var firstTime = true
var x     = 0
do {
  print("gimme a number...\n? ")
  try {
    x = readInt()
  } catch {
    case eof: java.io.IOException => EOF = !EOF
    case numFormat: java.lang.NumberFormatException => EOF = !EOF
  }
  if (!EOF) {
    if (firstTime) {
      max = x
      firstTime = !firstTime
    }
    if ( x > max )
      max = x
  }
} while ( ! EOF)
println("maximum is " + max)
```

异常 java.io.IOException 专门用于处理输入和输出错误，而异常 java.lang.NumberFormatException 是在期望数字时给出了非数字时引起的。

Exercise 2.11 修改此代码，使其可以计算给定的最大数和最小数。

## 2.6 子类和继承

子类描述一组对象的结构。然而，子类定义是通过描述对现有类的扩展和更改来实现的，该现有类称为其 *超类*。超类的所有字段都隐式包含在子类定义中。方法可以显式覆盖或隐式包含，如同字段一样。当方法被覆盖时，它保留其名称和可能的类型，但计算不同的内容。

首先，让我们定义一个非常简单的类，用于描述继承的一些方面：

```
class Fruit {
 def price() = 0.5
}
```

这个类没有字段，只有一个方法。这个类的子类可以包含额外的字段和/或方法，或者原始方法的修改版本，或者两者兼有。假设柠檬每个 0.5 欧元。那么下面是描述柠檬的类 Fruit 的子类：

```
class Lemon extends Fruit {
 def color = "yellow"
}
```

请注意，关键字 extends 用于指定类 Lemon 是类 Fruit 的子类。

Exercise 2.12 执行以下命令时，计算机屏幕上会打印什么？

```
var l = new Lemon()
println("price: "+l.price()+" color: "+l.color())
```

从这个描述中，人们会得出结论：子类定义是一种方便的方式，可以从先前的定义中定义新的、不相关的类，而无需重复相同的定义。事实上，这并不正确。考虑以下代码片段：

```
def worth(f: Fruit) = f.price()
var l = new Lemon()
var f = new Fruit()
f = l
println(worth(f))
```

虽然 f 和 l 是不同的类型，但 Lemon 是类型 Fruit 的子类型。此外，Liskov 替换原则 [48] 是赋值 f = l 有意义的原因。该原则可以表述为：如果 L 是 F 的子类型，那么可以用类型 L 的对象替换类型 F 的对象，而不会改变程序的含义。但是，应注意赋值 l = f 是不正确的（为什么？）。

覆盖方法意味着在子类中更改继承的方法。例如，如果柠檬每个 0.2 欧元，则可以按如下方式指定：

```
class Lemon extends Fruit {
  override def price() = 0.2
  def color() = "yellow"
}
```

关键字 override 用于指定随后的方法定义不是新的方法定义，而是被覆盖的方法。如果 l 是 Lemon 类型，f 是 Fruit 类型，那么以下代码

```
f = l
println("price: "+f.price())
```

将在计算机屏幕上打印数字 0.2。让我们再看一个子类示例。

我们将定义第 24 页介绍过的类 cell 的子类。我们将这个新类称为 reCell，即可恢复单元格，也就是一个记住其先前值的单元格：

```
class reCell extends cell {
  private var backup : Int = 0
  override def set(n : Int) = {
    backup = this.contents
    super.set(n) //this.contents = n
  }
  def restore() = contents = backup
}
```

字段 backup 被声明为 private。回顾一下，类 cell 有一个名为 contents 的字段，它也是 private 的。还要回顾一下，private 字段不可访问。然而，它们不仅不可访问，而且不能被子类继承，也不能覆盖父类中的定义。因此，之前的定义不正确，因为类 cell 的定义实际上不可扩展。为了解决这个问题，我们需要将字段 contents 定义为 protected。这样的字段不可见，但可继承。

## Exercise 2.13 修改类 cell 的定义，使其可扩展。

方法 set 被覆盖。请注意，字段 backup 被赋予字段 contents 的值，而该字段通过调用超类的方法获得其新值——关键字 super 指的是当前定义的类的超类。

假设我们选择按如下方式定义类 cell：

```
class newcell (protected var contents : Int) {
  def this () = this(0)
  def get() = contents
  def set(n: Int) = {
    contents = n
  }
}
```

不幸的是，如何定义这个类的子类并不明显。与其解释如何指定这个类的子类，不如给出一个简单示例，使所有相关细节变得清晰：

```
class renewCell (x : Int) extends newcell(x) {
  private var backup : Int = x
  override def set(n: Int) = {
    backup = this.contents
    super.set(n)
  }
  def restore() = contents = backup
}
```

这里 x 是一个虚拟变量，隐式引用字段 contents。

## Exercise 2.14 以下命令的输出将是什么：

```
var C = new reCell(5)
println(C.get())
C.set(9)
println(C.get())
C.restore()
println(C.get())
```

我们已经了解了在声明子类时该怎么做，该子类在构造该子类的对象时具有相同数量的已初始化成员。问题是：如何声明一个具有不同数量成员的子类，这些成员
