

catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
}

输出：51 55（它表示文件中只有2个字节，以下是它们的值）

解释/分析：（如你所知，StreamWriter的默认编码方案是UTF-8，对于ASCII范围内的字符是相同的，因此对于该数字范围内的项目，你可以查看UTF-8表或ASCII表）。我们注意到输出是51 55。我们可以查看UTF-8转换表或ASCII表来转换这些值。我们发现51和55分别对应字符3和7……我们写了什么？37！这意味着StreamWriter写入的是给定内容的字符串表示。

2. 使用StreamWriter编写一个程序，将数字289.57存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。（只需修改前一题的解决方案代码）。

输出：50 56 56 46 53 55（它表示文件中有6个字节，以下是它们的值）

解释/分析：查看ASCII表或UTF-8表，我们将这些字节转换如下：[2][8][9][.][5][7]……简而言之，即289.57的字符串表示。可以清楚地看到，我们给出的值已转换为UTF-8字符串并写入文件，与前一题相同。

3. 使用StreamWriter编写一个程序，将字符'€'存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。（只需修改前一题的代码）。

输出：226 130 172（文件中有3个字节，以下是它们的值）。

这转换为E2 82 AC（十六进制）。

解释/分析：必须查阅UTF-8表来翻译这组字符（这超出了ASCII字符范围）；UTF-8表将确认这3个字节是字符'€'的UTF-8表示。本练习只是确认StreamWriter的默认输出编码是UTF-8。

4. 编写一个使用BinaryWriter将数字37写入文件的程序。使用BinaryReader将内容读回到字节数组并解释内容。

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
            string fileName01 = "file_03.bin";
            try
            {
                Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Create, FileAccess.ReadWrite);
                BinaryWriter bw01 = new BinaryWriter(fs01);
                bw01.Write(37);
                bw01.Flush(); // Make sure it writes it.
                BinaryReader br01 = new BinaryReader(fs01);
                br01.BaseStream.Seek(0, SeekOrigin.Begin); // Back to the start of the stream
                // Now read it in as a string of bytes
                byte[] byteArray = br01.ReadBytes((int)fs01.Length);
                Console.WriteLine("The number of bytes read = {0}", byteArray.Length);
                // Now write the bytes out
                for (int x = 0; x < byteArray.Length; x++)
                {
                    Console.Write(byteArray[x]);
                    Console.Write(" ");
                }
                br01.Close(); // This also closes the underlying stream.
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
        }
    }
}
```

输出：37 0 0 0（它表示文件中只有4个字节，以下是它们的值）。
解释/分析：BinaryWriter以数字在内存中存储的形式写出数字。数字37是一个int（在内存中占用4字节），这就是为什么文件中返回了四个字节。数据以反向字节顺序写入文件。正确/自然的字节顺序是0 0 0 37。将其转换回十进制表示，我们得到37。
这意味着BinaryWriter写入的是数值类型的实际内存表示。

- 5. 使用值950重复相同的实验。
- 输出：读回的内容是：182 3 0 0
- （它是反向字节顺序，因此我们将字节设置为正确顺序：0 0 3 182）。
- 将其转换回十进制表示，我们得到原始值 3*2^8 + 182 = 950

- 6. 使用值65801重复相同的实验。
- 发现：打印的内容是9 1 1 0，因此我们手动将其转换为正确/自然的字节顺序，即0 1 1 9。我们将其转换为十进制如下：0*2^24 + 1*2^16 + 1*2^8 + 9 = 65801

- 7. 你观察到BinaryWriter写入数据的方式与StreamWriter写出数据的方式之间有哪些主要区别？
- StreamWriter将要写出的内容转换为字符串，然后以UTF-8编码并写出。另一方面，BinaryWriter获取数据的内部表示并以这种方式写入目标文件（如果需要，会带有一些前置字段）。

- 8. 使用BinaryWriter，将单精度浮点数289.57写入文件。使用BinaryReader将内容读回到字节数组并解释内容。
- 考虑字节顺序后，得到的字节为以下4个字节：67 144 200 246
- 这对应于存储单精度浮点值的IEEE格式。
- 将此与StreamWriter存储相同数据的方式进行对比。

- 9. 使用StreamWriter，将字符'A'存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。
- 输出：65
- 这是字符A的UTF-8表示。
- 因此，对于单个字符（非数字），BinaryWriter只是写出相关字符的UTF-8表示。

- 10. 使用BinaryWriter，将字符'€'存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。
- 输出：226 130 172（十进制）
- 这是字符€的UTF-8表示。
- 因此，对于单个非数字字符，BinaryWriter只是写出相关字符的UTF-8表示。在此情况下，这与StreamWriter相同。

- 11. 使用StreamWriter，将字符串"Hello"存储到文件中。使用BinaryReader读取内容并解释内容。
- 输出：72 101 108 108 111
- 查看UTF-8表（对于这些字符，ASCII表足够了），这对应于：
- [H] [e] [l] [l] [o]

12. 使用BinaryWriter，将字符串"Hello"存储到文件中。使用BinaryReader读取内容并解释内容。

5 72 101 108 108 111

我们看到前缀5，表示后面跟着一个5字符的字符串。但是，字符串的其余部分与StreamWriter的情况完全相同。

总结/结论：StreamWriters始终将数据（无论是字符串、char还是数字）转换为字符串，默认将其编码为UTF-8，然后写出。然而，BinaryWriters对于数字，使用数字的内部表示作为写出数字的格式。BinaryWriter以UTF-8表示写出char和字符串数据；对于字符串，数据前面会加上一个指示字符串长度的前缀。

## 第36章. 将对象保存到磁盘：序列化与反序列化（简介）

有时需要将对象保存到磁盘以便稍后检索。在本书迄今为止的工作中，我们没有保留对象状态信息。在本章中，我们将介绍涉及将对象转换为可存储形式（序列化）、将其保存到磁盘，然后从磁盘读回序列化对象并将其还原为对象形式（反序列化）的练习。

本章使用的关键类包括`Stream`和`BinaryFormatter`。

| No. | Question | Answer |
|---|---|---|
| 1. | 解释序列化和反序列化的概念。 | 序列化是将对象转换为所选形式（二进制、XML、SOAP）并将其存储到或传输到所选位置的手段，该位置可以是平面文件、数据库、内存或网络。反序列化是获取序列化数据并将其转换回原始对象形式的过程。 |
| 2. | 为什么要序列化对象？ | 序列化在以下场景中很有用（不限于这些）：当你希望在程序会话之间保留对象状态（例如游戏中的角色状态）以及当你希望以目标系统可用于重建对象的形式将对象传输到另一个系统时。 |
| 3. | C#中存在哪些类型的序列化？请简要描述。 | 1. 二进制序列化 – 这将对象转换为并存储为字节流。2. XML序列化 – 这将相关对象的字段按用户指定的架构形式放入XML流中。3. SOAP序列化 – 这实际上是XML序列化的一种变体，它将对象序列化为符合SOAP规范的XML流。 |
| 4. | 二进制序列化和XML序列化之间有哪些关键区别？ | 二进制序列化可以序列化被序列化类型的所有字段，而XML序列化仅序列化公共属性和字段；简而言之，XML序列化不保留被序列化类型的完整保真度。 |
| 5. | 如何使类可序列化？ | 在要序列化的类定义上方添加以下特性（包括括号）：`[Serializable]` |
| 6. | 结构体可序列化吗？ | 可以。与类的方式相同。 |
| 7. | 如果给定类可序列化，其子类是否自动可序列化？ | 不可以。`[Serializable]`特性必须放在每个打算可序列化的类上方；子类不会从其父类继承`[Serializable]`特性。 |
| 8. | 反序列化对象时会调用对象的构造函数吗？ | 不会。如果构造函数不仅仅初始化字段值（字段值在序列化中被保留），则应注意这一点。 |
| 9. | 鉴于下面的程序，编写代码以实现对象circle01的二进制序列化和反序列化。 | 要验证代码的正确运行，请序列化对象circle01，然后将类Circle的序列化对象恢复到新对象circle02，并打印其面积、周长和直径，以证明circle02的值确实对应于circle01的值。 |

```csharp
[Serializable]
public class Circle
{
    private float radius;
```

