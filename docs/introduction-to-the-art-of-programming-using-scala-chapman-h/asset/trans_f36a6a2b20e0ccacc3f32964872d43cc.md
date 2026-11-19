

更重要的是，如果方法是抽象的而你没有实现它，除非类被标记为抽象，否则会生成语法错误。

为了帮助你理解第二个原因，让我们看一个示例，了解Scala为什么在重写方法时首先要求override关键字。考虑这个Rectangle版本。

```
class Rectangle(val width:Double,val height:Double,c:Color) extends Shape(c) {
 def area:Double = width*height
 def circumference:Double = 2.0*(width+height)
 override def draw(g: Graphics) { // ERROR: Not really an override
 g.setPaint(color)
 g.fill(new Rectangle2D.Double(0,0,0.0,width,height))
 }
}
```

override关键字已从area和circumference中删除，因为它们在超类型中是抽象的。draw方法上有一条注释告诉你它无法编译。你能说出哪里出错了吗？这里有一个非常微妙的错误，大多数人没有注释就会忽略它，即使有注释，你很可能也很难发现它。错误在于x被列为Graphics类型而不是Graphics2D。这种小拼写错误在编码时很容易发生，如果它是语法错误，可能会产生非常难以追踪的逻辑错误。Scala在此用法中要求override，以便如果你更改类型，它会成为语法错误。在不需要override的情况下（因为超类型中的方法是抽象的），参数或方法名中的拼写错误会导致该方法未实现，这将生成一个不同的错误，指出类必须是抽象的，因为某个方法是抽象的。

## 19.2.6 traits（特性）

类和对象构造不是在Scala中创建新类型的唯一方法。第三个选项（对本章很重要）是trait。trait在很多方面与抽象类非常相似。两个主要区别是trait不能接受参数，并且你可以从多个trait中继承。

上面没有明确说明，但你可能已经注意到，没有描述如何在extends后列出多个类。这不是疏忽，你不允许在那里列出多个类。你可以在类后跟随多个trait，或者只有一个或多个trait。你继承的各种类型由with关键字分隔。

为了理解你为什么想要这样做，请考虑以下示例。假设你正在编写软件来模拟人们在建筑物中移动，以帮助设计空间。你有一个名为Person的类型，表示模拟中可以存在的每个人。你合作的公司知道，有一些类别的人的行为方式截然不同，模拟必须处理这些方式。例如，他们需要Parent、Child和GeneralAdult类型。建筑物对设施的需求意味着他们还需要Male和Female类型。最后这一部分对单继承构成了问题，因为你希望能够通过从Parent和Male继承来表示Father类型。子类型关系在那里是合理的，但如果这两个类型都写成类，你将无法同时使用它们。

```
trait Person { ... }
trait Parent extends Person { ... }
trait Male extends Person { ... }
class Father extends Parent with Male { ... }
```

在这里，Parent和Male都是Person的子类型，Father从两者继承。在这种情况下，Person必须是一个trait。这是因为trait只能从其他trait继承，不能从类继承。在此之后，Parent或Male其中之一本可以是类，但不能两者都是，因为否则Father将无法从两者继承。没有充分理由将其中一个设为类，选择trait可以提供一致性。

构建这些类型的另一种方法是将trait用作混入类型。代码可能如下所示。

```
class Person { ... }
trait Parent { ... }
trait Male { ... }
class Father extends Person with Parent with Male { ... }
```

在这种构造中，Parent和Male类型都是不从Person继承的trait。相反，它们与Person混合以创建Father。这种方法可能更高级一些，如果Parent和Male类型涉及需要知道它们将与Person一起使用的代码，你将需要使用自类型（self-types），它们在附录B中讨论。现在重要的是，你要意识到这个选项存在，以便在我们构建不同的继承层次结构时，你会了解正在发生的事情。

### trait还是抽象类？

Scala程序员面临的一个标准问题是，在编写将与继承一起使用的抽象类型时，是选择抽象类还是trait。这里的经验法则是优先选择trait，因为它允许多重继承的灵活性。虽然它不能接受参数，但你希望作为参数提供的任何值都可以放入trait中并保持未定义，以便最终实现它们的类将不得不为这些值提供值。

## 19.2.7 final

当某物是抽象的时，基本上意味着它必须在子类中被“重写”。1 有时，也有用可以说明某物不能被重写，或在子类型中更改。可以使用final关键字来强制执行此要求。你可以使用final来修改你不希望在子类型中更改的成员数据或方法。当你不希望允许该类有任何子类型时，也可以用它来修改整个类。

你可能想知道为什么要将某物设为final。回答这个问题的一个原因是，你希望保留当前实现中的某种行为，这种行为不应在子类型中被更改。这也可以是一种方式，告诉使用某个类的东西，从该类型的对象获得的行为不可能与从该特定类型获得的行为不同。

在类型中使用`final`来保留行为的最常见情况是，当类定义了一个不可变类型时。不可变类型的优势以及它们如何用于简化代码，本书已经多次讨论过。没有继承时，如果你编写了一个不可变类型，你就知道该类型的任何对象都可以传递给其他代码，而无需担心它被更改。² 使用继承时，除非你将`class`设为`final`，否则这不会自动成立。原因是子类型可能会添加可变数据和/或重写方法，使得新实现包含对可变状态的某些引用。为了帮助你理解这一点，请考虑下面的可变类示例。

```scala
class CharInStrComp(str:String) {
  def positionCompare(str2:String,index:Int) : Int = {
    if(index >= str.length) {
      if(index >= str2.length) 0 else 1
    } else if(index >= str2.length) -1 else {
      str(index).compareTo(str2(index))
    }
  }
}
```

这个类是不可变的。从技术上讲，它甚至没有可变的成员数据。因此，如果你有一个从此类创建的对象，它可以自由传递。但是，使用继承时，就有可能这样做。

```scala
class CntCharInStrComp(str:String) extends CharInStrComp(str) {
  var cnt = 0
  override def positionCompare(str2:String,index:Int) : Int = {
    cnt += 1
    super.positionCompare(str2,index)
  }
}
```

如果你创建一个`CntCharInStrComp`的实例，它可以在任何需要`CharInStrComp`的地方使用。唯一的问题是，如果在代码依赖对象不可变的地方这样做，该代码现在可能会崩溃，因为它被传递了一个可变对象。为了防止这种情况发生，原始版本应该设为`final`，如下所示。

```scala
final class CharInStrComp(str:String) {
  def positionCompare(str2:String,index:Int) : Int = {
    if(index >= str.length) {
      if(index >= str2.length) 0 else 1
    } else if(index >= str2.length) -1 else {
      str(index).compareTo(str2(index))
    }
  }
}
```

现在，任何尝试创建子类型（无论是否可变）的操作都会产生错误。

`final`关键字在编程中经常被使用不足。但是，当不应该有子类型或某物不应该被重写时，养成将事物设为`final`的习惯是件好事。这不仅是一种安全的做法，标记为`final`的代码有时也可以编译成更快的实现。

