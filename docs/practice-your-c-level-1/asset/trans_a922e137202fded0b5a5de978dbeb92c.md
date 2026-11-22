

```csharp
int bytesReadSoFar=0;
int numBytesToRead=(int)fs01.Length;
int bytesReadThisTime;
while(numBytesToRead > 0)
{
    bytesReadThisTime = fs01.Read(byteArray01, bytesReadSoFar, numBytesToRead);
    bytesReadSoFar += bytesReadThisTime;
    numBytesToRead = numBytesToRead - bytesReadSoFar;
}
//We wrote it out in ASCII so we now convert it from ASCII to a string
string01 = Encoding.ASCII.GetString(byteArray01);
Console.WriteLine("The file contents are:\n{0}", string01);
fs01.Close();
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
}
```

## 27. 编写一个程序，使用 FileStream.Write 方法将文本 "Mary had a little lamb" 写入目录 fstests 中的新文件 test_file_03.txt，编码格式为 UTF-16。
另外，打印以下内容：(1) 字符串的长度和 (2) 生成的文件的长度。解释这两个长度之间的任何差异。
提示：Encoding.Unicode.GetBytes(<string>)

```csharp
using System;
using System.IO;
using System.Text;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string dirName01 = "fstests";
string fileName01 = "test_file_03.txt";
string newline = Environment.NewLine;
string string01 = "Mary had a little lamb";
//Print out the string length
Console.WriteLine("The length of the input string = {0}", string01.Length);
//Now translate the string to a string of bytes for the FileStream to write
//We are however writing a UTF-16 string.
//Don't forget that C# calls UTF-16 Unicode!
byte[] byteArray01 = Encoding.Unicode.GetBytes(string01);
try
{
//Change directory to the directory fstests
Environment.CurrentDirectory =
Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
Path.DirectorySeparatorChar + dirName01;
FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
fs01.Write(byteArray01, 0, byteArray01.Length);
//Print out the file size
Console.WriteLine("File size = {0}", fs01.Length);
fs01.Close();
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
}
```

## 观察/解释

输入字符串长度为 22 个字符，这产生了 44 个字符的文件大小。原因是 UTF-16 每个字符占用 2 个字节。

## 28. 方法 FileStream.Seek 的作用是什么？

当流打开时，有一个“光标”，FileStream 使用它来跟踪文件中的当前位置。关于文件的任何操作都相对于光标的位置。可以通过使用方法 FileStream.Seek 显式地将此光标前后移动。这种前后移动非常有用，因为我们并不总是按顺序访问文件内容，因此在不需要时，能够在文件中从一个位置跳转到另一个位置，比逐字节遍历文件更高效。使用此方法的一个例子是，当我们拥有已知固定大小的数据集时，可以将光标以相关数据集的固定大小的倍数移动，以定位所需的数据集，而不是遍历文件中的每个字节。

## 29. 解释以下三个常量的含义：

- 1. System.IO.SeekOrigin.Begin
- 2. System.IO.SeekOrigin.Current
- 3. System.IO.SeekOrigin.End

- 1. Begin – 此常量用于相对于文件开头执行查找操作。例如，<FileStream>.Seek(10,System.IO.SeekOrigin.Begin); 表示从文件开头查找 10。
- 2. Current – 此常量用于相对于光标当前位置执行查找操作。
- 3. End – 此常量用于相对于文件末尾执行查找操作；由于相对数可以是负数，因此可以用于向后遍历文件。

- M 手动将文件 test_file_01.txt 的内容修改为 "Mary had a little lamb"。

## 30. 编写一个程序，将文件 test_file_01.txt 中的单词 "Mary" 更改为 "John"。回顾该文件为 ASCII 格式。之后，读取文件内容并将其打印到控制台。

在记事本中打开文件以确认运行程序后的内容。

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string string01 = "John";
            string fileContents;
            byte[] byteArray01 = Encoding.ASCII.GetBytes(string01); //convert "john" to ASCII
            byte[] byteArray02; // We will use this to read the contents back
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
                + Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.ReadWrite);
                // The 'cursor' starts at the beginning of the file when using this
                // particular file mode.

                // Write the first 4 bytes in byteArray01 to the current cursor
                // position of the file.
                fs01.Write(byteArray01, 0, 4);

                byteArray02 = new byte[fs01.Length]; // we are going to use this
                // to read the file contents
                // Now move the 'file cursor' to a position 0 bytes away from the
                // beginning, i.e., to the start of the file.
                fs01.Seek(0, System.IO.SeekOrigin.Begin);

                fs01.Read(byteArray02, 0, (int)fs01.Length);

                fileContents = Encoding.ASCII.GetString(byteArray02);
                // Conversion of the ASCII byte array to a string.
                Console.WriteLine("The file contents are now: {0}", fileContents);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

注释
请注意解决方案中的注释。
可尝试的一个实验：你可以注释掉包含 fs01.Seek 的行，并观察结果输出。
（首先将文件重置为其原始内容）。

## BinaryWriter、BinaryReader、StreamWriter、StreamReader

FileStream 类提供了对文件内容按字节进行精细控制的功能。在迄今为止使用 FileStream 写入数据的练习中，我们先将数据转换为字节数组。然而，有时我们只想将 C# 字符串（为 Unicode）、整数、浮点数等写入磁盘，而无需直接关心字节级别的情况。我们现在转到更高层，以便于读写；即 BinaryWriter/BinaryReader 和 StreamWriter/StreamReader。

## 31. 解释为什么会选择 BinaryWriter/Reader 而不是 StreamWriter/Reader。

如果您的数据包含二进制数据，例如 mpeg 文件、jpeg 文件，则应选择 BinaryWriter/Reader。但是，如果您的数据仅包含“文本”数据，例如字符串和数字，则应选择 StreamWriter/Reader，因为它主要用于文本数据的表示。

请注意，BinaryWriter/Reader 是 StreamWriter/Reader 能够处理的事物的有效 Writer/Reader。

## 32. 使用 BinaryWriter，将以下值存储到先前使用的目录 fstests 中的文件 file_01.bin 中；55, 22, 44, 870.1, "hello"。

（因此我们正在写入 int32、int32、int32、float 然后是字符串类型的数据）。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_01.bin";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.OpenOrCreate,
                FileAccess.ReadWrite);
                BinaryWriter bw01 = new BinaryWriter(fs01);
                bw01.Write(55); bw01.Write(22); bw01.Write(44); bw01.Write(870.1);
                bw01.Write("Hello");
                bw01.Close(); // Also closes the underlying stream
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

## 33. 使用 BinaryReader，读回前一个练习中写出的数据并将其打印到控制台。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_01.bin";

            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;

                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.Read);

                BinaryReader br01 = new BinaryReader(fs01);

                // Since we know what we wrote, let's read & print
                Console.WriteLine(br01.ReadInt32());
                Console.WriteLine(br01.ReadInt32());
                Console.WriteLine(br01.ReadInt32());
                Console.WriteLine(br01.ReadDouble());
                Console.WriteLine(br01.ReadString());

                br01.Close(); // This also closes the underlying stream.
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

注意：BinaryReader 要求您知道写入文件的数据类型及其顺序。例如，如果文件中包含单一类型的数据，则编写循环从文件读取数据非常简单。如果向文件写入混合数据，则您的程序需要知道数据的类型和顺序。

## 34. 使用 BinaryWriter，将 1000 到 1115 的整数写入文件，然后使用 BinaryReader 将它们读回并打印出来。

