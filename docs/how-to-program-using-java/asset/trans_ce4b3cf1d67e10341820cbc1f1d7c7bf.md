

## 使用文件进行输入和输出

以案例研究程序为例，很明显，只有最基本的程序才能在不从文件接收输入且不向文件写入至少一些数据的情况下运行。但是，到目前为止，我们还没有学习如何在 Java 中实现这一点。幸运的是，帮助就在身边，因为 Java 提供了各种允许你读取、写入和以其他方式操作文件的类。这些类位于包 `java.io` 中，我们将简要讨论其中仅有的两个类（`FileReader` 和 `FileWriter`），以及两个处理读取和写入缓冲以提高效率的包装类。

直接使用 `FileReader` 和 `FileWriter` 类传输数据的开销可能非常大，尤其是当需要以许多小块的方式访问大量数据时。回想一下书中开头附近的烹饪类比——在称量 200 克糖时，一次抓一把将内容物倒入秤中，比一次一颗粒甚至一勺子更容易、更高效。

同样，对于文件读取和写入，以少量大块（例如一次一行）读写，远比以大量小块（例如逐字或逐字符）读写要高效得多。Java 提供了两个类，`BufferedReader` 和 `BufferedWriter`，它们负责以大块读写数据，有时甚至程序员都不知道。使用缓冲类的另一个方便的副作用是，初学者更容易学习其接口；`FileReader` 和 `FileWriter` 类倾向于一次操作一个字符或字符数组，但缓冲类隐藏了这种复杂性，允许程序员完全使用更熟悉的对象，例如 `Strings`。有关所有这些类的完整详细信息可以在 API 文档中找到。

最后要提到的一点是，在 Java 中执行文件输入或输出时，这一点很重要，即几乎所有方法都可能抛出异常（通常是 `IOException`），因此调用文件输入或输出代码的方法应包含一个带有匹配 `catch` 块的 `try` 块来处理异常。

### 从文件读取数据

`FileReader` 有多个构造函数，我们将使用的那个接受一个参数，即一个 `String`，包含我们要读取的文件的路径：

```
FileReader file = new FileReader ("c:\\path\\to\\file");
```

为了使读取更高效，我们将 `FileReader` 对象作为参数传递给 `BufferedReader` 构造函数：

```
FileReader file = new FileReader ("c:\\path\\to\\file");
BufferedReader reader = new BufferedReader (file);
```

可以合并这两条语句，通过即时创建 `FileReader` 对象（在这种情况下没问题，因为我们不需要再次直接访问该对象）：

```
BufferedReader reader = new BufferedReader
(new FileReader ("c:\\path\\to\\file"));
```

使用 `BufferedReader` 读取数据很容易。在内部，该类会跟踪文件中的当前位置，我们将讨论的唯一方法 readLine，会从当前位置读取所有数据，直到但不包括下一个回车符。让我们创建一个虚拟文件来测试这一点：

```
This is a line of text.
This is another line.
```

保存文件并确保记住其名称。为了讨论方便，我们将其命名为 testfile.txt。现在初始化读取器对象（记得包含相应的库）：

```java
import java.io.*; // IMPORTANT!
try (
    BufferedReader reader = new BufferedReader (new FileReader ("testfile.txt"));
) catch (IOException ioe) {
    System.err.println ("Error reading from testfile.txt");
    // ioe.printStackTrace (); // uncomment for more verbose output
}
```

我们现在可以使用 readLine 方法从文件中读取：

```java
System.out.println (reader.readLine ());
```

这将产生以下输出：

```
This is a line of text.
```

读取整个文件并不像在循环中包含 readLine 调用那样简单，因为到达文件末尾时不会抛出异常。幸运的是，当 readLine 方法尝试读取文件末尾之后时，它会返回特殊值 null，因此我们可以在循环中包含对此的检查：

```java
String tmpString = "";
do {
    System.out.println (tmpString);
    tmpString = reader.readLine ();
} while (tmpString != null);
```

这段代码应该遍历文件，逐行打印每一行。当到达文件末尾时，readLine 方法返回值 null，检查 tmpString != null 失败，控制权跳出循环。

我们需要做的最后一件事是关闭输入流。这可以防止文件损坏，并释放系统可在其他地方使用的资源。关闭流的方法名为 close：

```java
reader.close ();
```

### 向文件写入数据

我们已经遇到了文件输入所需的类，现在让我们看看它们的“同伙”，即输出类。正如我们在本节开头所说，这些类称为 FileWriter 和 BufferedWriter，它们的行为同样相当容易理解。

与上面创建读取器对象的方式类似，我们创建一个 BufferedWriter 对象，它接受一个 FileWriter 对象作为参数。这个 FileWriter 对象又接受一个包含文件名的 String 作为参数。这一切都在必需的 try 块内进行，其下方配有伴随的 catch 块。

创建写入器对象很简单：

```
BufferedWriter writer = new BufferedWriter
(new FileWriter ("c:\path\to\file"));
```

同样，我们只需要少数几个方法。第一个是 write 方法，它接受一个 String 作为参数，并将该 String 的内容写入文件：

```
writer.write ("testing 1 2 3");
```

与更熟悉的 System.out.print 方法相比，此方法的一个局限是，你应该只传递一个 String 作为参数。此方法的另一个版本接受一个 int，但它做的是完全不同的事情，并可能引起各种混淆。幸运的是，有一种方法可以强制编译器和 JVM 将不同类型的内容视为 String，因为我们可以将任何这些值追加到 String 上，我们只需将它们追加到一个空 String 上：

```
writer.write ("" + 4); // writes the String '4' to the file
```

还值得记住的是，write 方法会精确地写入你告诉它的内容，因此如果你想写入一行文本，你需要确保在行末也写入 '\n'（换行符）字符！

我们需要知道的第二个方法是 close 方法，原因与前面为读取器类概述的相同。语法完全相同：

```
writer.close (); // close the output stream
```

然而，这还不是全部。由于我们正在缓冲要输出的数据，我们需要确保在关闭输出流之前，所有数据都已写入文件。有一个第三个方法 flush，它强制将缓冲区的内容传输到文件（称为刷新缓冲区）。这在文件写入代码中经常出现：

```
writer.flush (); // write every last byte
writer.close (); // close file
```

那么，让我们看一些文件写入的示例代码。然后我们将重新审视案例研究，将所学内容融入到真实程序中。

```java
import java.io.*;
...
try {
 BufferedWriter writer = new BufferedWriter
 (new FileWriter ("testfile.txt"));
 writer.write ("Oh let the sun beat down upon my face\n");
 // any other output we wish
 writer.flush (); // flush the buffer
}
```

- 事实上，如果我们实例化一个 PrintWriter 对象（来自包 java.io），并将此 BufferedWriter 对象作为参数，我们将可以访问与 System.out 类相同的 print 和 println 方法。这意味着我们可以使用 printWriter.println(line)，而不是 writer.write(line + "\n")。自己试一下。

