

话说回来，如果你知道某个特定文件包含文本，通常会发现使用 StreamReader 和 StreamWriter 类而不是 FileStream 类来读写它更方便。这是因为这些类工作在稍高一级的层面，并且专门用于读写文本。它们实现的方法能够根据流的内容自动检测停止读取文本的合适位置。具体来说：

- 这些类实现了一次读取或写入一行文本的方法，`StreamReader.ReadLine()` 和 `StreamWriter.WriteLine()`。在读取的情况下，这意味着流会自动为你确定下一个回车符的位置并在该点停止读取。在写入的情况下，这意味着流会自动将回车-换行组合附加到它写出的文本中。

- 使用 `StreamReader` 和 `StreamWriter` 类，你不需要担心文件中使用的编码（文本格式）。可能的编码包括 ASCII（每个字符 1 字节），或任何基于 Unicode 的格式，即 Unicode、UTF7、UTF8 和 UTF32。Windows 9x 系统上的文本文件始终是 ASCII，因为 Windows 9x 不支持 Unicode；但是，由于 Windows NT、2000、XP、2003、Vista、Windows Server 2008 和 Windows 7 都支持 Unicode，文本文件理论上可能包含 Unicode、UTF7、UTF8 或 UTF32 数据，而不是 ASCII 数据。惯例是，如果文件是 ASCII，我们将提供包含文本的内容。如果它是任何 Unicode 格式，这将由文件的前 2 或 3 字节指示，这些字节被设置为特定的值组合以指示文件中使用的格式。

这些字节称为 *字节代码标记*。当你使用任何标准 Windows 应用程序（例如记事本或 WordPad）打开文件时，你不需要担心这个问题，因为这些应用程序了解不同的编码方法，并会自动正确读取文件。这对 `StreamReader` 类也适用，它能正确读取任何这些格式的文件，而 `StreamWriter` 类能够使用你请求的任何编码技术来格式化它写出的文本。但是，如果你想使用 `FileStream` 类来读取和显示文本文件，则需要自己处理这个问题。

## StreamReader 类

`StreamReader` 用于读取文本文件。构造 `StreamReader` 在某些方面比构造 `FileStream` 实例更容易，因为使用 `StreamReader` 时不需要一些 `FileStream` 选项。特别是，模式和访问类型与 `StreamReader` 无关，因为使用 `StreamReader` 唯一能做的就是读取！此外，没有直接选项来指定共享权限。但是，有一些新选项：

- 你需要指定如何处理不同的编码方法。你可以指示 `StreamReader` 检查文件开头的字节代码标记以确定编码方法，或者直接告诉 `StreamReader` 假定文件使用指定的编码方法。

- 与其提供要读取的文件名，不如提供对另一个流的引用。

最后这个选项值得进一步讨论，因为它说明了将读写数据模型基于流概念的另一个优势。由于 `StreamReader` 工作在相对较高的层面，如果你有另一个流用于从其他来源读取数据，但你希望使用 `StreamReader` 提供的功能来处理该流，就好像它包含文本一样，那么你会发现这很有用。你可以通过简单地将此流的输出传递给 `StreamReader` 来实现这一点。这样一来，`StreamReader` 可以用于读取和处理来自任何数据源的数据——而不仅仅是文件。这基本上就是前面关于 `BinaryReader` 类讨论的情况。但是，在本书中，你仅使用 `StreamReader` 直接连接到文件。

这些可能性的结果是 `StreamReader` 拥有大量构造函数。不仅如此，还有一个 `FileInfo` 方法返回 `StreamReader` 引用：`OpenText()`。下面仅演示其中一些构造函数。

最简单的构造函数只接受一个文件名。这个 `StreamReader` 检查字节顺序标记以确定编码：

```
StreamReader sr = new StreamReader(@"C:\My Documents\ReadMe.txt");
```

或者，你可以指定假定使用 UTF8 编码：

```
StreamReader sr = new StreamReader(@"C:\My Documents\ReadMe.txt", Encoding.UTF8);
```

你通过使用 `System.Text.Encoding` 类上的几个属性之一来指定编码。这个类是一个抽象基类，从中派生出许多类，并实现实际执行文本编码的方法。每个属性返回适当类的实例，你可以使用的可能属性如下：

- ASCII
- Unicode
- UTF7
- UTF8
- UTF32
- BigEndianUnicode

下面的示例演示如何将 `StreamReader` 挂钩到 `FileStream`。这样做的优势是，你可以指定是否创建文件以及共享权限，而如果直接将 `StreamReader` 附加到文件，则无法做到这一点：

```
FileStream fs = new FileStream(@"C:\My Documents\ReadMe.txt", FileMode.Open, FileAccess.Read, FileShare.None); StreamReader sr = new StreamReader(fs);
```

在这个示例中，你指定 `StreamReader` 将查找字节代码标记以确定所使用的编码方法，就像它在下面的示例中所做的那样，在这些示例中，`StreamReader` 是从 `FileInfo` 实例获得的：

```
FileInfo myFile = new FileInfo(@"C:\My Documents\ReadMe.txt"); StreamReader sr = myFile.OpenText();
```

与 `FileStream` 一样，你应该在使用后始终关闭 `StreamReader`。如果不这样做，文件将保持对其他进程锁定（除非你使用 `FileStream` 构造 `StreamReader` 并指定了 `FileShare.ShareReadWrite`）：

```
sr.Close();
```

既然你已经费心实例化了一个 `StreamReader`，你就可以用它做些事情了。与 `FileStream` 一样，你将只看到读取数据的各种方式，其他不太常用的 `StreamReader` 方法留给 SDK 文档。

可能最容易使用的方法是 `ReadLine()`，它会一直读取直到行尾。它不包括返回字符串中标记行尾的回车-换行组合：

```
string nextLine = sr.ReadLine();
```

或者，你可以一次性将文件的其余部分（或严格地说，流的其余部分）捕获到一个字符串中：

```
string restOfStream = sr.ReadToEnd();
```

你可以读取一个字符：

```
int nextChar = sr.Read();
```

`Read()` 的这个重载将返回的字符强制转换为 `int`。这样做是为了在流已到达末尾时，有选项返回值 –1。

最后，你可以将指定数量的字符读取到一个数组中，并带有偏移量：

```
int nChars = 100;
char [] charArray = new char[nChars];
int nCharsRead = sr.Read(charArray, 0, nChars);
```

如果你请求读取的字符数多于文件中剩余的字符数，nCharsRead 将小于 nChars。

## StreamWriter 类

它的工作方式与 StreamReader 相同，只不过你只能使用 StreamWriter 将数据写入文件（或另一个流）。构造 StreamWriter 的可能性包括：

```
StreamWriter sw = new StreamWriter(@"C:\My Documents\ReadMe.txt");
```

这将使用 UTF8 编码，.NET 将其视为默认编码方法。如果需要，你可以指定替代编码：

```
StreamWriter sw = new StreamWriter(@"C:\My Documents\ReadMe.txt", true,
Encoding.ASCII);
```

在这个构造函数中，第二个参数是一个布尔值，指示是否应以追加模式打开文件。奇怪的是，没有只接受文件名和编码类的构造函数。

当然，你可能希望将 StreamWriter 挂钩到文件流，以便对打开文件的选项有更多控制：

```
FileStream fs = new FileStream(@"C:\My Documents\ReadMe.txt",
FileMode.CreateNew, FileAccess.Write, FileShare.Read);
StreamWriter sw = new StreamWriter(fs);
```

FileStream 不实现任何返回 StreamWriter 类的方法。

或者，如果你想创建新文件并开始向其中写入数据，你会发现这个序列很有用：

```
FileInfo myFile = new FileInfo(@"C:\My Documents\NewFile.txt");
StreamWriter sw = myFile.CreateText();
```

与所有其他流类一样，在使用完 StreamWriter 类后关闭它非常重要：

```
sw.Close();
```

向流写入数据是通过 StreamWriter.Write() 的 17 个重载之一来完成的。最简单的写入是输出一个字符串：

```
string nextLine = "Groovy Line";
sw.WriteLine(nextLine);
```

也可以写出单个字符：

```
char nextChar = 'a';
sw.Write(nextChar);
```

也可以写出一个字符数组：

```
char [] charArray = new char[100];
// initialize these characters
sw.Write(charArray);
```

甚至可以写出字符数组的一部分：

```
int nCharsToWrite = 50;
int startAllocation = 25;
char [] charArray = new char[100];
```

