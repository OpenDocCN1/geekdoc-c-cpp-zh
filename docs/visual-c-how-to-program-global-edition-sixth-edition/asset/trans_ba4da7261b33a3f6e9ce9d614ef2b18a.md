

## 文件和流

![](img/0bb58a0bf8cd9ce396869b1f2d921360_739_0.png)

### 目标

- 创建、读取、写入和更新文件。
- 使用类 File 和 Directory 获取计算机上文件和目录的信息。
- 使用 LINQ 搜索目录。
- 熟悉顺序访问文件处理。
- 使用类 FileStream、StreamReader 和 StreamWriter 从文件读取文本并向文件写入文本。
- 使用类 FileStream 和 BinaryFormatter 从文件读取对象并向文件写入对象。

### 17.1 简介

变量和数组仅提供数据的临时存储——当局部变量“超出作用域”或程序终止时，数据会丢失。相比之下，文件（以及我们在第 22 章中介绍的数据库）用于长期保留大量数据，即使创建数据的程序终止后也是如此。文件中维护的数据通常称为持久数据。计算机将文件存储在二级存储设备上，例如硬盘驱动器、固态驱动器、闪存驱动器、DVD 和磁带。在本章中，我们将解释如何在 C# 程序中创建、更新和处理数据文件。

我们将概述 Framework 类库中的一些文件处理类。然后，我们将创建 Windows 窗体应用，这些应用可以写入和读取人类可读的文本文件以及以二进制格式存储整个对象的二进制文件。最后，我们将展示示例，说明如何确定计算机上文件和目录的信息。

### 17.2 文件和流

C# 将每个文件视为字节的顺序流（图 17.1）。每个文件要么以文件结束标记结束，要么在记录在系统维护的管理数据结构中的特定字节号处结束，因为文件组织取决于操作系统。处理字节流的 C# 程序仅在到达流的末尾时从操作系统接收一个指示——程序不需要知道底层平台如何表示文件或流。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_740_0.png)

图 17.1 | C# 对 n 字节文件的视图。

#### 控制台应用中的标准流

当打开文件时，会创建一个对象并将流与该对象关联。当控制台应用执行时，运行时环境会创建三个流对象，分别可通过属性 Console.Out、Console.In 和 Console.Error 访问。这些对象使用流来促进程序与特定文件或设备之间的通信。Console.In 指的是标准输入流对象，它使程序能够从键盘输入数据。Console.Out 指的是标准输出流对象，它使程序能够向屏幕输出数据。Console.Error 指的是标准错误流对象，它使程序能够向屏幕输出错误消息。这些可以重定向到其他文件或设备。我们在代码应用中一直在使用 Console.Out 和 Console.In：

- 控制台方法 Write 和 WriteLine 使用 Console.Out 执行输出，以及
- 控制台方法 Read 和 ReadLine 使用 Console.In 执行输入。

#### 文件处理类

Framework 类库中有许多文件处理类。System.IO 命名空间包括流类，例如 StreamReader（用于从流进行文本输入）、StreamWriter（用于向流进行文本输出）和 FileStream（用于从流进行输入和向流进行输出）。这些流类分别继承自抽象类 TextReader、TextWriter 和 Stream。Console.Out 和 Console.Error 的类型为 TextWriter。Console.In 的类型为 TextReader。系统会创建 TextReader 和 TextWriter 派生类的对象来初始化 Console 属性 Console.In 和 Console.Out。

抽象类 Stream 提供了将流表示为字节的功能。类 FileStream、MemoryStream 和 BufferedStream（均来自命名空间 System.IO）继承自类 Stream。类 FileStream 可用于向文件写入数据和从文件读取数据。类 MemoryStream 允许直接在内存中传输数据——这比从外部设备读取和写入要快得多。

类 BufferedStream 使用缓冲区将数据传输到流或从流传输数据。缓冲是一种 I/O 性能增强技术，其中每个输出操作都指向内存中的一个区域，称为缓冲区，该区域足够大，可以容纳许多输出操作的数据。然后，每当缓冲区填满时，实际传输到输出设备就会在一次大的物理输出操作中执行。指向内存中输出缓冲区的输出操作通常称为逻辑输出操作。缓冲还可以用于加速输入操作，即最初将比所需更多的数据读入缓冲区，以便后续读取从高速内存而不是较慢的外部设备获取数据。

在本章中，我们将使用关键流类来实现创建和操作顺序访问文件的文件处理程序。

### 17.3 创建顺序访问文本文件

C# 对文件不强加任何结构。因此，“记录”的概念在 C# 文件中不存在。这意味着您必须构建文件以满足应用的要求。接下来的几个示例使用文本和特殊字符来组织我们自己对“记录”的概念。

#### 类 BankUIForm

以下示例演示了银行账户维护应用中的文件处理。这些程序具有相似的用户界面，因此我们创建了可重用的类 BankUIForm（图 17.2）来封装通用 GUI（请参见图 17.2 中的屏幕截图）。类 BankUIForm（本章示例的 BankLibrary 项目的一部分）包含四个标签和四个文本框。方法 ClearTextBoxes（第 22–30 行）、SetTextBoxValues（第 33–51 行）和 GetTextBoxValues（第 54–59 行）分别清除、设置文本框中的文本和从文本框获取文本。使用可视继承（在第 15.13 节中介绍），您可以扩展此类来创建本章中多个示例的 GUI。请记住，要重用类 BankUIForm，必须将 GUI 编译为类库，然后在每个将重用它的项目中添加对新类库 DLL 的引用（请参见第 15.13 节）。

```csharp
// Fig. 17.2: BankUIForm.cs
// A reusable Windows Form for the examples in this chapter.

using System;
using System.Windows.Forms;

namespace BankLibrary
{
   public partial class BankUIForm : Form
   {
      protected int TextBoxCount { get; set; } = 4; // number of TextBoxes

      // enumeration constants specify TextBox indices
      public enum TextBoxIndices { Account, First, Last, Balance }

      // parameterless constructor
      public BankUIForm()
      {
         InitializeComponent();
      }

      // clear all TextBoxes
      public void ClearTextBoxes()
      {
         // iterate through every Control on form
         foreach (Control guiControl in Controls)
         {
            // if Control is TextBox, clear it
            if (guiControl is TextBox textBox)
               textBox.Clear();
         }
      }

      // set text box values to string-array values
      public void SetTextBoxValues(string[] values)
      {
         // determine whether string array has length
         if (values.Length != TextBoxCount)
         {
            // throw exception if not correct length
            throw new ArgumentException(
               $"{nameof(values)} must be {TextBoxCount} strings in the array",
               nameof(values));
         }
         else // set array values if array has correct length
         {
            // set array values to TextBox values
            accountTextBox.Text = values[(int) TextBoxIndices.Account];
            firstNameTextBox.Text = values[(int) TextBoxIndices.First];
            lastNameTextBox.Text = values[(int) TextBoxIndices.Last];
            balanceTextBox.Text = values[(int) TextBoxIndices.Balance];
         }
      }

      // return TextBox values as string array
      public string[] GetTextBoxValues()
      {
         return new string[] {
            accountTextBox.Text,
            firstNameTextBox.Text,
            lastNameTextBox.Text,
            balanceTextBox.Text};
      }
   }
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_743_0.png)

**图 17.2** | 本章示例的可重用 Windows 窗体。（第 2 部分，共 2 部分）

#### 类 Record

图 17.3 包含类 Record，图 17.4、17.6 和 17.7 使用该类来维护写入或读取文件的每个记录中的信息。该类也属于 BankLibrary，因此它与类 BankUIForm 位于同一项目中。

```csharp
// Fig. 17.3: Record.cs
// Class that represents a data record.
namespace BankLibrary
{
   public class Record
   {
      public int Account { get; set; }
      public string FirstName { get; set; }
      public string LastName { get; set; }
      public decimal Balance { get; set; }
   }
}
```

**图 17.3** | 表示数据记录的类。（第 1 部分，共 2 部分）

