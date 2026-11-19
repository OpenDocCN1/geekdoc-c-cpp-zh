
对其内容进行序列化。只有当所有内容都可序列化时，这才有效。如果你尝试在这里运行这段代码，你会发现它会抛出一个异常。

```scala
import java.io._

class OtherData(val id:String,val course:String)
class Student(val name:String,val grades:Array[Int],val od:OtherData) extends
  Serializable

object Main {
  def main(args:Array[String]) {
    val os = new ObjectOutputStream(new FileOutputStream("fall.bin"))
    val s = new Student("John",Array(98,90),new OtherData("0123","CS2"))
    os.writeObject(s)
    os.close()
  }
}
```

异常的详细信息如下所示。

```
java.io.NotSerializableException: OtherData
```

这段代码的问题在于 od: OtherData 是 Student 的一个成员，但它不可序列化。因此，当序列化过程到达 od 成员时，会失败。在这种情况下，只需让 OtherData 扩展 Serializable 即可轻松修复。在其他情况下，你不会拥有这种控制权，因为你正在处理的类型可能是由他人编写的，并且不可序列化。

处理不可序列化信息的一种方法是干脆不将其写出。在其他一些情况下，这种方法也是有效的。例如，DrawRectangle 类型保留 propPanel 变量，以便用户每次查看设置时都不会创建新的图形用户界面（GUI）组件。但是，如果你保存一个 DrawRectangle，则没有必要保存与 GUI 组件相关的所有信息。这些信息可以从其他信息中轻松重新创建。要在 Scala 中做到这一点，我们使用一个注解。

注解由一个以 @ 开头的普通名称指定。注解提供关于程序的元信息。即由更高级别的工具使用，并不真正属于常规程序代码的信息。Scala 编译器中包含许多标准注解。你可以在 API 中识别它们，因为它们以小写字母开头。与序列化相关的两个注解是 @transient 和 @SerialVersionUID。如果你有一个类中不希望被序列化的成员，只需用 @transient 对其进行注解。这里我们有代码，其中 od 已经这样做了。

```scala
import java.io._

class OtherData(val id:String, val course:String)
class Student(val name:String,
  val grades:Array[Int],
  @transient val od:OtherData) extends Serializable

object Main {
  def main(args:Array[String]) {
    val oos = new ObjectOutputStream(new FileOutputStream("pass.bin"))
    val s = new Student("John",Array(98,90),new OtherData("0123","CS2"))
    oos.writeObject(s)
    oos.close()

    val ois = new ObjectInputStream(new FileInputStream("pass.bin"))
    ois.readObject() match {
      case s2: Student => println(s2.name+ " "+s2.grades+ " "+s2.od)
      case _ => println("Unknown type read.")
    }
    ois.close()
  }
}
```

这段代码还会读回对象并打印不同的字段。这样做是为了说明当你读取带有 transient 字段的序列化对象时会发生什么。该字段不是序列化的一部分，因此当对象被读回时，该字段会被赋予默认值。对于 AnyRef 的任何子类型，默认值均为 null。运行这段代码会向你显示，打印的最后一个值确实是 null。

另一个注解 @SerialVersionUID 用于为类型附加版本号。这样做是为了在重新加载对象时，可以将保存版本的版本号与加载版本的版本号进行比较，以确保它们相同。Java 会自动为你生成这些版本号，但每当类型的代码发生变化时，它们几乎都会改变。这会导致保存的文件损坏，即使它们本可以正常工作。为了防止这种情况，你可以考虑在类型声明之前放置此注解，后跟一个数字 ID 参数。

这对你的编程意味着，任何 transient 的东西通常都必须是 var 而不是 val。这是因为当你反序列化这样的对象时，该成员将拥有一个几乎肯定需要更改的默认值。另一方面，使用任何 transient 成员的地方可能需要有条件代码，如果值未正确设置，则初始化这些值。这正是我们在创建的 Drawable 类型中对 propPanel 所做的。如果字段被频繁访问，你应该考虑拥有一个仅通过方法访问的私有局部 var。下面是遵循该规则的 Student 的替代版本。

```scala
class Student(val name:String,
  val grades:Array[Int],
  @transient private var lod:OtherData) extends Serializable {
  assert(lod != null)
  def od : OtherData = {
    if(lod==null) {
      lod = new OtherData("012345","Default")
    }
    lod
  }
}
```

你可以将此版本替换到上面的代码中，打印输出中将不再出现 null。这是因为现在对 s2.od 的引用是对方法的调用，如果成员 lod 未被赋值，该方法将创建一个默认值。

## 自定义序列化

默认序列化在许多情况下都很出色。但是，对于某些类型，它可能非常低效。此外，可能存在这样的情况：即使某个成员不可序列化，你也确实需要为其存储信息。出于这个原因，可以覆盖默认实现并使用你自己的自定义序列化。

要覆盖默认实现，你需要实现私有方法 writeObject(oos:ObjectOutputStream) 和 readObject(ois:ObjectInputStream)。在这些方法中，你首先要做的分别是调用 oos.defaultWriteObject() 和 ois.defaultReadObject()。这将写出或读入所有应作为默认序列化一部分的信息。即使没有要序列化的字段，你仍然需要调用它。之后，你向流中写入或从流中读取。下面是使用此方法的 Student 示例。

```scala
class Student(val name:String,
                  val grades:Array[Int],
                  @transient private var lod:OtherData) extends Serializable {
  assert(lod != null)
  def od = lod
  private def writeObject(oos:ObjectOutputStream) {
    oos.defaultWriteObject()
    oos.writeUTF(od.id)
    oos.writeUTF(od.course)
  }
  private def readObject(ois:ObjectInputStream) {
    ois.defaultReadObject()
    lod = new OtherData(ois.readUTF(), ois.readUTF())
  }
}
```

lod 成员仍然是一个私有 var。它需要是私有的，因为它是一个 var。它需要是 var，因为 readObject 中对其进行赋值的那一行。外部代码使用 od 方法访问该值。请注意，在这种情况下该方法更简单，因为它不需要检查 lod 的值。

这个例子可能看起来有点傻，但找到自定义序列化的实际用途并不难。我们在第 12 章中介绍的 java.awt.image.BufferedImage 类恰好不可序列化。这种类型使用频率很高，你可能会发现如果它能与对象一起写入会很有帮助。下面演示了你可能如何做到这一点。

```scala
class Painting(val name:String,
                   // ...
                   // transient private var lImg:BufferedImage) extends Serializable {
  assert(lImg != null)
  def img = lImg
  private def writeObject(oos:ObjectOutputStream) {
    oos.defaultWriteObject()
    oos.writeInt(img.getWidth())
    oos.writeInt(img.getHeight())
    oos.writeInt(img.getType())
    for(i <- 0 until img.getWidth(); j <- 0 until img.getHeight()) {
      oos.writeInt(img.getRGB(i,j))
    }
  }
  private def readObject(ois:ObjectInputStream) {
    ois.defaultReadObject()
    val (w,h,t) = (ois.readInt(), ois.readInt(), ois.readInt())
    img = new BufferedImage(w,h,t)
    for(i <- 0 until w; j <- 0 until h) {
        img.setRGB(i,j,ois.readInt())
    }
  }
}
```

这段代码首先写入图像的宽度、高度和类型，然后跟上所有红绿蓝（RGB）像素值。在读回对象时，先读取前三个值，然后创建图像，接着读取图像的其余部分。

## 22.4.3.2 XML 序列化

Java 的默认序列化带有二进制格式的标准优势和局限性。此外，它仅适用于在 Java 虚拟机（JVM）下运行的程序。这不仅包括 Java 和 Scala，还包括许多其他语言。它不包括所有语言。C 和 C++ 是没有 JVM 实现的语言的突出例子。也有一些情况下，你不需要二进制格式的优势，而更希望拥有 XML 的可移植性和可读性。

没有内置方法将对象转换为 XML 或将其读回，但你可以相当容易地将这种功能添加到自己的代码中。为此，我们将对每个希望能够序列化的类遵循三条相当简单的规则。

- 在类中放置一个 `toXML : scala.xml.Node` 方法，返回一个包含你想要为这些对象保存的所有信息的 XML 元素。
- 包含一个带有 `apply(node:scala.xml.Node) : Type` 方法的伴生对象，该方法反序列化 XML 节点并返回你创建的类型的对象。
- 将所有要序列化的字段设为类的参数。

如果你在类型之间始终如一地这样做，当一个类型包含对另一个类型的引用时，你可以简单地在该类型上调用 `toXML`。6 你可以使用 `scala.xml.XML` 中的常规方法从文件读取 XML 或将其写回文件。

## 压缩流

如果你在电脑上花了很多时间做事情或从互联网下载文件，那么很有可能在某个时候遇到过 ZIP 文件。Windows® 中的压缩文件使用这种格式。它允许你将许多文件合并为一个，对于某些文件，特别是存储文本数据的文件，它使它们大大
