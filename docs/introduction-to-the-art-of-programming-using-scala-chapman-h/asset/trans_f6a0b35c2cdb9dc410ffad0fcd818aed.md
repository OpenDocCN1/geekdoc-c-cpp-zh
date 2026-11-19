

```scala
timer.stop()
button.text = "Start"
}
contents += button
} => BorderPanel.Position.North
}
propPanel
```

```scala
override def toString = "Bouncing Balls"
def toXML : xml.Node =
<drawBouncingBalls>
{balls.map(_.toXML)}
</drawBouncingBalls>
}
```

```scala
object DrawBouncingBalls {
def apply(p: DrawTransform, data: xml.Node) = {
new DrawBouncingBalls(p,Vector((data \ "ball").map(bxml => {
val x = (bxml \ "@x").text.toDouble
val y = (bxml \ "@y").text.toDouble
val vx = (bxml \ "@vx").text.toDouble
val vy = (bxml \ "@vy").text.toDouble
val size = (bxml \ "@size").text.toDouble
Ball(x, y, vx, vy, size)
}):_*))
}
}
```

```scala
def apply(p: DrawTransform, minSize: Double = 0.01, maxSize: Double = 0.05) = {
new DrawBouncingBalls(p, Vector.fill(20) {
val size = minSize + math.random * (maxSize - minSize)
Ball(size + math.random * (1 - 2 * size), size = math.random * (1 - 2 * size),
(math.random - 0.5) * 0.02, (math.random - 0.5) * 0.02, size)
})
}
```

```scala
case class Ball(x: Double, y: Double, vx: Double, vy: Double, size: Double) {
def toXML = <ball x={x.toString} y={y.toString}
vx={vx.toString} vy={vy.toString} size={size.toString}/>
}
```

为了使集合能够以两种方式正确序列化，需要将创建球的代码移至伴生对象的 apply 方法中。此外，计时器需要是瞬态的，以便在加载文件后，属性面板上的按钮仍能继续工作。

剩下唯一需要转换的类型是 DrawTransform。为支持默认序列化而对该类型所做的修改相当微小。而针对 XML 序列化的修改则稍显重要。

```scala
class DrawTransform(val parent: DrawTransform,
private var transformType: DrawTransform.TransformType.Value =
DrawTransform.TransformType.Translate,
private val transformValue: Array[Double] = Array.fill(3)(0.0)
) extends Drawable {
private val subnodes = mutable.Buffer[Drawable]()
@transient private var propPanel: Component = null
import DrawTransform.TransformType._
...
```

```scala
def toXML : xml.Node =
<drawTransform type={transformType.id.toString}>
values={transformValue.mkString(":")}>
{subnodes.map(_.toXML)}
</DrawTransform>
```

```scala
private def buildTransform: AffineTransform = transformType match {
case Translate =>
AffineTransform.getTranslateInstance(transformValue(0), transformValue(1))
case Rotate =>
AffineTransform.getRotateInstance(transformValue(0), transformValue(1),
transformValue(2))
case Scale =>
AffineTransform.getScaleInstance(transformValue(0), transformValue(1))
case Shear =>
AffineTransform.getShearInstance(transformValue(0), transformValue(1))
}
```

```scala
...
def drawing=(d: Drawing) {
iDrawing = d
subnodes.foreach(_.drawing = d)
}
```

```scala
...
}
object DrawTransform {
object TransformType extends Enumeration {
val Translate, Rotate, Scale, Shear = Value
}
```

```scala
def makeDrawable(p: DrawTransform, xml: xml.Node): Drawable = {
xml.label match {
case "drawTransform" => DrawTransform(p, xml)
case "drawRectangle" => DrawRectangle(p, xml)
case "drawEllipse" => DrawEllipse(p, xml)
case "drawMandelbrot" => DrawMandelbrot(p, xml)
case "drawBouncingBalls" => DrawBouncingBalls(p, xml)
case _ => throw new IllegalArgumentException("XML contains unknown type: " + xml)
}
}
```

```scala
def apply(p: DrawTransform, data: xml.Node) = {
  val ret = new DrawTransform(p, TransformType((data \ "@type").text.toInt),
    (data \ "@values").text.split(",").map(_.toDouble))
  data.child.filter { case x: Elem => true; case _ => false }
    .map(xml => makeDrawable(ret, xml)).foreach(ret.addChild)
  ret
}
```

转换类型的枚举已移至伴生对象，以消除其可能对序列化造成的问题。subnodes 成员未包含在参数列表中，因为在反序列化变换时，其下的 Drawables 需要将其作为父级。出于这个原因，我们需要先实例化一个尚未包含子项的完整变换，然后创建子项并将其添加到变换中。这一切都由伴生对象中的方法处理。最后，此处实现的 drawing = 方法不仅设置本地值，还会递归地为所有子节点设置值。

有了这些更改，你现在可以随心所欲地创建图形，并以三种样式之一将其保存，然后重新加载。在实际中，你可能会在二进制序列化和 XML 序列化方法之间进行选择，因为很少有应用程序需要同时支持两者。

## 22.6 本章结束材料

### 22.6.1 概念总结

- java.io 包包含许多有用的类型。有四个扩展的类型层次结构，分别以 InputStream、OutputStream、Reader 和 Writer 为根。前两个具有读写字节的操作。后两个操作字符。我们之前已了解如何使用 scala.io.Source 和 java.io.PrintWriter 进行文本访问，因此本章主要关注两个流层次结构。

- InputStream 和 OutputStream 类都是抽象的。它们的子类型有两种一般形式：一种是实际指定读写源或目标的，另一种是修改读写方式或功能的。FileInputStream 和 FileOutputStream 属于前一种类型。它们提供附加到文件的流行为。

- 异常是处理代码中意外情况或其他错误的一种方式。当出现问题时，可以抛出异常。然后，由调用发生错误的函数的代码来决定如何处理。
  - 异常处理通过 try-catch 表达式完成。可能失败的代码放在 try 块中。catch 偏函数包含针对编码者知道如何在该点处理的不同异常的情况。
  - 当抛出异常时，它会立即开始弹出调用栈，直到遇到可以处理它的 catch。如果不存在这样的 catch，它会一直到达调用栈的顶部并使该线程崩溃。

- 贷款模式是 Scala 中一种实用的方法，可轻松编写能够抛出异常的代码。

- 主要流类型还有其他不固有附加到源或目标的子类型。这些类会更改基本方法的行为或添加其他方法以提供新功能。你使用它们来“装饰”现有流。
  - 最常见的装饰形式之一是缓冲。这确保了磁盘访问等慢速操作以大块方式进行。
  - DataInputStream 和 DataOutputStream 提供了其他方法，允许你以二进制形式读取或写入数据。这通常比文本更快、更紧凑，但失去了人类可读性的便利性。
  - ObjectInputStream 和 ObjectOutputStream 在提供基本二进制数据读写功能的基础上更进一步，它们允许你序列化整个对象，前提是对象遵循某些规则。

### 22.6.2 练习

- 1. 将绘图的保存设为单个选项，并为对话框提供不同的文件类型和扩展名。

- 2. 在本章编写的代码中添加代码，如果出现问题，使用 Dialog.showMessage 弹出错误消息。

- 3. 所示的保存绘图代码存在一个重大错误，如果在没有打开绘图时尝试保存就会发生。找出这是什么，并编辑代码以修复它。

- 4. 创建一个名为 Matrix 的类，其内部包含一个 Array[Array[Double]]。编写代码，使你的类可以使用 Java 序列化、XML 和自定义二进制格式进行序列化和反序列化。

- 5. 创建一个包含 1,000,000 个整数值的二进制文件，使用 DataOutputStream 的 writeInt 写入。尝试在 DataInputStream 和 FileInputStream 之间不带和带 BufferedInputStream 的情况下将其读回。计时结果以查看在你的硬件上这有多大影响。

- 6. 编写一个包含十个值的整数二进制文件。使这些值都不同，也许是随机的。使用 xxd 尝试将每个值加一并将结果放入另一个文件。编写 Scala 代码读回该文件，看看你所做的是否有效。

- 7. 如果你完成了上一个练习并正在寻找重大挑战，尝试使用 Doubles 而不是 Ints 做同样的事情。

- 8. 编写代码将一些 XML 数据保存到文件。这里的挑战是，它应该写入 ZIP 文件，而不是纯文本。使用解压缩实用程序查看你所做的是否有效。另外，尝试使用 Scala 将其读回。

