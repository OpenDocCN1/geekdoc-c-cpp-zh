

```csharp
{
    string dirName01 = "fstests";
    string fileName01 = "test_file_01.txt";
    try
    {
        Environment.CurrentDirectory =
        Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
        Path.DirectorySeparatorChar + dirName01;
        // In effect, change directory to the directory fstests
        FileStream fs01 = new FileStream(fileName01, FileMode.Open,
        FileAccess.Read,
        FileShare.None);
        fs01.Close();
    }
    catch (Exception e)
    {
        Console.WriteLine(e.Message);
    }
    Console.ReadKey();
}
```

## 观察

代码将抛出异常，因为另一个程序已经打开了该文件。我们的代码是为了检查另一个应用程序是否已经打开了此文件；我们通过尝试获取其独占锁来实现此检查。

异常的文本将类似于“进程无法访问文件 <文件名>，因为它正由另一个进程使用。”

## 注意

由于记事本处理其打开的文件的方式，我们不得不为此实验使用 Microsoft Word；记事本似乎不会在其打开的文件上保持打开的 FileStream，而是选择在需要写入磁盘时稍后重新获取 FileStream。

- 18. 在 C# 中，char 占用多少字节，为什么？

char 占用两个字节。

char 用于表示 Unicode UTF-16 编码的字符，这些字符要么占用 2 字节（对于 BMP 中的每个字符），要么每个占用 4 字节。如果需要支持需要 4 字节的字符，则在这种情况下将使用 2 个 char（总共占用 4 字节）。

- 19. 在文件 test_file_01.txt 上打开一个 FileStream 并打印出文件的大小。
（如果文件中没有任何数据，请使用记事本将您的名字输入其中，并计算您输入的字符数（包括空格）。）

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
            string fileName01 = "test_file_01.txt";
            long length = 0;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Open);
                length = fs01.Length;
                fs01.Close();
                Console.WriteLine("The length is {0}", length);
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

## 预期结果

报告的此文本文件长度应等于您输入的字符数（如果您输入的字符在您的代码页的 ASCII 范围内）。

- 20. 鉴于如前所述 C# 中的 char 由两个字节表示，为什么流的长度正好是文件中的字符数，而不是两倍？

原因很明显，因为此文件由记事本以 ASCII 或 UTF-8 编码保存；对于输入的字符，它们都适合 ASCII 字符集（或 UTF-8 的前 127 个字符范围），每个字符仅需要一个字节来表示。

- 21. ASCII 字符集的优点和缺点是什么？

**优势：** ASCII 字符集占用空间较小。它每个字符只需要一个字节。
**劣势：** 它无法支持超过有限多样性的字符，因此不适合多语言数据集。

关于字符集和字节编码的这些编码练习的相关性将在本章后面变得明显。您需要熟悉 ASCII 字符、char 类型、Unicode 字符以及 `char` `String` 编码的大小和关系概念，才能享受本章中的练习。

- 22. FileStream 写入和读取的数据类型是什么？

字节。

这意味着 FileStream 本地将传递给它的数据视为字节流，而不是 char 流或任何其他类型。

- 23. 将一个 FileStream 的内容复制到另一个 FileStream

使用相应的 FileStream 方法，将文件 `test_file_01.txt` 复制到同一目录下名为 `test_file_02.txt` 的新文件中。

通过目视验证新文件及其内容的创建。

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
            string fileName01 = "test_file_01.txt";
            string fileName02 = "test_file_02.txt";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.Read);
                FileStream fs02 = new FileStream(fileName02, FileMode.Create, FileAccess.Write);
                fs01.CopyTo(fs02);
                Console.WriteLine("Copying done");
                fs01.Close();
                fs02.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

使用 FileStream.Write 方法将文本 "\nMary had a little lamb.\n" 添加到文件 test_file_01.txt。将这些内容作为 ASCII 字符流写出，而不是 C# 使用的默认 UTF-16。使用记事本查看生成的文件。

提示：Encoding.ASCII.GetBytes(string01)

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
            string newline = Environment.NewLine;
            string string01 = newline + "Mary had a little lamb" + newline;

            // Convert the string to a byte Array with an encoding type of ASCII.
            // byte[] byteArray01 = Encoding.ASCII.GetBytes(string01);

            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                    Path.DirectorySeparatorChar + dirName01;

                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
                fs01.Write(byteArray01, 0, byteArray01.Length);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

读取文件 test_file_01.txt 的所有内容，将其转换为字符串并打印出来。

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
            string string01; // To get the data from the file
            byte[] byteArray01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.ReadWrite);
                byteArray01 = new byte[fs01.Length];
                fs01.Read(byteArray01, 0, (int)fs01.Length);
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
}
```

注意：关于解决方案中第一个高亮行，这是因为我们知道正在读取的这个特定文件占用的空间小于 int（FileStream.Read 将其作为参数），而且是一个相当小的文件，因此我们能够将文件长度强制转换为 int 并指示一次性完成读取。通常，您应该在循环中分块读取文件，直到读取完所有内容。分块读取的原因是存在磁盘可能不会一次性将整个文件返回给您的风险，因此您必须通过 Read 向磁盘请求所需内容，检查已获得的内容，如果不匹配，则继续请求，直到获得所有请求的内容。

- 26. 重写上述练习的解决方案，但这次请安全地分块读取文件。假设文件大小适合整数。

提示：<FileStream>.Read(byte[] array, int offset, int count)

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
            string string01; // To get the data from the file
            byte[] byteArray01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.ReadWrite);
                byteArray01 = new byte[(int)fs01.Length];
```

