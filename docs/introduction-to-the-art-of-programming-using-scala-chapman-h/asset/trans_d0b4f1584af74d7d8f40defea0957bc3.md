

![](img/ac77fa5629f6b6775571d77945ea990e_489_0.png)

图 19.3：这个水果的类图添加了一些我们可能需要的方法，以及它们在子类中可能被如何重写。

makeBreakfastShake。它需要有一个名为 canEatSkin 的方法，该方法不接受参数并返回布尔值，还有一个也不接受参数的 peel 方法。为了让 Banana 类型的对象可以替代 Fruit，它们必须具有相同的这些方法。

由此可见，继承的代码复用部分不仅仅是为了减少代码重复，它还有助于子类化。子类型保证拥有外部代码可能调用的超类型的所有方法和数据成员。

当然，你可能并不总是希望这些方法做同样的事情。在这种情况下，Banana 类型的对象对 canEatPeel 应该返回 false，而 Strawberry 类型的对象应该返回 true。在子类中更改方法的实现称为重写。确实，这就是为什么在第 12 章的 paint 方法中需要 override 关键字。图 19.3 显示了一个使用更完整格式的 UML 类图，以便你可以看到其中可能包含的方法。

该图中的 Fruit 类型有六个不同的方法，适用于 Fruit 的所有不同子类型。这些方法中的每一个都可以以某种默认方式实现。四个子类型仅列出它们重写的方法。其他方法作为继承的结果以其默认实现存在。

回到图 19.1，你会注意到 Scala 类型系统的基本结构中存在大量继承。你创建的每个类都会自动从名为 AnyRef 的类型继承，而 AnyRef 又继承自 Any。你可以在 API 中查看，Any、AnyRef 和 AnyVal 类型位于类列表的最顶部。如果你查看 AnyRef，你会看到有许多不同的方法会出现在你创建的任何类中。我们可以通过在 REPL 中创建一个小类并调用其中一个方法来演示这一点。

```scala
scala> class Vect3D(val x:Double,val y:Double,val z:Double)
defined class Vect3D
```

这里有一个不可变 3-D 向量类型的类，它没有方法，只有三个组件的公共成员。第二行创建此类的一个实例，随后是一条通知，说明变量 jHat 是 Vect3D 类型并具有给定值。这个值有点奇怪，带有类名，后跟 @ 符号和一个数字。第三行显示对从 AnyRef 继承的方法的调用，即 toString 方法。这个调用清楚地表明值的文本来源。toString 方法实际上定义在 Any 类型上，因此在 Scala 中可以安全地对任何对象调用它。出于这个原因，它被广泛用于获取对象的表示形式。这里我们看到它被 REPL 调用。

```scala
scala> class Vect3D(val x:Double,val y:Double,val z:Double) {
  override def toString():String = "Vect3D(" + x + ", " + y + ", " + z + ")"
}
defined class Vect3D
```

```scala
scala> val jHat = new Vect3D(0,1,0)
jHat: Vect3D = Vect3D(0.0, 1.0, 0.0)
```

```scala
scala> jHat.toString
res1: String = Vect3D(0.0, 1.0, 0.0)
```

在与继承的 toString 具有相同签名的 def 中包含 override，使我们获得不同的实现。你可以看到，现在在 REPL 中打印对象值以及直接调用方法时都会使用它。

这个示例展示了一个继承的方法以及如何重写它，但它并没有实际演示如何在代码中获得继承。它使用了默认获得的继承。如果我们想从 AnyRef 以外的东西继承，我们使用 extends 关键字。这个关键字放在类参数之后，开始类体的左花括号之前。

```scala
class Name(args) extends Supertype { body }
```

如果不加入 extends 关键字，默认会获得 extends AnyRef。

为了说明这一点，让我们看一个继承的经典示例。我们定义一个名为 Shape 的超类型，它有一些我们期望所有形状都能做的事情的方法。

```scala
class Shape {
def area:Double = 0.0
def circumference:Double = 0.0
def draw(g:Graphics2D) {}
}
```

我们可能希望将许多不同类型的形状作为这个类的子类型。这里有两个可能的示例。

```scala
class Rectangle(val width:Double,val height:Double) extends Shape {
  override def area:Double = width*height
  override def circumference:Double = 2.0*(width+height)
  override def draw(g:Graphics2D) {
    g.fill(new Rectangle2D.Double(0.0,0.0,width,height))
  }
}
```

```scala
class Circle(val radius:Double) extends Shape {
  override def area:Double = math.Pi*radius*radius
  override def circumference:Double = 2.0*math.Pi*radius
  override def draw(g:Graphics2D) {
    g.fill(new Ellipse2D.Double(0.0,0.0,2.0*radius,2.0*radius))
  }
}
```

这些类中的每一个都接受一些参数并扩展 Shape，然后重写 Shape 的所有方法。

我们现在可以编写接受 Shape 实例并将其传递给 Rectangle 或 Circle 实例的代码，它将正常工作。之所以能工作，是因为继承保证了我们可以在 Shape 实例上调用的任何方法都将在子类型中定义。考虑以下函数及其两次调用。

```scala
def areaCircumferenceRatio(s:Shape):Double = {
  s.area/s.circumference
}
```

```scala
val circleCR = areaCircumferenceRatio(new Circle(5))
val rectCR = areaCircumferenceRatio(new Rectangle(4,5))
```

这是多态的核心，一段可以在多种类型上工作的代码。这是通用多态，因为在未来的任何时候，我们都可以创建一个新的 Shape 子类型，它也能与这段代码一起工作。

一般来说，继承应当用于表示“是一种”（is-a）关系。在我们迄今看到的示例中，说苹果是一种水果或矩形是一种形状似乎很自然。如果你不能这样说，那么继承可能不是你想要使用的结构。相反，你应该使用组合。这是将一种类型的实例作为某个类的成员，而不是从它继承。为了获得功能，你对该成员进行调用。组合用于模拟“有一个”（has-a）关系。我们将在书中后面看到许多这种结构的示例。应当强调，你不想滥用继承。代码复用方面可能看起来很棒，但子类化只有在合理时才应使用。

反之亦然。有时你会有 is-a 关系且子类化有意义，但通过代码复用获得的并非所有方法都适用。在这种情况下，你也应避免使用继承。一个例子是正方形。显然正方形是一种形状。此外，正方形是一种矩形。这种关系可以用以下单行类来表达。

```scala
class Square(length:Double) extends Rectangle(length,length)
```

在这里，Square 类接受一个边长参数。它扩展 Rectangle，并将该长度作为高度和宽度参数传递。正如这个示例所示，当子类型接受参数时，它们在 extends 之后超类型名称后面的参数列表中传递。

鉴于我们为 Rectangle 编写的内容，Square 的这个实现是完全可接受的，对 Square 实例的所有方法调用都将按预期工作。那只是因为我们的 Rectangle 类型碰巧是不可变的。考虑 Rectangle 的这个替代实现。

```scala
class Rectangle(var width:Double,var height:Double) extends Shape {
  override def area:Double = width*height
  override def circumference:Double = 2.0*(width+height)
  override def draw(g:Graphics2D) {
    g.fill(new Rectangle2D.Double(0,0,width,height))
  }
}
```

如果将其与上面的 Square 定义一起使用，一切都能正常编译，甚至可能看起来运行正常。然而，这个实现确实存在根本性问题。要看清这一点，请考虑以下代码。

```scala
val square = new Square(5)
square.width=20 // WARNING: Works in code, but not what we want.
println(square.area)
```

这做了一件本不应该可能的事情。它创建了一个 20 乘 5 的“正方形”。这当然不符合正方形的常规定义。

这里的问题是，当我们使 Rectangle 类型可变时，我们实际上引入了两个新方法：def width_=(w:Double) 和 def height_=(h:Double)。这些方法不适合 Square，但由于继承，我们的 Square 类型获得了它们。

试图通过显式重写设置宽度和高度字段的方法来修复这一点很有诱惑力，就像在这个代码中所做的那样。

```scala
class Square(length:Double) extends Rectangle(length,length) {
  override def width_=(w:Double) // ERROR: Can't override mutable variables.
  width = w
  height = w
  override def height_=(h:Double) // ERROR: Can't override mutable variables.
  height = h
  width = h
}
```

这无法编译，因为不允许重写与变量关联的方法。即使允许这样做，或者我们使用不同的方法来访问和设置变量，这也不是个好主意。要理解为什么，请考虑当执行类似 rect.width = 20 的行时，程序员期望发生什么。显然，编写这一行的程序员期望它更改 width 字段中存储的值。如果 height 字段也随之更改，那将是意外行为，并且可能违反函数其他地方所做的假设。这可能导致非常难以找到的错误，因为代码在与 Rectangle 实例一起使用时工作正常，而对程序的推理不太可能帮助程序员找到错误。

所以要小心如何使用继承。只有在既想要子类化又想要代码复用时才应使用它。

