

像 File 对象一样，Path 对象表示一个可能存在也可能不存在于硬盘上的文件。你可以这样测试文件是否存在：

```java
Path p = Paths.get(path);
if (p.exists())
{
    System.out.println
    ("The input file does not exist!");
}
```

要创建新文件，请使用 createFile 方法，如下所示：

```java
Path p = Paths.get("c:\\test.txt");
try
{
    p.createFile();
    System.out.println ("File created!");
}
catch (Exception e)
{
    System.out.println ("Error: " + e.getMessage());
}
```

请注意，如果无法创建文件，createFile 方法会抛出异常。此异常的 getMessage 方法会返回一条说明无法创建文件原因的消息。

## 获取目录的内容

File 类的一个弱点是它不擅长处理大型目录。特别是，listFiles 等允许你访问目录内容的方法会返回 File 对象数组。如果目录中只有几十个甚至几百个文件，这没问题，但如果目录中有成千上万甚至几万个文件呢？简而言之，File 类不可扩展。

Path 类通过允许你使用 DirectoryStream 定义的流对象来访问目录内容，弥补了这一不足。关于使用流的更多内容，我将在第 VIII 册第 2 章中详述，但目前只需知道，流提供了一种一次访问大量数据项的简单方式。你可以使用增强 for 语句轻松检索目录流中的项，如本示例所示：

```java
Path c = Paths.get("C:\\");
try
{
    DirectoryStream<Path> stream =
    c.newDirectoryStream();
    for (Path entry: stream)
    {
        System.out.println(entry.toString());
    }
}
catch (Exception e)
{
    System.out.println("Error: " + e.getMessage());
}
```

本示例显示 C:\ 目录的内容列表，类似于在命令提示符下键入 DIR C:\ 的效果。

你可以修改前面的示例，仅列出文本文件（扩展名为 `.txt` 的文件），方法是将 `try` 语句后的第一条语句更改为如下内容：

```java
DirectoryStream<Path> stream =
c.newDirectoryStream("*.txt");
```

## 使用文件访问者遍历文件树

在本章前面的“获取目录的内容”部分中，我提到，使用 File 类处理主目录的子目录需要花哨的递归编程。使用 Java 1.7（及更高版本），你可以使用一项新功能，它会为你完成困难的递归编程部分。它通过遍历文件树——访问树中的每个文件并调用你创建的特殊类（称为文件访问者）定义的一个或多个方法——来实现这一点。以下是这种魔法的工作原理的基本细节：

- 1. 创建一个文件访问者类，它继承自 `FileVisitor`，或者更常见的是 `SimpleFileVisitor`。

`SimpleFileVisitor` 类定义了几个方法，这些方法会针对文件树中的每个文件调用，如表 1-5 所示。

| 方法 | 说明 |
| :--- | :--- |
| FileVisitResult visitFile(T file, BasicFileAttributes attr) | 针对文件树中的每个文件调用一次。 |
| FileVisitResult visitFileFailed(T file, IOException e) | 如果无法访问文件，则调用。 |
| FileVisitResult preVisitDirectory(T dir) | 针对文件树中的每个目录调用一次。在访问目录中的任何文件之前调用此方法。 |
| FileVisitResult preVisitDirectory(T dir, IOException e) | 针对文件树中无法访问的每个目录调用一次。 |
| FileVisitResult postVisitDirectory(T dir) | 针对文件树中的每个目录调用一次。在访问完目录中的所有文件后调用此方法。 |

- 2. 在文件访问者中，重写 SimpleFileVisitor 类定义的一个或多个方法。

这些方法是你在遍历目录树时，为每个要访问的文件编写要执行代码的地方。你始终希望重写表 1-5 中列出的至少三个方法：

- visitFile，针对文件树中的每个文件调用
- visitFileFailed，针对每个无法访问的文件调用（通常由于权限问题）
- preVisitDirectoryFailed，针对每个无法访问的目录调用

- 3. 创建一个 Path 对象，指示你要遍历的文件树的起点（即根）。

例如，如果你想访问 C: 驱动器上的所有文件，此路径应指向 C:\。

- 4. 调用静态 Files 类的 walkFileTree 方法来处理文件。

此方法只接受两个参数：Path 对象（标识你文件树的根）和你的文件访问者类的一个实例。

还觉得困惑吗？一个示例应该能让事情变得清晰。清单 1-1 展示了我能想到的最简单的文件访问者示例。该程序列出 C:\Windows\System32 中的所有文件，包括其所有子文件夹。

## 清单 1-1：简单文件访问者

```java
import java.nio.file.*;
import java.io.*;
import java.nio.file.attribute.*;

public class FileVisitorDemo
{
  public static void main(String[] args)
  {
    Path start = Paths.get("c:\\Windows\\System32");
    MyFileVisitor visitor = new MyFileVisitor();
    try
    {
      Files.walkFileTree(start, visitor);
    }
    catch (Exception e)
    {
      System.out.println(e.getMessage());
    }
  }
  private static class MyFileVisitor extends SimpleFileVisitor <Path>
```

## 清单 1-1（续）

```java
public FileVisitResult visitFile(Path file,
   BasicFileAttributes attr) {
   System.out.println(file.toString());
   return FileVisitResult.CONTINUE;
}
public FileVisitResult visitFileFailed(Path file,
   BasicFileAttributes attr) {
   System.out.println(file.toString() + " COULD NOT ACCESS!");
   return FileVisitResult.CONTINUE;
}
public FileVisitResult preVisitDirectoryFailed
   (Path dir, IOException e) {
   System.out.println(dir.toString() + " COULD NOT ACCESS!");
   return FileVisitResult.CONTINUE;
}
}
```

以下是该程序工作原理的要点：

- 9. 创建一个 Path 类的实例，从 C:\\Windows\\System32 开始遍历文件树。你可以用任何想要的目录替换此路径。
- 10. 创建一个 MyFileVisitor 类的实例，该类在程序稍后定义（第 21 行）。
- 13. 使用第 10 行创建的 MyFileVisitor 对象，从 start 指示的目录开始遍历文件树。
- 21. 定义 MyFileVisitor 类，该类扩展 SimpleFileVisitor 类。SimpleFileVisitor 是泛型类，因此你必须指定类型。通常你会指定 Path 类型，以便 SimpleFileVisitor 处理 Path 对象。
- 23. 重写 visitFile 方法，在遍历文件树时，每访问一个文件就调用一次。此方法只是将文件名打印到控制台。在更现实的程序中，你会对文件执行更重要的操作，例如复制它或打开文件并读取其内容。
- 27. 生成 visitFile 方法的返回值，其类型为 FileVisitResult。最常用的返回值是 CONTINUE，它表示文件树遍历器应继续处理文件。其他选项包括 TERMINATE、SKIP_SIBLINGS 和 SKIP_SUBTREE。
- 30. 重写 visitFileFailed 方法，每当无法访问文件时都会调用。在此程序中，visitFileFailed 方法只是打印一条错误消息。
- 36. 重写 preVisitDirectoryFailed 方法，每当无法访问目录时都会调用。与 visitFileFailed 方法类似，preVisitDirectoryFailed 方法只是打印一条错误消息。

## 第 2 章：使用文件流

### 本章内容

- 了解 Java 流
- 读取和写入文本流
- 读取和写入二进制流

I/O，I/O，去干活去了。

经典歌曲大致如此唱道，这几乎概括了计算机的整个用途。没有 I/O（输入/输出），计算机——以及运行在其上的程序——将毫无价值。

很难想象任何有用的计算机程序不进行某种形式的 I/O。即使是本书中介绍的第一个程序——经典的 Hello, World! 程序——也会进行 I/O；它在屏幕上显示一条简单的消息。

在本章中，你将了解 Java 将数据输入和输出程序的最基本技术：流。在本书中，你一直在使用流。当你使用 System.out.print 或 System.out.println 方法在控制台上显示文本时，你实际上是在将数据发送到输出流；当你使用 Scanner 对象从 System.in 获取数据时，你正在从输入流读取数据。

在本章中，你将在已有的流 I/O 知识基础上深入学习，并了解如何使用它来读写硬盘文件中的数据。

### 理解流

流只是程序之间字符的流动。流的另一端可以是任何可以接受或生成字符流的东西，包括控制台窗口、打印机、磁盘驱动器上的文件，甚至是另一个程序。

流不知道你的数据的结构或含义；流只是一系列字符。在第 VIII 册的后续章节中，你将了解如何使用数据库和 XML 在更高级别上处理数据。

