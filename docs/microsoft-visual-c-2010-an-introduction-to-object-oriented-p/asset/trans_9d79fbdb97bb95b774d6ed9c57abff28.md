
（续）

```csharp
if(File.Exists(fileName))
{
    Console.WriteLine("File exists");
    Console.WriteLine("File was created " +
    File.GetCreationTime(fileName));
    Console.WriteLine("File was last accessed " +
    File.GetLastAccessTime(fileName));
    Console.WriteLine("File was last written to " +
    File.GetLastWriteTime(fileName));
}
else
{
    Console.WriteLine("File does not exist");
}
}
```

图 14-1 FileStatistics 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_683_0.png)

图 14-2 FileStatistics 程序的两次典型运行

在图 14-1 的 FileStatistics 程序中，文件必须与正在运行的程序位于同一目录中。

Directory 类为您提供有关目录或文件夹的信息。表 14-2 列出了 Directory 类中的一些可用方法。

| 方法 | 描述 |
| :--- | :--- |
| CreateDirectory() | 创建一个目录 |
| Delete() | 删除一个目录 |
| Exists() | 如果指定的目录存在，则返回 true |
| GetCreationTime() | 返回一个 DateTime 对象，指定目录的创建时间 |
| GetDirectories() | 返回一个字符串数组，包含指定目录中的子目录名称 |
| GetFiles() | 返回一个字符串数组，包含指定目录中的文件名称 |
| GetLastAccessTime() | 返回一个 DateTime 对象，指定目录上次访问时间 |
| GetLastWriteTime() | 返回一个 DateTime 对象，指定目录上次修改时间 |
| Move() | 将目录移动到指定位置 |

表 14-2 Directory 类的选定方法

图 14-3 包含一个程序，该程序提示用户输入目录，然后显示其中存储的文件列表。图 14-4 显示了该程序的两次典型运行。

```csharp
using System;
using System.IO;
public class DirectoryInformation
{
    public static void Main()
    {
        string directoryName;
        string[] listOfFiles;
        Console.Write("Enter a folder >> ");
        directoryName = Console.ReadLine();
        if(Directory.Exists(directoryName))
        {
            Console.WriteLine("Directory exists, " +
            "and it contains the following: ");
            listOfFiles = Directory.GetFiles(directoryName);
            for(int x = 0; x < listOfFiles.Length; ++x);
            Console.WriteLine(" {0}", listOfFiles[x]);
        }
        else
        {
            Console.WriteLine("Directory does not exist");
        }
    }
}
```

图 14-3 DirectoryInformation 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_685_0.png)

图 14-4 DirectoryInformation 程序的两次典型运行

## 计算机文件以及 File 和 Directory 类

- 1. 临时存储是非易失性的；永久存储是易失性的。
- 2. 向文件写入数据时，会将数据从 RAM 复制到永久存储设备。
- 3. 大多数计算机用户将文件组织到目录中；文件所在的完整目录层次结构即为其路径。

错误的陈述是 #1。临时存储是易失性的；永久存储是非易失性的。

## 了解文件中的数据组织

大多数企业每天都会生成和使用大量数据。您可以将数据存储在程序中的变量中，但这种存储是临时的。当应用程序结束时，变量不再存在，数据会丢失。变量存储在计算机的主内存或主存储器（RAM）中。当您需要保留数据一段较长时间时，必须将数据保存在永久的二级存储设备上。

企业以一种称为数据层次结构的关系存储数据，如图 14-5 所示。对大多数人来说，最小的有用数据单元是字符。字符是构成数据的任何字母、数字或其他特殊符号（如标点符号）之一。字符由位（代表计算机电路的 0 和 1）组成，但使用数据的人并不关心 'A' 的内部表示是 01000001 还是 10111110；相反，他们关心的是 'A' 的含义。例如，它可能表示课程成绩、某人的姓名首字母或公司代码。

C# 使用 Unicode 来表示其字符。您在第 1 章中首次了解了 Unicode。

在计算机术语中，字符可以是任何一组位，并不一定代表字母或数字。其中一些不与自然语言中的字符对应；例如，某些“字符”会发出声音或控制显示。您还使用过 "\n" 字符来开始新行。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_686_0.png)

图 14-5 数据层次结构

您可以将字符视为信息单元，而非具有特定外观的数据。例如，数学字符 pi (π) 和希腊字母 pi 看起来相同，但具有两个不同的 Unicode 值。

特定计算机上用于表示数据的所有字符的集合即为该计算机的字符集。

企业使用数据时，会将字符分组为字段。字段是具有一定含义的字符或字符组。例如，字符 T、o 和 m 可能代表您的名字。其他数据字段可能表示姓氏、社会安全号码、邮政编码和薪水等项目。

字段组合在一起形成记录。记录是包含有关实体数据的字段集合。例如，某人的名和姓、社会安全号码、邮政编码和薪水代表该人的记录。在 C# 编程中，您已创建许多类，例如 Employee 类或 Student 类。您可以将这些类中通常存储的数据视为记录。这些类包含代表数据字段的单个变量。企业的数据记录通常表示人、项目、销售交易或其他具体对象或事件。

用于在顺序文件中唯一标识每个记录的字段是键字段。

记录分组以创建文件。数据文件由相关记录组成，例如公司的人事文件，其中包含每位公司员工的一条记录。有些文件只有少量记录——也许您的教授为您的班级维护了一个包含 25 条记录的文件，每位学生一条记录。其他文件包含数千甚至数百万条记录。例如，大型保险公司维护投保人文件，邮购目录公司维护可用商品文件。当按文件中记录的位置顺序读取每条记录时，数据文件即为顺序访问文件。通常，记录按某个字段的值排序存储；例如，员工可能按社会安全号码顺序存储，库存项目可能按项目编号顺序存储。

当记录不按顺序使用时，文件即作为随机访问文件使用，这意味着记录可以按任意顺序访问。

应用程序在使用数据文件之前，必须先打开该文件。C# 应用程序通过创建对象并将字节流与该对象关联来打开文件。使用完文件后，程序应关闭文件——即使文件对您的应用程序不可用。未能关闭输入文件（您正在从中读取数据的文件）通常不会导致严重后果；数据仍然存在于文件中。但是，如果您未能关闭输出文件（您正在向其中写入数据的文件），数据可能会变得无法访问。您应始终关闭打开的每个文件，并在不再需要文件时立即关闭。毫无理由地保持文件打开会占用计算机资源，并会影响计算机性能。此外，特别是在网络中，另一个程序可能正在等待使用该文件。

商业数据经常存储在数据库中。您将在下一章中了解数据库。

未能关闭一次只允许一个客户端访问的输入文件，可能会对另一个应用程序产生影响。例如，如果您的程序在添加新项目后仍保持公司库存文件打开，那么负责为客户处理订单的程序可能无法正确工作。

## 了解文件中的数据组织

- 1. 字段是具有一定含义的字符或字符组。
- 2. 记录是包含有关实体信息的数据文件集合。
- 3. 顺序访问数据文件通常包含按某个字段的值排序存储的记录。

错误的陈述是 #2。记录是包含有关实体数据的字段集合。
