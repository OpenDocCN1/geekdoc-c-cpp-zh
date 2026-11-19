

使用 List 和 Array 类型时，你已经看到它们是参数化的。我们可以创建 List[Int] 或 List[String]。迭代器也是如此。Source 和 BufferedSource 类型具体是 Iterator[Char]。这意味着它们天然地作用于单个字符。如果你调用 map 或 filter 之类的函数，或者将 Iterator 转换为 List 或 Array，结果将是一堆字符。

从技术上讲，你想要的所有数据都是字符形式，但以这种格式操作可能有点困难。出于这个原因，有一个名为 getLines 的方法，它会返回一个不同的 Iterator。这个新 Iterator 的类型是 Iterator[String]，每个元素都是文件中的一整行，末尾没有换行符。

### 9.3.2 String split 方法

即使是行也不总是那么有用，因为每行可能包含多个数据片段。将 String 分割成不同片段的方法有很多种。对于大多数用途，其中最简单的是 split 方法。split 方法接受一个 String 参数，该参数应为你想要分割的片段之间的分隔符。然后它将返回一个 Array[String]，包含被该分隔符分隔的所有内容。下面是一个简单的例子。

```
scala> "This is a test.".split(" ")
res4: Array[java.lang.String] = Array(This, is, a, test.)
```

字符串 "This is a test." 使用单个空格作为分隔符进行分割。结果中的每个元素都是字符串中的一个单词。

从技术上讲，split 的参数是一个正则表达式。我们将在第 30 章之前不深入探讨正则表达式的细节。此时值得提及的只有几点。正则表达式可以包含多个字符。此外，字符 "+" 和 "*" 具有特殊含义。"+" 表示其前面的字符可以出现一次或多次，而 "*" 表示它可以出现零次或多次。此时值得提及这一点，因为输入中单词之间可能有多个空格，这并不罕见。为处理这种情况，你通常会使用 " +" 调用 split，而不是仅使用一个空格。

现在我们想要结合逐行读取文件的能力，将 split 方法付诸实践。我们想要创建代码，从文件中读取数值数据到一个二维数据结构中。在此情况下，我们将创建一个二维 Array，因为直接访问功能对我们想要使用此功能的大多数应用都很有用。我们将以两种不同的方式来做这一点。我们将把它分解为两个函数。第一个函数将适用于任何 Iterator[String]，并返回我们想要的 Array[Array[Double]]。Iterator[String] 很有帮助，因为 getLines 会给我们这个，而且这比强制将其作为文件更灵活。第二个函数将接受一个文件名并返回 Array[Array[Double]]。它本身不会做太多事情，只是使用 Source 读取文件并将该 Iterator 传递给第一个函数。两个函数还将接受 split 的分隔符，以便调用者可以选择分割的内容。

```
def dataGrid(lines:Iterator[String],delim:String):Array[Array[Double]] = {
lines.map(s => s.split(delim).map(_.toDouble)).toArray
}
```

```
def fileToDataGrid(fileName:String,delim:String):Array[Array[Double]] = {
dataGrid(Source.fromFile(fileName).getLines,delim)
}
```

现在我们可以通过对名为 numbers.txt 的文件进行调用来演示其工作原理。该文件包含一个 3x3 单位矩阵的值，值之间用逗号分隔，如下所示。

```
1.0, 0.0, 0.0
0.0, 1.0, 0.0
0.0, 0.0, 1.0
```

选择 CSV 格式是特别的，因为如果你让 Excel® 仅写出数字的 CSV 格式，你会得到这样的结果。CSV 代表逗号分隔值（Comma Separated Values）。如果我们包含非数值数据，情况会更复杂。在 CSV 文件中，任何非数值内容都放在双引号内。我们暂时忽略这一点，仅处理数字。

我们可以读取此文件并在 REPL 中查看结果。

```
scala> fileToDataGrid("numbers.txt", ",")
res0: Array[Array[Double]] = Array(Array(1.0, 0.0, 0.0),
        Array(0.0, 1.0, 0.0),
        Array(0.0, 0.0, 1.0))
```

这里的内容应该都很清楚，唯一可能的例外是分隔符。对于此文件，使用分隔符 " , " 也可以工作。但是，该分隔符不够健壮。如果逗号前后有任何额外的空格，它就会失败。如果逗号后面漏掉了空格，它也会失败。

即使使用这个分隔符，dataGrid 方法也有改进的空间。我们并不打算让它处理字符串，因此如果文件中存在非数字字符串导致此函数崩溃，我们不认为这是个问题。更成问题的是，它也不能很好地处理空白。在 CSV 文件中，可能出现两种空白：一种是两个逗号之间没有任何内容，另一种是完全空白的行。如果文件中当前出现这两种情况之一，我们的代码将无法正常响应。我们可以通过添加一些额外逻辑在当前版本中修复这个问题，但只要我们只需跳过空白，使用 for 循环和 if 守卫会更容易。

```
def dataGrid(lines:Iterator[String],delim:String):Array[Array[Double]] = {
  (for(l <- lines; if(!l.trim.isEmpty)) yield {
    for(n <- l.split(delim); if(!n.trim.isEmpty)) yield n.trim.toDouble
  }).toArray
}
```

if 守卫使得跳过不符合我们要求的内容变得容易。在此情况下，我们想要的是一个非空字符串。String 上的 trim 方法会返回一个新字符串，其中所有前导和尾随空白都被移除。

### 9.3.3 从其他来源读取

scala.io.Source 对象的一个好处是，它不仅只有 fromFile 方法可用于读取文件。事实上，scala.io.Source 中有不少以 from 开头的不同方法。我们这里只考虑其中一个，不过你当然可以去 API 查看其他方法。你可能会觉得最有趣的一个是 fromURL(s:String) 方法。URL 代表统一资源定位符（Uniform Resource Locator），是你在网页浏览器地址栏中输入的内容。你调用此方法并传入一个作为 String 的 URL，这与你在网页浏览器中输入的内容非常相似。

这使得让程序从网页读取信息变得非常容易。

例如，执行以下行将把我的网页内容作为字符串返回。

```
Source.fromURL("http://www.cs.trinity.edu/~mlevis/").mkString
```

你可以用这个 Source 做与使用文件 Source 相同的一切操作。与文件一样，Source 是一个 Iterator，因此在不调用 reset 的情况下只能读取一遍。这也很合理，因为在现代计算机上，比从硬盘读取更慢的事情，就是从网页读取信息。

### 9.3.4 其他选项（基于 Java）

使用带有 getLines 的 scala.io.Source 的优势在于，你会得到一个基于 Scala 的 Iterator，它拥有你在使用 List 和 Array 类型时已经习惯的所有方法。然而，这并不意味着 Source 总是你的最佳选择。在许多情况下，你可能会发现 java.util.Scanner 类更好。

java.util.Scanner 类具有读取特定类型数据的方法，以及检查是否有特定类型数据可用的方法。以下是可用方法的示例。

- hasNext():Boolean - 检查是否有另一个“单词”。
- hasNextDouble():Boolean - 检查是否有 Double 准备好读取。
- hasNextInt():Boolean - 检查是否有 Int 准备好读取。
- hasNextLine():Boolean - 检查是否有文本行准备好读取。
- next():String - 读取下一个“单词”。
- nextDouble():Double - 读取下一个 Double。
- nextInt():Int - 读取下一个 Int。
- nextLine():String - 读取下一行文本。
- useDelimiter(pattern:String) - 更改用于分隔符的模式。

这个列表应该相当不言自明。唯一可能让人疑惑的是为什么“单词”加了引号。原因体现在上面列出的最后一个方法。当你想用 Scanner 读取一个“单词”时，它会读取到下一个分隔符，无论该分隔符是什么。默认情况下，它是任何空白字符的分组。

要使用 Scanner，你需要创建一个。为此，你可能需要导入 java.util.Scanner 并使用以下表达式。

```
import java.util.Scanner
import java.io.File
```

文件需要是一个具有 java.io.File 类型的表达式，这也需要通过 new 表达式创建，并且可能还需要导入。将这些组合在一起，你可以将类似这样的内容放入程序中，以读取并打印一堆 Int。

```
val sc = new Scanner(new File("numbers.txt"))
while(sc.hasNextInt) {
```

