
OS 开发被封装为框架。框架包的名称始终采用 frameworkName.framework 的形式。

框架可以封装用任何语言编写的动态库，但你最可能遇到的框架都具有 Objective-C 或纯 C 接口。

> 注意 框架在 Mac OS X 和 iOS 编程中非常常见，但你也可以链接到程序所需的任何常规静态库或动态库。

## 使用框架

要使用 Objective-C 或 C 框架，你必须导入代码中将要使用的任何框架定义的类或函数的头文件。大多数框架都有一个组头文件，用于导入框架的所有单独头文件。有些框架是伞形框架。伞形框架是包含两个或多个其他框架的框架。

以下行导入 Foundation 框架中类的所有相关头文件：

```
#import <Foundation/Foundation.h>
```

组导入不会导致程序膨胀；它只是使框架中的所有类可用。导入适当的头文件可以让编译器满意。你还必须通过告诉链接器将框架添加到其查找可执行代码片段的位置列表中，来让链接器满意。Xcode 在创建项目时会自动将基本所需的框架（基于项目类型）添加到你的项目中。要向项目添加框架，请转到 Xcode 项目窗口的“组和文件”部分，右键单击（控制单击）“外部框架和库”文件夹。然后从弹出菜单中选择“添加 > 现有框架”，如图 8.1 所示。

如果你使用 GNU 编译器 gcc 从命令行编译程序，则必须将正在使用的任何框架的名称传递给 gcc。方法是使用 -framework 标志，后跟框架名称（不带 .framework 扩展名）。例如：

```
gcc myProgram.m -framework Foundation
```

如果你使用多个框架，则必须在 gcc 命令行上列出所有框架，每个框架都带有自己的 -framework 标志。

```
gcc myProgram.m -framework Foundation -framework CoreFoundation
```

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_195_0.png)

图 8.1 向 Xcode 项目添加框架

## Cocoa 框架

Cocoa 是 Apple 用来指代使用他们购买 NeXTStep 时获得的 Objective-C 技术编写的 Mac OS X 程序的名称。Cocoa 框架是一个伞形框架，包含构建 Cocoa 应用程序所用的三个主要框架：

- **Foundation 框架：** Foundation 包含几乎任何应用程序所需的基本对象。下一章将介绍一些重要的 Foundation 类。
- **AppKit 框架：** AppKit 是 Application Kit 的缩写。AppKit 包含在 OS X 上构建 GUI 应用程序所需的类。
- **Core Data：** Core Data 是最近添加的内容（随 Mac OS X 10.4 推出）。它是一个用于管理持久对象（即在程序调用之间保存到磁盘上的对象）集合的框架。

可以通过导入以下内容获取这三个框架的所有头文件：

```
#import <Cocoa/Cocoa.h>
```

如果你编写的命令行程序不使用 Core Data 或 AppKit，则可以只使用 Foundation 组头文件：

```
#import <Foundation/Foundation.h>
```

Objective-C 语言与 Cocoa 框架之间的关系，类似于 Java 语言与 Java 类库之间的关系：语言本身简洁且相对容易学习，但真正的工作是学习库的细节。仅学习 Objective-C 就能让你成为合格的 Cocoa 程序员固然很好，但不幸的是这只是第一步。在掌握本书内容后，你需要花些高质量时间阅读 Cocoa 框架的文档，或阅读 Aaron Hillegass 编写的 *面向 Mac OS X 的 Cocoa 编程（第 3 版）* 等书籍，¹ 然后再开发你的杀手级应用。

## iPhone

在 iPhone 上，UIKit 框架取代了 AppKit，并提供构成 iPhone 用户界面的类。导入 UIKit 的头文件会自动导入 Foundation 头文件以及 UIKit 的头文件：

```
#import <UIKit/UIKit.h>
```

UIKit 和 Foundation 合称为 *Cocoa Touch*。

> 注意
> 尽管名称与 Cocoa 相似，但并不存在实际的 Cocoa Touch 伞形框架，也不存在 *CocoaTouch.h* 头文件。

## AppKit

AppKit 是一个包含近 200 个相互关联的类的大型框架，用于构建 Mac OS X GUI 应用程序。对 AppKit 的详细介绍超出了本书的范围，但本节简要介绍了一些 AppKit 的主要类。

在最简单的形式中，GUI 应用程序在屏幕的一个或多个区域显示一些信息（文本、图像）。然后用户通过使用鼠标、键盘或其他输入设备与应用程序交互。操作系统将这些交互封装在一个称为 *事件* 的容器中，并将事件转发给应用程序。然后应用程序使用这些事件来修改其内部状态，并将更改显示回屏幕。

编写 GUI 应用程序需要了解的 AppKit 类包括：

- NSApplication 是 Cocoa GUI 应用程序的中心类——每个应用程序都必须包含它的单个实例。与其子类化 NSApplication 不同，所需的任何自定义都是通过创建一个单独的对象并将其指定为 NSApplication 的代理来处理的。
- NSWindow 表示屏幕上的窗口。
- NSView 表示窗口的一个区域。大多数窗口都有一个 NSView 层次结构。
- NSEvent 携带用户与应用程序交互的信息：事件类型、事件发生的屏幕位置、记录事件发生时间的时间戳，以及事件期间是否按下了修饰键。
- NSButton、NSSlider、NSMenu、NSSegmentedControl 和 NSColorWell 等控件为用户与应用程序交互提供了手段。
- NSDocument 是用于构建允许用户同时打开和处理多个数据集的应用程序的主要类。

AppKit 还提供封装了低级 C 语言 Core Graphics 库大部分功能的 Objective-C 类。你可以使用 AppKit 类来绘制矢量图形（NSBezierPath）或位图图像（NSImage）。

许多 AppKit 类非常复杂，并拥有广泛的方法目录。例如，随 Mac OS X 附带的 TextEdit 程序的大部分编辑功能直接来自类 NSTextView（NSTextView 的子类）。你可以在 Xcode Tools 提供的示例中查看 TextEdit 程序的完整源代码：/Developer/Examples/TextEdit。

1. Aaron Hillegass, *面向 Mac OS X 的 Cocoa 编程（第 3 版）* (Addison-Wesley, 2008).

## Core Foundation

Core Foundation 是一个低级 C 语言框架，（部分）与 Objective-C Foundation 框架相对应。它定义数据类型并提供许多其他 C 语言框架使用的服务。这里提到 Core Foundation 是因为在 Cocoa 或 Cocoa Touch 程序中有时需要使用 Core Foundation 类型。如果你的程序使用其他低级 C 框架（例如 Core Graphics），则经常需要这样做。（Core Graphics 在下一节中介绍。）尽管它是用纯 C 编写的，但 Core Foundation 组织为对象。一些常见的 Core Foundation 类型包括 CFString、CFArray、CFMutableArray、CFDictionary、CFMutableDictionary、CFData 和 CFNumber。

> 注意
> 尽管 C 不是面向对象语言，但它可以用于实现自定义对象系统。

Core Foundation 对象使用不透明指针访问（请参见即将出现的侧边栏“不透明指针”）。Core Foundation 对象的指针声明被隐藏在使用类型名称并在末尾添加 Ref 的 typedef 中。声明 CFMutableArray* 被 typedef CFMutableArrayRef 隐藏。

作为 Core Foundation 对象的示例，以下代码行创建一个 Core Foundation 可变数组：

```
CFMutableArrayRef cfMutableArray =
CFArrayCreateMutable (
CFAllocatorRef allocator,
CFIndex capacity,
const CFArrayCallBacks *callBacks
);
```
