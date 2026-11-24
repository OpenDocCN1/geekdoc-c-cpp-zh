

## Note

这可能是全文中最具指导意义的练习，但并不容易！图 15.6 显示了名为 myMusic 的示例 MusicCollection 可能的样子。它包含三个播放列表，其中包括主播放列表库。库中包含五首歌曲。playlist1 包含两首歌曲，playlist2 包含一首。以下是一些提示：充分利用 NSMutableArray 类，在每个新播放列表中仅存储歌曲的引用（而非副本）。（使用 addObject: 方法来实现。）

![](img/5c938370611bc26a999128688b854a97_362_0.png)

### Figure 15.6 Example music collection data structures

- 10. 编写一个程序，接受一个包含 NSNumber 对象的 NSArray（其中每个 NSNumber 表示一个整数），并生成一个频率图表，列出每个整数及其在数组中出现的次数。使用 NSCountedSet 对象来构建频率计数。

- 11. 当使用 addCard: 方法将地址卡添加到地址簿时，谁拥有该地址卡？该卡上的任何信息以后是否可以更改，从而影响地址簿中存储的卡片？你能想到一种更安全的方法来实现 addCard: 方法吗？

## 16. Working with Files

Foundation 框架使你能够访问文件系统，以便对文件和目录执行基本操作。这由 `NSFileManager` 提供，其方法包括以下功能：

- 创建新文件
- 从现有文件读取
- 将数据写入文件
- 重命名文件
- 删除（删除）文件
- 测试文件是否存在
- 确定文件的大小以及其他属性
- 制作文件副本
- 测试两个文件以查看其内容是否相等

许多这些操作也可以在目录上执行。例如，你可以创建目录、读取其内容或删除它。另一个功能是能够 `link` 文件。也就是说，能够让同一文件以两个不同的名称存在，甚至可能位于不同的目录中。

要打开文件并对文件执行多个读写操作，你使用 `NSFileHandle` 提供的方法。此类中的方法使你能够：

- 打开文件以进行读取、写入或更新（读取和写入）
- 定位到文件中的指定位置
- 从文件读取或向文件写入指定数量的字节

`NSFileHandle` 提供的方法也可以应用于设备或套接字。但是，本章我们仅专注于处理普通文件。

`NSURL` 类允许你在应用程序中处理 URL。我们通过一个简单的示例来了解此类，该示例展示了如何从 Internet 读取数据。

`NSBundle` 类提供方法，允许你处理你的 *应用程序包*。这包括搜索包中特定资源的能力（例如，所有 JPEG 图像）。我们将在本章末尾简要介绍此类。

### Managing Files and Directories: `NSFileManager`

`NSFileManager` 使用文件的 *路径名* 唯一标识文件或目录。路径名是一个 `NSString` 对象，可以是相对路径名或全路径名。*相对路径名* 是相对于当前目录的路径名。因此，文件名 `copy1.m` 表示当前目录中的文件 `copy1.m`。斜杠字符分隔路径中的目录列表。文件名 `ch16/copy1.m` 也是一个相对路径名，标识存储在目录 `ch16` 中的文件 `copy1.m`，该目录包含在当前目录中。

全路径名，也称为 *绝对路径名*，以开头的 `/` 开头。斜杠实际上是一个目录，称为 *根目录*。在我的 Mac 上，我主目录的全路径名是 `/Users/stevekochan`。此路径名指定三个目录：`/`（根目录）、Users 和 stevekochan。

特殊波浪号字符 (~) 用作用户主目录的缩写。因此，~linda 是用户 linda 主目录的缩写，其路径可能是 /Users/linda/linda。单独的波浪号字符表示当前用户的主目录，这意味着路径名 ~/copy1.m 将引用存储在当前用户主目录中的文件 copy1.m。其他特殊的 UNIX 风格路径名字符，例如表示当前目录的 . 和表示父目录的 ..，应在被任何 Foundation 文件处理方法使用之前从路径名中删除。有多种路径实用程序可供你使用，我们将在本章后面讨论它们。

尽量避免将路径名硬编码到程序中。如你在本章中将看到的，有可用的方法和函数，使你能够获取当前目录、用户主目录以及可用于创建临时文件的目录的路径名。你应尽可能多地利用这些方法。你将在本章后面看到，Foundation 有一个用于获取特殊目录列表的函数，例如用户的 Documents 目录。此函数对于开发 OS X 和 iOS 应用程序很有用。

表 16.1 总结了一些用于处理文件的基本 NSFileManager 方法。在该表中，path、path1、path2、from 和 to 均为 NSString 对象；attr 是 NSDictionary 对象；err 是指向 NSError 对象的指针，你可以提供它以获取有关特定错误的更多信息。如果为 err 指定 NULL，将采用默认操作，对于返回 BOOL 的方法，如果操作成功则返回 YES，如果失败则返回 NO。本章不介绍此对象的用法。

| 方法 | 描述 |
| :--- | :--- |
| - (NSData *) contentsAtPath: path | 从文件读取数据 |
| - (BOOL) createFileAtPath: path contents: (NSData *) data attributes: attr | 将数据写入文件 |
| - (BOOL) removeItemAtPath: path error: err | 删除文件 |
| - (BOOL) moveItemAtPath: fromPath: toPath: to error: err | 重命名或移动文件（to 不能已存在） |
| - (BOOL) copyItemAtPath: fromPath: toPath: to error: err | 复制文件（to 不能已存在） |
| - (BOOL) contentsEqualAtPath: path1 andPath: path2 | 比较两个文件的内容 |
| - (BOOL) fileExistsAtPath: path | 测试文件是否存在 |
| - (BOOL) isReadableFileAtPath: path | 测试文件是否存在且可读 |
| - (BOOL) isWritableFileAtPath: path | 测试文件是否存在且可写 |
| - (NSDictionary *) attributesOfItemAtPath: path error: err | 获取文件属性 |
| - (BOOL) setAttributesOfItemAtPath: attr error: err | 更改文件属性 |

### Table 16.1 Common NSFileManager File Methods

每个文件方法都在通过向类发送 defaultManager 消息创建的 NSFileManager 对象上调用，如下所示：

单击此处查看代码图像

```
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

例如，要从当前目录删除名为 todolist 的文件，你首先像以前所示创建 NSFileManager 对象，然后调用 removeItemAtPath: 方法，如下所示：

单击此处查看代码图像

```
[fm removeItemAtPath: @"todolist" error: NULL];
```

你可以测试返回的结果，以确保文件删除成功：

单击此处查看代码图像

```
if ([fm removeItemAtPath: @"todolist" error: NULL] == NO) {
    NSLog (@"Couldn't remove file todolist");
    return 1;
}
```

属性字典使你能够指定（among other things）你正在创建的文件的权限，或获取或更改现有文件的信息。对于文件创建，如果为此参数指定 nil，则为文件设置默认权限。attributesOfItemAtPath: traverseLink: 方法返回包含指定文件属性的字典。traverseLink: 参数对于符号链接是 YES 或 NO。如果文件是符号链接且指定 YES，则返回链接目标文件的属性；如果指定 NO，则返回链接本身的属性。

对于预先存在的文件，属性字典包括文件所有者、大小、创建日期等信息。字典中的每个属性都可以根据其键提取，所有键均定义在 <Foundation/NSFileManager.h> 中。例如，NSFileSize 是文件大小的键。

程序 16.1 展示了文件的一些基本操作。此示例假设你在当前目录中有一个名为 testfile 的文件，包含以下三行文本：

单击此处查看代码图像

```
This is a test file with some data in it.
Here's another line of data.
And a third.
```

### Program 16.1

单击此处查看代码图像

```
// Basic File operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSString        *fName = @"testfile";
        NSFileManager   *fm;
        NSDictionary    *attr;

        // Need to create an instance of the file manager

        fm = [NSFileManager defaultManager];

        // Let's make sure our test file exists first

        if ([fm fileExistsAtPath: fName] == NO) {
            NSLog(@"File doesn't exist!");
            return 1;
        }

        //now let's make a copy

        if ([fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO) {
            NSLog(@"File Copy failed!");
            return 2;
        }

        // Now let's test to see if the two files are equal
```

