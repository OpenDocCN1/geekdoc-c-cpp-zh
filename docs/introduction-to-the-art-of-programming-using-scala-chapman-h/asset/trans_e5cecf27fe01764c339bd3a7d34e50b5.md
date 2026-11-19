

## 16.1.4.4 apply 方法

使用 apply 方法时，事情会以一种更微妙的方式变得更加有趣。你可以像编写类中可能包含的任何其他方法一样编写 apply。你也可以像调用任何其他方法一样调用它。不过，Scala 还允许你不使用点或方法名来调用 apply 方法。当你去掉这些时，看起来就像是把对象当作函数来对待。事实上，这正是 Scala 中所有函数的工作方式。如前所述，Scala 中的一切都是对象。这也包括函数。函数只是一个具有适当 apply 方法的类型的对象。

对 apply 的巧妙使用，就是你一直在对所有集合类型进行索引的方式。考虑你可以在 REPL 中编写的以下代码。

```scala
scala> val arr=Array(5,7,4,6,3,2,8)
arr: Array[Int] = Array(5, 7, 4, 6, 3, 2, 8)
```

```scala
scala> arr(3)
res0: Int = 6
```

```scala
scala> arr.apply(3)
res1: Int = 6
```

对 arr(3) 的调用实际上只是 arr.apply(3) 的简写。Scala 在这里所做的 nothing more than 假设存在对 apply 的调用。

我们如何在自己的代码中使用这一点？假设我们编写一个名为 CourseSection 的类，用于为我们跟踪课程中的学生。我们可以使其能够使用学生姓名或学生 ID 来“访问”课程部分。

```scala
class CourseSection(val subject:String,val number:Int,
    val title:String) {
  private var students=List[Student]()
  def addStudent(stu:Student) {
    students ::= stu
  }
  def apply(key:String):Option[Student] = {
    students.find(s => s.id==key || s.name==key)
  }
}
```

这里的 apply 方法返回 Option[Student]，因为可能没有匹配的学生。在这种情况下，它返回值 None。否则，它将返回带有适当 Student 数据的 Some[Student]。有了这个，你可以编写以下代码。

```scala
val course=new CourseSection("CSCI",1321,
    "Principles of Programming II")
course.addStudent(john)
course("0123456").get.quizzes += 88
```

这会创建一个新课程，然后添加我们上面在变量 john 中创建的学生。最后一行按 ID 查找我们的学生并添加一个测验成绩。调用 get 是必需的，因为 apply 返回一个 Option。请注意，如果课程中没有匹配的学生，这段代码会导致错误。

## 16.1.4.5 update 方法

拥有 apply 方法对许多情况来说已经足够了。例如，对于不可变集合来说，这正是所需的全部。鉴于我们编写 CourseSection 类的方式，这也是我们所需要的全部。但是，如果你想对数组进行类似赋值的操作，这就不够了。基本上它只是查找东西，而不会更改东西。要做到这一点，你使用 update 方法。当 Scala 看到这样的表达式时

```scala
obj(args) = e
```

它将其转换为形式的调用

```scala
obj.update(args, e)
```

因此，你可以通过正确实现 update 方法来获得索引赋值。

## 16.1.4.6 方法重载

方法可以重载。这意味着，只要参数数量或参数类型不同，你就可以有两个同名的不同方法。方法重载的能力很有用，但你不想滥用它，因为它会让读者难以理解正在发生的事情，甚至会使代码变得模糊以至于无法编译。对于必须具有特定名称的特殊方法，重载是使用不同类型获得所需功能的唯一方式。

为了理解这一点，假设你有一个表示数字网格的类，也许用于电子表格。这是一种使用 apply 方法获取值很有意义的情况。但是，在电子表格中引用单元格有几种方式。程序中最明显的方法是传递两个 Int 作为行和列。但是，当你运行电子表格程序时，通常使用字母表示列、数字表示行来引用单元格。你可能希望允许以 String 和 Int（例如 "C", 13）或仅 String（例如 "C13"）的形式传递这些内容。通过重载，你可以像这里所示编写三个不同的 apply 方法和 update 方法。

```scala
class Spreadsheet(row: Int, columns: Int) {
  private val data = Array.fill(row, columns)(0.0)
  def apply(c: Int, r: Int): Double = data(r)(c)
  def update(c: Int, r: Int, v: Double) = data(r)(c) = v
  def apply(c: String, r: Int) : Double = data(r)(calcColumn(c))
  def update(c: String, r: Int, v: Double) = data(r)(calcColumn(c)) = v
  def apply(cell:String): Double = {
    val (c,r) = cell.partition(_.isLetter)
    data(r.toInt)(calcColumn(c))
  }
  def update(cell:String, v:Double) = {
    val (c,r) = cell.partition(_.isLetter)
    data(r.toInt)(calcColumn(c)) = v
  }
  private def calcColumn(c:String) : Int = {
    c.toLowerCase.foldLeft(0)((v,c) => v*26+(c-'a'))
  }
}
```

使用这段代码，你可以做这样的事情。

```scala
val ss = new Spreadsheet(10,10)
ss("c5") = 14
ss(3,8) = 24
println(ss("c", 5) + " " + ss("d", 8))
```

这提供了一种非常自然的方式来使用方便的任何样式访问元素。一般来说，如果可以使用略有不同的名称，你可能不应该重载方法。大多数时候，不同的名称会导致代码更不容易出错且更易于阅读。

## 16.1.4.7 向量示例

为了帮助演示这些不同的功能如何工作，我们将编写一个表示 3-D 向量的类。我们将为其提供 x、y 和 z 分量，然后定义我们希望能够对其执行的操作类型。我们必须为这个做出的第一个重大设计决定之一是希望向量对象是可变的还是不可变的。在这个示例中，我们将采用不可变版本，因为它更好地演示了函数式设计，并且在这里效果更好。这种方法更占用内存，在某些应用中可能更慢，因为它不会改变向量。但是，它通常会产生更好、更可靠的代码，在某些应用中会更快，因为它防止了防御性拷贝。这就是当你不希望你的对象版本被更改时，制作对象副本传递给其他代码的地方。

我们将从包含 *、+、-、* 和 / 运算符的类声明开始。它还有两个版本的 apply。最后有一个名为 toString 的方法，我们将在第 19 章中了解更多。此方法决定打印 Vect 类型对象时我们看到的内容。拥有一种帮助你看到正在发生的事情以纠正问题的形式非常有用。

```scala
class Vect(val x:Double, val y:Double, val z:Double) {
 def +(v:Vect):Vect = new Vect(x+v.x,y+v.y,z+v.z)
 def -(v:Vect):Vect = new Vect(x-v.x,y-v.y,z-v.z)
 def *(c:Double):Vect = new Vect(c*x,c*y,c*z)
 def /(c:Double):Vect = new Vect(x/c,y/c,z/c)
 def apply(i:Int):Double = i match {
 case 0 => x
 case 1 => y
 case 2 => z
 }
 def apply(is:Seq[Int]):Seq[Double] = {
 is.map(Array(x,y,z))
 }
 override def toString = "<"+x+", "+y+", "+z+">"
}
```

apply 的第一个版本允许你索引不同的坐标。它使用 match 表达式编写，当然还有其他做法。apply 的第二个版本更不寻常。它允许你通过传入一系列索引来获取 x、y 和 z 值作为序列。2

编写了这段代码后，我们可以实例化 Vect 类型的对象并对其执行指定的操作。

```scala
scala> val v1=new Vect(1,2,3)
v1: Vect = <1.0, 2.0, 3.0>
scala> val v2=new Vect(2,-4,7)
v2: Vect = <2.0, -4.0, 7.0>
scala> val v3=v1+v2
v3: Vect = <3.0, -2.0, 10.0>
scala> val v4=v3*6
v4: Vect = <24.0, -12.0, 60.0>
```

请注意，使用这里的代码，我们必须将标量放在乘号右侧。如果你尝试 8*v3，你会得到一个错误。这是因为 Scala 将其视为 (8).*(v3)。值 8 是一个 Int，它没有适用于 Vect 的 * 版本。可以绕过这一点，但这需要一个称为隐式转换的更高级概念，我们暂时不想考虑。目前，我们很乐意将标量放在右侧。

3-向量还有另外两个常见操作：点积和叉积。点积返回一个标量，叉积返回一个向量。编写这些时，我们必须做出一个重大决定：我们希望它们是符号还是单词？我们不能对两者都只使用 *，因为 Scala 无法弄清楚我们在任何给定时间想使用哪一个。而且，读代码的人可能也无法弄清楚。Scala 确实给我们提供了使用多个运算符符号的更长符号名称的能力。所以也许点积用 **++**，叉积用 **--**。你不能使用 **++** 和 **++**，因为 * 和 x 不是运算符字符。在这种情况下选择 + 和 - 基于对点积和叉积公式的了解，但两者都不太合适，大多数人也不会将其读作点积和叉积。出于这个原因，我们将坚持使用普通的字母方法名。

```scala
def dot(v:Vect):Double = x*v.x+y*v.y+z*v.z
def cross(v:Vect):Vect =
new Vect(y*v.z-z*v.y,z*v.x-x*v.z,x*v.y-y*v.x)
```

我们仍然可以在运算符表示法中使用这些。唯一的问题是字符的优先级低于乘法，因此必须使用括号来强制执行操作顺序。

因为这些是不可变的，所以没有提供 update 方法。理论上，你可以使它们可变并提供一个 update。你可能还希望提供 +=、-=、*= 和 /= 运算符，它们进行变异而不是制作新副本。这样做留给读者作为练习。

2 这种索引类型在 MATLAB® 中是标准操作，处理数组和矩阵是该语言的主要用途。

