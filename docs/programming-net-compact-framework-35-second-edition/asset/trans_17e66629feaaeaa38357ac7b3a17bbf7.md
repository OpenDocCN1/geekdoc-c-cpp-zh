

指定文件名后，该过程与打开过程几乎相同；会创建一个 FileStream 对象，并用它创建一个 StreamWriter 对象，将 Text 属性的内容写入文件。清单 5.5 显示了代码。

### 清单 5.5: 处理文件保存请求

```
private void mitemFileSave_Click(object sender,
    EventArgs e)
{
    // If the user has not yet specified
    // a file name, do SaveAs.
    // Else,
    // open, write, and close the file.
    if ( strCurrentFile == string.Empty )
    {
        mitemFileSaveAs_Click(sender, e);
    }
    else
    {
    // If the file does not exist,
    // create it.
    if ( ! File.Exists(strCurrentFile) )
    {
    File.Create(strCurrentFile).Close();
    }

    // Create Writer.
    StreamWriter swtFile =
    new StreamWriter(
    new FileStream(strCurrentFile,
    FileMode.Truncate),
    this.encodeFile);

    // Write the file.
    swtFile.Write(this.txtInput.Text);
    // Close the file.
    swtFile.Close();
    }
}
```

SaveAs 处理程序向用户显示一个 SaveFileDialog 对象。如果用户输入文件名，处理程序会将文件名存储到 Form 变量中，然后调用 Save 处理程序来完成该过程，如清单 5.6 所示。

### 清单 5.6: 处理文件另存为请求

```
private void mitemFileSaveAs_Click(object sender,
    EventArgs e)
{
    // Get the file name from the user.
    if ( fdlgSave == null )
    {
        fdlgSave = new SaveFileDialog();
    }

    switch (fdlgSave.ShowDialog())
    {
    case DialogResult.OK:
        // Save the file name.
        strCurrentFile = fdlgSave.FileName;
        // Save the file.
        mitemFileSave_Click(sender, e);
        break;
    default:
        break;
    }
}
```

因此，将我们的记事本文本内容与文件之间进行传输，关键在于使用围绕 Stream 对象的读取器或写入器对象来指定文件、指定编码并传输文本。

## 5.2.7 二进制文件 I/O

作为第二项增强功能，为了允许将应用程序设置保存到文件并从文件恢复，我们使用能够处理不仅仅是文本的读取器和写入器对象——我们的一些设置是 System.Single 和 System.Int32 等值类型，以及 System.String。为了处理这种多样性，BinaryReader 和 BinaryWriter 对象是最佳选择，因为它们旨在读取和写入值数据类型。

在时间和空间有限的移动世界中，以二进制格式读写数据通常很有优势。二进制格式节省空间，因为整数、单精度、双精度等通常以其值类型格式存储所需的空间，比作为文本字符存储要少。例如，1.234567E12 作为 System.Single 需要 4 字节的存储空间，而作为 System.String 则需要 22 字节（11 x 2）。二进制格式还能节省时间，因为数据不需要在 String 之间转换，也不需要编码。

此外，桌面程序员可能会发现，在 .NET Compact Framework 中比在桌面上更可能使用二进制文件 I/O，因为 .NET 的二进制序列化类尚未移植到 .NET Compact Framework。二进制文件 I/O 因此成为将属性值序列化到文件的一种“自定义”机制。

为了保持简单，在我们的示例中，我们仅保存和恢复字体设置（名称、大小和样式）。本章稍后，我们将修改应用程序，使用注册表而不是文件来存储程序设置。

某些设置（例如 Font.Style）是自定义整数。也就是说，尽管它们的定义源自 Integer，但它们并非真正的值数据类型。有些设置了 FlagsAttribute 特性。由于 BinaryReader 和 BinaryWriter 类旨在使用值数据类型，您必须将这些派生整数强制转换为整数，并且由于 FlagsAttribute，您需要使用 unchecked 转换来执行此操作。

## 5.2.8 写入二进制数据

### 清单 5.7: 将数据以二进制格式保存到文件

```
private void SaveSettingsToFile()
{
    // Create the directory if it does not
    // already exist, and make it the
    // current directory.
    if ( ! Directory.Exists(strDirName) )
    {
        Directory.CreateDirectory(strDirName);
    }
    Directory.SetCurrentDirectory(strDirName);

    // Create the file if it does not
    // already exist.
    if ( ! File.Exists(strFileName) )
    {
        File.Create(strFileName).Close();
    }

    // Create a BinaryWriter (wrapped around a
    // FileStream wrapped around the file)
    // for output using the user-specified
    // encoding.
    BinaryWriter bwtFile =
        new BinaryWriter(
        new FileStream(strFileName,
        FileMode.OpenOrCreate,
        FileAccess.Write,
        FileShare.None),
        encodeFile);

    // Write the three fields, each of a
    // different data type.
    // Close the file.
    bwtFile.Write(textInput.Font.Name);
    bwtFile.Write(textInput.Font.Size);
    bwtFile.Write(unchecked((int)textInput.Font.Style));
    bwtFile.Close();
}
```

SaveSettingsToFile 例程接收目录名和文件名，以及所需的编码。它首先使用 Directory 和 File 类来创建目录和文件（如果它们尚不存在）。从技术上讲，这段代码是多余的，因为即将创建一个 Stream 对象，其构造函数参数之一指定是“打开”还是“创建”。我们包含这段多余代码是为了说明以下几点。

- 使用 Directory 和 File 静态方法无需实例化对象。
- 使用 File 类创建文件也会打开该文件。无法为已打开的文件创建 Stream 对象。因此，如果您使用 File 类创建一个打算稍后通过 Stream 对象访问的文件，则必须在创建后关闭该文件。

文件创建并关闭后，应用程序会为该文件创建一个围绕 Stream 对象的 BinaryWriter 对象。打开 BinaryWriter 对象与我们在本章前面使用的打开 StreamWriter 对象相同，如前面在清单 5.5 中所示。我们指定编码，因为我们要写入的字段之一是字符串字段。默认为 UTF-8 的编码参数应用于所有字符串。文件打开并创建 BinaryWriter 后，我们只需逐个字段写入，然后关闭文件。三个 Write 语句中的每一个都调用该函数的不同重载，分别输出字符串、单精度浮点数和整数。

## 5.2.9 读取二进制数据

读取二进制数据比写入稍微棘手一些。写入数据时，无需过多关注各个字段的数据类型，因为 BinaryWriter 类中用于写入数据的所有方法都命名为 write。您可以让编译器来查找正确的重载方法。

然而，读取数据时，您必须更加关注数据类型，因为 BinaryReader 类有 18 个不同的方法，预期类型作为方法名称的一部分。例如，您调用 ReadInt32 来读取 32 位整数，调用 ReadDouble 来读取双精度浮点数。虽然这并非需要过多精力，但比写入二进制数据时稍多一些。

我们示例程序中从二进制文件读取应用程序设置的代码出现在清单 5.8 中。如对 ReadString、ReadSingle 和 ReadInt32 方法的调用所示，读取二进制文件时，您必须关注预期的数据类型和预期的顺序。

### 清单 5.8: 从文件读取二进制数据

```
private void ReadSettingsFromFile()
{
    // Make the directory the current directory.
    Directory.SetCurrentDirectory(strDirName);

    // Create a BinaryReader (wrapped around a
    // FileStream wrapped around the file)
    // for input using the user-specified
    // encoding.
    BinaryReader brdrFile =
        new BinaryReader(
        new FileStream(strFileName,
        FileMode.OpenOrCreate,
        FileAccess.Read,
        FileShare.None),
        encodeFile);

    // Read the three fields and create the font.
    textInput.Font =
        new Font(brdrFile.ReadString(),
        brdrFile.ReadSingle(),
        (FontStyle)brdrFile.ReadInt32());
    brdrFile.Close();
}

