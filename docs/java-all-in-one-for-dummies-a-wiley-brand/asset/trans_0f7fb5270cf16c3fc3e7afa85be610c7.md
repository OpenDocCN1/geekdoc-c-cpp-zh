

## 了解类构造函数和方法

表 1-1 列出了 File 类的主要构造函数和方法。

| 构造函数 | 描述 |
| :--- | :--- |
| `File(String pathname)` | 使用指定路径名创建文件。 |

| 字段 | 描述 |
| :--- | :--- |
| `String separator` | 分隔此系统上路径名的组件；通常是 \\ 或 /。 |

| 方法 | 描述 |
| :--- | :--- |
| `boolean canRead()` | 确定文件是否可读。 |
| `boolean canWrite()` | 确定文件是否可写。 |
| `boolean createNewFile()` | 如果文件不存在，则在硬盘上创建该文件。如果文件已创建，该方法返回 true；如果文件已存在，则返回 false。 |
| `boolean delete()` | 删除文件或目录。如果文件成功删除，该方法返回 true。 |
| `boolean exists()` | 如果文件存在于硬盘上，则返回 true；如果文件不存在，则返回 false。 |
| `String getCanonicalPath()` | 返回文件的完整路径，包括在 Windows 系统上运行时的驱动器号；抛出 IOException。 |
| `String getName()` | 获取此文件的名称。 |
| `String getParent()` | 获取此文件或目录的父目录名称。 |
| `File getParentFile()` | 获取表示此文件或目录父目录的 File 对象。 |
| `boolean isDirectory()` | 如果此 File 对象是目录，则返回 true；如果是文件，则返回 false。 |
| `boolean isFile()` | 如果此 File 对象是文件，则返回 true；如果是目录，则返回 false。 |
| `boolean isHidden()` | 如果此文件或目录被操作系统标记为隐藏，则返回 true。 |
| `long lastModified()` | 返回文件上次修改的时间，以 1970 年 1 月 1 日 00:00:00 以来的毫秒数表示。 |
| `long length()` | 返回文件的大小（以字节为单位）。 |
| `String[] list()` | 返回一个 String 对象数组，包含此目录中每个文件和目录的名称。每个字符串是简单的文件名，而不是完整路径。如果此 File 对象不是目录，则该方法返回 null。 |
| `File[] listFiles()` | 返回一个 File 对象数组，表示此目录中的每个文件和目录。如果此 File 对象不是目录，则该方法返回 null。 |
| `static File[] listRoots()` | 返回一个数组，包含 Java 运行时可用的每个文件系统根目录的 File 对象。Unix 系统通常只有一个根目录，但 Windows 系统每个驱动器都有一个根目录。 |
| `boolean mkdir()` | 从此 File 对象在硬盘上创建一个目录。如果目录成功创建，该方法返回 true。 |
| `boolean mkdirs()` | 从此 File 对象在硬盘上创建一个目录，包括目录路径中列出但不存在的任何父目录。如果目录成功创建，该方法返回 true。 |
| `boolean renameTo(File dest)` | 将 File 对象重命名为指定的目标 File 对象。如果重命名成功，该方法返回 true。 |
| `boolean setLastModified(long time)` | 为 File 对象设置上次修改时间。如果时间设置成功，该方法返回 true。 |
| `boolean setReadOnly()` | 将文件标记为只读。如果文件成功标记，该方法返回 true。 |
| `String toString()` | 以字符串形式返回此文件或目录的路径名。 |

### 创建 File 对象

要创建 File 对象，请调用 File 构造函数，并传递表示文件名的字符串作为参数。示例如下：

```
File f = new File("hits.log");
```

此处文件名为 hits.log，且位于当前目录中，当前目录通常是启动 Java 虚拟机 (JVM) 的目录。

如果不希望文件位于当前目录中，可以在参数字符串中提供完整路径名。不过，您现在正进入 Java 中少数几个与系统相关的领域之一，因为编写路径名的方式取决于您使用的操作系统。例如，路径名 c:\logs\hits.log 对 Windows 系统有效，但对 Unix 或 Macintosh 系统无效，因为这些系统不使用驱动器号，而是使用正斜杠而不是反斜杠来分隔目录。

如果将路径名硬编码为字符串字面量，则反斜杠字符是 Java 字符串的转义字符。因此，您必须编写两个反斜杠才能在路径名中得到一个反斜杠。必须将路径 c:\logs\hits.log 编写如下：

![](img/a7a3ea72276c112c1453bb006c12f3e8_745_0.png)

```
String path = "c:\\logs\\hits.log";
```

### 创建文件

创建 File 对象不会在硬盘上创建文件。相反，它会创建一个内存中的对象，表示可能存在也可能不存在于硬盘上的文件或目录。要查明文件或目录是否存在，可以使用 exists 方法，如本示例所示：

```
File f = new File(path);
if (!f.exists())
    System.out.println("The input file does not exist!");
```

如果文件不存在，则在控制台上显示一条错误消息。

要在硬盘上创建新文件，请使用要使用的文件名创建 File 对象，然后使用 createNewFile 方法，如下所示：

```
File f = new File(path);
if (f.createNewFile())
    System.out.println("File created.");
else
    System.out.println("File could not be created.");
```

请注意，`createNewFile` 方法返回一个布尔值，指示文件是否成功创建。如果文件已存在，`createNewFile` 返回 false，因此在调用 `createNewFile` 之前无需使用 `exists` 方法。

使用 `createNewFile` 方法创建文件时，文件中没有任何内容。如果希望文件包含数据，可以使用我在第 VIII 册，第 2 章中描述的类将信息写入文件。

![](img/a7a3ea72276c112c1453bb006c12f3e8_746_0.png)

### 获取文件信息

`File` 类的多个方法仅返回关于文件或目录的信息。例如，可以通过调用其 `isDirectory` 或 `isFile` 方法来查明 `File` 对象表示的是文件还是目录。其他方法可让您查明文件是只读还是隐藏，或检索文件的创建时间和上次修改时间。

可以通过多种常用方式获取 `File` 对象表示的文件的名称：

- 要仅获取文件名，请使用 `getName` 方法。该方法返回仅包含文件名（不包含完整路径）的字符串。
- 要获取创建 `File` 对象时指定的路径（例如 `\log\hit.log`），请改用 `toString` 方法。
- 要获取文件的完整路径（即包含驱动器号（适用于 Windows 系统）以及通往文件的所有目录和子目录的完整路径），请使用 `getCanonicalPath` 方法。该方法会删除任何与系统相关的特性，例如相对路径、点（表示当前目录）和双点（表示父目录），以获取文件的实际路径。

### 获取目录内容

`directory` 是包含其他文件或目录列表的文件。由于目录只是一种特殊类型的文件，因此它由 `File` 类的对象表示。可以通过调用特定 `File` 对象的 `isDirectory` 方法来判断它是否为目录。如果该方法返回 true，则该 `File` 是目录。然后可以通过调用 `listFiles` 方法获取目录中包含的所有文件的数组。

以下代码片段列出了路径名存储在 `String` 变量 `path` 中的目录里每个文件的名称：

```
File dir = new File(path);
if (dir.isDirectory())
{
    File[] files = dir.listFiles();
    for (File f : files)
        System.out.println(f.getName());
}
```

