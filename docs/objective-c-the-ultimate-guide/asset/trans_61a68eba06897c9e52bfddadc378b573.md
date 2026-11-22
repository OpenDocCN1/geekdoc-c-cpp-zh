
defaultManager用于创建类的实例。例如：获取NSFileManager对象实例：

```
NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
```

## 检查文件是否存在

NSFileManager类具有一个fileExistsAtPath实例方法，用于确定特定文件是否已存在。该方法接受一个提供文件路径的NSString对象作为输入，并返回布尔值YES或NO，指示该文件是否存在：

```
NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
if ([filemgr fileExistsAtPath: @"/tmp/myfiles.txt"] == YES)
    NSLog (@"The File is exists");
else
    NSLog (@"The File does not found");
```

## 比较两个文件的内容

contentsEqualAtPath函数用于比较两个文件的内容是否相等。该方法接受要比较的两个文件的路径作为参数，并返回布尔值YES或NO，指示文件内容是否匹配：

```
NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
if ([filemgr contentsEqualAtPath: @"/tmp/myfiles.txt"
andPath: @"/tmp/sales.txt"] == YES)
    NSLog (@"The File contents is match");
else
    NSLog (@"File contents don't match");
```

## 在Objective-C中检查文件是否可读、可写、可执行和可删除

大多数操作系统都包含某种形式的文件访问控制。这些通常以属性的形式存在，用于控制每个用户或用户组对文件的访问程度。因此，不能保证我们的软件一定有权读取或写入某个文件，也不能保证拥有删除或执行该文件所需的权限。使用isReadableFileAtPath、isWritableFileAtPath、isExecutableFileAtPath和isDeletableFileAtPath方法是确定应用程序是否拥有某项访问权限的最简单方法。每个方法接受一个文件路径作为单个输入，并返回布尔值YES或NO。例如，以下代码片段验证文件是否可写：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr isWritableFileAtPath: @"/tmp/myfiles.txt"] == YES)
    NSLog (@"The File is writable");
else
    NSLog (@"The File is read only");
```

## 文件移动/重命名

moveItemAtURL函数用于重命名文件（前提是拥有适当权限）。该函数返回布尔值YES或NO，并接受要重定位的文件的路径名、目标路径以及一个可选的NSError对象（包含操作过程中发现的任何问题的信息）作为输入。如果不需要错误描述信息，此选项设置为NULL。如果目标文件路径已存在，此过程将失败。

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

NSURL *oldPath = [NSURL fileURLWithPath:@"/tmp/myfiles.txt"];
NSURL *newPath = [NSURL fileURLWithPath:@"/tmp/newfiles.txt"];

[filemgr moveItemAtURL: oldPath toURL: newPath error: nil];
```

## 复制文件

copyItemAtPath函数用于复制文件。与移动方法类似，此函数将源路径名、目标路径名和一个可选的NSError对象作为参数。返回的布尔结果指示操作是否成功：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr copyItemAtPath: @"/tmp/myfile.txt"
toPath: @"/Users/demo/newfiles.txt" error: NULL] == YES)
    NSLog (@"Copy-successful");
else
    NSLog (@"Copy-failed");
```

## 删除文件

removeItemAtPath函数从文件系统中删除由路径提供的文件。要删除的文件的路径名以及一个可选的NSError对象作为参数传递给该过程。操作的成功与否通常以布尔值YES或NO的返回值形式报告：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr removeItemAtPath: @"/tmp/myfiles.txt"
error: NULL] == YES)
    NSLog (@"Remove-successful");
else
    NSLog (@"Remove-failed");
```

## 创建符号链接

createSymbolicLinkAtPath函数用于创建指向特定文件的符号链接。该函数接受符号链接的路径、链接应指向的文件的路径以及一个可选的NSError对象。例如，以下代码从/tmp/Users/demo/myfiles21.txt生成指向预先存在的文件/tmp/myfiles.txt的符号链接：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr createSymbolicLinkAtPath: @"/tmp/myfiles2.txt"
withDestinationPath: @"/tmp/myfiles.txt" error: NULL] == YES)
    NSLog (@"Link-successful");
else
    NSLog (@"Link-failed");

NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
if ([filemgr createSymbolicLinkAtPath: @"/Users/demo/files1.txt"
withDestinationPath: @"/tmp/myfiles.txt" error: NULL] == YES)
    NSLog (@"Remove-successful");
else
    NSLog (@"Remove-failed");
```

## 使用NSFileManager读取和写入文件

NSFileManager类提供基本的文件读写功能。与NSFileHandle类提供的可能性相比，这些功能相当有限，但仍然可能有所帮助。

首先，可以使用contentsAtPath方法读取文件的内容并将其存储在NSData对象中：

```
NSFileManager *filemgr;
NSData *databuffer;
filemgr = [NSFileManager defaultManager];
databuffer = [filemgr contentsAtPath: @"/tmp/myfiles.txt"];
```

将文件内容存储在NSData对象后，可以使用createFileAtPath方法将数据写入新文件：

```
databuffer = [filemgr contentsAtPath: @"/tmp/myfiles.txt"];
[filemgr createFileAtPath: @"/tmp/newfiles.txt"
contents: databuffer attributes: nil];
```

<google>IOSBOX</google> 在前面的示例中，我们将现有文件的内容转移到了新文件。但是，我们无法控制读取或写入的数据量，也无法将数据添加到现有文件的末尾。如果在前面的示例中文件/tmp/newfiles.txt之前已存在，它及其包含的任何数据都将被源文件的内容替换。需要一个更灵活的系统。Foundation框架以NSFileHandle类的形式提供了此功能。

## 使用NSFileHandle类管理文件

NSFileHandle类拥有多种方法，旨在提供与文件交互的更复杂机制。该类用于管理设备、网络套接字和文件。在以下部分中，我们将探讨此类的一些最常见应用。

## 创建NSFileHandle类型的对象

当以读取、写入或修改方式打开文件时，会生成一个NSFileHandle对象（用于读取和写入）。fileHandleForReadingAtPath、fileHandleForWritingAtPath和fileHandleForUpdatingAtPath函数用于此目的。打开文件后，在使用完毕后必须使用closeFile方法将其关闭。如果打开文件失败（例如尝试打开不存在的文件进行读取），这些方法将返回nil。

例如，以下代码示例以读写方式打开文件，然后在不实际修改文件的情况下将其关闭：

```
NSFileHandle *file;

file = [NSFileHandle fileHandleForWritingAtPath: @"/tmp/myfiles.txt"];

if (file == nil)
    NSLog(@"Failed to open the file");

[file closeFile];
```

## NSFileHandle文件偏移量和查找

NSFileHandle对象会跟踪文件中的当前位置。这称为文件偏移量。首次打开文件时，其偏移量为0（文件开头）。这意味着使用NSFileHandle方法的所有读取或写入操作都将从文件中的偏移量0开始。要在文件中的不同位置执行操作（例如在末尾追加数据），首先查找所需的偏移量是至关重要的。使用seekToEndOfFile函数将当前偏移量移动到文件末尾。例如，seekToFileOffset使我们能够定义偏移量应定位的文件内的特定位置。识别当前偏移量的最后一种方法是offsetInFile方法。偏移量保存为unsigned long，以容纳大文件大小。

以下示例以读取方式打开文件，然后使用一系列方法将偏移量移动到各个位置，并在每次更改后打印当前偏移量：

```
NSFileHandle *file;

file = [NSFileHandle fileHandleForUpdatingAtPath:
@"/tmp/myfiles.txt"];

if (file == nil)
    NSLog(@"Failed to open the file");

NSLog (@"Offset = %llu", [file offsetInFile]);

[file seekToEndOfFile];

NSLog (@"Offset = %llu", [file offsetInFile]);

[file seekToFileOffset: 30];

NSLog (@"Offset = %llu", [file offsetInFile]);

[file closeFile];
```

文件偏移量是使用NSFileHandle类处理文件的重要组成部分，因此请花时间确保我们理解这一概念。如果不知道当前偏移量，就很难预测数据将在文件中的哪个位置被读取或写入。

## 从文件读取数据

打开文件并为其分配文件句柄后，将从当前偏移量点读取该文件的内容。readDataOfLength函数从文件中读取指定数量的字节，从当前
