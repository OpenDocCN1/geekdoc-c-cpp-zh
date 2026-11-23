

Console.WriteLine("UTF-32");
stream.Seek(4, SeekOrigin.Begin);
return Encoding.UTF32;
}
else if (bom[0] == 0xef && bom[1] == 0xbb)
{
    Console.WriteLine("UTF-16, little endian");
    stream.Seek(2, SeekOrigin.Begin);
    return Encoding.Unicode;
}
else if (bom[0] == 0xfe && bom[1] == 0xff)
{
    Console.WriteLine("UTF-16, big endian");
    stream.Seek(2, SeekOrigin.Begin);
    return Encoding.BigEndianUnicode;
}
else if (bom[0] == 0xff && bom[1] == 0xfe)
{
    Console.WriteLine("UTF-32");
    stream.Seek(2, SeekOrigin.Begin);
    return Encoding.UTF32;
}
else if (bom[0] == 0x2b && bom[1] == 0x2f && bom[2] == 0x76)
{
    Console.WriteLine("UTF-7");
    stream.Seek(3, SeekOrigin.Begin);
    return Encoding.UTF7;
}
stream.Seek(0, SeekOrigin.Begin);
return Encoding.Default;
```

文件的开头可以是字符 FF 和 FE。这些字节的顺序提供了关于文档存储方式的信息。双字节 Unicode 可以以小端序或大端序存储。如果是 FF 后跟 FE，则为小端序；如果是 FE 后跟 FF，则为大端序。这种字节序追溯到 IBM 的大型机（使用大端序进行字节排序）以及数字设备公司的 PDP11 系统（使用小端序）。与具有不同字节序的计算机进行网络通信需要更改一侧的字节顺序。如今，Intel CPU 架构使用小端序，而 ARM 架构允许在小端序和大端序之间切换。

这些编码之间还有什么其他区别？使用 ASCII 时，7 位足以表示每个字符。ASCII 最初基于英文字母，提供小写、大写和控制字符。扩展 ASCII 利用第 8 位来允许切换到特定语言的字符。切换并不那么容易，因为它需要注意代码页，并且对某些亚洲语言来说提供的字符也不够。UTF-16（Unicode 文本格式）通过为每个字符使用 16 位来解决这个问题。由于 UTF-16 对历史字形仍然不够，UTF-32 为每个字符使用 32 位。尽管 Windows NT 3.1 已将默认编码切换为 UTF-16（之前是微软对 ASCII 的扩展），但大多数操作系统仍然使用 UTF-8。UTF-8 是为 Plan 9 操作系统发明的，后来于 2007 年成为一种格式（这取代了之前最常见的字符编码 ASCII），UTF-8 对字符定义使用可变长度。一个字符由 1 到 6 个字节定义。UTF-8 通过文件开头的字符序列检测：0xEF, 0xBB, 0xBF。

## 读取流

打开文件并创建流后，使用 Read 方法读取文件。此过程重复，直到该方法返回 0。使用之前定义的 GetEncoding 方法创建的 Encoder 来创建字符串。不要忘记使用 Dispose 方法关闭流。如果可能，请使用 using 语句——就像本代码示例中所做的那样——来自动释放流（代码文件 StreamsSample/Program.cs）：

```
public static void ReadFileUsingFileStream(string fileName)
{
    const int BUFFER_SIZE = 256;
    using (var stream = new FileStream(fileName, FileMode.Open,
    FileAccess.Read, FileShare.Read))
    {
        ShowStreamInformation(stream);
        Encoding encoding = GetEncoding(stream);
        byte[] buffer = new byte[BUFFER_SIZE];
        bool completed = false;
        do
        {
            int nread = stream.Read(buffer, 0, BUFFER_SIZE);
            if (nread == 0) completed = true;
            if (nread < BUFFER_SIZE)
            {
                Array.Clear(buffer, nread, BUFFER_SIZE - nread);
            }
            string s = encoding.GetString(buffer, 0, nread);
            Console.WriteLine($"{nread} bytes");
            Console.WriteLine(s);
        } while (!completed);
    }
}
```

## 写入流

向文本文件写入简单字符串演示了如何写入流。要创建可写入的流，可以使用 File.OpenWrite 方法。这次借助 Path.GetTempFileName 创建了一个临时文件名。GetTempFileName 定义的默认文件扩展名通过 Path.ChangeExtension 更改为 txt（代码文件 StreamSamples/Program.cs）：

```
public static void WriteTextFile()
{
    string tempTextFileName = Path.ChangeExtension(Path.GetTempFileName(),
        ".txt");
    using (FileStream stream = File.OpenWrite(tempTextFileName))
    {
        //...
    }
}
```

写入 UTF-8 文件时，需要将前缀写入文件。可以通过将 UTF-8 前缀的 3 个字节使用 WriteByte 方法发送到流来完成：

```
stream.WriteByte(0xef);
stream.WriteByte(0xbf);
stream.WriteByte(0xbb);
```

对此有一种替代方法。您不需要记住用于指定编码的字节。Encoding 类已经包含此信息。GetPreamble 方法返回一个包含文件前缀的字节数组。此字节数组使用 Stream 类的 Write 方法写入：

```
byte[] preamble = Encoding.UTF8.GetPreamble();
stream.Write(preamble, 0, preamble.Length);
```

现在可以写入文件的内容了。由于 Write 方法需要字节数组来写入，因此需要转换字符串。要将字符串转换为 UTF-8 字节数组，Encoding.UTF8.GetBytes 可以完成这项工作，然后再写入字节数组：

```
string hello = "Hello, World!";
byte[] buffer = Encoding.UTF8.GetBytes(hello);
stream.Write(buffer, 0, buffer.Length);
Console.WriteLine($"File {stream.Name} written");
```

您可以使用记事本等编辑器打开临时文件，它将使用正确的编码。

## 复制流

现在让我们通过复制文件内容来结合流的读取和写入。使用下一个代码片段，可读流使用 File.OpenRead 打开，可写流使用 File.OpenWrite 打开。缓冲区使用 Stream.Read 方法读取，并使用 Stream.Write 方法写入（代码文件 StreamsSamples/Program.cs）：

```
public static void CopyUsingStreams(string inputFile, string outputFile)
{
    const int BUFFER_SIZE = 4096;
    using (var inputStream = File.OpenRead(inputFile))
    using (var outputStream = File.OpenWrite(outputFile))
    {
        byte[] buffer = new byte[BUFFER_SIZE];
        bool completed = false;
        do
        {
            int nRead = inputStream.Read(buffer, 0, BUFFER_SIZE);
            if (nRead == 0) completed = true;
            outputStream.Write(buffer, 0, nRead);
        } while (!completed);
    }
}
```

要复制流，不需要编写读取和写入流的代码。相反，可以使用 Stream 类的 CopyTo 方法，如下所示（代码文件 StreamSamples/Program.cs）：

```
public static void CopyUsingStream2(string inputFile, string outputFile)
{
    using (var inputStream = File.OpenRead(inputFile))
    using (var outputStream = File.OpenWrite(outputFile))
    {
        inputStream.CopyTo(outputStream);
    }
}
```

## 使用流的随机访问

对流进行随机访问的优势在于——即使对于大文件——您也可以快速访问文件中的特定位置。

要查看随机访问的实际效果，以下代码片段创建一个大文件。此代码片段创建文件 sampledata.data，其中包含长度相同的记录，每条记录包含一个数字、一段文本和一个随机日期。传递给方法的记录数量借助 Enumerable.Range 方法创建。Select 方法创建一个包含 Number、Text 和 Date 属性的匿名类型。从这些记录中，创建一个带有 #- 和后缀的字符串，每个值具有固定长度，值之间用分隔符分隔。WriteAsync 方法将记录写入流（代码文件 StreamSamples/Program.cs）：

```
const string SampleFilePath = "./samplefile.data";
public static async Task CreateSamplefile(int nRecords)
{
    FileStream stream = File.Create(SampleFilePath);
    using (var writer = new StreamWriter(stream))
    {
        var r = new Random();
        var records = Enumerable.Range(0, nRecords).Select(x => new
        {
            Number = x,

