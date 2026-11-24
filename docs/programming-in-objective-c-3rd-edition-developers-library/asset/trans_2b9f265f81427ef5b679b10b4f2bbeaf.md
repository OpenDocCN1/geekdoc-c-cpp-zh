

创建一个 musicCollection 对象，并向集合中添加播放列表和从集合中删除播放列表。

搜索并显示任何歌曲、任何播放列表或整个音乐集合的信息。

确保你的所有类都不会泄漏内存！

- 10. 编写一个程序，该程序接受一个 NSNumber 对象的 NSArray（其中每个 NSNumber 表示一个整数），并生成一个频率图表，列出每个整数及其在数组中出现的次数。使用 NSCountedSet 对象来构建频率计数。

- 11. 当使用 addCard: 方法将地址卡添加到通讯录时，谁拥有该地址卡？卡上的任何信息是否以后可以更改并影响通讯录中存储的卡片？你能想到一种更安全的方法来实现 addCard: 方法吗？

## 使用文件

Foundation 框架使你能够访问文件系统以对文件和目录执行基本操作。这是由 NSFileManager 提供的，其方法包括以下功能：

- 创建新文件
- 从现有文件读取
- 将数据写入文件
- 重命名文件
- 删除（删除）文件
- 测试文件是否存在
- 确定文件大小以及其他属性
- 制作文件副本
- 测试两个文件以查看其内容是否相等

许多这些操作也可以在目录上执行。例如，你可以创建目录、读取其内容或删除它。另一个功能是链接文件的能力。也就是说，能够使同一文件以两个不同的名称存在，甚至可能在不同的目录中。

要打开文件并对文件执行多个读写操作，你使用 NSFileHandle 提供的方法。此类中的方法使你能够：

- 以读取、写入或更新（读取和写入）模式打开文件
- 在文件中定位到指定位置
- 从文件读取或向文件写入指定数量的字节

NSFileHandle 提供的方法也可以应用于设备或套接字。但是，本章将仅关注处理普通文件。

NSURL 类允许你在应用程序中处理 URL。我们将通过一个简单的示例来查看此类，该示例展示如何从 Internet 读取数据。

NSFileManager 类提供方法，允许你处理应用程序的包。这包括搜索包中特定资源的能力，例如所有 JPEG 图像。我们将在本章末尾简要介绍此类。

## 管理文件和目录：NSFileManager

文件或目录通过文件的 `pathname` 唯一地标识给 `NSFileManager`。pathname 是一个 `NSString` 对象，可以是相对路径名或完整路径名。相对路径名是相对于当前目录的路径名。因此，文件名 `copy1.m` 表示当前目录中的文件 `copy1.m`。斜杠字符分隔路径中的目录列表。文件名 `ch16/copy1.m` 也是一个相对路径名，标识存储在目录 `ch16` 中的文件 `copy1.m`，该目录包含在当前目录中。

完整路径名（也称为绝对路径名）以开头的 / 开始。斜杠实际上是一个目录，称为根目录。在我的 Mac 上，到我主目录的完整路径名是 `/Users/stevekochon`。此路径名指定三个目录：/（根目录）、`Users` 和 `stevekochon`。

特殊波浪号字符 (~) 用作用户主目录的缩写。因此，`~linda` 将是用户 `linda` 主目录的缩写，其路径可能是 `/Users/linda`。单独的波浪号字符表示当前用户的主目录，这意味着路径名 `~/copy1.m` 将引用当前用户主目录中存储的文件 `copy1.m`。其他特殊的 UNIX 风格路径名字符，例如表示当前目录的 `.` 和表示父目录的 `..`，应在被任何 Foundation 文件处理方法使用之前从路径名中删除。有各种路径实用程序可供你使用，本章稍后将讨论它们。

你应该尽量避免将路径名硬编码到程序中。如本章所示，有可用的方法和函数，使你能够获取当前目录、用户主目录以及可用于创建临时文件的目录的路径名。你应该尽可能多地利用这些方法。本章稍后你将看到，Foundation 有一个用于获取特殊目录列表的函数，例如用户的 `Documents` 目录。此函数对于开发 Mac OS X 和 iOS 应用程序很有用。

## 表 16.1 常见的 NSFileManager 文件方法

| 方法 | 描述 |
| :--- | :--- |
| `-(NSData *) contentsAtPath: path` | 从文件读取数据 |
| `-(BOOL) createFileAtPath: path contents: (NSData *) data attributes: attr` | 将数据写入文件 |
| `-(BOOL) removeItemAtPath: path error: err` | 删除文件 |
| `-(BOOL) moveItemAtPath: from toPath: to error: err` | 重命名或移动文件（to 不能已存在） |
| `-(BOOL) copyItemAtPath: from toPath: to error: err` | 复制文件（to 不能已存在） |
| `-(BOOL) contentsEqualAtPath: path1 andPath: path2` | 比较两个文件的内容 |
| `-(BOOL) fileExistsAtPath: path` | 测试文件是否存在 |
| `-(BOOL) isReadableFileAtPath: path` | 测试文件是否存在且可读 |
| `-(BOOL) isWritableFileAtPath: path` | 测试文件是否存在且可写 |
| `-(NSDictionary *) attributesOfItemAtPath: path error: err` | 获取文件属性 |
| `-(BOOL) setAttributesOfItemAtPath: attr error: err` | 更改文件属性 |

文件方法中的每一个都是在通过向类发送 defaultManager 消息创建的 NSFileManager 对象上调用的，如下所示：

```
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

例如，要从当前目录删除名为 todolist 的文件，你首先会像之前所示创建 NSFileManager 对象，然后调用 removeItemAtPath: 方法，如下所示：

```
[fm removeItemAtPath: @"todolist" error: NULL];
```

你可以测试返回的结果以确保文件删除成功：

```
if ([fm removeItemAtPath: @"todolist" error: NULL] == NO) {
    NSLog (@"Couldn't remove file todolist");
    return 1;
}
```

属性字典使你能够指定（除其他外）你正在创建的文件的权限，或获取或更改现有文件的信息。对于文件创建，如果为此参数指定 nil，则为文件设置默认权限。attributesOfItemAtPath:traverseLink: 方法返回包含指定文件属性的字典。traverseLink: 参数对于符号链接是 YES 或 NO。如果文件是符号链接且指定 yes，则返回链接目标文件的属性；如果指定 no，则返回链接本身的属性。

对于现有文件，属性字典包括文件所有者、大小、创建日期等信息。字典中的每个属性都可以根据其键提取，所有键均定义在 <Foundation/NSFileManager.h> 中。例如，NSFileSize 是文件大小的键。

程序 16.1 显示了文件的一些基本操作。此示例假设你在当前目录中有一个名为 testfile 的文件，包含以下三行文本：

这是一个包含一些数据的测试文件。
这里是另一行数据。
还有一行。

## 程序 16.1

```
// Basic file operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString    *fName = @"testfile";
    NSFileManager *fm;
    NSDictionary  *attr;

    // Need to create an instance of the file manager
    fm = [NSFileManager defaultManager];

    // Let's make sure our test file exists first
    if ([fm fileExistsAtPath: fName] == NO) {
        NSLog(@"File doesn't exist!");
        return 1;
    }

    //now lets make a copy
    if ([fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO) {
        NSLog(@"File Copy failed!");
        return 2;
    }

    // Now let's test to see if the two files are equal
    if ([fm contentsEqualAtPath: fName andPath: @"newfile"] == NO) {
```

