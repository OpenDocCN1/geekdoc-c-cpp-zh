

已清除：

```
user_field.text = ""
user_field.requestFocus
```

显然，方法 requestFocus 会将焦点移动到其被调用的组件上。

在许多情况下，我们希望用户在文本字段中输入特定类型的内容。例如，如果构建一个处理所得税报表的应用程序，那么大多数字段将是数值型，且最多包含两位小数。因此，为了减少不必要的检查，最好只允许在特定文本字段中输入某些类型的字符。在 Scala 中，使用 FormattedTextField 时可以使用此功能。不幸的是，要正确使用此类，需要了解大量 Java 类。因此，我们不会采用此方案。另一方面，我们将介绍一个更简单的方案，该方案仅使用 Java 的 MaskFormatter。此类根据字符串生成格式化程序。该字符串可以包含普通字符和表 6.1 中显示的特殊格式字符。例如，字符串 "€ ####" 可用于创建一个显示欧元符号且用户必须输入小于 1000 欧元金额的文本字段。作为设计原则，我们认为

### 表 6.1 MaskFormatter 掩码中可能出现的特殊字符

| 字符 | 描述 |
|---|---|
| # | 任何有效的十进制数字（即，c.isDigit，其中 c 是 Char，如果 c 是十进制数字则方法 isDigit 返回 true，将返回 true） |
| ' | 转义字符，用于转义任何特殊格式字符 |
| U | 任何字母字符（即，c.isLetter，如果 c 是拉丁文、希腊文等字母则方法 isLetter 返回 true，将返回 true），所有大写字母映射为大写 |
| L | 任何字母字符，所有大写字母映射为小写 |
| A | 任何字母或数字字符 |
| ? | 任何字母字符。不执行任何转换 |
| * | 任何字符 |
| H | 任何十六进制数字（即，0–9、a–f 或 A–F） |

在 Scala 代码中直接使用 Java 类应保持最小化。因此，我们定义了这个新的 MaskFormatter 组件，以便该类的用户仅隐式地使用 Java 类。以下代码定义了这个类：

```
class MaskedTextField(format: String)
extends TextComponent.HasColumns {
  var formatter : javax.swing.text.MaskFormatter = null
  try {
    formatter = new javax.swing.text.MaskFormatter(format)
  } catch {
    case e : java.text.ParseException =>
      println("bad formatter")
      exit(-1)
  }
  override lazy val peer: javax.swing.JFormattedTextField =
    new javax.swing.JFormattedTextField(formatter)
  def columns: Int = peer.getColumns
  def columns_=(n: Int) = peer.setColumns(n)
}
```

方法 text 未定义，因为它是从特质 TextComponent.HasColumns 继承的，该特质是类 TextComponent 的“子类”。请注意，特质 TextComponent.HasColumns 将“字段” columns 定义为抽象，这就是为什么我们需要定义它的原因。同样，特质 TextComponent.HasRows 将“字段” rows 定义为抽象，因此任何扩展它的类都必须显式定义它。

## 6.10 表格

表格是一种 GUI 组件，可用于以表格形式显示数据（例如，可以将电子表格视为典型的以表格形式显示数据的应用程序）。通常，无法修改任何单元格的内容，但可选地，程序设计者可以允许用户编辑数据。显然，表格显示的数据不是表格的一部分，例如，可以使用同一个表格显示不同的数据集。

可以通过创建类 Table 的实例来构建表格。为了构建表格，可以向构造函数提供两个数组或两个整数。在第一种情况下，第一个数组实际上是类型 Any 的数组的数组，包含表格中显示的数据，而第二个数组包含用作行名的字符串。在第二种情况下，我们创建一个包含

| 第一作者 | 第二作者 | 第三作者 | 标题 | 副标题 | 出版社 | 地址 | 年份 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 阿波斯托洛斯·西罗普洛斯 | 无作者 | 无作者 | 超文本 | 计算机科学 | 施普林格 | 纽约 | 2000 |
| 阿波斯托洛斯·西罗普洛斯 | 安东尼奥斯·措索米蒂斯 | 尼克·索弗罗尼乌 | 数字排版 | ...简介 | 施普林格 | 纽约 | 2003 |
| 克里斯·劳伦斯 | 无作者 | 无作者 | 通往 Scala 的步骤 | | 剑桥大... | 纽约 | 2010 |
| 唐纳德·克努斯 | 无作者 | 无作者 | 标准类型... | | 艾迪生-韦斯利 | 麻省雷丁 | 2003 |
| 亚伯拉罕·埃斯卡菲 | 无作者 | 无作者 | 给急性子的 TeX | 第 11 版，练习... | 艾迪生-韦斯利 | 麻省雷丁 | 1998 |

图 6.39 数据来自 XML 文件的典型表格。

$n \times m$ 个单元格，其中 $n$ 和 $m$ 分别是第一个和第二个整数参数。图 6.39 所示的表格是使用第一个构造函数创建的，而数据是从 XML 文件读取的。以下代码展示了表格的构建方式：

```
def top = new MainFrame {
  title = "XML Display"
  val columnNames = Array("First Author",
    "Second Author",
    "Third Author",
    "Title",
    "Subtitle",
    "Publisher",
    "Address",
    "Year")
  val table = new Table(books.toArray, columnNames) {
    preferredViewportSize = new java.awt.Dimension(900,200)
  }
  contents = new ScrollPane { contents = table }
}
```

类 java.awt.Dimension 是一个封装组件宽度和高度的类，分别在字段 width 和 height 中。实际上，“字段” preferredSize 获取此类的实例作为值。

## 练习 6.20 包含 XML 内容的输入文件具有以下格式：

```
<library>
<book>
<authors><author>A.B</author>...</authors>
<title>Title</title>
<subtitle>Subtitle</subtitle>
<publisher>Publisher</publisher>
<address>Address</address>
<year>2010</year>
</book>
......
</library>
```

按设计，最多可以有三个 <author> 元素。XML 内容将使用以下命令加载

```
var library = XML.loadFile("library.xml")
```

而它必须存储在以下数组中：

```
var books : List[Array[Any]] = Nil
```

编写“填充”数组 books 的代码。

类 Table 的定义并不十分灵活。目前无法轻松添加或删除行。因此，我们无法轻松将 XML 查看器转换为 XML 编辑器。为了能够添加/删除行，我们需要能够传递 ArrayBuffer 而不是 Array。大致来说，ArrayBuffer 是一个可以增长的数组。以下与语言解释器的交互展示了 ArrayBuffer 的基本功能（出于排版原因，输出已被截断）：

```
scala> import scala.collection.mutable._
import scala.collection.mutable._

scala> var A = new ArrayBuffer[Int]
A: scala.collection.mutable.ArrayBuffer[Int] = ArrayBuffer()

scala> A += 2 //append element

scala> A += 3

scala> A
res2: ArrayBuffer[Int] = ArrayBuffer(2, 3)

scala> A.+:(1) //prepend element
scala> A
res2: ArrayBuffer[Int] = ArrayBuffer(1, 2, 3)

scala> A.remove(2) //remove element
res5: Int = 3

scala> A
res2: ArrayBuffer[Int] = ArrayBuffer(1, 2)
```

或者，可以定义一个新的表格模型。一般来说，正确操作表格需要深入了解 javax.swing.JTable，这超出了本书的范围，因此我们在此结束对表格及其功能的介绍。

## 6.11 小应用程序

小应用程序是用任何语言编写、运行在 JVM 之上的程序，可以像图像一样包含在 HTML 页面中。要查看此类页面，需要使用支持 Java 技术的浏览器（默认情况下，大多数当前浏览器都支持 Java 技术）。要在 HTML 页面中包含小应用程序，需要了解 HTML <APPLET> 标签的基础知识。但是，为了满足我们的需求，以下标签的一般形式就足够了：

```
<applet code="AppletSubclass.class"
archive="custom.jar,scala-swing.jar,scala-library.jar"
width="500" height="500">
</applet>
```

属性 archive 用于指定一个或多个 Java 归档文件的位置。在此特定示例中，我们列出了标准 Scala 库归档文件 scala-library.jar 和 scala-swing.jar。当然，更好的做法是将这些库与最终归档文件捆绑在一起（有关更多详细信息，请参见附录 B），但在这里我们希望尽可能简单。

构建小应用程序与构建普通 GUI 应用程序类似。但是，存在一些差异。以下骨架代码展示了小应用程序的一般结构：

```
class SkeletonApplet extends Applet {
object ui extends UI with Reactor {
override def init : Unit = { ... }
override def start : Unit = { ... }
override def stop : Unit = { ... }
}
}
```

抽象类 Applet.UI 声明了上面显示的三个方法，并提供了“字段” contents 的重新定义。特质 Reactor 定义了方法 listenTo 和 deafTo，其效果是从事件监听器中移除事件。浏览器调用方法 init 以通知小应用程序它已加载到系统中，调用方法 start 以通知小应用程序应开始执行，并调用方法 stop 以通知小应用程序应停止执行。通常，应使用 init 来初始化一些变量，不过，在大多数情况下这并非必要。因此，可以将小应用程序的全部代码放在

