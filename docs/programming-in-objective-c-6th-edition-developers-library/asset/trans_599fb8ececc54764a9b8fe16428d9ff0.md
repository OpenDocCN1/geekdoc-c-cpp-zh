

value: 如果写入操作成功则为 YES，如果失败则为 NO（也许指定了无效的文件路径名，或者文件系统已满）。

从归档文件恢复数据很简单：你只需按相反顺序操作即可。首先，你需要像之前一样分配一个数据区域。接下来，你需要将归档文件读入数据区域；然后，你必须创建一个 NSKeyedUnarchiver 对象，并指示它从指定区域解码数据。你必须调用解码方法来提取和解码你的归档对象。完成后，你向 NSKeyedUnarchiver 对象发送一条 finishDecoding 消息。所有这些都在 Program 19.10 中完成。

### Program 19.10

![](img/5c938370611bc26a999128688b854a97_424_0.png)

```
#import "AddressBook.h"
#import "Foo.h"
int main (int argc, char * argv[])
{
@autoreleasepool {
NSData *dataArea;
NSKeyedUnarchiver *unarchiver;
Foo *myFoo;
AddressBook *myBook;
// Read in the archive and connect an
// NSKeyedUnarchiver object to it
dataArea = [NSData dataWithContentsOfFile: @"myArchive"];
if (! dataArea) {
NSLog (@"Can't read back archive file!");
return 1;
}
unarchiver = [[NSKeyedUnarchiver alloc]
initForReadingWithData: dataArea];
// Decode the objects we previously stored in the archive
myBook = [unarchiver decodeObjectForKey: @"myaddrbook"];
myFoo = [unarchiver decodeObjectForKey: @"myfoo"];
[unarchiver finishDecoding];
// Verify that the restore was successful
[myBook list];
NSLog (@"%@\n%i\n%f", myFoo.strVal, myFoo.intVal, myFoo.floatVal);
}
return 0;
}
```

### Program 19.10 Output

![](img/5c938370611bc26a999128688b854a97_424_1.png)

```
----- Contents of: Steve's Address Book -----
Jamie Baker           jbaker@hitmail.com
Julia Kochan          jewls337@axlc.com
Stephen Kochan        steve@steve_kochan.com
Tony Iannino          tony.iannino@techfitness.com
-------------------------------------------
This is the string
12345
98.6
-------------------------------------------
```

输出验证了地址簿和你的 Foo 对象已成功从归档文件中恢复。

### 使用归档器复制对象

在 Program 18.2 中，你尝试复制一个包含可变字符串元素的数组，并了解了如何对数组进行浅拷贝。也就是说，实际的字符串本身并未被复制——只复制了对它们的引用。

你可以使用 Foundation 的归档功能来创建对象的深拷贝。例如，Program 19.11 通过将 dataArray 归档到缓冲区，然后对其进行解档，并将结果赋值给 dataArray2，从而将 dataArray 复制到 dataArray2。此过程不需要使用文件；归档和解档过程都可以在内存中完成。

### Program 19.11

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSData    *data;
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     [NSMutableString stringWithString: @"one"],
                                     [NSMutableString stringWithString: @"two"],
                                     [NSMutableString stringWithString: @"three"],
                                     nil
                                    ];

        NSMutableArray  *dataArray2;
        NSMutableString *mStr;

        // Make a deep copy using the archiver
        data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
        dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

        mStr = dataArray2[0];
        [mStr appendString: @"ONE"];

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@"%@", elem);

        NSLog (@"\ndataArray2: ");
```

```
for ( NSString *elem in dataArray2 )
    NSLog (@"%@", elem);
}
return 0;
}
```

### Program 19.11 Output

```
dataArray:
one
two
three
dataArray2:
oneONE
two
three
```

输出验证了更改 dataArray2 的第一个元素不会影响 dataArray 的第一个元素。这是因为通过归档/解档过程创建了字符串的新副本。

Program 19.11 中的复制操作通过以下两行代码执行：

[点击此处查看代码图像](#)

```
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

你甚至可以避免中间赋值，使用单条语句执行复制，如下所示：

[点击此处查看代码图像](#)

```
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
    [NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

下次当你需要对对象或不支持 NSCopying 协议的对象进行深拷贝时，或许会想起这种技术。

## 练习

- 1. 在第 6 章“做决策”中，Program 6.10A 生成了一个素数表。修改该程序，将数字存储在一个 NSMutableArray 对象中。然后将生成的数组作为 XML 属性列表写入文件 primes.pl。检查文件的内容。

- 2. 编写一个程序，读取练习 1 中创建的 XML 属性列表，并将值存储在数组对象中。显示数组的所有元素，以验证恢复操作是否成功。

- 3. 修改 Program 19.2，以显示存储在 /Library/Preferences 文件夹中的某个 XML 属性列表（.plist 文件）的内容。

- 4. 编写一个程序，读取归档的 AddressBook，并根据命令行提供的名称查找条目，如下所示：

```
$ lookup gregory
```

## III：Cocoa、Cocoa Touch 和 iOS SDK

## 20. Cocoa 和 Cocoa Touch 简介

在本书中，你开发的程序都具有简单的用户界面。你依赖 `NSLog` 例程以简单文本行的形式显示输出。然而，尽管这个例程很有用，但其功能非常有限。当然，你在 Mac 或 iPhone 上使用的其他程序并不那么不友好。事实上，Mac 的声誉建立在其用户友好的对话框和易用性之上。幸运的是，Xcode 及其内置的用户界面设计工具正是在此处提供帮助。这种组合不仅为程序开发提供了一个强大的环境（包括编辑和调试工具，以及便捷的在线文档访问），还提供了一个轻松开发复杂图形用户界面（GUI）的环境。

为你的 Mac OS X 应用程序提供丰富用户体验支持的框架称为 Cocoa，它实际上由三个框架组成：你已经熟悉的 Foundation 框架；用于轻松存储和管理数据驱动数据的 Core Data 框架；以及 Application Kit (AppKit) 框架。最后一个框架提供与窗口、按钮、列表等相关的类。

### 框架层

通常使用图表来说明将最顶层的应用程序与底层硬件分隔开的不同层。图 20.1 描绘了其中一种表示。

![](img/5c938370611bc26a999128688b854a97_429_0.png)

图 20.1 应用程序层次结构

内核以设备驱动程序的形式提供与硬件的低级通信。它管理系统资源，包括调度程序执行、管理内存和电源，以及执行基本 I/O 操作。

正如其名称所暗示的，Core Services 提供比上层更低级或“核心”级别的支持。例如，在这里你可以找到对集合、网络、调试、文件管理、文件夹、内存管理、线程、时间和电源的支持。

应用程序服务层包括对打印和图形渲染的支持，包括 Quartz、OpenGL 和 QuickTime。

在你的应用程序下方直接是 Cocoa 层。如前所述，Cocoa 包括 Foundation、Core Data 和 AppKit 框架。Foundation 提供用于处理集合、字符串、内存管理、文件系统、归档等的类。AppKit 提供用于管理视图、窗口、文档以及 Mac OS X 闻名的丰富用户界面的类。

从这个描述来看，某些层之间似乎存在功能重复。集合同时存在于 Cocoa 和 Core Services 层中。然而，前者建立在后者的支持之上。此外，在某些情况下，一个层可以被绕过或“桥接”。例如，某些 Foundation 类（如处理文件系统的类）直接依赖 Core Services 层中的功能，从而绕过应用程序服务层。在许多情况下，Foundation 框架定义了较低级别 Core Services 层（主要用过程式 C 语言编写）中定义的数据结构的面向对象映射。

### Cocoa Touch

iPhone、iPod touch 和 iPad 等 iOS 设备包含运行缩减版 Mac OS X 的计算机。iOS 设备中存在的一些功能，例如加速度计和近接传感器，是这些设备特有的，在其他 Mac OS X 计算机（如 MacBook Pro 或 iMac）上找不到。

> 注意
> 
> 实际上，Mac 笔记本包含一个加速度计，以便在计算机掉落时可以停靠硬盘；但是，你无法直接从程序中访问此加速度计。

而 Cocoa 框架是为 Mac OS X 桌面和笔记本电脑应用程序开发设计的，Cocoa Touch 框架则是针对 iOS 设备的应用程序。

Cocoa 和 Cocoa Touch 都共享 Foundation 和 Core Data 框架。然而，UIKit 在 Cocoa Touch 下取代了 AppKit 框架，为许多相同类型的对象（如窗口、视图、按钮、文本字段等）提供支持。此外，Cocoa Touch 提供用于处理加速度计、陀螺仪、使用 GPS 和 Wi-Fi 信号进行三角定位以及触控驱动界面的类，并且还消除了不需要的类。

至此结束了对 Cocoa 和 Cocoa Touch 的简要概述。在下一章中，你将学习如何使用 iOS 软件开发工具包 (SDK) 中包含的模拟器为 iPhone 编写应用程序。

