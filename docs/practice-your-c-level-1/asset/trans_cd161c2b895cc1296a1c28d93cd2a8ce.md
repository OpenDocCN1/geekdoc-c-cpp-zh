

```csharp
Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
+ Path.DirectorySeparatorChar + dirName01;

// In effect, change directory to the directory fstests

FileStream fs01 = new FileStream(fileName01, FileMode.Create);
Console.WriteLine("File {0} created\n", fileName01);
fs01.Close();

}
catch (Exception e)
{   Console.WriteLine(e.Message); }
Console.ReadKey();

}
}
}
```

注释：注意此代码中 try 块的起始位置。

### 预期结果
如果未抛出任何异常，请查看文件夹 fstests 内部；文件 test_file_01.txt 将已被创建，大小为 0。

手动打开刚创建的文件 test_file_01.txt。在其中输入你的姓名，然后保存并关闭它。注意文件的大小。

7. 重新运行上面练习 6 中的代码，并解释其对文件 test_file_01.txt 的影响。

### 预期结果
文件内容被清除（即文件已被截断为大小为 0），因为文件模式 Create 会覆盖已存在的文件。

8. 尝试使用模式 CreateNew 在上面的文件 test_file_01.txt 上创建 FileStream。

代码：修改练习 6 的解决方案以使用 FileMode.CreateNew。
### 预期结果
将抛出一个异常 System.IO.IOException（并由此代码捕获），指示文件已存在，因为 CreateNew 确实只会在文件不存在时尝试创建新文件。

9. 解释以下 FileAccess 成员的含义：
- Read
- Write
- ReadWrite

1. Read - 表示用于访问该文件的 FileStream 仅用于读取文件，而不用于写入。如果尝试使用它进行写入，将导致异常。
2. Write - 表示用于访问该文件的 FileStream 仅用于写入文件，而不用于读取。如果尝试使用它进行读取，将导致异常。
3. ReadWrite - 表示用于访问该文件的 FileStream 可同时用于读取和写入文件。

10. 以下内容有什么区别：
`FileAccess.Read|FileAccess.Write`
和
`FileAccess.ReadWrite`

没有区别。FileAccess 是位枚举，因此在第 1 个语句中，我们正在“打开读取标志并同时打开写入标志”。第 2 个语句只是第 1 个语句的简写。

通过右键单击文件并在显示的窗口中适当设置权限，手动将文件 test_file_01.txt 的权限修改为只读。

11. 编写一个程序，尝试以追加模式和 FileAccess 写入模式打开先前创建的测试文件 test_file_01.txt。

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
            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                    Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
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

### 预期结果
将发生异常，因为我们正在尝试获取对已指定为只读的文件的写入访问权限。

12. 解释文件共享权限的概念。
在此上下文中，文件共享权限是指你希望其他流能够以何种模式访问你当前已打开流的文件。例如，在打开用于写入的流时，你可能认为允许其他应用程序打开同一文件的流进行读取是可以接受的，但在你向流写入时不允许写入。在其他情况下，你可能甚至不希望任何其他应用程序打开该文件的流进行读取或写入，而在另一些情况下，你可能满足于其他 FileStream 在你同时写入和读取文件时也进行写入和读取。

13. 解释以下每个文件共享枚举选项：
- None
- Read
- ReadWrite
- Write

- None – 使用此选项打开 FileStream 后，没有其他 FileStream 能够并发出于任何目的访问该文件。
- Read – 使用此选项打开 FileStream 时，其他 FileStream 能够同时访问该文件进行读取。
- ReadWrite – 使用此选项打开 FileStream 时，其他 FileStream 可以同时读取和写入打开的文件。
- Write – 使用此选项打开 FileStream 时，其他 FileStream 可以同时写入文件，但不允许读取文件。

注意：即使你设置了这些选项中的任何一个，访问文件的其他应用程序的特定行为也可能阻止它们利用你的应用程序设置的文件共享选项；例如，其他应用程序可能希望独占访问文件。

手动修改文件 test_file_01.txt 的权限，以移除之前设置的只读权限。
另外，再次在文件中输入你的姓名并保存。

14. 按以下方式修改练习 11 的解决方案：
- 添加属性 FileShare.None。
- 在关闭 FileStream 的行之前添加语句 Console.ReadKey();。
运行代码；它将在 Console.ReadKey() 行处暂停。在暂停期间，手动尝试使用记事本打开先前创建的文件 test_file_01.txt 并报告结果。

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
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append,
                FileAccess.Write,
                FileShare.None);
                Console.ReadKey(); // Hold it here while you open the file manually.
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

### 预期结果
尝试在记事本中手动打开文件时，由于文件上设置了 FileShare.None 选项，记事本无法打开。记事本会给出类似以下的消息：“进程无法访问该文件，因为它正由另一进程使用”。

| 15. 将前一练习解决方案中的 FileShare 模式更改为 FileShare.Read。重新运行上述实验，这次在程序暂停时手动向文件添加文本，然后尝试保存。描述所见结果。 | 预期结果<br>尝试在记事本中手动打开文件时，记事本将打开该文件。记事本确实允许向文件输入数据，但在尝试保存数据时，记事本指出：“进程无法访问该文件，因为它正由另一进程使用”，因此不允许我们保存修改。 |
| 16. 如何确定现有文件当前是否正被另一应用程序访问？ | 解决方案是尝试使用 FileMode.Open、FileAccess.Read 和 FileShare.None 打开该文件。如果返回异常，则你知道另一应用程序正在访问该文件。 |
| 17. 执行以下操作：<br>1. 编写一个程序，使用上述解决方案中所述的选项打开文件 test_file_01.txt，在步骤 3 之前不要运行此程序。<br>2. 使用 Microsoft Word 打开该文件。<br>3. 运行步骤 #1 中编写的程序。<br>说明你的观察结果。 | using System;<br>using System.IO;<br>namespace PracticeYourCSharp<br>{<br>class Program<br>{<br>static void Main(string[] args) |

