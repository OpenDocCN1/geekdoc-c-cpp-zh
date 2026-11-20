

## 获取所选文件

- JFileChooser.DIRECTORIES_ONLY：使用此选项，用户只能选择目录，不能选择文件。此选项的一个常见用途是让用户为应用程序使用的文件选择默认位置，而无需实际打开文件。

- JFileChooser.FILES_AND_DIRECTORIES：此选项允许用户选择文件或目录。对于大多数应用程序，您希望用户选择文件或目录，但不能两者都选，因此您可能不会经常使用此选项。

除了“打开”对话框外，您还可以通过调用 showSaveDialog 方法显示“保存”对话框。“保存”对话框与“打开”对话框类似，但标题和“确定”按钮上显示的文本的默认值不同。除此之外，这些对话框的工作方式基本相同。

文件选择器对话框是一个模态对话框，这意味着在调用 showOpenDialog 方法后，您的应用程序将被占用，直到用户单击“打开”或“取消”按钮关闭文件选择器对话框。

您可以通过检查 showOpenDialog 方法返回的值来确定用户单击了哪个按钮：

- 如果用户单击了“打开”，则返回值为 JFileChooser.APPROVE_OPTION。

- 如果用户单击了“取消”，则返回值为 JFileChooser.CANCEL_OPTION。

- 如果发生 I/O（输入/输出）或其他错误，则返回值为 JFileChooser.ERROR_OPTION。

假设 showOpenDialog 方法返回 APPROVE_OPTION，您可以使用 getSelectedFile 方法获取用户选择的文件的 File 对象。然后，您可以在程序的其他地方使用此 File 对象来读取或写入数据。

综上所述，这是一个显示文件选择器对话框并返回用户选择的文件的 File 对象的方法。如果用户取消或发生错误，该方法返回 null。

```
private File getFile() {
    JFileChooser fc = new JFileChooser();
    int result = fc.showOpenDialog(null);
    File file = null;
    if (result == JFileChooser.APPROVE_OPTION)
        file = fc.getSelectedFile();
    return file;
}
```

当用户单击按钮、选择菜单命令或以其他方式表示要打开文件时，您可以从操作事件处理程序中调用此方法。

## 使用文件筛选器

文件选择器对话框包含一个“文件类型”下拉列表筛选器，用户可以使用它来控制选择器显示哪些类型的文件。默认情况下，此下拉列表中唯一可用的项目是“所有文件”，它根本不筛选文件。如果要向此列表添加另一个筛选器，则必须创建一个扩展 FileFilter 抽象类的类，然后将该类的实例传递给 addChoosableFileFilter 方法。

表 1-3 列出了 FileFilter 类的方法。幸运的是，它只有两个方法需要实现。此类位于 javax.swing.filechooser 包中。

出于某种原因，Java 设计师给这个类起了与 java.io 包中一个接口相同的名称，该接口也经常用于处理文件的应用程序中。因此，在扩展此类时，您需要完全限定此类，如下所示：

![](img/a7a3ea72276c112c1453bb006c12f3e8_754_0.png)

```
class JavaFilter
extends javax.swing.filechooser.FileFilter
```

| 方法 | 描述 |
| --- | --- |
| public boolean abstract accept (File f) | 必须实现此方法，如果希望在选择器中显示文件，则返回 true；如果不希望显示文件，则返回 false。 |
| public String abstract getDescription() | 必须实现此方法，以返回在选择器对话框的“文件类型”下拉列表中显示的描述字符串。 |

getDescription 方法只是返回在“文件类型”下拉列表中显示的文本。您通常使用单个 return 语句来实现它，该语句返回描述。示例如下：

```
public String getDescription()
{
    return "Java files (*.java)";
}
```

在此处，字符串 Java files (*.java) 将显示在“文件类型”下拉列表中。

accept 方法执行文件筛选器的工作。文件选择器对其显示的每个文件调用此方法。文件作为参数传递。accept 方法返回一个布尔值，指示是否显示该文件。

accept 方法可以使用任何它想要的标准来决定接受哪些文件和拒绝哪些文件。大多数筛选器基于文件名的扩展名部分来执行此操作。不幸的是，File 类没有返回文件扩展名的方法，但您可以使用 getName 方法获取名称，然后使用带有正则表达式的 matches 方法来确定文件是否为您要查找的类型。以下 if 语句确定变量 name 中的文件名是否为 .java 文件：

```
if (name.matches(".*\\.java"))
```

此处，正则表达式匹配以任意字符序列开头并以 .java 结尾的字符串。（有关正则表达式的更多信息，请参阅第 V 卷第 3 章。）

以下是一个显示扩展名为 .java 的文件的 FileFilter 类：

```
private class JavaFilter
    extends javax.swing.filechooser.FileFilter
{
    public boolean accept(File f)
    {
        if (f.isDirectory())
            return true;
        String name = f.getName();
        if (name.matches(".*\\.java"))
            return true;
        else
            return false;
    }
    public String getDescription()
    {
        return "Java files (*.java)";
    }
}
```

创建实现文件筛选器的类后，可以通过调用 addChoosableFileFilter 方法并传递 FileFilter 类的新实例，将文件筛选器添加到文件选择器中，如下所示：

```
fc.setChoosableFileFilter(new JavaFilter());
```

如果需要，可以通过调用 setAcceptAllFileFilterUsed 方法来删除“所有文件”筛选器，如下所示：

```
fc.setAcceptAllFileFilterUsed(false);
```

然后，只有添加到文件选择器的文件筛选器才会出现在“文件类型”下拉列表中。

## 使用 Path 对象

Java 1.7 引入了一种名为 Path 的新对象类型，以解决 File 类的若干弱点，File 类自 Java 1.0 版本起就是 Java 的一部分。Path 对象解决的 File 类缺陷中最严重的一点是，File 类的大多数操作在出现问题时不会提供详细的错误信息。例如，File 类的 delete 方法返回一个布尔值以指示文件是否已删除，但如果无法删除文件，则无法查明原因。Path 对象通过在操作失败时抛出包含详细错误信息的异常来纠正这一缺陷。

请注意，Path 实际上不是一个类，而是一个接口。这意味着您不能通过调用构造函数直接创建 Path 对象。相反，您使用名为 Paths 的新类的方法来创建 Path 对象。命名令人困惑——Path 与 Paths，接口与类——但使用 Paths 类创建 Path 对象后，您就会习惯这种区别。

Path 接口和 Paths 类都位于 java.nio.file 包中，因此任何使用它们的程序都应导入 java.nio.file.*。

表 1-4 列出了 Path 类的构造函数和方法。

| 方法 | 描述 |
| --- | --- |
| Path copyTo(Path target) | 将文件复制到指定的目标文件。 |
| Path moveTo(Path target) | 将文件移动到目标路径并删除原始文件。 |
| Path createDirectory() | 如果硬盘上不存在目录，则创建该目录。 |
| Path createFile() | 如果硬盘上不存在文件，则创建该文件。 |
| void delete() | 删除文件或目录。如果文件或目录不存在或无法删除，该方法将抛出异常。 |
| void deleteIfExists() | 如果文件或目录存在，则将其删除。如果文件或目录不存在，该方法不会抛出异常。 |
| boolean exists() | 如果文件存在于硬盘上，则返回 `true`；如果文件不存在于硬盘上，则返回 `false`。 |
| boolean notExists() | 如果文件不存在于硬盘上，则返回 `true`；如果文件存在于硬盘上，则返回 `false`。 |
| String toAbsolutePath() | 返回文件的完整绝对路径，包括在 Windows 系统上运行时的驱动器号。 |
| DirectoryStream newDirectoryStream() | 获取一个 `DirectoryStream` 对象，可用于读取目录的内容。 |
| DirectoryStream newDirectoryStream(String filter) | 获取一个由筛选器字符串过滤的 `DirectoryStream` 对象，该字符串可以包含通配符（例如 `*.txt`）以仅检索 `.txt` 文件。 |
| boolean isFile() | 如果此 File 对象是文件，则返回 `true`；如果是目录，则返回 `false`。 |
| String toString() | 以字符串形式返回此文件或目录的路径名。 |

## 使用 Paths 类创建文件

您一开始可能会感到困惑的一件事是，Path 对象是通过调用 Paths 类的静态方法来创建的。Path 和 Paths 是两个不同的东西：Path 是一个接口，Paths 是一个类。要创建 Path 对象，请使用静态 Paths 类的 get 方法，如下所示：

```
Path p = Paths.get("c:\\test.txt");
```

在此处，文件名为 test.txt，且位于 C: 驱动器的根目录中。

