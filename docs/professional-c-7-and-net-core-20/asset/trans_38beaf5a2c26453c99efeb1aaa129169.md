

```csharp
Console.WriteLine($"{Directory.GetDirectoryName(fileInfo.Name)}");
Console.WriteLine($"Read only: {fileInfo.IsReadOnly}");
Console.WriteLine($"Extension: {fileInfo.Extension}");
Console.WriteLine($"Length: {fileInfo.Length}");
Console.WriteLine($"Creation time: {fileInfo.CreationTime}");
Console.WriteLine($"Last access time: {fileInfo.LastAccessTime}");
Console.WriteLine($"File attributes: {fileInfo.Attributes}");
}
```

将当前目录的 Program.cs 文件名传递给此方法，`FileInfo/Program.cs` 会产生以下输出（在我的机器上）：

```
Name: Program.cs
Directory: C:\ProcSharpSource\files\ProfessionalCSharp7\FilesAndStreams\FilesAndStreams.Samples\WorkingWithFilesAndDirectories
Read only: False
Extension: .cs
Length: 7637
Creation time: Friday, September 1, 2017 12:48:51 PM
Last access time: Friday, September 1, 2017 07:12 PM
File attributes: Archive
```

`FileInfo` 类的少数属性不可设置；它们仅定义 get 访问器。无法检索文件名、文件扩展名和文件长度。创建时间和上次访问时间可以设置。方法 `ChangeFileProperties` 将文件的创建时间写入控制台，随后将创建时间更改为 2025 年的一个日期。

```csharp
private static void ChangeFileProperties()
{
    string fileName = Path.Combine(GetDocumentsFolder(), SampleFileName);
    var file = new FileInfo(fileName);
    if (file.Exists)
    {
        Console.WriteLine($"{nameof(file.SampleFileName) before calling this method}");
        Console.WriteLine("You can do this by invoking this program with the -c argument");
        return;
    }
    Console.WriteLine($"Creation time: {file.CreationTime:F}");
    file.CreationTime = new DateTime(2025, 12, 24, 15, 0, 0);
    Console.WriteLine($"Creation time: {file.CreationTime:F}");
}
```

运行程序会显示文件的初始创建时间以及更改后的创建时间。使用此技术可以创建未来的文件（至少可以指定创建时间）。

```
creation time: Sunday, December 20, 2015 9:41:49 AM
creation time: Wednesday, December 24, 2015 3:00:00 PM
```

> **注意** 最初，能够手动修改这些属性可能看起来很奇怪，但它可能非常有用。例如，如果你有一个程序，它通过简单地读取文件、删除它，然后用新内容创建一个新文件来有效地修改文件，你可能希望修改创建日期以匹配旧文件的原始创建日期。

## 使用 File 读取和写入

使用 File.ReadAllText 和 File.WriteAllText，你可以使用单个字符串读取和写入文件。除了使用一个字符串外，你还可以使用为文件中的每一行使用字符串的文件操作，如下所示。

与将所有行读取到单个字符串不同，方法 File.ReadAllLines 返回一个字符串数组。使用此方法，你可以根据每一行进行不同的处理，但仍需将完整文件读入内存（代码文件 WorkingWithFilesAndFolders/Program.cs）：

```csharp
public static void ReadingFileByLine(string fileName)
{
    string[] lines = File.ReadAllLines(fileName);
    int i = 1;
    foreach (var line in lines)
    {
        Console.WriteLine($"[{i++}]. {line}");
    }
    //...
}
```

要逐行读取而无需等待所有行都被读取，可以使用方法 File.ReadLines。此方法返回 IEnumerable<string>，你可以在完整文件读取完之前就开始遍历文件：

```csharp
public static void ReadingFileByLineByLine(string fileName)
{
    //...
    IEnumerable<string> lines = File.ReadLines(fileName);
    int i = 1;
    foreach (var line in lines)
    {
        Console.WriteLine($"[{i++}]. {line}");
    }
}
```

要写入字符串集合，可以使用方法 File.WriteAllLines。此方法接受文件名和 IEnumerable<string> 类型作为参数：

```csharp
public static void WriteAFile()
{
    string fileName = Path.Combine(GetDocumentsFolder(), "movies.txt");
    string[] movies =
    {
        "Snow White And The Seven Dwarfs",
        "Gone With The Wind",
        "Casablanca",
        "The Bridge On the River Kwai",
        "Home Alone II"
    };
    File.WriteAllLines(fileName, movies);
}
```

要将字符串追加到现有文件，请使用 File.AppendAllLines：

```csharp
string[] moreMovies =
{
    "Psycho",
    "Easy Rider",
    "Star Wars",
    "The Matrix"
};
File.AppendAllLines(fileName, moreMovies);
```

## 枚举文件

要处理多个文件，可以使用 Directory 类。Directory 定义了方法 GetFiles，它返回目录中所有文件的字符串数组。方法 GetDirectories 返回所有目录的字符串数组。

所有这些方法都定义了重载，允许传递搜索模式和 SearchOption 枚举的值。SearchOption 使你可以使用 AllDirectories 或 TopDirectoryOnly 的值遍历所有子目录或停留在顶级目录。搜索模式不允许传递第 9 章“字符串和正则表达式”中讨论的正则表达式；它仅传递使用 * 表示任意字符、? 表示单个字符的简单表达式。

当遍历大型目录（或子目录）时，方法 GetFiles 和 GetDirectories 需要在返回结果之前拥有完整结果。替代方案是使用方法 EnumerateDirectories 和 EnumerateFiles。这些方法为搜索模式和选项提供相同的参数，但它们会立即开始使用 IEnumerable<string> 返回结果。

让我们看一个示例。在目录及其所有子目录中，如果存在同名且大小相同的另一个文件，则会删除所有以 Copy 结尾的文件。你可以通过在文件夹中按 Ctrl+A 选择所有文件，按 Ctrl+C 复制，然后在鼠标仍在同一文件夹中时按 Ctrl+V 粘贴来轻松模拟此操作。新文件会应用 Copy 后缀。

方法 DeleteDuplicateFiles 遍历第一个参数传递的目录中的所有文件，使用选项 SearchOption.AllDirectories 遍历所有子目录。在 foreach 语句中，迭代中的当前文件与上一次迭代的文件进行比较。在文件名相同且仅 Copy 后缀不同，并且文件大小也相同的情况下，通过调用 FileInfo.Delete 删除复制的文件（代码文件 WorkingWithFilesAndFolders/Program.cs）：

```csharp
private void DeleteDuplicateFiles(string directory, bool checkOnly)
{
    IEnumerable<string> fileName = Directory.EnumerateFiles(directory,
        "*.*", SearchOption.AllDirectories);
    string previousFileName = string.Empty;
    foreach (string fileName in fileNames)
    {
        string previousFileName = Path.GetFileNameWithoutExtension(previousFileName);
        if ((string.IsNullOrEmpty(previousFileName) &&
            previousFileName.EndsWith(" Copy")) &&
            fileName.StartsWith(previousFileName.Substring(0,
            0, previousFileName.LastIndexOf(" - Copy")))
        {
            var copiedFile = new FileInfo(previousFileName);
            var originalFile = new FileInfo(fileName);
            if (copiedFile.Length == originalFile.Length)
            {
                Console.WriteLine($"Delete {copiedFile.Name}");
                if (!checkOnly)
                    copiedFile.Delete();
            }
        }
        previousFileName = fileName;
    }
}
```

## 使用流

现在让我们探讨使用文件时可用的更强大选项：流。流的概念已经存在很长时间了。流是用于传输数据的对象。数据可以向两个方向之一传输：

- 如果数据从某个外部源传输到你的程序，则称为从流中读取。
- 如果数据从你的程序传输到某个外部源，则称为写入流。

外部源通常是文件，但并非总是如此。其他可能性包括以下内容：

- 使用某些网络协议在网络上读取或写入数据，其目的是让另一台计算机接收或发送此数据
- 从命名管道读取或写入
- 从内存区域读取或写入

某些流仅允许写入，某些流仅允许读取，某些流允许随机访问。随机访问使你可以在流中随意定位光标——例如，从流的开头开始读取，随后移动到流的末尾，然后继续使用流中间的位置。

在这些示例中，Microsoft 提供了一个用于从内存写入或读取的 .NET 类：System.IO.MemoryStream 对象。System.Net.Sockets.NetworkStream 对象处理网络数据。Stream 类不对数据对象的性质做任何假设。它可以是文件流、内存流、网络流，或你能想到的任何数据源。

某些流还可以链接。例如，DeflateStream 可用于压缩数据。此流反过来可以写入 FileStream、MemoryStream 或 NetworkStream。CryptoStream 使你能够加密数据。还可以将 DeflateStream 链接到 CryptoStream，以便反过来写入 FileStream。

> 注意 第 24 章“安全”解释了如何使用 CryptoStream。

使用流时，外部源甚至可以是你自己代码中的变量。这听起来可能很矛盾，但使用流在变量之间传输数据的技术可以是转换数据类型的有用技巧。C 语言使用了类似的东西——sprintf 函数——来在整数数据类型和字符串之间转换或格式化字符串。

拥有一个专门用于数据传输的对象，而不是使用 FileInfo 或 DirectoryInfo 类来完成此操作，其优势在于：将数据传输的概念与特定的数据源分离，使交换数据源变得更加容易。流对象本身包含大量有关在外部源与代码中的变量之间移动数据的通用代码。通过将此代码与任何特定数据源的概念分开，使此代码在不同情况下更容易重复使用。

虽然直接读写流并不那么容易，但你可以使用读取器和写入器。这是另一种关注点分离。读取器和写入器可以读写流。例如，StringReader 和 StringWriter 类属于与你稍后用于读写文本文件的两个类相同的继承树。这些类几乎肯定会在幕后共享大量代码。图 22.2 说明了 System.IO 命名空间中流相关类的层次结构。

