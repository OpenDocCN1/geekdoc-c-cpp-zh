

## 第三方框架

一些公司和独立开发者提供用于执行专门任务的 Objective-C 或 C 框架。这些框架可能是商业授权的，也可能是各种“免费”程度之一。你可以像使用 Apple 提供的任何框架一样使用这些框架——你可以通过将第三方框架添加到 Xcode 项目窗口的 Frameworks 文件夹中来链接到第三方框架。

只有一个复杂之处。如果你将应用程序与某个框架链接，那么该框架的副本必须在运行该应用程序的任何系统上可用。这对 Apple 提供的框架来说不是问题。那些框架保证已安装在任何功能正常的 Mac OS X 系统上。但第三方框架并非如此。

如果操作系统找不到应用程序所使用的某个框架的副本，该应用程序将在启动时崩溃：

```
Dyld Error Message:
Library not loaded:
@executable_path/.../Frameworks/VitalStuff.framework/Versions/A/VitalStuff
Referenced from: /Applications/KillerApp.app/Contents/MacOS/KillerApp
Reason: image not found
```

为防止崩溃，你必须在应用程序的 Xcode 项目中添加一个复制阶段，将任何第三方框架复制到应用程序包的 Frameworks 目录中。

> 注意
> 如果你正在创建多个使用相同框架的应用程序，你的应用程序安装程序应将框架复制到 /Library/Frameworks，以便可以共享。

你可以创建自己的框架。如果你开发了一组打算在多个应用程序中使用的类，可能会这样做。你会设计、编写和测试这些类，然后使用 Xcode 将它们构建为框架。构建完框架后，你可以像使用任何其他第三方框架一样使用它——将新框架添加到你的应用程序的 Xcode 项目中，并确保框架被复制到应用程序包中。

## 内部机制

从技术上讲，框架是版本化的包。版本化包的目录结构设计为允许不同版本的内容共存。这使得框架的维护者可以向框架添加内容，同时仍保留原始版本的框架供旧代码使用。以下是典型框架目录的结构：

```
SomeFramework.framework/
SomeFramework -> Versions/Current/SomeFramework
Headers@ -> Versions/Current/Headers
Resources@ -> Versions/Current/Resources
Versions/
A/
SomeFramework*
Headers/
Resources/
Current@ -> A
```

前面示例中的框架仍处于初始 (A) 版本。顶层条目 SomeFramework、Headers 和 Resources 是符号链接，最终指向目录的当前版本。

> 注意
> 在前面的列表中，符号链接由目录名末尾的 @ 字符指示。包含可执行代码的文件由尾随星号 (*) 指示：
> SomeFramework*。

大多数时候，你不需要在框架目录中随意查找，但查看框架的头文件通常很有用。如果随框架附带的文档不清楚（或者第三方框架的作者粗鲁地未向你提供文档），这一点尤其正确。

有些框架是伞形框架——即包含其他框架的框架。前面章节中描述的 Cocoa 框架就是伞形框架的一个示例。伞形框架提供的额外间接层级使其维护者可以在不影响框架客户端的情况下，对框架的子框架进行重新组织。

Apple 提供的框架位于 /System/Library/Frameworks 目录中。应用程序为系统上所有用户安装的框架位于 /Library/Frameworks 目录中。应用程序还可以包含仅供其自身使用的私有框架。这些框架位于应用程序包内的 Frameworks 目录中：MyApp.app/Contents/Frameworks。

Mac OS X 和 iOS 还拥有一些仅供内部使用的私有框架。如果你发现其中一个框架，没有什么能阻止你使用它。但是，使用私有框架是个坏主意。它们可能会在未来的操作系统版本中更改或消失。此外，在 iOS 上，使用私有框架会导致你的应用被 App Store 拒绝。

## 摘要

框架是包（目录层次结构），可方便地访问动态库的可执行代码和资源。所有 Objective-C 程序都使用 Foundation 框架，该框架定义了任何非平凡程序所需的基本类。Mac OS X GUI 程序使用 AppKit 框架中的类来构建其 UI；iPhone UI 使用 UIKit 框架中的类。Apple 还为音频和图形等专门任务提供许多其他框架。其中一些是 C 语言框架，使用 Core Foundation 框架中定义的对象系统和内存管理函数。

## 常用 Foundation 类

Objective-C 是一种非常精简的语言。Objective-C 的大部分功能都在于其关联的类库，称为 **框架**。前一章介绍了框架的一般主题。在本章中，我们将查看 Foundation 框架中的几个类。

Foundation 框架为字符串、数组、字典和数字对象等基本实体提供类。虽然可以编写不使用 Foundation 框架中类的 Objective-C 程序，但使用 Foundation 类而不是创建自己的等效类，可以缩短开发时间并减少错误。

本章首先介绍一些关于同时具有不可变和可变版本的 Foundation 类以及作为类簇实现的类的一般信息。接着概述介绍一些最广泛使用的 Foundation 类：`NSString`、`NSArray`、`NSDictionary`、`NSSet`、`NSData`，以及它们的可变子类 `NSMutableString`、`NSMutableArray` 和 `NSMutableData`。本章最后介绍 Foundation 定义的一些非对象结构：`NSRange`、`NSPoint`、`NSSize` 和 `NSRect`。

> **注意**
> 你可以在以下网址找到 Foundation 类的完整列表及其文档：http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/ObjC_classic/。

### 不可变和可变类

用作其他 Objective-C 对象、字符或字节容器的 Foundation 类分为两种类型：不可变和可变。基本类是不可变的。创建不可变类的实例后，你无法更改其内容。例如，如果你创建一个 `NSArray`（不可变）的实例，并想向数组中添加一个对象，则必须创建一个包含该附加对象的新数组并释放原始数组。可变容器类都是其对应不可变类的子类。

为容器创建单独的可变和不可变类，允许在不可变类的实现中获得一些幕后效率。当你创建不可变数组时，它所持有的对象数量在创建时固定。对象的实际存储可以是一个简单的固定大小内存块。可变数组必须使用更复杂的存储系统，允许其内容增长或缩小。本章考虑的不可变和可变类对包括 NSString 和 NSMutableString、NSArray 和 NSMutableArray、NSDictionary 和 NSMutableDictionary、NSSet 和 NSMutableSet、NSData 和 NSMutableData，以及 NSIndexSet 和 NSMutableIndexSet。

### 类簇

NSString、NSArray、NSDictionary、NSSet、NSNumber 和 NSData 类是作为类簇实现的。类簇是一种在简单接口背后隐藏复杂性的方法。在类簇中，公开可见的类是抽象类。类的实际实现由一组私有“具体”子类提供，这些子类隐藏在公开可见的类背后。私有子类都实现了公开可见类定义的接口，但其内部实现可能有所不同，以优化存储或性能。当你请求公共类的实例时，你会收到类簇中某个私有子类的实例。选择由你使用的 init 方法决定。

> 注意 有关类簇的完整讨论，请参阅 Erik M. Buck 和 Donald A. Yackman 编著的《Cocoa Design Patterns》（Addison-Wesley, 2010）。

将类实现为类簇会带来几个后果：

- 作为类簇实现的类的 init 方法会用适当的具体子类的不同对象替换 alloc 返回的对象。类的 alloc 方法返回一个属于特殊占位符类的临时对象。init 方法释放临时对象并返回类簇中某个具体子类的实例。这一序列有一个重要的含义：你绝不应该保留对 alloc 返回的对象的引用。将你的 alloc 和 init 编写为单个嵌套语句：

```
SomeClassCluster *aClassCluster = [[SomeClassCluster alloc] init];
```

如第 6 章“类和对象”中所述，嵌套的 alloc、init 是对象创建的标准惯用法。如果你养成使用标准惯用法的习惯，就不必考虑这个问题。

- 不应在作为类簇实现的类的实例上使用 NSObject 内省方法 isMemberOfClass:：

```
NSArray *array = [NSArray arrayWithObject: @"Foo"];
BOOL test = [array isMemberOfClass: [NSArray class]];
```

