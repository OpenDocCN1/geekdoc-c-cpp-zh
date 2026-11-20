

以下代码片段更具选择性，因为它仅列出文件，不列出子目录，也不列出隐藏文件：

```java
File dir = new File(path);
if (dir.isDirectory()) {
    File[] files = dir.listFiles();
    for (File f : files) {
        if (f.isFile() && !f.isHidden())
            System.out.println(f.getName());
    }
}
```

> **提示:** 目录列表特别适合用于递归编程，因为 listFiles 方法返回的每个 File 对象可能是另一个目录，而该目录本身又包含文件和目录列表。有关递归编程的说明以及递归列出目录的示例，请参见第 V 卷第 4 章。

## 重命名文件

您可以使用 renameTo 方法重命名文件。该方法使用另一个 File 对象作为参数，指定要将当前文件重命名为什么文件。它返回一个布尔值，指示文件是否重命名成功。

以下语句将名为 hits.log 的文件重命名为 savedhits.log：

```java
File f = new File("hits.log");
if (f.renameTo(new File("savedhits.log")))
    System.out.println("File renamed.");
else
    System.out.println("File not renamed.");
```

根据操作系统的功能，renameTo 方法还可以将文件从一个目录移动到另一个目录。此代码将文件 hits.log 从文件夹 logs 移动到文件夹 savedlogs：

```java
File f = new File("logs\\hits.log");
if (f.renameTo(new File("savedlogs\\hits.log")))
    System.out.println("File moved.");
else
    System.out.println("File not moved.");
```

> **提示:** 始终测试 renameTo 方法的返回值，以确保文件已成功重命名。

## 删除文件

要删除文件，请为该文件创建一个 File 对象，然后调用 delete 方法，如本示例所示：

```
File f = new File("hits.log");
if (f.delete())
    System.out.println("File deleted.");
else
    System.out.println("File not deleted.");
```

如果该文件是目录，则目录必须为空才能删除。

通过一些递归编程，您可以创建一个删除非空目录的方法——但请务必注意即将发出的警告。该方法大致如下：

```
private static void deleteFile(File dir)
{
    File[] files = dir.listFiles();
    for (File f : files)
    {
        if (f.isDirectory())
            deleteFile(f);
        else
            f.delete();
    }
    dir.delete();
}
```

然后，要删除名为 folder1 的文件夹及其所有文件和子目录，请调用 deleteFile 方法：

```
deleteFile(new File("folder1"));
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_748_0.png)

将此功能添加到程序中非常危险。在未先仔细测试的情况下，请勿使用它。如果您不小心删除了硬盘上的所有文件，请不要怪我！

## 使用命令行参数

自第 I 卷第 1 章以来，我在迄今介绍的每个 Java 程序中都使用了此结构：

```
public static void main(String[] args)
```

是时候弄清楚 main 方法的 args 参数有什么用了。args 参数是一个字符串数组，可让您访问用户运行程序时指定的任何命令行参数。

假设您从命令程序中运行名为 Test 的 Java 程序，如下所示：

```
C:\>java Test the quick brown fox
```

在这种情况下，Java 程序会传递四个参数：the、quick、brown 和 fox。您可以通过 args 数组访问这些参数。

假设 Test 类的 main 方法编写如下：

```java
public static void main(String[] args)
{
   for (String s : args)
      System.out.println(s);
}
```

然后，使用前几段所示命令运行程序时，程序会在控制台上显示以下输出：

```
the
quick
brown
fox
```

命令行参数在处理文件的 Java 程序中很有用，可作为向程序传递路径名的方式。以下程序列出作为参数传递给程序的目录中的所有文件：

```java
import java.io.*;

public class ListDirectory
{
   public static void main(String[] args)
   {
      if (args.length > 0)
      {
         String path = args[0];
         File dir = new File(path);
         if (dir.isDirectory())
         {
            File[] files = dir.listFiles();
            for (File f : files)
            {
               System.out.println(f.getName());
            }
         }
         else
            System.out.println("Not a directory.");
      }
   }
}
```

## 在 Swing 应用程序中选择文件

在大多数情况下，您不希望在 Swing 应用程序中处理命令行参数。相反，您希望使用 JFileChooser 类让用户选择要处理的文件。该类只需几行代码即可显示与您在其他图形用户界面 (GUI) 应用程序中见过的打开和保存对话框类似的对话框。

图 1-1 显示了使用仅这两行代码创建的打开对话框：

```
JFileChooser fc = new JFileChooser();
int result = fc.showOpenDialog(this);
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_750_0.png)

图 1-1：由 JFileChooser 类显示的打开对话框。

此代码出现在扩展 JFrame 类的框架类中，因此 showOpenDialog 调用中的 this 关键字引用父框架。

showOpenDialog 方法返回的结果指示用户是选择打开文件还是单击取消，JFileChooser 类提供了一个方便的 getSelectedFile 方法，您可以使用它获取用户所选文件的 File 对象。

关于 JFileChooser 类需要知道的重要一点是，它并不实际打开或保存用户选择的文件；相反，它返回用户所选文件的 File 对象。您的程序负责打开或保存文件。

JFileChooser 类有许多其他方法，您可以使用这些方法以几乎任何可想象的方式定制其外观和行为。表 1-2 列出了此强大类的常用构造函数和方法。

| 构造函数 | 说明 |
| :--- | :--- |
| `JFileChooser()` | 创建一个从用户默认目录开始的文件选择器。在 Windows 系统中，此目录通常是 `My Documents`。 |
| `JFileChooser(File file)` | 创建一个从 file 参数指示的位置开始的文件选择器。 |
| `JFileChooser(String path)` | 创建一个从 path 字符串指示的位置开始的文件选择器。 |
| 方法 | 说明 |
| `void addChoosableFileFilter(FileFilter filter)` | 向选择器添加文件过滤器。 |
| `File getSelectedFile()` | 返回用户所选文件的 `File` 对象。 |
| `File[] getSelectedFiles()` | 如果文件选择器允许多选，则返回用户所选文件的 `File` 对象数组。 |
| `void setAcceptAllFileFilterUsed(boolean value)` | 如果为 false，则从文件选择器中删除“所有文件”过滤器。 |
| `void setApproveButtonText(String text)` | 设置“确定”按钮的文本。 |
| `void setDialogTitle(String title)` | 设置文件选择器对话框显示的标题。 |
| `void setFileHidingEnabled(boolean value)` | 如果为 true，则不显示隐藏文件。 |
| `void setMultiSelectionEnabled(boolean value)` | 如果为 true，则允许用户选择多个文件。 |
| `int showDialog(Component parent, String text)` | 显示带有“确定”按钮指定文本的自定义对话框。返回值为 `JFileChooser.CANCEL_OPTION`、`APPROVE_OPTION` 和 `ERROR_OPTION`。 |
| `void setFileSelectionMode(int mode)` | 确定用户可以选择文件、目录还是两者皆可。参数可指定为 `JFileChooser.FILES_ONLY`、`JFileChooser.DIRECTORIES_ONLY` 或 `FILES_AND_DIRECTORIES`。 |
| `int showOpenDialog(Component parent)` | 显示“打开”对话框。返回值与 `showDialog` 方法相同。 |
| `int showSaveDialog(Component parent)` | 显示“保存”对话框。返回值与 `showDialog` 方法相同。 |

## 创建打开对话框

如您刚才所见，只需几行代码即可创建“打开”对话框。首先，调用 JFileChooser 构造函数创建 JFileChooser 实例，然后调用 showOpenDialog 方法显示“打开”对话框。

如果不向构造函数传递参数，文件选择器将从用户默认目录开始，在大多数系统中，该目录是操作系统的当前目录。如果要从其他目录开始，您有两个选项：

- 为目录创建一个 File 对象，然后将该 File 对象传递给构造函数。
- 将要开始的目录的路径名传递给构造函数。

JFileChooser 类还包含可让您控制选择器对话框外观的方法。例如，您可以使用 setDialogTitle 方法设置标题（默认是 Open），并可以使用 setFileHidingEnabled 方法控制是否显示隐藏文件。如果要允许用户选择多个文件，请使用 setMultiSelectionEnabled 方法。

setFileSelectionMode 方法可让您指定用户可以选择文件、目录还是两者皆可。此方法的选项需要稍作说明：

- JFileChooser.FILES_ONLY：使用此选项（即默认选项），用户只能在文件选择器对话框中选择文件。用户可以在文件选择器对话框中导航目录，但不能实际选择目录。

