

## 搜索顺序文本文件

当你从顺序文本文件读取数据时，如图 14-14 中的 ReadSequentialFile 程序所示，程序从文件开头开始，依次读取每条记录，直到读完所有记录。后续记录按顺序读取，因为文件的 **文件位置指针** 保存了下一个要读取的字节编号。例如，如果文件中每条记录长 32 字节，则在程序执行期间，文件位置指针依次保存 0、32、64 等等。

在程序执行期间，有时需要多次从头开始处理文件。例如，假设你想不断提示用户输入最低工资，然后在文件中搜索赚取至少该工资的员工。你可以将用户输入的最低值与数据文件中的每个工资进行比较，并列出符合要求的员工。但是，生成一个列表后，文件指针位于文件末尾，无法再读取任何记录。要重新读取文件，你可以关闭它并重新打开它，但这会带来不必要的开销。相反，你可以使用 Seek() 方法和 SeekOrigin 枚举重新定位文件指针。例如，以下语句将名为 inFile 的文件的指针重新定位到距文件 Begin 位置 0 字节处：

```
inFile.Seek(0, SeekOrigin.Begin);
```

表 14-6 列出了你可以使用的 SeekOrigin 枚举中的值。

| 成员 | 说明 |
| :--- | :--- |
| Begin | 指定流的开头 |
| Current | 指定流的当前位置 |
| End | 指定流的末尾 |

图 14-16 包含一个程序，该程序反复搜索文件以生成满足最低工资要求的员工列表。程序中的阴影部分表示与图 14-4 中的 ReadSequentialFile 应用程序的区别。在此程序中，每当用户输入的最低工资不等于 999 时，文件位置指针将设置为文件开头，然后读取每条记录并将其与最低值进行比较。图 14-17 显示了该程序的典型执行情况。

```
using System;
using System.IO;
public class FindEmployees
{
    public static void Main()
    {
        const char DELIM = ',';
        const int END = 999;
        const string FILENAME = "EmployeeData.txt";
        Employee emp = new Employee();
        FileStream inFile = new FileStream(FILENAME,
        FileMode.Open, FileAccess.Read);
        StreamReader reader = new StreamReader(inFile);
        string recordIn;
        string[] fields;
        double minSalary;
        Console.Write("Enter minimum salary to find or " +
        END + " to quit >> ");
        minSalary = Convert.ToDouble(Console.ReadLine());
        while(minSalary != END)
        {
            Console.WriteLine("\n{0,-5}{1,-12}{2,8}\n",
            "Num", "Name", "Salary");
            inFile.Seek(0, SeekOrigin.Begin);
            recordIn = reader.ReadLine();
            while(recordIn != null)
            {
                fields = recordIn.Split(DELIM);
                emp.EmpNum = Convert.ToInt32(fields[0]);
                emp.Name = fields[1];
                emp.Salary = Convert.ToDouble(fields[2]);
                if(emp.Salary >= minSalary)
                {
                    Console.WriteLine("{0,-5}{1,-12}{2,8}",
                    emp.EmpNum, emp.Name,
                    emp.Salary.ToString("C"));
                }
                recordIn = reader.ReadLine();
            }
            Console.Write("\nEnter minimum salary to find or " +
            END + " to quit >> ");
            minSalary = Convert.ToDouble(Console.ReadLine());
        }
        reader.Close(); // Error occurs if
        inFile.Close(); //these two statements are reversed
    }
}
```

### 图 14-16 FindEmployees 程序

图 14-16 中的程序旨在演示使用 Seek() 方法。在商业环境中，如果其他用户可能正在等待该文件，你可能更倾向于不在一个应用程序中保持文件打开。作为替代方案，你可以将所有记录加载到数组中，然后在数组中搜索所需的记录。这种方法也存在问题，因为你必须高估文件中的记录数量，才能创建足够大的数组来容纳它们。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_700_0.png)

### 图 14-17 FindEmployees 程序的典型执行

当你搜索超过文件长度的位置时，不会导致错误。相反，文件大小会增长。在 Microsoft Windows NT 及更高版本中，添加到文件末尾的任何数据都会设置为零。在 Microsoft Windows 98 或更早版本中，添加到文件末尾的任何数据不会设置为零。这意味着先前删除的数据可能会对流可见。

## 搜索顺序文本文件

- 1. 当你从顺序文件读取数据时，程序从文件开头开始，依次读取每条记录，直到读完所有记录。
- 2. 当你从顺序文件读取时，其文件位置指针保存了要读取的记录编号。
- 3. 要重新读取文件，你可以关闭它并重新打开它，也可以将文件指针重新定位到文件开头。

## 了解序列化和反序列化

将数据写入文本文件可以让你存储数据以供以后使用。但是，将数据写入文本文件确实存在两个缺点：

- 文本文件中的数据可以在记事本等文本编辑器中轻松读取。虽然开发人员在测试程序时此功能很有用，但这不是一种非常安全的数据存储方式。
- 当数据文件中的记录包含许多字段时，在将记录存储到磁盘之前，将每个字段转换为文本并使用分隔符合并字段非常麻烦。同样，当你读取文本文件时，消除分隔符、将文本拆分为标记并将每个标记转换为适当的数据类型也有些笨拙。一次性将整个对象写入文件会更方便。

C# 提供了一种称为序列化的技术，可用于将对象写入数据文件和从数据文件读取对象。序列化是将对象转换为字节流的过程。反序列化是逆过程；它将字节流转换回对象。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_701_0.png)

要创建可序列化的类，请使用 [Serializable] 特性标记它，如图 14-18 中的阴影语句所示。图中的 Employee 类与图 14-10 中的类相同，除了 [Serializable] 特性。

```
[Serializable]
class Employee
{
    public int EmpNum {get; set;}
    public string Name {get; set;}
    public double Salary {get; set;}
}
```

### 图 14-18 可序列化的 Employee 类

在使用 [Serializable] 特性标记的类中，每个实例变量也必须可序列化。默认情况下，所有 C# 简单数据类型都是可序列化的，包括字符串。但是，如果你的类包含更复杂数据类型的字段，则必须检查这些类的声明以确保它们可序列化。默认情况下，数组对象是可序列化的。但是，如果数组包含对其他对象的引用，例如 Dates 或 Students，则这些对象必须可序列化。

如果你想能够将类对象写入文件，可以实现 ISerializable 接口，而不是使用 [Serializable] 特性标记类。使用这种方法时，你必须编写名为 GetObjectData() 的方法。使用特性标记类更简单。

使用序列化的程序中包含两个命名空间：

- System.Runtime.Serialization.Formatters.Binary;
- System.Runtime.Serialization;

当你创建将对象写入文件的程序时，可以使用类似以下的语句声明 BinaryFormatter 类的实例：

```
BinaryFormatter bFormatter = new BinaryFormatter();
```

然后，在将类对象填充数据后，你可以使用类似以下的语句将其写入名为 outFile 的输出文件流：

```
bFormatter.Serialize(outFile, objectFilledWithData);
```

Serialize() 方法接受两个参数——对输出文件的引用和对可能包含任意数量数据字段的可序列化对象的引用。整个对象通过此单条语句写入数据文件。

同样，当你从数据文件读取对象时，可以使用类似以下的语句：

```
objectInstance = (TypeOfObject)bFormatter.Deserialize(inFile);
```

此语句使用带有 BinaryFormatter 对象的 Deserialize() 方法从文件中读取一个对象。对象被强制转换为适当的类型，并可以分配给对象的实例。然后你可以访问各个字段。无论对象包含多少数据字段，都可以通过此单条语句读取整个对象。

图 14-19 显示了一个程序，该程序将 Employee 类对象写入文件，随后从文件将其读入程序。在为输出文件声明 FileStream 后，在第一个阴影语句中声明了 BinaryFormatter。用户输入 Employee 的 ID 号、姓名和工资，完成的对象在第二个阴影语句中写入文件。当用户输入 999 时，输出文件将关闭。

