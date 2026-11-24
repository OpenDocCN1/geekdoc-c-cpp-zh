

## 程序 16.6

```objc
// Implement a basic copy utility
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileManager *fm;
    NSProcessInfo *proc;
    NSString *source, *dest;
    BOOL isDir;
    NSArray *args;

    fm = [NSFileManager defaultManager];
    proc = [NSProcessInfo processInfo];
    args = [proc arguments];

    // Check for two arguments on the command line
    if ([args count] != 3) {
        NSLog (@"Usage: %s source dest", [proc processName]);
        return 1;
    }

    source = [args objectAtIndex: 1];
    dest = [args objectAtIndex: 2];

    // Make sure the source file can be read
    if ([fm isReadableFileAtPath: source] == NO) {
        NSLog (@"Can't read %@", source);
        return 2;
    }

    // See if the destination file is a directory
    // if it is, add the source to the end of the destination
    [fm fileExistsAtPath: dest isDirectory: &isDir];

    if (isDir == YES)
        dest = [dest stringByAppendingPathComponent:
                [source lastPathComponent]];

    // Remove the destination file if it already exists
    [fm removeItemAtPath: dest error: NULL];

    // Okay, time to perform the copy
    if ([fm copyItemAtPath: source toPath: dest error: NULL] == NO) {
        NSLog (@"Copy failed!");
        return 3;
    }

    NSLog (@"Copy of %@ to %@ succeeded!", source, dest);

    [pool drain];
    return 0;
}
```

## 程序 16.6 输出

```
$ ls -1          see what files we have
total 96
-rwxr-xr-x  1 steveko  staff   19956 Jul 24 14:33 copy
-rw-r--r--  1 steveko  staff   1484 Jul 24 14:32 copy.m
-rw-r--r--  1 steveko  staff   1403 Jul 24 14:30 file1.m
drwxr-xr-x  2 steveko  staff     68 Jul 24 14:40 newdir
-rw-r--r--  1 steveko  staff   1568 Jul 24 14:42 path1.m
-rw-r--r--  1 steveko  staff     84 Jul 24 14:42 path2.m
$ copy           try with no args
Usage: copy source dest
$ copy foo foo22
Can't read foo
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m   compare the files
$ copy copy.m newdir     try copy into directory
Copy of copy.m to newdir/copy.m succeeded!
$ ls -1 newdir
total 8
-rwxr-xr-x  1 steveko  staff   1484 Jul 24 14:44 copy.m
$
```

## 注意

> 显示的输出将因系统而异，具体取决于你在运行本程序时当前目录中存储的文件。

NSProcessInfo 的 arguments 方法返回一个字符串对象数组。数组的第一个元素是进程名称，其余元素包含在命令行上输入的参数。

你首先要检查命令行上是否输入了两个参数。方法是测试从 arguments 方法返回的 args 数组的大小。如果此测试通过，程序将从 args 数组中提取源文件名和目标文件名，并分别将其值赋给 source 和 dest。

接下来，程序检查源文件是否可读，如果不可读，则发出错误消息并退出。

语句

```
[fm fileExistsAtPath: dest isDirectory: &isDir];
```

检查由 dest 指定的文件是否是目录。如前所述，答案——YES 或 NO——存储在变量 isDir 中。

如果 dest 是目录，则要将源文件名的最后一个路径组件追加到目录名称的末尾。你使用路径实用工具方法 stringByAppendingPathComponent: 来完成此操作。因此，如果 source 的值为字符串 ch16/copy1.m，dest 的值为 /Users/stevekochan/progs，且后者是目录，则将 dest 的值更改为 /Users/stevekochan/progs/copy1.m。

copyItemAtPath:toPath:error: 方法不允许覆盖文件。因此，为了避免错误，程序首先尝试使用 removeFileAtPath:handler: 方法删除目标文件。此方法是否成功并不重要，因为如果目标文件不存在，它也会失败。

到达程序末尾时，可以假设一切顺利，并发出相应消息。

## 基本文件操作：NSFileHandle

NSFileHandle 提供的方法使你能够更紧密地处理文件。在本章开头，我们列出了使用这些方法可以执行的一些操作。

通常，在使用对文件的引用时，请遵循以下三个步骤：

- 1. 打开文件并获取一个 NSFileHandle 对象，该对象在后续 I/O 操作中持有对文件的引用。
- 2. 在打开的文件上执行 I/O 操作。
- 3. 关闭文件。

表 16.7 汇总了一些常用的 NSFileHandle 方法。在本表中，fh 是 NSFileHandle 对象，data 是 NSData 对象，path 是 NSString 对象，offset 是无符号长长整型。

## 表 16.7 常用 NSFileHandle 方法

| 方法 | 描述 |
|---|---|
| + (NSFileHandle *) fileHandleForReadingAtPath: path | 以读取方式打开文件 |
| + (NSFileHandle *) fileHandleForWritingAtPath: path | 以写入方式打开文件 |
| + (NSFileHandle *) fileHandleForUpdatingAtPath: path | 以更新方式打开文件（读取和写入） |
| - (NSData *) availableData | 返回可从设备或通道读取的数据 |
| - (NSData *) readDataToEndOfFile | 读取剩余数据直到文件末尾（最多 UINT_MAX 字节） |
| - (NSData *) readDataOfLength: (NSUInteger) bytes | 从文件读取指定数量的字节 |
| - (void) writeData: data | 将数据写入文件 |
| - (unsigned long long) offsetInFile | 获取当前文件偏移量 |
| - (void) seekToFileOffset: offset | 设置当前文件偏移量 |
| - (unsigned long long) seekToEndOfFile | 将当前文件偏移量定位到文件末尾 |
| - (void) truncateFileAtOffset: offset | 将文件大小设置为 offset 字节（如有需要则填充） |
| - (void) closeFile | 关闭文件 |

此处未显示用于获取标准输入、标准输出、标准错误和空设备的 NSFileHandles 的方法。这些方法的形式为 fileHandleWithDevice:，其中 Device 可以是 StandardInput、StandardOutput、StandardError 或 NullDevice。

此处也未显示用于在后台（即异步）读取和写入数据的方法。

你应该注意，NSFileHandle 类不提供创建文件的功能。这必须使用 NSFileManager 方法来完成，正如我们之前所述。因此，fileHandleForWritingAtPath: 和 fileHandleForUpdatingAtPath: 都假设文件存在，如果不存在则返回 nil。在两种情况下，文件偏移量都设置为文件开头，因此写入（或在更新模式下读取）从文件开始处进行。另外，如果你习惯于在 UNIX 下编程，你应该注意，以写入方式打开文件不会截断文件。如果你有此意图，必须自己执行截断操作。

## 程序 16.7

```objc
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileHandle *inFile, *outFile;
    NSData *buffer;

    // Open the file testfile for reading

    inFile = [NSFileHandle fileHandleForReadingAtPath: @"testfile"];

    if (inFile == nil) {
        NSLog (@"Open of testfile for reading failed");
        return 1;
    }

    // Create the output file first if necessary

    [[NSFileManager defaultManager] createFileAtPath: @"testout"
                                              contents: nil attributes: nil);

    // Now open outfile for writing

    outFile = [NSFileHandle fileHandleForWritingAtPath: @"testout"];

    if (outFile == nil) {
        NSLog(@"Open of testout for writing failed");
        return 2;
    }

    // Truncate the output file since it may contain data
    [outFile truncateFileAtOffset: 0];

    // Read the data from inFile and write it to outFile
    buffer = [inFile readDataToEndOfFile];
    [outFile writeData: buffer];

    // Close the two files
    [inFile closeFile];
    [outFile closeFile];

    // Verify the file's contents
    NSLog(@"%@", [NSString stringWithContentsOfFile: @"testout" encoding:
        NSUTF8StringEncoding error: nil]);

    [pool drain];
    return 0;
}
```

## 程序 16.7 输出

This is a test file with some data in it.
Here's another line of data.
And a third.

方法 readDataToEndOfFile: 一次读取最多 0xFFFFFFFF 字节的数据，
该值在 <limits.h> 中定义，等于 0xFFFFFFFF。这对于你需要编写的任何应用程序都足够大。
你也可以将操作拆分为执行较小的读取和写入。你甚至可以设置一个循环，一次在文件之间传输一个缓冲区的字节，
使用 readDataOfLength: 方法。例如，你的缓冲区大小可能是 8,192（8Kb）或 131,072（128Kb）。
通常使用 2 的幂，因为底层操作系统通常以这种大小的数据块执行其 I/O 操作。
你可能希望在你的系统上尝试不同的值，以查看哪种效果最好。

如果读取方法在未读取任何数据的情况下到达文件末尾，它将返回一个空的 NSData 对象（即一个没有字节的缓冲区）。你可以应用 length

