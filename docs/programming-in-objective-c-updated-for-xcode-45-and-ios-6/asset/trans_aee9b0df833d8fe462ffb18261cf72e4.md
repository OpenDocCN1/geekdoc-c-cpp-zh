

## 7. 鉴于以下定义

```
char *message = "Programming in Objective-C is fun";
char *message2 = "You said it";
NSString *str1 = @"x @1";
int x = 100;
```

确定以下各组中每个 NSLog 调用是否有效，并产生与该组中其他调用相同的输出。

```
/* set 1 */
NSLog (@"Programming in Objective-C is fun");
NSLog (@"%s", "Programming in Objective-C is fun");
NSLog (@"%s", message);
```

```
/* set 2 */
NSLog (@"You said it");
NSLog (@"%s", message2);
NSLog (@"%s", message2[0]);
```

```
/* set 3 */
NSLog (@"it");
NSLog (@"%s", message2 + 4);
NSLog (@"%s", message2[4]);
```

8. 编写一个程序，打印其所有命令行参数，每行一个，在终端中显示。注意将包含空格字符的参数用引号括起来的效果。

## 9. 以下哪些语句会产生输出 This is a test？请解释。

```
NSLog (@"This is a test");
NSLog ("This is a test");
NSLog (@"%s", "This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
```

## Part II

## The Foundation Framework

- 14 Introduction to the Foundation Framework
- 15 Numbers, Strings, and Collections
- 16 Working with Files
- 17 Memory Management
- 18 Copying Objects
- 19 Archiving

## Introduction to the Foundation Framework

框架是一组逻辑上分组在一起的类、方法、函数和文档，旨在使程序开发更加容易。在 Mac OS X 上，有超过 80 个框架可用于开发程序，因此您可以轻松处理 Mac 的通讯录结构、刻录 CD、播放 DVD、使用 QuickTime 播放电影、播放歌曲等等。

为所有程序开发提供基础或基石的框架称为 Foundation 框架。本框架是本书第二部分的主题，它使您能够使用基本对象（如数字和字符串）以及对象集合（如数组、字典和集合）。其他功能包括处理日期和时间、使用自动内存管理、使用底层文件系统、存储（或归档）对象，以及处理点和矩形等几何数据结构。

Application Kit 框架包含大量用于开发交互式图形应用程序的类和方法。这些功能使您能够轻松处理文本、菜单、工具栏、表格、文档、剪贴板和窗口。在 Mac OS X 中，Cocoa 这一术语统称为 Foundation 框架和 Application Kit 框架。Cocoa Touch 这一术语统称为 Foundation 框架和 UIKit 框架。第三部分“Cocoa 和 iPhone SDK”对此主题提供了更多细节。附录 D“资源”中也列出了许多资源。

### Foundation Documentation

为了参考，您应该知道系统中 Foundation 头文件的存储位置。它们位于以下目录：

```
/System/Library/Frameworks/Foundation.framework/Headers
```

> 头文件实际上链接到另一个存储它们的目录，但这对您来说并无区别。

在系统中导航到此目录并熟悉其内容。您还应该利用存储在系统上的 Foundation 框架文档（深藏在 /Developer/Documentation 目录中），该文档也可在 Apple 网站上在线查阅。大部分文档以 HTML 文件形式存在，供浏览器查看，或以 Acrobat PDF 文件形式存在。该文档中包含所有 Foundation 类以及所有已实现的方法和函数的描述。

如果您使用 Xcode 开发程序，可以通过 Xcode 帮助菜单中提供的文档窗口轻松访问文档。该窗口使您能够轻松搜索和访问存储在本地计算机上或在线提供的文档。图 14.1 显示了在 Xcode 文档窗口中搜索字符串 "foundation framework" 的结果。从显示标题 "Foundation Framework Reference" 的窗格中，您可以轻松访问所有 Foundation 类的文档。

![](img/baa6a987bf81f56f303131b940ee64a8_328_0.png)

图 14.1 使用 Xcode 查阅 Foundation 参考文档

如果您在 Xcode 中编辑文件，并希望立即访问特定头文件、方法或类的文档，只需在编辑器窗口中选中文本并右键单击即可。从出现的菜单中，您可以根据需要选择“在文档中查找所选文本”或“在 API 参考中查找所选文本”。Xcode 将搜索文档库并显示与您的查询匹配的结果。让我们看看这是如何工作的。`NSString` 类是一个 Foundation 类，用于处理字符串。（它在下一章中有详细说明。）假设您正在编辑一个使用此类的程序，并希望了解有关它及其方法的更多信息。您可以在编辑窗口中选中出现的单词 `NSString` 并右键单击它。如果随后从出现的菜单中选择“在 API 参考中查找所选文本”，您将看到一个类似于图 14.2 所示的文档窗口。

![](img/baa6a987bf81f56f303131b940ee64a8_329_0.png)

图 14.2 获取 NSString 类的文档。

如果在标记为“NSString 类参考”的窗格中向下滚动，您将找到（among other things）该类支持的所有方法列表。这是查找类实现的方法信息（包括其工作原理和预期参数）的简便方法。您也可以在 developer.apple.com/referencecelibrary 上在线访问文档，并通过点击 Cocoa、Frameworks、Foundation Framework Reference 链接找到 Foundation 参考文档。在此网站上，您还将

## Chapter 14 Introduction to the Foundation Framework

您将找到大量涵盖特定编程问题的文档，例如内存管理、字符串和文件管理。

除非您使用 Xcode 订阅特定的文档集，否则在线文档可能比存储在磁盘上的文档更及时。

这就结束了我们对 Foundation 框架的简要介绍。现在是时候了解其一些类，以及如何在应用程序中使用它们了。

## Numbers, Strings, and Collections

本章介绍了如何使用 Foundation 框架提供的一些基本对象。这些包括数字、字符串和集合，集合是指以数组、字典和集合形式处理对象组的能力。

Foundation 框架包含大量可供您使用的类、方法和函数。在 Mac OS X 上，大约有 125 个头文件可用。为方便起见，您可以直接使用以下导入：

```
#import <Foundation/Foundation.h>
```

由于 Foundation.h 文件导入了几乎所有其他 Foundation 头文件，您无需担心是否导入了正确的头文件。Xcode 会自动将此头文件插入您的程序中，如本书中每个示例所示。

使用此语句会显著增加编译时间。但是，您可以通过使用预编译头文件来避免这额外的时间。这些是编译器已预处理的文件。默认情况下，所有 Xcode 项目都受益于预编译头文件。

在本章中，您将为使用的每个对象使用特定的头文件。这将是一个有用的练习，帮助您熟悉每个头文件包含的内容。

> > **注意** 如果您愿意，可以继续只导入 Foundation.h，但如果您导入每个示例中显示的单独文件，则应删除 Xcode 在您创建新的 Foundation 工具项目时自动为您包含的文件 project_name_Prefix.pch。当您从项目中删除该文件时，当 Xcode 提示时，请务必选择“删除引用”。

