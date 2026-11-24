

- 步骤 2：将 i 设置为 2。
- 步骤 3：如果 i > n，算法终止。
- 步骤 4：如果 Pi 为 0，则 i 是质数。
- 步骤 5：对于所有正整数 j，使得 i x j <= n，将 Pi x j 设置为 1。
- 步骤 6：向 i 加 1 并转到步骤 3。

- 4. 编写一个函数，将传递给它的数组中的所有 Fraction 相加，并将结果作为 Fraction 返回。

- 5. 为名为 Date 的 struct date 编写 typedef 定义，以便你可以在程序中进行诸如

Date todaysDate;

之类的声明。

- 6. 如文中所述，定义 Date 类而不是 date 结构体更符合面向对象编程的概念。定义这样一个类，包含适当的 setter 和 getter 方法。还要添加一个名为 dateUpdate 的方法，返回其参数之后的一天。
你认为将 Date 定义为类而不是结构体有什么优点吗？你认为有什么缺点吗？

- 7. 给定以下定义

```
char *message = "Programming in Objective-C is fun";
char message2[] = "You said it";
int x = 100;
```

确定以下各组中每个 NSLog 调用是否有效，并产生与该组中其他调用相同的输出。

```
/*** set 1 ***/
NSLog (@"Programming in Objective-C is fun");
NSLog (@"%s", "Programming in Objective-C is fun");
NSLog (@"%s", message);
```

```
/*** set 2 ***/
NSLog (@"You said it");
NSLog (@"%s", message2);
NSLog (@"%s", &message2[0]);
```

```
/*** set 3 ***/
NSLog (@"said it");
NSLog (@"%s", message2 + 4);
NSLog (@"%s", &message2[4]);
```

- 8. 编写一个程序，在终端中逐行打印其所有命令行参数。注意将包含空格字符的参数用引号括起来的效果。

- 9. 以下哪些语句会产生输出 This is a test？请解释。

```
NSLog (@"This is a test");
NSLog(@"This is a test");
NSLog(@"This is a test");
NSLog(@"%s", "This is a test");
NSLog(@"%s", @"This is a test");
NSLog(@"%s", "This is a test");
NSLog(@"%s", @"This is a test");
NSLog(@"%@", @"This is a test");
NSLog(@"%@", @"This is a test");
```

- 10. 将程序 13.14 中的 exchange 函数重写为块并进行测试。

## II: Foundation 框架

## 14. Foundation 框架简介

框架是一组逻辑上分组在一起的类、方法、函数和文档，以便使程序开发更加容易。在 OS X 上，有超过 100 个框架可用于开发应用程序，因此你可以轻松处理 Mac 的通讯录结构、刻录 CD、播放 DVD、使用 QuickTime 播放电影、播放歌曲等等。

为所有程序开发提供基础或基石的框架称为 Foundation 框架。本书第二部分的主题就是这个框架，它使你能够处理基本对象（如数字和字符串）以及对象集合（如数组、字典和集合）。其他功能还包括处理日期和时间、使用自动内存管理、处理底层文件系统、存储（或归档）对象，以及处理点和矩形等几何数据结构。

Application Kit 框架包含大量用于开发交互式图形应用程序的类和方法。这些功能使你能够轻松处理文本、菜单、工具栏、表格、文档、粘贴板和窗口。在 OS X 中，Cocoa 这个术语统称为 Foundation 框架、Application Kit 框架和第三个名为 Core Data 的框架。Cocoa Touch 这个术语统称为 Foundation、Core Data 和 UIKit 框架。第三部分“Cocoa、Cocoa Touch 和 iOS SDK”对该主题提供了更多细节。

### Foundation 框架文档

你应该充分利用存储在系统上的 Foundation 框架文档（如果你选择下载本地副本），这些文档也可在 Apple 网站上在线查阅。大部分文档以 HTML 文件形式存在，供浏览器查看，或以 Acrobat PDF 文件形式存在。此文档中包含了所有 Foundation 类以及所有已实现方法和函数的描述。我将 Foundation 文档的 URL 作为书签保存在浏览器中，以便轻松查找有关 Foundation 类的信息。

如果你使用 Xcode 开发程序，可以通过多种方式轻松访问文档。你可以从“帮助”菜单进入主文档窗口“文档和 API 参考”。该窗口使你能够轻松搜索和访问存储在本地计算机上或在线可用的文档。图 14.1 显示了在 Xcode 帮助窗口中搜索字符串“NSString”的结果。

![](img/5c938370611bc26a999128688b854a97_299_0.png)

图 14.1 使用 Xcode 查阅参考文档

如果你在 Xcode 中编辑文件，并希望立即访问特定头文件、方法或类的文档，只需将光标置于要搜索的类、方法或变量上，按住 Option 键并单击即可。这样会为你所选内容提供快速摘要。图 14.2 显示了当鼠标光标位于文本 NSString 上且你按住 Option 键单击鼠标时出现的窗格。

![](img/5c938370611bc26a999128688b854a97_300_0.png)

图 14.2 NSString 快速参考

你可以通过单击帮助窗格中的相应链接，直接访问 `NSString.h` 头文件或该类的类参考。这是一个非常出色且方便的工具，你应该习惯使用它！

你还可以打开“快速帮助”窗格，使其始终显示，并在你输入或选择程序中的项目时自动更新。只需选择“查看”、“实用工具”、“显示快速帮助检查器”即可打开如图 14.3 所示的窗口布局，默认情况下“快速帮助”菜单将出现在最右侧的窗格中。

![](img/5c938370611bc26a999128688b854a97_301_0.png)

图 14.3 视图窗格中显示的快速帮助

你可以在线访问 Mac OS X 参考库 http://developer.apple.com/library/mac/navigation/index.html 并导航到相应的参考资料。在此地址，你还可以找到涵盖特定编程问题的大量文档，例如内存管理、字符串和文件管理。

除非你订阅了 Xcode 的文档自动更新（查看 Xcode、偏好设置、下载内容、文档），否则在线文档可能比存储在磁盘上的文档更及时。

至此，我们对 Foundation 框架的简要介绍就结束了。现在是时候了解它的一些类，以及如何在应用程序中好好利用它们了。

## 15. 数字、字符串和集合

本章介绍了如何使用 Foundation 框架提供的一些基本对象。这些包括数字、字符串和集合，集合是指以数组、字典和集合形式处理对象组的能力。

Foundation 框架包含大量可供你使用的类、方法和函数。在 OS X 下大约有 125 个头文件可用。为方便起见，你可以直接使用以下导入语句：

```
#import <Foundation/Foundation.h>
```

由于 Foundation.h 文件导入了几乎所有其他 Foundation 头文件，你不必担心是否导入了正确的头文件。正如你在本书中的每个示例中所见，Xcode 会自动将此头文件插入你的程序。

使用此语句会显著增加编译时间。不过，你可以通过使用预编译头文件（编译器已预处理的文件）来避免这额外的时间。默认情况下，所有 Xcode 项目都受益于预编译头文件。此外，从 Xcode 5 开始，一项名为“模块”的新功能可以帮助加快编译时间，并帮助避免应用程序可能使用的不同库之间的名称冲突。

### 数字对象

迄今为止我们所处理的所有数值数据类型，例如整数、浮点数和长整数，都是 Objective-C 语言中的基本数据类型；也就是说，它们不是对象。例如，你不能向它们发送消息。不过，有时你需要将这些值作为对象来处理。例如，Foundation 对象 NSArray 使你能够设置一个可以存储值的数组。这些值必须是对象，因此你不能直接将任何基本数据类型存储在这些数组中。相反，要存储任何基本数值数据类型（包括 char 数据类型），可以使用 NSNumber 类从这些数据类型创建对象（参见程序 15.1）。

### 程序 15.1

```
// Working with Numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber    *myNumber, *floatNumber, *intNumber;
        NSInteger   myInt;

        // integer value
        intNumber = [NSNumber numberWithInteger: 100];
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);
```

