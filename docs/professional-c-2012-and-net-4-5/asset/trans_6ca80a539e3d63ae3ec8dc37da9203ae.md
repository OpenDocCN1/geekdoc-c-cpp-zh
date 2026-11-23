

- 这些类实现了每次读取或写入一行文本的方法，`StreamReader.ReadLine` 和 `StreamWriter.WriteLine`。在读取的情况下，这意味着流会自动确定下一个回车符的位置并在该点停止读取。在写入的情况下，这意味着流会自动将回车-换行组合追加到它写出的文本中。

- 通过使用 `StreamReader` 和 `StreamWriter` 类，您无需担心文件中使用的编码（文本格式）。可能的编码包括 ASCII（每个字符 1 字节）或任何基于 Unicode 的格式，即 Unicode、UTF7、UTF8 和 UTF32。Windows 9x 系统上的文本文件始终为 ASCII，因为 Windows 9x 不支持 Unicode；但是，Windows NT、2000、XP、2003、Vista、Windows Server 2008、Windows 7 和 Windows 8 均支持 Unicode；文本文件理论上可能包含 Unicode UTF8、UTF7 或 UTF32 数据，而不是 ASCII 数据。如果是 ASCII 格式，它仅包含文本。如果是任何 Unicode 格式，则由文件的前 2 或 3 字节指示，这些字节设置为特定的值组合以指示文件中使用的格式。

这些字节称为字节代码标记。使用任何标准 Windows 应用程序（例如记事本或写字板）打开文件时，您无需担心此问题，因为这些应用程序了解不同的编码方法并会自动正确读取文件。`StreamReader` 类也是如此，它可以正确读取任何这些格式的文件；而 `StreamWriter` 类能够使用您请求的任何编码技术来格式化其写出的文本。但是，如果您想使用 `FileStream` 类读取并显示文本文件，则需要自行处理此问题。

## StreamReader 类

`StreamReader` 用于读取文本文件。构建 `StreamReader` 在某些方面比构建 `FileStream` 实例更容易，因为使用 `StreamReader` 时不需要某些 `FileStream` 选项。特别是，模式和访问类型与 `StreamReader` 无关，因为使用 `StreamReader` 唯一能做的事就是读取。此外，没有直接选项来指定共享权限。但是，有几个新选项：

- 您需要指定如何处理不同的编码方法。您可以指示 `StreamReader` 检查文件开头的字节顺序标记以确定编码方法，也可以直接告诉 `StreamReader` 假定文件使用指定的编码方法。

- 与其提供要读取的文件名，不如提供对另一个流的引用。

最后一个选项需要多加讨论，因为它说明了将读写数据的模型基于流概念的另一个优势。由于 `StreamReader` 在相对较高的级别工作，当您有另一个流用于从其他来源读取数据，但希望使用 `StreamReader` 提供的功能来处理该其他流，就好像它包含文本一样时，您可能会发现它很有用。您可以通过简单地将此流的输出传递给 `StreamReader` 来实现这一点。这样一来，`StreamReader` 可用于读取和处理来自任何数据源的数据，而不仅仅是文件。这基本上就是前面关于 `BinaryReader` 类讨论的情况。但是，在本书中，您仅使用 `StreamReader` 直接连接到文件。

这些可能性的结果是 `StreamReader` 拥有大量构造函数。不仅如此，还有一个 `FileInfo` 方法返回 `StreamReader` 引用：`OpenText`。以下示例仅说明其中一些构造函数。

最简单的构造函数只接受一个文件名。此 `StreamReader` 检查字节顺序标记以确定编码：

```
StreamReader sr = new StreamReader(@"C:\My Documents\ReadMe.txt");
```

或者，您可以指定假定使用 UTF8 编码：

```
StreamReader sr = new StreamReader(@"C:\My Documents\ReadMe.txt", Encoding.UTF8);
```

您可以通过使用 `System.Text.Encoding` 类上的几个属性之一来指定编码。此类是抽象基类，多个类从中派生，并实现实际执行文本编码的方法。每个属性返回适当类的实例，您可以使用的可能属性如下：

- ASCII
- Unicode
- UTF7
- UTF8
- UTF32
- BigEndianUnicode

以下示例演示如何将 `StreamReader` 连接到 `FileStream`。这样做的优势是，您可以指定是否创建文件以及共享权限，而直接将 `StreamReader` 附加到文件时无法做到这一点：

```
FileStream fs = new FileStream(@"C:\My Documents\ReadMe.txt",
FileMode.Open, FileAccess.Read, FileShare.None);
StreamReader sr = new StreamReader(fs);
```

对于此示例，您指定 `StreamReader` 将查找字节顺序标记以确定所使用的编码方法，如以下示例所示，其中 `StreamReader` 从 `FileInfo` 实例获得：

```
FileInfo myFile = new FileInfo(@"C:\My Documents\ReadMe.txt");
StreamReader sr = myFile.OpenText();
```

与 `FileStream` 一样，使用后应始终关闭 `StreamReader`。否则，文件将保持锁定，其他进程无法访问（除非您使用 `FileStream` 构建 `StreamReader` 并指定了 `FileShare.ShareReadWrite`）：

```
sr.Close();
```

既然您已经费心实例化了 `StreamReader`，就可以用它做些事情了。与 `FileStream` 一样，以下示例演示了读取数据的各种方式；其他不常用的 `StreamReader` 方法留给 SDK 文档。

可能最容易使用的方法是 `ReadLine`，它会一直读取直到行尾。它不包括标记行尾的回车-换行组合在返回的字符串中：

```
string nextLine = sr.ReadLine();
```

或者，您可以一次性获取文件的其余部分（或严格地说，流的其余部分）作为一个字符串：

```
string restOfStream = sr.ReadToEnd();
```

您可以按如下方式读取单个字符：

```
int nextChar = sr.Read();
```

`Read` 的此重载将返回的字符转换为 `int`。这样，如果已到达流的末尾，它可以返回 -1。

最后，您可以将指定数量的字符读取到带偏移量的数组中：

```
// to read 100 characters in.

int nChars = 100;
char [] charArray = new char[nChars];
int nCharsRead = sr.Read(charArray, 0, nChars);
```

如果请求读取的字符数多于文件中剩余的字符数，nCharsRead 将小于 nChars。

## StreamWriter 类

它的工作方式与 StreamReader 相同，只不过只能使用 StreamWriter 将数据写入文件（或另一个流）。构造 StreamWriter 的可能性包括以下内容：

```
StreamWriter sw = new StreamWriter(@"C:\My Documents\ReadMe.txt");
```

前面的示例使用 UTF8 编码，.NET 将其视为默认编码方法。如果需要，您可以指定替代编码：

```
StreamWriter sw = new StreamWriter(@"C:\My Documents\ReadMe.txt", true,
Encoding.ASCII);
```

在此构造函数中，第二个参数是一个布尔值，指示是否应以追加模式打开文件。奇怪的是，没有仅接受文件名和编码类的构造函数。

当然，您可能希望将 StreamWriter 连接到文件流，以便对打开文件的选项有更多控制：

```
FileStream fs = new FileStream(@"C:\My Documents\ReadMe.txt",
FileMode.CreateNew, FileAccess.Write, FileShare.Read);
StreamWriter sw = new StreamWriter(fs);
```

FileStream 不实现任何返回 StreamWriter 类的方法。

或者，如果您想创建新文件并开始向其中写入数据，会发现以下序列很有用：

```
FileInfo myFile = new FileInfo(@"C:\My Documents\NewFile.txt");
StreamWriter sw = myFile.CreateText();
```

与所有其他流类一样，使用完 StreamWriter 类后将其关闭非常重要：

```
sw.Close();
```

向流写入数据是使用 StreamWriter.Write 的 17 个重载之一来完成的。最简单的重载写出一个字符串：

```
string nextline = "Groovy Line";
sw.Write(nextLine);
```

也可以写出单个字符：

```
char nextChar = 'a';
sw.Write(nextChar);
```

以及字符数组：

```
char [] charArray = new char[100];

// initialize these characters
sw.Write(charArray);
```

