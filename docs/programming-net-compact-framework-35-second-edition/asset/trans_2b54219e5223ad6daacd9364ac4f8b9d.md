

数据类型。但是，使用 BinaryReader 对象读取数据时，需要为要读取的每个值指定特定于数据类型的例程，例如 ReadSingle，或者使用其通用 Read 方法，然后自行解析输入字节。我们认为使用特定于类型的方法进行读取要容易得多。

因此，如果要将结构体的字段写入文件，可以使用 BinaryWriter 对象来完成。首先创建 FileStream 对象，然后创建 BinaryWriter 对象，并将 FileStream 对象指定为输入参数。随后使用 BinaryWriter 将结构体的内容输出到文件，如清单 5.1 所示。要读回数据，请创建 BinaryReader 对象并使用相应的类型特定读取方法，如我们在本章后面针对示例应用程序所演示的。

或者，如果您认为 XML 是数据的合适存储格式，可以使用 XML I/O 类将数据持久化到 XML 文件中，如我们在本章后面也将演示的那样。

### 清单 5.1：使用 BinaryWriter 对象

```
using System;
using System.Text;
using System.IO:

:
private struct ourFontInfo
{
    public string strName;
    public float sglSize;
    public int intStyle;
}

ourFontInfo fiNotepadCE;

:
' Place data in the fields.
:
' Open a writer for the file.
BinaryWriter bwrFile =
    new BinaryWriter(
        new FileStream(strFileName,
            FileMode.OpenOrCreate,
            FileAccess.Write,
            FileShare.None),
        encodeFile);
' Write the three fields to the file.
bwrFile.Write(textInput.Font.Name);
bwrFile.Write(textInput.Font.Size);
bwrFile.Write(unchecked((int)textInput.Font.Style));
bwrFile.Close();
```

读取器和写入器对象将自身封装在 Stream 对象周围，并且只能通过其包含的 Stream 对象提供功能。在清单 5.1 中，如果要将相同的结构体写入套接字而不是文件，则应创建 NetworkStream 对象而非 FileStream 对象。其余代码保持不变。

## 5.2.4 对数据进行编码和解码

在数据传输过程中，还可以对其进行编码或解码。编码将数据从 Unicode 转换为其他字符集。在存储介质与流之间传输字节时支持的字符集转换包括 7 位 ASCII、8 位 Unicode (UTF-8)、简体中文和日文 shift-jis。解码将这些字符集中的字符转换为 Unicode。

编码由 System.Text.Encoding 类的成员执行。选择所需的编码，并将其指定为读取器或写入器对象的构造函数参数。对象创建后，无法更改读取器和写入器对象的编码属性。表 5.4 显示了 Encoding 类的常用属性和方法，表 5.5 显示了几种更常见的编码。

### 表 5.4：Encoding 类的属性和方法

| 属性和方法 | 说明 |
|---|---|
| Convert | 将字节数组从一种编码转换为另一种编码 |
| GetEncoding | 获取用于指定代码页或编码名称的编码对象；例如，GetEncoding(1252) 或 GetEncoding("GB18030")（参见表 5.5） |
| Default | 获取执行默认 (UTF-7) 编码的对象 |
| ASCII | 获取执行 ASCII 编码的对象 |
| Unicode | 获取执行 Unicode 编码的对象 |
| BigEndianUnicode | 获取执行大端序编码的对象 |
| UTF7 | 获取执行 UTF-7 编码的对象 |
| UTF8 | 获取执行 UTF-8 编码的对象 |

### 表 5.5：常见编码

| 代码页 | 说明 |
|---|---|
| 932 | "日文 shift-jis" |
| 1200 | "UTF-16LE","utf-16","ucs-2","unicode",或"ISO-10646-UCS-2" |
| 1201 | "UTF-16BE" 或 "unicodeFFFE" |
| 1252 | "windows-1252" |
| 65000 | "utf-7","csUnicode11UTF7","unicode-1-1-utf-7","unicode-2-0-utf-7","x-unicode-1-1-utf-7", 或 "x-unicode-2-0-utf-7" |
| 65001 | "utf-8","unicode-1-1-utf-8","unicode-2-0-utf-8","x-unicode-1-1-utf-8", 或 "x-unicode-2-0-utf-8" |
| 20127 | "us-ascii","us-ascii","ANSI_X3.4-1968","ANSI_X3.4-1986","cp367","csASCII","IBM367","iso-ir-6","ISO646-US", 或 "ISO_646.irv:1991" |
| 54936 | "GB18030" |

读取器和写入器对象确定数据的流式传输方式；流类型确定流的目标。这种将面向数据的功能与不同类型的终结点相结合的混搭能力，凸显了 .NET 文件 I/O 的灵活性。它允许您以多种编码将各种数据类型传输到各种存储介质，同时对任何组合（大多）使用相同的方法。

## 5.2.5 使用 I/O 类

介绍了 I/O 类之后，我们现在开始使用它们。对于示例程序，我们创建了一个 .NET Compact Framework 版本的记事本，如图 5.1 所示。该示例允许用户读取、写入和编辑文本文件的内容，就像桌面系统上的记事本一样，并可以将应用程序设置保存到文件并从中恢复。我们展示了两种保存文本的不同方法：一种是使用 BinaryWriter 对象和自定义结构体对象，另一种是稍后使用 XmlTextWriter 对象。此应用程序初始版本的代码在清单 5.2 至 5.10 中介绍，可在图书网站的 Storage 项目中找到。应用程序的后续增强功能在清单 5.11 至 5.21 中介绍。

![](img/2f1aa64dd495785f02701c4a6de4cd61_230_0.png)

### 图 5.1：示例应用程序，.NET Compact Framework 版本的记事本

因为 OpenFileDialog 和 SaveFileDialog 对话框仅显示位于 My Documents 目录下的文件和目录，所以我们使用 My Documents\YaoDurant\NotepadCE 作为应用程序执行所有文件 I/O 的目录。

我们使用 IDE 定义图 5.1 所示的菜单，然后编写代码来处理各种选择。与往常一样，我们确保已指定必要的命名空间并定义了目录路径，如清单 5.2 所示。

### 清单 5.2：存储程序的开头

```
using System;
using System.Text;
using System.Drawing;
using System.Windows.Forms;
using System.IO;
```

Encoding Choices 菜单上的所有选择都可以由一个例程来处理，该例程将名为 encodeFile 的窗体变量设置为请求的编码。该例程在清单 5.3 中显示。清单 5.3 还显示了用于初始化 encodeFile 变量的代码。

### 清单 5.3：处理 Encoding Choices

```
private Encoding encodeFile = Encoding.Default;
:
:
private void mitmFFFormat_Click(object sender,
EventArgs e)
{
// Set this.encodeFile to the selected encoding.
this.encodeFile = Encoding.Default;
if ( ((MenuItem)sender) == mitmFFascii )
{
this.encodeFile = Encoding.ASCII;
}
else if ( ((MenuItem)sender) == mitmFFunicode )
{
this.encodeFile = Encoding.Unicode;
}
else if ( ((MenuItem)sender) == mitmFFutf8 )
{
this.encodeFile = Encoding.UTF8;
}
else if ( ((MenuItem)sender) == mitmFFutf7 )
{
this.encodeFile = Encoding.UTF7;
}
}
```

因为应用程序持有的文本实际上只是覆盖大部分窗体的多行文本框控件的内容，所以读取和写入内容意味着将文本框控件的 Text 属性与文件之间进行传输。

## 5.2.6 文本文件 I/O

当用户从文件菜单中选择“打开”时，应用程序会创建一个 System.Windows.Forms.OpenFileDialog 对象（如果尚未创建），设置其初始目录和筛选器属性，并将对话框呈现给用户。用户取消对话框或指定所需文件后，应用程序会保存文件名以供将来参考，为请求的文件创建 FileStream 对象，并使用它加上请求的编码来创建 StreamReader 对象。使用 StreamReader 对象，应用程序将文件的全部内容读取到多行文本框控件中，然后关闭文件。清单 5.4 显示了代码。

### 清单 5.4：处理文件打开请求

```
private void mitemFileOpen_Click(object sender,
    EventArgs e)
{
    // Create an OpenFileDialog if necessary.
    if (fdlgOpen == null )
    {
        fdlgOpen = new OpenFileDialog();
    }
    fdlgOpen.InitialDirectory = "NotepadCE";
    fdlgOpen.Filter =
        "dat files (*.dat)|*.dat|" +
        "txt files (*.txt)|*.txt|" +
        "All files (*.*)|*.*";
    // Show it.
    switch (fdlgOpen.ShowDialog())
    {
        // Check the user's response.
        case DialogResult.OK:
        // Save the file name.
        strCurrentFile = fdlgOpen.FileName;
        // Open, read, and close the file.
        StreamReader srrdrFile =
            new StreamReader(
            new FileStream(strCurrentFile,
            FileMode.Open),
            this.encodeFile);
        this.txtInput.Text = srrdrFile.ReadToEnd();
        srrdrFile.Close();
        break;
        default:
        break;
    }
}
```

文件菜单的“保存”处理程序会检查是否存在当前文件名。如果不存在，它会调用“另存为”处理程序来完成该过程。

