# Objective-C 简明指南




## 编辑

本出版物由 Syncfusion, Inc. 副总裁 Daniel Jebaraj 编辑。

## 简明系列图书背后的故事

Daniel Jebaraj, Syncfusion, Inc. 副总裁

## 保持领先

如许多位所知道，Syncfusion 是微软平台软件组件的提供商。这使我们始终处于既令人兴奋又充满挑战的前沿位置。

每当微软发布新平台或工具时（如今似乎每隔一周就有一次），我们都必须快速自我教育。

## 信息丰富但更难消化

实际上，这意味着大量的图书订单、博客搜索和 Twitter 浏览。

尽管互联网上可用的信息越来越多，越来越多的书籍正在出版，甚至涉及相对新的主题，但一个持续制约我们的方面是无法找到简洁的技术概览书籍。

我们通常面临两种选择：阅读几本 500 页以上的书，或者在网上搜索相关的博客文章和其他文章。和所有有工作要做、有客户要服务的人一样，我们觉得这非常令人沮丧。

## 简明系列

这种沮丧转化为一种强烈的愿望：制作一系列面向微软平台开发者的简洁技术书籍。

我们坚信，考虑到这类开发者已有的背景知识，大多数主题都可以转化为 50 到 100 页的书籍。

这正是我们决心通过简明系列来实现的目标。难道不是所有美好的事物都源于改变现状的强烈愿望吗？

## 最佳作者，最佳内容

每位作者都从一群与我们共享愿景的才华横溢的专家中精心挑选。您手中持有的这本书，以及本系列中的其他书籍，都是作者们不懈努力的成果。您将发现原创内容，保证能让您在喝几杯咖啡的时间内快速上手。

## 永久免费

Syncfusion 将致力于制作多个主题的书籍。这些书籍将永久免费。我们发布的任何更新也将免费。

## 免费？有什么陷阱？

这里没有陷阱。Syncfusion 对此努力有切身利益。

作为组件供应商，我们一贯的独特主张是，我们提供的框架比市场上任何其他供应商都更深入、更广泛。开发者教育大大有助于我们与那些承诺“用一键启用 AJAX 支持”或“把月亮变成奶酪”的竞争对手进行市场推广和销售。

## 告诉我们您的想法

如果您有任何感兴趣的主题、想法或反馈，请随时发送至 succinctly-series@syncfusion.com。

我们衷心希望您喜欢阅读这本书，并希望它能帮助您更好地理解学习主题。感谢阅读。

请在 Twitter 上关注我们，并在 Facebook 上“点赞”我们，以帮助我们传播简明系列的消息！

![](img/4d54a0ce1dc13f2878faf89244b43ccd_8_0.png)

![](img/4d54a0ce1dc13f2878faf89244b43ccd_8_1.png)

## 简介

Objective-C 是原生 Apple 应用程序背后的编程语言。该语言最初在 20 世纪 80 年代设计，目的是为 ANSI C 编程语言添加面向对象功能，此后已被用于创建从命令行工具到 Mac 程序再到移动应用的各种东西。您可以将 Objective-C 视为 Apple 版本的 C# 编程语言。

但是，学习 Objective-C 只是 iPhone、iPad 和 Mac 应用开发的一个方面。在语言之上，有一些框架提供了为这些平台构建应用所需的工具。例如，UIKit 框架定义了您在 iPhone 上看到的基本 UI 组件（按钮、列表、图像等），而 Core Data 框架提供了用于从设备保存和检索数据的 API。Objective-C 是将这些工具粘合在一起并将其组装成有用程序的粘合剂。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_9_0.png)

图 1：Objective-C 将多个框架的各个方面整合在一起

Objective-C 简明指南是关于 Apple 应用开发的两部分系列的第一部分。在本书中，我们将通过动手示例探索整个 Objective-C 语言。我们将通过构建命令行工具来专注于学习核心语言概念，这意味着我们不会在本书中构建图形应用程序。这为 iOS 简明指南奠定了基础，后者探索了 iPhone 和 iPad 应用程序底层的 iOS 框架。两本书都使用 Xcode，Apple 的官方集成开发环境。

### Objective-C 语言

对于来自 C# 背景的开发者，Objective-C 保留了许多相同的工作流程和面向对象概念。您仍然编写代码，将其编译为可执行文件，并当然使用对象来组织应用程序。Objective-C 提供了标准的面向对象结构，如接口、类、类/实例方法和访问器。话虽如此，Objective-C 与 C++ 和 C# 等语言之间仍有几个重要区别。

您首先会注意到，Objective-C 在对象之间通信时使用完全不同的语法。例如，比较 C# 的方法调用语法与 Objective-C 的消息发送语法：

```
person.sayHello(); // C# method calling.
[person sayHello]; // Objective-C message sending.
```

与调用绑定到对象的方法不同，Objective-C 使用方括号表示法在对象之间“发送消息”。出于大多数实际目的，您可以将消息发送视为方法调用，除非会导致混淆，否则我们将这两个术语互换使用。

其次，Objective-C 设计为 C 的超集，这意味着可以使用任何 Objective-C 编译器编译 C 代码。这也意味着您可以在同一项目甚至同一文件中组合 Objective-C 和 C。此外，大多数现代编译器还加入了 C++，因此实际上可以在单个文件中混合 Objective-C、C++ 和 C。这对 Objective-C 新手来说可能非常令人困惑，但它也使整个 C/C++ 生态系统对 Mac 和 iOS 应用程序可用。

我们将在 Objective-C 简明指南中探讨这些差异及更多内容。

## 示例代码

如果您使用书中提供的代码重新创建示例，您将从本书中学到更多。

使用书中提供的代码的一组精选示例可在线获取。这些示例对于理解 Objective-C 至关重要。这些示例可从 https://bitbucket.org/syncfusion/objective-c_succinctly 下载。适用于特定部分的示例将在适用部分中按以下格式提及：

包含的代码示例：{name of the sample folder}

## 设置

Objective-C 有许多编译器，但本书将专注于 Xcode IDE，它附带编译器、文本编辑器、调试器、界面编辑器以及创建 iOS 应用所需的一切，打包在一个方便的包中。在撰写本文时，Xcode 仅适用于 OS X，因此您需要使用 Mac 才能运行本书中的任何代码。

我们将首先介绍 Xcode 的安装过程，然后学习如何创建应用程序并探索 IDE 的一些突出功能。





## 安装

![](img/4d54a0ce1dc13f2878faf89244b43ccd_11_0.png)

图 2: Mac App Store 中的 Xcode 徽标

Xcode 可从 Mac App Store 下载。导航到该链接或在 Mac App Store 中搜索 **Xcode**，然后单击左上角的 **免费** 开始下载。Xcode 应用程序相当大，因此下载至少需要几分钟。如果您不确定下载是否正在进行，可以在 Mac App Store 的 **已购项目** 选项卡中查看其状态：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_11_1.png)

图 3: Mac App Store 中的已购项目选项卡

向下滚动以找到 Xcode 下载，您应该会看到一个进度条，指示下载进度。下载完成后，安装应该很简单，启动程序时您应该（希望如此）会看到一个友好的欢迎屏幕。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_11_2.png)

图 4: Xcode 欢迎屏幕

## 创建应用程序

我们的第一个 Objective-C 应用程序将是一个简单的命令行 "Hello, World!" 程序。要创建 Xcode 项目，请在欢迎屏幕中单击 **创建新的 Xcode 项目**。或者，您也可以选择 **文件 > 新建 > 项目...**。这将让您有机会选择项目模板。如您所见，模板分为 iOS 应用或 Mac OS X 应用。在本系列的第二部分中，我们将使用几个 iOS 模板，但目前，让我们坚持使用 **Mac OS X > 应用程序** 下的简单 **命令行工具** 模板：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_12_0.png)

图 5: Mac OS X 模板类别和命令行工具模板图标

接下来，您应该会看到新项目的一些配置选项。对于 **产品名称**，请使用 **HelloObjectiveC**。如果您计划分发此程序，则需要通过注册为 Apple 的 **开发者** 来获取公司标识符，但由于这是个人项目，您可以使用 **edu.self**。这充当应用程序的唯一命名空间。对于 **类型**，请选择 **Foundation**（稍后详细介绍），并确保选中 **使用自动引用计数** 复选框，因为我们不想手动管理内存。您的最终配置选项应如下所示：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_12_1.png)

图 6: 新项目的配置选项

最后，您应该能够选择保存项目的位置。随意保存到您喜欢的位置，但取消选择窗口底部的 **源代码控制** 选项。这将在项目文件夹中初始化一个 Git 仓库，但我们处理的是如此小的项目，不需要担心版本控制。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_12_2.png)

图 7: 取消选择源代码控制选项

为项目选择位置并单击 **创建** 后，Xcode 会创建一个名为 **HelloObjectiveC** 的新文件夹。在其中，您应该会找到 _另一个_ **HelloObjectiveC** 文件夹，其中包含项目文件，以及一个 **HelloObjectiveC.xcodeproj** 文件夹；但是，后者更像是一个文件而不是文件夹。**HelloObjectiveC.xcodeproj** 定义了应用程序的元数据，以及 IDE 的本地配置设置。

在 **.xcodeproj** 文件夹中，您实际上只 _需要_ **project.pbxproj** 文件，该文件包含构建设置和其他项目相关信息。也就是说，如果您的项目处于版本控制之下，project.pbxproj 是 HelloObjectiveC.xcodeproj 中唯一需要置于版本控制下的文件。

双击 HelloObjectiveC.xcodeproj 文件夹将启动 Xcode 并打开项目。

## 了解 Xcode IDE

Xcode 是一个功能众多的大型应用程序，因此拥有相应复杂的界面。值得花些时间熟悉以下屏幕截图中突出显示的各种 UI 组件。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_13_0.png)

图 8: Xcode IDE 的主要组件

如您所见，Xcode 界面分为三个主要窗口：项目导航器（蓝色）、编辑器/工作区（黄色）和实用工具区（紫色）。导航器让您选择文件、查找代码中断并调试程序。编辑器是您完成大部分工作的地方——您在其中编辑代码，对于图形应用程序，您在其中设计用户界面并控制应用程序的流程。但是，同样，对于《Objective-C 精要》，我们不需要任何界面编辑工具。最后，实用工具区让您为所选组件定义选项（例如，与特定文件关联的构建目标）。

您可以使用右上角的视图选择器（绿色）控制哪些窗口可见；但是，无法隐藏工作区。单击视图选择器中的中心按钮将显示一个输出窗口，我们可以在其中查看应用程序的日志数据。

## 编辑文件

我们的命令行模板附带一个 Objective-C 文件，main.m。.m 扩展名用于仅包含 Objective-C 代码的文件，而 .mm 扩展名用于包含 Objective-C 和 C、Objective-C 和 C++ 或三者组合的文件。要编辑 main.m，请在导航器面板中选择它，您应该会在编辑器窗口中看到以下代码：

```
//
// main.m
// HelloObjectiveC
//
// Created by Ryan Hodson on 8/21/12.
// Copyright (c) 2012 __MyCompanyName__. All rights reserved.
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[])
{
    @autoreleasepool {
        // Insert code here...
        NSLog(@"Hello, World!");
    }
    return 0;
}
```

下一章将对这段代码进行深入解释，但目前，唯一重要的是 NSLog() 函数，它将字符串输出到控制台。还要注意，Objective-C 字符串前面带有 @ 符号（大多数仅限于 Objective-C 的构造也是如此），并且必须用双引号括起来。

## 编译代码

## 包含的代码示例：HelloObjectiveC

要编译此代码并运行生成的可执行文件，只需单击 IDE 左上角的 Run 按钮。或者，您可以在主菜单栏中选择 Product > Run，或使用 Cmd+R 键盘快捷键。这应该会在屏幕底部打开输出面板，显示 "Hello, World!" 消息：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_15_0.png)

图 9: HelloObjectiveC 日志输出

## 总结

这就是安装 Xcode IDE 并使用它创建和编译 Objective-C 项目的基础知识。我们没有进行任何编码，但希望您对 Xcode 界面感到更加自如，并且至少能够浏览项目的文件。在下一章中，我们将开始实际编写 Objective-C 代码，定义类、实例化对象并向它们发送消息。

# 第 1 章 Hello, Objective-C

本章旨在帮助您适应 Objective-C 编程风格。本章结束时，您将能够实例化对象、创建和调用方法以及声明属性。请记住，目标是对 Objective-C 的主要面向对象方面进行非常简要的概述，而不是对每个组件进行详细描述。后续章节将填补本章中省略的许多概念细节。

## 创建类

包含的代码示例：HelloObjectiveC With Class

让我们直接开始创建一个新的 Objective-C 文件。在 Xcode IDE 中，导航到 File > New > File... 或使用 Cmd+N 快捷键向项目添加文件。下一个对话框让您选择要创建的文件类型。在 Cocoa Touch 类别下，选择 Objective-C 类。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_16_0.png)

图 10: Objective-C 类图标

您将有机会为新类指定一个名称。让我们将我们的类命名为 Person。对于父类，请使用 NSObject，它是所有 Objective-C 类继承的顶级对象。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_16_1.png)

图 11: 定义新的 Person 类

单击 Next 将打开文件浏览器，要求您为类输入 Group，以及 Target。使用默认 Group，应该是 HelloObjectiveC。Groups 是 Xcode 特有的机制，用于对类似文件进行分组，但它们不是在文件级别实现的。无论我们的新类属于哪个组，它都将出现在与其余项目文件相同的文件夹中。对于 Targets，请确保选择了 HelloObjectiveC。这确保每当我们构建 HelloObjectiveC 目标时，都会编译新类。




![](img/4d54a0ce1dc13f2878faf89244b43ccd_17_0.png)

### 图 12：为新类选择构建目标

最后，单击 **创建** 来创建类。在 Xcode 文件导航器中，你现在应该能找到两个新类：**Person.h** 和 **Person.m**。就像 C 编程语言一样，Objective-C 使用 **.h** 作为头文件的扩展名，头文件包含特定函数或类的接口——这与 C# 接口不同，在 Objective-C 中它被称为 **协议**。**.m** 文件是 **Person** 类的相应实现。

将类的接口与其实现分离，可以向第三方对象隐藏实现细节。需要与该类交互的其他文件导入 **头文件**——绝不是实现文件。这提供了调用方法和访问属性所需的抽象定义，同时与类的实现完全独立。

## 类的组成部分

在项目导航器中，选择 **Person.h** 在编辑器面板中打开它。你应该看到以下 Objective-C 代码：

```objectivec
#import <Foundation/Foundation.h>

@interface Person : NSObject

@end
```

**#import** 指令在当前上下文中包含另一个文件。包含头文件可以让我们访问其定义的所有类和函数。在此示例中，我们包含了 Foundation 框架。Foundation 框架定义了 Objective-C 语言的基本构造——例如字符串、数组、字典等——因此它几乎是每个 Objective-C 程序的必要组成部分。

**@interface** 指令开始一个类的接口。接下来是类名 **Person**，后跟冒号和父类 **NSObject**。如前所述，**NSObject** 是 Objective-C 中的顶级对象。它包含创建和销毁实例所需的方法，以及所有对象共享的一些其他有用功能。

任何方法或属性都将在 **@end** 指令之前声明，但目前，**Person.h** 是一个空接口。我们稍后会更改这一点，但首先让我们快速查看一下实现文件 **Person.m**：

```objectivec
#import "Person.h"

@implementation Person

@end
```

这与头文件非常相似，但它包含了 **Person.h** 头文件。实现文件 _必须_ 包含其关联的头文件，否则它们将无法找到正在尝试实现的类。

还要注意，这个 #**import** 指令使用引号而不是尖括号。引号应用于导入 _本地_ 头文件，而尖括号表示 _全局_ 头文件。全局头文件位于项目之外，并在构建过程中链接到编译器。Apple 的标准框架始终包含在尖括号中，而你的项目文件应使用引号导入。

当然，.m 文件使用 @**implementation** 指令而不是 @**interface**。请注意，你 _不必_ 在这里指定父类，因为此信息已包含在头文件中。

## 定义方法

接下来，我们将向 **Person** 类添加一个方法声明。请记住这是一个两步过程：首先我们需要将其添加到接口，然后再添加到实现。因此，将 **Person.h** 更改为以下内容：

```objectivec
#import <Foundation/Foundation.h>

@interface Person : NSObject

- (void)sayHello;

@end
```

如你所见，实例方法以连字符开头，后跟括号中的返回类型（**void**），然后是方法名和分号。现在我们已将其放在接口中，切换到 **Person.m** 以定义实现。请注意，Xcode 在 @**implementation** 行旁边添加了一个小黄色三角形。如果你单击它，你会找到一条警告消息，显示 _实现不完整_。这是 Xcode 众多调试功能之一。让我们通过将 **Person.m** 更改为以下内容来修复该问题：

```objectivec
#import "Person.h"

@implementation Person

- (void)sayHello {
    NSLog(@"Hello, my name is HAL.");
}
@end
```

与接口声明一样，实例方法的实现以连字符、返回类型和函数名开头。实现本身在方法名后的花括号中定义，就像 C# 方法一样。对于 `sayHello`，我们只是使用 `NSLog()` 向控制台输出一条消息。

在你输入时，Xcode 会显示一些自动完成选项，并且它还应该为你关闭了花括号。这些行为可以通过在菜单栏中导航到 **Xcode > 偏好设置...** 并单击 **文本编辑** 图标来更改。

## 实例化对象

让我们尝试实例化我们的 `Person` 类并调用我们的新 `sayHello` 方法。请记住，像任何 C 程序一样，main() 是我们 `HelloObjectiveC` 应用程序的入口点。因此，回到 `main.m`，更改 `NSLog(@"`

```objectivec
#import <Foundation/Foundation.h>
#import "Person.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *somePerson = [[Person alloc] init];
    }
    return 0;
}
```

`Person *somePerson` 表达式声明了一个名为 `somePerson` 的变量，并告诉编译器它将保存 `Person` 类的一个实例。变量名旁边的星号表示它是一个 **指针**，这是在 Objective-C 中引用对象的最常见方式。我们将在后面更详细地讨论指针。

接下来，`[[Person alloc] init]` 代码创建 `Person` 类的一个新实例。方括号表示法可能需要一些时间来适应，但在概念上，它与 C# 和其他 Simula 风格语言中用于方法调用的括号相同。前面的代码示例在 C# 中等效于以下内容：

```
Person somePerson = new Person();
somePerson.init();
```

`[Person alloc]` 调用为新实例分配所需的内存，而 `init` 调用用于执行任何类型的自定义初始化代码。请注意，Objective-C 中没有像 C# 或 C++ 那样的“构造方法”——你必须手动调用 init 方法（或其某个变体）来设置对象。因此，Objective-C 中几乎所有的对象创建都是一个两步过程：分配，然后初始化。你将在 Objective-C 程序中经常看到这种模式。

## 调用方法

现在我们有了一个可用的对象，可以调用我们的 sayHello 方法。请注意，Objective-C 中的正确术语是“发送消息”，而不是“调用方法”，但就我们的目的而言，我们可以将它们视为同义。将以下行添加到 `main.m`：

```
[somePerson sayHello];
```

就像前面示例中的 alloc/init 方法一样，自定义方法调用使用方括号。同样，这与在 C# 中执行 somePerson.sayHello() 相同。运行你的程序应该在 Xcode 输出面板中显示 Hello, my name is HAL.：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_20_0.png)

图 13：sayHello 方法生成的输出

## 添加方法参数

除了方括号之外，Objective-C 的方法命名约定是来自 C#、C++、Java、Python 或几乎任何其他非 Smalltalk 语言的开发人员面临的最大调整之一。Objective-C 方法名称的设计旨在尽可能具有描述性。其理念是以一种方式定义方法，即大声读出来就能告诉你它做什么。

作为示例，让我们向我们的 sayHello 方法添加一个 name 参数。首先，我们需要在头文件 (Person.h) 中更新方法声明：

```
- (void)sayHelloToName:(NSString *)aName;
```

添加参数实际上改变了函数的名称——参数不像在 C# 中（例如 sayHello(name)）那样是一个独立实体。(NSString *) 部分定义了参数的数据类型，而 aName 是实现代码中可以访问的实际变量，我们现在将定义它。将 Person.m 中的 sayHello 更改为以下代码示例。当你开始输入时，Xcode 应该会自动完成新方法名。

```objectivec
- (void)sayHelloToName:(NSString *)aName { NSLog(@"Hello %@, my name is HAL.", aName); }
```



```
}
```

这个新的 `NSLog()` 配置使用格式字符串将 `aName` 参数添加到输出中。我们将在下一章详细介绍 `NSLog()`，但目前你只需要知道它会将格式字符串中的 `%@` 替换为 `aName`。这大致相当于 C# 中的 `String.Format()`。

将参数命名为 `aName` 与 `sayHelloToName` 看起来可能有些冗余，但当你阅读方法调用方式时，它更有意义。在 `main.m` 中，将 `sayHello` 调用更改为：

```
[somePerson sayHelloToName:@"Bill"];
```

现在，你应该能够运行程序并在输出面板中看到 `Hello Bill, my name is HAL.`。如你所见，Objective-C 方法名称虽然冗长，但非常有信息量。与 C# 风格的 `sayHello(name)` 调用不同，Objective-C 使你很难意外地将错误值传递给方法。当然，代价是方法名称很长，但这就是 Xcode 提供如此便捷的自动完成功能的原因。在本书中，我们将看到更多冗长（且更实用）的 Objective-C 方法名称示例。

## 定义属性

### 包含的代码示例：使用属性

与任何面向对象语言一样，Objective-C 方法是操作对象内部状态的手段。这种状态通常表示为附加到对象的一组属性。例如，我们可以向 `Person` 接口添加一个 `name` 属性来动态存储每个实例的名称：

```
@property (copy) NSString *name;
```

`@property` 声明开始一个新属性，`(copy)` 元组指定属性的行为，而 `NSString *name` 定义一个名为 `name` 且保存字符串值的属性。通常，属性声明放在方法声明之前，但只要它位于 `Person.h` 的 `@interface` 和 `@end` 之间，就没问题。

使用 `@property` 而不是私有属性，可以让你在实现文件中访问 `@synthesize` 指令。它允许你自动为关联属性创建访问器方法。例如，在 `Person.m` 中，添加以下内容（同样，属性实现通常放在方法实现之前）：

```
@synthesize name = _name;
```

`@synthesize` 是一个便捷指令，告诉编译器为属性生成 getter 和 setter 方法。等号后面的部分用作属性的实例变量（即私有成员），这意味着我们可以在 `Person.m` 内部使用 `_name` 来访问 `name` 属性。例如，尝试将 `sayHelloToName` 方法更改为：

```
- (void)sayHelloToName:(NSString *)aName {
    NSLog(@"Hello %@, my name is %@.", aName, _name);
}
```

默认情况下，getter 方法名称与属性名称相同，setter 方法名称是在大写属性名称前加上 `set`。因此，我们可以通过将 `main.m` 更改为以下内容来动态设置 `Person` 对象的名称：

```
Person *somePerson = [[Person alloc] init];
[somePerson setName:@"HAL 9000"];
[somePerson sayHelloToName:@"Bill"];
```

运行程序现在应该会输出 Hello Bill, my name is HAL 9000。

## 总结

本章介绍了 Objective-C 类的基本组件。我们学习了如何将类分为接口（.h）和实现文件（.m）、实例化对象、定义和调用方法以及声明属性。希望你现在对 Objective-C 的方括号表示法和其他语法特性感到更加自在。

请记住，本章旨在快速介绍 Objective-C 的 OOP 构造，而不是对每个组件进行深入讨论。在即将到来的章节中，我们将更详细地探讨数据类型、属性声明、方法定义以及 Objective-C 程序的常见设计模式。

# 第 2 章 数据类型

Objective-C 有两类数据类型。首先，请记住 Objective-C 是 C 的超集，因此你可以使用所有原生 C 数据类型，如 char、int、float 等。Objective-C 还定义了一些自己的低级类型，包括布尔类型。我们将所有这些称为“原始数据类型”。

其次，Objective-C 提供了几种高级数据结构，如字符串、数组、字典和日期。这些高级数据类型作为 Objective-C 对象实现，因此你会看到前一章中许多相同的面向对象构造。由于这些都在 Foundation 框架中定义，我们将它们称为“基础数据结构”。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_23_0.png)

本章涵盖原始数据类型和最重要的基础数据结构。到本章结束时，你应该能牢固掌握 Objective-C 程序中可能需要的每种数据结构。

## 显示值

除了数据类型，我们还将在本章中学习更多关于 NSLog() 字符串格式化的内容。这将使我们能够在 Xcode 控制台中显示各种变量，这是调试应用程序不可或缺的技能。

如前一章所示，NSLog() 可以使用格式字符串调用。在格式字符串中，你使用 % 符号来指定占位符值，NSLog() 会用作为额外参数传递的值来填充它们。例如，以下代码中的 %@ 会被 aName 变量替换：

```
NSLog(@"Hello %@, my name is HAL.", aName);
```

%@ 用作对象的占位符（Objective-C 字符串作为对象实现），但原始数据类型使用它们自己的格式说明符，将在各自的章节中介绍。

## 原始数据类型

本章前半部分介绍原生 Objective-C 数据类型，并讨论如何使用 `NSLog()` 格式字符串显示它们。本节中介绍的数据类型大小取决于系统——真正了解数据类型大小的唯一方法是使用 `sizeof()` 函数。例如，你可以使用以下代码检查 `char` 的大小：

```
NSLog(@"%lu", sizeof(char));
```

这应该输出 1，这意味着 `char` 占用 1 字节内存。`%lu` 占位符用于无符号长整数（稍后将更详细讨论），这是 `sizeof()` 的返回类型。即将到来的章节将讨论 Objective-C 数据类型的最常见大小，但请记住，这可能与你的系统不同。

## 布尔值

Objective-C 程序使用 `BOOL` 数据类型来存储布尔值。Objective-C 还定义了自己的 true 和 false 关键字，分别是 `YES` 和 `NO`。要通过 `NSLog()` 显示 `BOOL` 值，请在格式字符串中使用 `%i`：

```
BOOL isHuman = NO;
NSLog(@"It's alive: %i", isHuman);
```

`%i` 说明符用于显示整数，因此这应该输出 `It's alive: 0`。

从技术上讲，`BOOL` 是 `signed char` 类型的宏（将在下一节讨论）。这意味着 `BOOL` 变量可以存储比 `YES` 和 `NO` 更多的值，它们实际上分别是 `1` 和 `0` 的宏。但是，大多数开发者永远不会使用这个额外功能，因为它可能是条件语句中令人沮丧的错误来源：

```
BOOL isHuman = 127;
if (isHuman) {
    // This will execute.
    NSLog(@"isHuman is TRUE");
}
if (isHuman == YES) {
    // But this *won't* execute.
    NSLog(@"isHuman is YES");
}
```

任何大于 `0` 的值都将求值为 true，因此第一个条件将执行，但第二个不会执行，因为 `127 != 1`。取决于你如何使用 `BOOL` 变量，这种区别可能是可取的，也可能不是。

## 字符

Objective-C 使用与 ANSI C 相同的 `char` 数据类型。它表示一个单字节有符号整数，可用于存储 -128 到 127 之间的值或 ASCII 字符。要将 `char` 显示为整数，只需使用前一个代码示例中介绍的通用 `%i` 说明符。要将其格式化为 ASCII 字符，请使用 `%c`：

```
char letter = 'z';
NSLog(@"The ASCII letter %c is actually the number %i", letter, letter);
```

与所有整数数据类型一样，可以分配一个 _无符号 char_，它可以记录 0 到 255 之间的值。不要使用 `%i` 说明符，而应使用 `%u` 作为无符号整数的占位符：

```
unsigned char tinyInt = 255;
NSLog(@"The unsigned char is: %u", tinyInt);
```

## 短整数

短整数是 2 字节有符号整数，应用于 -32768 到 32767 之间的值。要使用 `NSLog()` 显示它们，请使用 `%hi` 说明符（`h` 是前两个代码示例中相同 `%i` 的“修饰符”）。例如：

```
short int littleInt = 27000;
NSLog(@"The short int is: %hi", littleInt);
```

无符号短整数可以与无符号字符以相同方式创建，最多可容纳 65535。同样，`%hu` 中的 `u` 与用于通用无符号整数的 `%u` 中的 `u` 相同：

```
unsigned short int uLittleInt = 42000;
NSLog(@"The unsigned short integer is: %hu", uLittleInt);
```

## “普通”整数

接下来是 `int`，在大多数系统上它是 4 字节整数。同样，请记住数据类型大小取决于系统——确切知道数据类型有多大的唯一方法是使用 `sizeof()` 函数：

```
NSLog(@"%lu", sizeof(int));
```

如果你的 `int` 类型确实是 4 字节，它可以容纳 -2147483648 到 2147483647 之间的值。

```
int normalInt = 1234567890;
```



NSLog(@"The normal integer is: %i", normalInt);

这也意味着无符号版本可以记录 0–4294967295。

## 长整数

如果 `int` 不足以满足您的需求，可以升级到 `long int` 数据类型，在大多数现代系统中占用 8 字节。这足以表示 -9223372036854775808 到 9223372036854775807 之间的值。长整数可以通过在 `%i` 或 `%u` 说明符前加上字母 `l` 来通过 `NSLog()` 显示，如下面的代码所示：

```c
long int bigInt = 9223372036854775807;
NSLog(@"The big integer is: %li", bigInt);

unsigned long int uBigInt = 18446744073709551615;
NSLog(@"The even bigger integer is: %lu", uBigInt);
```

18446744073709551615 是无符号版本的最大值，希望这是您需要存储的最大整数。

拥有如此多整数数据类型的背后理念，是让开发者能够在程序的内存占用与数值容量之间取得平衡。

## 浮点数

Objective-C 程序可以使用 `float` 类型来表示 4 字节浮点数。字面量应加上 `f` 后缀，以将值标记为单精度而非 `double`（将在下一节讨论）。使用 `%f` 说明符通过 `NSLog()` 输出浮点数：

```c
float someRealNumber = 0.42f;
NSLog(@"The floating-point number is: %f", someRealNumber);
```

您还可以在 `f` 前加上小数来指定浮点数本身的输出格式。例如，`%.3f` 将显示小数点后 3 位数字，并填充结果使总共有 5 位（在列出数值时对齐小数点很有用）。

虽然浮点数的范围远大于其定点数对应物，但请记住它们本质上 _不精确_。比较浮点数值时必须谨慎考虑，绝不应将其用于记录精度敏感的数据（例如，金钱）。在 Objective-C 中表示定点数值，请参阅 Foundation 数据结构部分中的 `NSDecimalNumber`。

## 双精度浮点数

`double` 数据类型是双精度浮点数。在大多数情况下，您可以将其视为 `float` 的更精确版本。您可以使用相同的 `%f` 说明符在 `NSLog()` 中显示双精度数，但不需要在字面量后追加 `f`：

```c
double anotherRealNumber = 0.42;
NSLog(@"The floating-point number is: %5.3f", anotherRealNumber);
```

## 结构体

Objective-C 还提供对 C 结构体的访问，可用于定义自定义数据结构。例如，如果您正在开发图形程序并与许多二维点交互，将它们封装在自定义类型中非常方便：

```c
typedef struct {
    float x;
    float y;
} Point2D;
```

**typedef** 关键字告诉编译器我们正在定义新数据类型，**struct** 创建实际的数据结构，其中包含变量 **x** 和 **y**，最后，**Point2D** 是新数据类型的名称。声明此 **struct** 后，您可以像使用任何内置类型一样使用 **Point2D**。例如，以下代码片段创建点 **(10.0, 0.5)** 并使用现有的 **NSLog()** 格式说明符将其显示出来。

```c
Point2D p1 = {10.0f, 0.5f};
NSLog(@"The point is at: (%.1f, %.1f)", p1.x, p1.y);
```

**{10.0f, 0.5f}** 表示法称为复合字面量，可用于初始化 **struct**。初始化后，您还可以使用 **=** 运算符为 **struct** 的属性赋新值。

```c
p1.x = -2.5f;
p1.y = 2.5f;
```

结构体对性能密集型应用很重要，但有时与高级 Foundation 数据结构集成起来比较困难。除非您在开发 3D 图形或其他 CPU 密集型应用，否则通常最好将自定义数据结构存储在完整的类中，而不是 **struct** 中。

## 数组

虽然 Objective-C 提供了其自身的面向对象数组数据类型，但它仍可让您访问 ANSI C 指定的低级数组。C 数组是在声明时分配的连续内存块，且所有元素必须为相同类型。与 C# 数组不同，这意味着您需要在声明时定义数组长度，且初始化后不能将另一个数组赋给它。

由于程序无法自动确定数组中有多少个元素，因此没有方便的 `NSLog()` 格式说明符来显示原生数组。相反，我们只能手动遍历每个元素并分别调用 `NSLog()`。例如，以下代码创建并显示一个包含 5 个整数的数组：

```c
int someValues[5] = {15, 32, 49, 90, 14};
for (int i = 0; i < 5; i++) {
    NSLog(@"The value at index %i is: %i", i, someValues[i]);
}
```

如您所见，C 数组很像原子变量，只不过您需要在方括号中提供其长度（[5]）。它们可以使用与结构体相同的复合字面量语法进行初始化，但所有值必须为相同类型。可以通过在方括号中传递项目编号来访问单个元素，这在大多数编程语言中都很常见。此外，您可以通过指针访问元素。

## 指针

指针提供了一种在 C 程序中直接访问内存地址的低级方式。而且，由于 C 数组只是连续的内存块，指针是与数组中的元素交互的自然方式。事实上，持有原生数组的变量实际上是指向数组中第一个元素的指针。

指针通过在变量名前加上星号 (*) 来创建。例如，我们可以使用以下代码为 `someValues` 数组中的第一个元素创建第二个引用：

```c
int someValues[5] = {15, 32, 49, 90, 14};
int *pointer = someValues;
```

`*pointer` 变量不存储 `int` 值，而是 `points` 到包含该值的内存地址。这可以如下可视化：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_28_0.png)

图 15：指向数组第一个元素的指针

要从内存地址中获取底层值，需要使用星号运算符对指针进行 **解引用**，如下所示：

```c
NSLog(@"The first value is: %i", *pointer);
```

这应该在您的输出面板中显示 **15**，因为这是 `pointer` 变量所指向的内存地址中存储的值。到目前为止，这只是访问普通（非指针）int 变量的一种非常令人困惑的方式。但是，当您开始使用 `++` 和 `--` 运算符移动指针时，事情会变得有趣得多。例如，我们可以按以下方式将指针递增到下一个内存地址：

```c
pointer++;
NSLog(@"The next value is: %i", *pointer);
```

由于数组是连续的内存块，指针现在将停留在数组第二个元素的地址上。因此，NSLog() 调用应显示 32 而不是 15。这可以如下可视化：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_29_0.png)

图 16：将指针递增到数组第二个元素

指针提供了一种遍历数组的替代方法。您不必通过方括号访问项目（例如，someValues[i]），只需递增指针并对其解引用即可获取下一个值：

```c
for (int i=0; i<5; i++) {
	pointer++;
	NSLog(@"The value at index %i is: %i", i, *pointer);
}
```

指针在高性能应用中有无数用途，但实际上，除非您在构建对速度极其在意的数据密集型应用，否则您可能不需要在原生数组中使用指针。

然而，指针对 Objective-C 程序仍然非常重要，因为每个对象都是通过指针引用的。这就是即将到来的 Foundation 数据结构部分中的所有数据结构都声明为指针的原因（例如，NSNumber *someNumber，而不是 NSNumber someNumber）。

## Void

void 类型表示值的缺失。void 不用于对变量进行类型声明，而是用于不返回值的函数和方法。例如，上一章中的 sayHello 方法未返回任何内容，因此使用 void 数据类型定义：

```
- (void)sayHello;
```




## nil 和 NULL

nil 和 NULL 关键字都用于表示空指针。这对于明确说明变量不包含任何内容很有用，而不是将其留作指向其最近内存地址的指针。

但是，两者之间存在严格的区别。nil 常量只应用作 Objective-C 对象的空值——它不应用于本机 C 风格指针（例如，int *somePointer）。NULL 可用于原始指针或 Objective-C 对象指针，不过 nil 是首选。

## 原始数据类型摘要

本章前半部分介绍了 Objective-C 程序员可用的原始数据类型。我们还简要了解了指针以及 nil 和 NULL 关键字。

重要的是要记住，变量中存储的值与其解释方式完全独立。unsigned ints 可以解释为 signed ints，而无需以任何方式更改变量。这就是为什么确保在 NSLog() 中使用正确的格式字符串非常重要。否则，你会纳闷为什么你的 unsigned 变量看起来像是在存储负数。正如我们在下一节中将看到的，这在面向对象的数据类型中不是那么大的问题。

本章剩余部分侧重于 Foundation 框架，该框架定义了所有 Objective-C 开发者都应该熟悉的几种面向对象的数据结构。

## Foundation 数据结构

原始数据类型对任何 Objective-C 程序都至关重要，但在如此低级别上工作通常很乏味。Foundation 框架将这些本机类型抽象为高级、面向对象的工具，让你专注于应用程序的工作方式，而不是如何存储数据。

以下数据结构在大多数高级编程语言中都很常见，但由于它是 Objective-C，它们具有用于操作所包含数据的独特方法名称。本节的目的是向你介绍 Foundation 框架中定义的核心类的最重要方面，而不是提供全面的 API 参考。如果你在寻找后者，请访问 Foundation Framework Reference。

## NSNumber

NSNumber 是数值类型（即 BOOL、char、short、int、long、float 和 double）的通用容器。它让你可以获取本章前面讨论的一种原始类型，并以面向对象的方式与之交互。这称为装箱，是 Objective-C 与 C 和 C++ 库交互的重要工具。

NSNumber 提供了几个方便的方法来在原始值之间进行转换。例如，你可以使用以下代码将整数存储在 NSNumber 中：

```
int someInteger = -27;
NSNumber *someNumber = [NSNumber numberWithInt:someInteger];
```

同样，可以使用 numberWithFloat: 创建浮点数，使用 numberWithDouble: 创建双精度浮点数，使用 numberWithBool: 创建 BOOL 等。可以使用相应的访问器方法访问记录的值：

```
NSLog(@"The stored number is: %i", [someNumber intValue]);
```

其他原始类型的访问器遵循相同的模式：floatValue、doubleValue、boolValue 等。

请记住，%@ 说明符用作对象的占位符。Foundation 框架中的大多数类都定义了自己的显示格式。NSNumber 将简单地显示其存储的值，因此以下格式字符串将输出与前面的代码片段完全相同的内容。不必弄清楚使用哪个说明符是使用 NSNumber 的便利优势之一。

```
NSLog(@"The stored number is: %@", someNumber);
```

请注意，NSNumber 是不可变类型，因此如果需要更改存储的值，必须创建一个新实例。这可能看起来像是很多开销，但与 Objective-C 程序中发生的其他一切相比，它实际上并不是什么大的性能损失。当然，如果这成为问题，你可以随时回退到本机 C 原始类型。

NSNumber 的另一个优势是能够将变量设置为 nil 以指示空值。无法对原始数值这样做。

## NSDecimalNumber

NSDecimalNumber 类是 Objective-C 的定点类。它可以表示比 float 或 double 更精确的数字，因此是表示货币或其他精度敏感数据的首选方式。创建 NSDecimalNumber 最简单的方法是使用 decimalNumberWithString: 方法，如下所示：

```
NSDecimalNumber *subtotal = [NSDecimalNumber
decimalNumberWithString:@"10.99"];
```

由于 NSDecimalNumber 使用比浮点数更精确的算术算法，因此不能使用标准 +、-、* 或 / 运算符。相反，NSDecimalNumber 为所有这些操作提供了自己的方法：

- decimalNumberByAdding:(NSDecimalNumber *)aNumber
- decimalNumberBySubtracting:(NSDecimalNumber *)aNumber
- decimalNumberByMultiplyingBy:(NSDecimalNumber *)aNumber
- decimalNumberByDividingBy:(NSDecimalNumber *)aNumber

与 NSNumber 类似，NSDecimalNumber 是不可变类型，因此所有这些方法都返回 NSDecimalNumber 的新实例。例如，下一个代码片段将产品价格乘以折扣百分比：

```objective-c
NSDecimalNumber *subtotal = [NSDecimalNumber
                             decimalNumberWithString:@"10.99"];
NSDecimalNumber *discount = [NSDecimalNumber
                             decimalNumberWithString:@".25"];
NSDecimalNumber *total = [subtotal decimalNumberByMultiplyingBy:discount];
NSLog(@"The product costs: %@", total);
```

但是，如果你运行此代码示例，会注意到它在小数点后输出了几位额外的数字。幸运的是，NSDecimalNumber 提供了配置其舍入行为的详细选项。这是使用 NSDecimalNumber 而非原始 float 或 double 数据类型的主要原因。要定义舍入行为，请使用所需参数创建 NSDecimalNumberHandler 的实例，然后通过 withBehavior 参数将其传递给 NSDecimalNumber 的算术操作。以下配置适用于处理货币：

```objective-c
NSDecimalNumberHandler *roundup = [NSDecimalNumberHandler
                                   decimalNumberHandlerWithRoundingMode:NSRoundUp
                                   scale:2
                                   raiseOnExactness:NO
                                   raiseOnOverflow:NO
                                   raiseOnUnderflow:NO
                                   raiseOnDivideByZero:YES];
NSDecimalNumber *roundedTotal = [subtotal
                                 decimalNumberByMultiplyingBy:discount
                                 withBehavior:roundup];
NSLog(@"The product costs: %@", roundedTotal);
```

NSRoundUp 参数告诉 NSDecimalNumber 操作向上舍入（其他选项为 NSRoundPlain、NSRoundDown 和 NSRoundBankers）。接下来，scale 参数定义小数点后的最大位数（注意，负值将开始删除小数点左侧的有效数字）。其余参数定义 NSDecimalNumber 操作的异常处理行为。在此示例中，我们告诉它忽略可能出错的一切，除非我们尝试除以零。这些参数共同确保我们的货币值始终有两位小数，并且始终向上舍入。

通常，NSDecimalNumber 的实例仅用于与其他 NSDecimalNumber 对象交互，但你可能偶尔需要将其转换为另一种数据类型：

```objective-c
double totalAsDouble = [roundedTotal doubleValue];
NSString *totalAsString = [roundedTotal stringValue];
```

stringValue 方法对于将值导出到数据库或其他持久存储特别有用（除非你真的不关心精度损失，否则不应将 NSDecimalNumber 存储为 double）。还值得一提的是，Core Data 框架确实为 NSDecimalNumber 提供了原生存储机制，但这超出了本书的范围。

## NSString

NSString 是绝大多数 Objective-C 程序使用的不可变字符串类。我们在 Hello, Objective-C 章节中已经见过它的实际应用，但让我们更仔细地看看它的一些方法。本质上，NSString 是一个代表字符的整数 C 数组的增强版。它的两个最基本的方法是：

- -(NSUInteger)length – 返回字符串中的字符数。
- -(unichar)characterAtIndex:(NSUInteger)theIndex – 返回 theIndex 处的字符。

这两个方法使遍历字符串中的单个字符成为可能。例如：

```
NSString *quote = @"Open the pod bay doors, HAL.";
for (int i=0; i<[quote length]; i++) {
    NSLog(@"%c", [quote characterAtIndex:i]);
}
```

然而，NSString 的真正威力在于其高级功能。以下列表描述了一些最常见的方法，但请记住，此列表远未完整。

- +(id)stringWithFormat:(NSString *)format ... – 使用与 NSLog() 相同的占位符格式创建字符串。
- -(NSString *)stringByAppendingString:(NSString *)aString – 将字符串追加到接收对象。
- -(NSString *)stringByAppendingFormat:(NSString *)format ... – 使用与 NSLog() 相同的占位符格式追加字符串。
- -(NSString *)lowercaseString – 返回接收字符串的小写形式。
- -(NSString *)substringWithRange:(NSRange)aRange – 返回位于 aRange 中的子字符串（有关用法，请参见以下示例）。
- -(NSRange)rangeOfString:(NSString *)aString – 在接收字符串中搜索 aString，并将结果的位置和长度作为 NSRange 返回（有关用法，请参见以下示例）。





- -(NSString *)stringByReplacingOccurrencesOfString:(NSString *)target withString:(NSString *)replacement – 将所有 target 的出现替换为 replacement。

这是最后一个方法的一个好例子，说明了 Objective-C 方法名称的冗长特性如何使程序具有自文档特性。它输入起来很长，但没有人会误解你试图用这个方法完成什么。以下示例演示了其中一些高级方法，并向你展示如何使用 NSRange，它是一个包含 location 和 length 字段的结构体。NSMakeRange() 是由 Foundation 框架定义的便捷函数，用于创建 NSRange。

```
NSString *quote = @"Open the pod bay doors, HAL.";
NSRange range = NSMakeRange(4, 18);
NSString *partialQuote = [quote substringWithRange:range];
NSLog(@"%@", partialQuote);

NSString *target = @"HAL";
NSRange result = [quote rangeOfString:target];
NSLog(@"Found %@ at index %lu. It’s %lu characters long.",
	target, result.location, result.length);
```

NSString 还具有直接读写文件内容的能力，但我们将把这留到本系列的第二本书 iOS Succinctly 中再讲。

## NSMutableString

你大概已经能猜到，NSMutableString 是 NSString 的可变对照体。可变字符串是指允许你更改单个字符而无需生成全新字符串的字符串。如果你要对字符串进行许多小的更改，使用可变字符串更高效，因为它会就地更改字符。另一方面，不可变字符串则需要为每个更改分配一个新字符串。

NSMutableString 是作为 NSString 的子类实现的，因此你可以使用所有 NSString 方法，此外还增加了一些用于就地操作字符数组的新方法：

- -(void)appendString:(NSString *)aString – 将 aString 追加到接收字符串的末尾。
- -(void)appendFormat:(NSString *)format ... – 使用与 NSLog() 相同的占位符格式追加字符串。
- -(void)insertString:(NSString *)aString atIndex:(NSUInteger)anIndex – 将字符串插入到指定索引处。
- -(void)deleteCharactersInRange:(NSRange)aRange – 从接收字符串中删除字符。
- -(void)replaceCharactersInRange:(NSRange)aRange withString:(NSString *)aString – 使用 aString 替换 aRange 中的字符。

请注意，这些方法的返回类型均为 **void**，而相应的 **NSString** 方法返回 **NSString** 对象。这表明了可变字符串的行为：无需返回任何内容，因为字符是就地操作的。

```
// With immutable strings.
NSString *quote = @"I'm sorry, Dave. I'm afraid I can't do that.";
NSString *newQuote = [quote
    stringByReplacingCharactersInRange:NSMakeRange(11, 4)
    withString:@"Cap'n"];

NSLog(@"%@", newQuote);

// With a mutable string.
NSMutableString *mquote = [NSMutableString stringWithString:quote];
[mquote replaceCharactersInRange:NSMakeRange(11, 4)
    withString:@"Cap'n"];
NSLog(@"%@", mquote);
```

从这个示例可以看出，可变字符串背后的基本工作流与不可变字符串大不相同。可变字符串方法作用 *于对象本身*，因此你可以反复使用同一个变量，即时更改其内容。不可变字符串方法需要多个变量；当然，你可以反复将新字符串赋值给同一个变量，但幕后仍会生成新字符串。

有时很难知道何时使用不可变数据类型而何时使用可变数据类型。可变字符串通常有非常特定的用例（例如，对标记进行操作的语言解析器），因此如果你不确定是否需要它，那大概率是不需要。对于类似前面示例的情况，使用 *不可变* 字符串会更合适。

## NSArray

数组是对象的有序集合，可让你维护和排序数据列表。与 `NSString` 类似，`NSArray` 是不可变的，因此其内容不能在不请求全新数组的情况下更改。以下列表显示了最重要的 `NSArray` 方法。再次说明，这只是一项概览，而非全面概述：

- +(id)arrayWithObjects:(id)firstObject, ... – 通过传入对象列表创建一个新数组。
- -(NSUInteger)count – 返回数组中的元素数量。
- -(id)objectAtIndex:(NSUInteger)anIndex – 返回数组中索引为 anIndex 的元素。
- -(BOOL)containsObject:(id)anObject – 返回 anObject 是否为数组的元素。
- -(NSUInteger)indexOfObject:(id)anObject – 返回 anObject 在数组中首次出现的索引。如果对象不在数组中，则返回 NSNotFound 常量。
- -(NSArray *)sortedArrayUsingFunction:(NSInteger (*)(id, id, void *))compareFunction context:(void *)context – 通过使用用户定义的函数比较对象来对数组进行排序（有关用法，请参见以下第二个示例）。

请注意，所有这些方法都使用泛型对象类型 id 作为参数。因此，NSArray 只能处理对象——它不能与原始数据类型一起使用。像 NSNumber 这样的类的实际功能现在应该更加清晰了：它们便于装箱。也就是说，它们通过将 char、int、float 等封装在面向对象的容器中，使得可以与 NSArray 一起使用。例如，以下代码片段展示了如何使用 NSArray 来管理 float 值列表：

```
NSNumber *n1 = [NSNumber numberWithFloat:22.5f];
NSNumber *n2 = [NSNumber numberWithFloat:8.0f];
NSNumber *n3 = [NSNumber numberWithFloat:-2.9f];
NSNumber *n4 = [NSNumber numberWithFloat:13.1f];
NSArray *numbers = [NSArray arrayWithObjects:n1, n2, n3, n4, nil];
NSLog(@"%@", numbers);
```

与原始 C 数组相比，NSArray 提供了大量高级功能，但当然，这也是有代价的。对于高性能应用程序，装箱可能是一项昂贵的操作。想象一下，一个图形程序使用成千上万个 float 来表示 3-D 空间中的顶点。仅为了 NSArray 兼容性而创建那么多 NSNumber 对象，并不是内存或 CPU 周期的高效利用。在这种情况下，你可能最好坚持使用原生 C 数组并直接处理原始数据类型。

sortedArrayUsingFunction: 方法的签名可能看起来令人生畏，但它实际上是为数组定义自定义排序算法的一种相对简单的方法。首先，你需要定义排序函数：

### 包含的代码示例：ArraySort

```
NSInteger sortFunction(id item1, id item2, void *context) {
    float number1 = [item1 floatValue];
    float number2 = [item2 floatValue];
    if (number1 < number2) {
        return NSOrderedAscending;
    } else if (number1 > number2) {
        return NSOrderedDescending;
    } else {
        return NSOrderedSame;
    }
}
```

这定义了一个非常简单的升序排序，但它演示了排序函数的基本组件。item1 和 item2 参数是当前正在比较的两个项目。由于值被装箱在 NSNumber 中，我们需要在比较之前提取这些值。然后进行实际比较，当 item1 应该放在 item2 之前时返回 NSOrderedAscending，当它应该放在 item2 之后时返回 NSOrderedDescending，当它们不需要排序时返回 NSOrderedSame。我们可以这样使用此排序函数：

```
int main(int argc, const char * argv[]) {
@autoreleasepool {
NSNumber *n1 = [NSNumber numberWithFloat:22.5f];
NSNumber *n2 = [NSNumber numberWithFloat:8.0f];
NSNumber *n3 = [NSNumber numberWithFloat:-2.9f];
NSNumber *n4 = [NSNumber numberWithFloat:13.1f];
NSArray *numbers = [NSArray arrayWithObjects:n1, n2, n3, n4, nil];
NSLog(@"%@", numbers);
NSArray *sortedNumbers = [numbers
sortedArrayUsingFunction:sortFunction
context:NULL];
NSLog(@"%@", sortedNumbers);
}
return 0;
}
```

第二个 NSLog() 输出应显示从 -2.9 到 22.5 的升序数字。sortedNumbers 是一个全新的数组，numbers 变量保持不变。然而，它们指向 n1、n2、n3 和 n4 的相同实例。

## NSMutableArray

NSMutableArray 是 NSArray 的可变对照体。在数组分配后更改项目是可能的，并且可以按任意数量的元素扩展或缩小数组。虽然不如 NSArray 高效，但能够逐个添加或删除项目的能力使 NSMutableArray 成为 Objective-C 应用程序中常见的数据结构。NSMutableArray 是 NSArray 的子类，因此两者都可以使用上一节中的方法进行创建、访问和排序，但它们还提供了一些用于操作其内容的额外方法：

- +(id)arrayWithCapacity:(NSUInteger)numItems – 创建一个空的可变数组。numItems 参数用作大小提示，因此应大致为你计划存储的初始项目数量。
- -(void)addObject:(id)anObject – 将给定对象添加到现有数组的末尾。
- -(void)insertObject:(id)anObject atIndex:(NSUInteger)anIndex – 将给定对象插入到指定索引处。
- -(void)removeObjectAtIndex:(NSUInteger)anIndex – 删除指定索引处的对象。
- -(void)removeAllObjects – 清空数组。
- -(void)replaceObjectAtIndex:(NSUInteger)anIndex withObject:(id)anObject – 使用 anObject 覆盖 anIndex 处的对象。





- -(void)exchangeObjectAtIndex:(NSUInteger)index1 withObjectAtIndex:(NSUInteger)index2 – 交换数组中两个对象的位置。

注意，这些可变方法中的大部分本质上是“写”方法，而NSArray部分讨论的方法大多是“读”方法。此外，可变排序方法与NSArray相同，只是它们在原地对数组进行排序，而不是生成新数组。这些差异与NSString与NSMutableString非常相似。下面是一个使用NSMutableArray作为队列的简单示例：

```
// Define some people.
NSString *n1 = @"HAL";
NSString *n2 = @"Dave";
NSString *n3 = @"Heywood";

// Initialize an empty queue.
NSMutableArray *queue = [NSMutableArray arrayWithCapacity:4];

// Add to the queue.
[queue addObject:n1];
[queue addObject:n2];
[queue addObject:n3];

// Remove from the queue.
NSLog(@"Removing %@ from queue.", [queue objectAtIndex:0]);
[queue removeObjectAtIndex:0];
NSLog(@"Removing %@ from queue.", [queue objectAtIndex:0]);
[queue removeObjectAtIndex:0];
NSLog(@"Removing %@ from queue.", [queue objectAtIndex:0]);
[queue removeObjectAtIndex:0];
```

## NSSet 和 NSMutableSet

集合也表示一组对象，但与数组不同，它们是无序集合。此外，所有元素都必须是唯一的。如果你不关心元素的顺序，或者想确保集合中没有重复项，应该使用NSSet和NSMutableSet而不是数组。此外，集合针对成员检查进行了优化，因此如果你的代码经常提出诸如“这个对象在这个组中吗？”之类的问题，你肯定应该使用集合而不是数组。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_39_0.png)

图 17：有序数组 vs. 无序集合

数据结构反映了其元素之间的底层关系。前一幅图的数组解释可能是：“Dave负责，然后是Heywood，然后是Frank，最后是HAL”，而集合的解释则更通用：“Dave、Heywood、Frank和HAL都是船员。”

除了顺序之外，集合和数组具有非常相似的功能和API。一些最重要的方法是：

- +(id)setWithObjects:(id)firstObject, ... – 通过传递对象列表创建一个新集合。
- +(id)setWithArray:(NSArray *)anArray – 使用数组的内容创建一个新集合。这是从`NSArray`中删除重复项的简单方法。
- -(NSUInteger)count – 返回集合中成员的数量。
- -(BOOL)containsObject:(id)anObject – 如果指定对象是集合的成员，则返回YES，否则返回NO。`NSArray`确实有一个相同的方法，但`NSSet`版本更高效。
- -(NSArray *)allObjects – 返回一个包含集合所有成员的`NSArray`。

你可以使用Objective-C的快速枚举语法遍历集合的成员，如下面的示例所示。请注意，由于`NSSet`是无序的，无法保证对象在遍历期间出现的顺序：

```
NSSet *crew = [NSSet setWithObjects:@"Dave", @"Heywood", @"Frank", @"HAL", nil];
for (id member in crew) {
    NSLog(@"%@", member);
}
```

Foundation框架还提供了一个名为NSMutableSet的NSSet可变版本。与NSMutableArray一样，你可以在创建可变集合后对其进行修改。这些“写”方法中的一些是：

- -(void)addObject:(id)anObject – 将指定对象添加到集合中。重复成员将被忽略。
- -(void)removeObject:(id)anObject – 从集合中删除指定对象。
- -(void)unionSet:(NSSet *)otherSet – 如果otherSet中的每个项尚未是接收集合的成员，则将其添加到接收集合中。

NSSet的不可变和可变版本都提供了几种其他方法，用于交集和相等性等逻辑操作。有关更多信息，请参阅官方参考文档。

## NSDictionary 和 NSMutableDictionary

字典（也称为关联数组）是键值对的无序关联。可以使用任何对象作为键或值，因此字典可以用于从动态为对象分配角色到将字符串命令映射到函数的任何事情。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_40_0.png)

图 18：无序键值对

与字符串、数组和集合一样，字典也有不可变和可变版本。NSDictionary的一些最常用方法是：

- +(id)dictionaryWithObjectsAndKeys:(id)firstValue, (id)firstKey, ... – 通过将键值对作为参数传递来创建字典。参数列表中的每两个对象定义一对，第一个对象定义值，第二个对象定义键（有关用法，请参见下一个示例）。
- -(NSUInteger)count – 返回字典中的条目数。
- -(id)objectForKey:(id)aKey – 返回与aKey关联的对象（值），如果没有aKey的条目，则返回nil。
- -(NSArray *)allKeys – 返回一个包含字典中所有键的新数组。
- -(NSArray *)allValues – 返回一个包含字典中所有值的新数组。
- -(NSArray *)allKeysForObject:(id)anObject – 返回一个包含与anObject关联的所有键的新数组。请注意，可能有多个键与单个对象关联，因此键必须作为数组返回，而不是单个对象。

NSMutableDictionary的两个核心方法在下面的列表中描述。同样，请注意，这些是NSDictionary相关“读”方法的“写”方法。

- -(void)setObject:(id)anObject forKey:(id<NSCopying>)aKey – 向字典中添加新的键值对。aKey参数必须符合NSCopying协议（有关更多信息，请参阅协议章节）。迄今为止我们讨论的所有对象都符合此协议，因此除非你使用自定义类作为键，否则不需要担心此问题。
- -(void)removeObjectForKey:(id)aKey – 使用aKey作为其键删除条目。

与NSSet一样，字典可以使用快速枚举语法进行遍历，如下所示：

```
NSMutableDictionary *crew = [NSMutableDictionary
dictionaryWithObjectsAndKeys:@"Dave", @"Capt'n",
@"Heywood", @"Scientist",
@"Frank", @"Engineer", nil];
[crew setObject:@"HAL" forKey:@"Crazy Computer"];
[crew removeObjectForKey:@"Engineer"];
for (id role in crew) {
NSLog(@"%@: %@", role, [crew objectForKey:role]);
}
```

这应该在控制台中输出以下内容，尽管项目可能以不同的顺序出现：

```
Scientist: Heywood
Crazy Computer: HAL
Capt'n: Dave
```

## id 数据类型

虽然id从技术上讲不是Foundation框架的一部分，但现在是介绍id类型的合适时机，它是通用对象数据类型。它可以持有任何Objective-C对象的指针，无论其类是什么。这使得可以在单个变量中存储不同种类的对象，为动态编程打开了大门。例如，id允许你将NSNumber、NSDecimalNumber或NSString存储在同一个变量中：

```
id mysteryObject = [NSNumber numberWithInt:5];
NSLog(@"%@", mysteryObject);

mysteryObject = [NSDecimalNumber decimalNumberWithString:@"5.1"];
NSLog(@"%@", mysteryObject);

mysteryObject = @"5.2";
NSLog(@"%@", mysteryObject);
```

请注意，id意味着值将是一个指针，因此变量声明不需要在变量名前加星号。换句话说，变量应始终声明为id mysteryObject，而不是id *mysteryObject。

由于id变量不检查它包含什么类型的对象，程序员有责任确保不会调用对象上未定义的方法或访问属性（例如，当变量包含NSString实例时，不要尝试调用stringValue）。

## Class 数据类型

Objective-C类本身也是对象，可以使用Class类型将其存储在变量中。你可以通过向特定类发送class消息来获取与其关联的类对象。下面的示例展示了如何检索类对象，将其存储在Class变量中，并使用它来确定id变量中存储的是哪种对象：

```
Class targetClass = [NSString class];

id mysteryObject = [NSNumber numberWithInt:5];
NSLog(@"%@", [mysteryObject isKindOfClass:targetClass]);

mysteryObject = [NSDecimalNumber decimalNumberWithString:@"5.1"];
NSLog(@"%@", [mysteryObject isKindOfClass:targetClass]);

mysteryObject = @"5.2";
NSLog(@"%@", [mysteryObject isKindOfClass:targetClass]);
```

Class数据类型为类带来了与id为对象带来的相同的动态功能。

## Foundation 数据结构摘要

本章后半部分介绍的类为几乎每个Objective-C程序奠定了基础。字符串、数组、集合和字典是几乎每种编程语言的核心，拥有如此高级的数据表示接口是生产力的重要方面。我们还了解到Objective-C需要将C原始类型装箱以便与这些Foundation框架类一起使用，这以性能和内存为代价提供了便捷的API。当然，你在Objective-C程序中始终可以自由地使用原始数据类型。





我们还考察了Objective-C应用程序中可用的另外两种面向对象数据类型：id 和 Class。它们共同为组织应用程序打开了广泛的可能性。

# 第 3 章 属性

现在我们已经了解了可用的数据类型，可以讨论如何以高效的方式实际使用它们了。我们在 Hello_Objective-C 章节中学习了如何声明属性，但本章将深入探讨公共属性和实例变量背后的细微差别。首先，我们将快速查看属性和实例变量的基本语法，然后讨论如何使用行为属性来修改访问器方法。

## 声明属性

可以使用 @property 指令在接口中声明属性。作为快速回顾，让我们查看在 Hello_Objective-C 章节中创建的 Person.h 文件：

```
#import <Foundation/Foundation.h>

@interface Person : NSObject

@property (copy) NSString *name;

@end
```

这声明了一个名为 name、类型为 NSString 的属性。(copy) 属性告诉运行时，当有人尝试设置 name 的值时该怎么做。在这种情况下，它会创建值的独立副本，而不是指向现有对象。我们将在下一章 内存管理 中详细讨论这一点。

## 实现属性

在 Hello, Objective-C 中，我们使用 @synthesize 指令自动创建 getter 和 setter 方法。请记住，getter 方法只是属性的名称，而默认的 setter 方法是 setName：

```
#import "Person.h"

@implementation Person

@synthesize name = _name;

@end
```

但是，也可以手动创建访问器方法。手动这样做有助于理解 @property 和 @synthesize 在幕后所做的工作。

### 包含的代码示例：ManualProperty

首先，向 Person 接口添加一个新属性：

```
@property (copy) NSString *name;
@property unsigned int age;
```

请注意，我们将 age 存储为原始数据类型（而不是对象的指针），因此不需要在属性名称前加星号。回到 Person.m 中，显式定义访问器方法：

```
- (unsigned int)age {
    return _age;
}

- (void)setAge:(unsigned int)age {
    _age = age;
}
```

这正是 @synthesize 会为我们做的事情，但现在我们有机会在赋值前验证值。不过，我们缺少一件东西：_age 实例变量。@synthesize 自动创建了一个 _name ivar，使我们可以为 name 属性省略此步骤。

## 实例变量

实例变量（也称为 ivars）是旨在在类内部使用的变量。它们可以在 @interface 或 @implementation 指令后的花括号内声明。例如，在 Person.h 中，将接口声明更改为以下内容：

```
@interface Person {
    unsigned int _age;
}
```

这定义了一个名为 _age 的实例变量，因此该类现在应该可以成功编译。默认情况下，在接口中声明的实例变量是受保护的。等效的 C# 类定义类似于：

```
class Person {
    protected uint _age;
}
```

Objective-C 的作用域修饰符与 C# 相同：私有变量只能由包含类访问，受保护变量可由所有子类访问，公共变量可供其他对象使用。你可以使用 @interface 内部的 @private、@protected 和 @public 指令来定义实例变量的作用域，如以下代码所示：

```
@interface Person : NSObject {
    @private
        NSString *_ssn;
    @protected
        unsigned int _age;
    @public
        NSString *job;
}
```

公共 ivar 实际上有点超出 Objective-C 的规范。带有公共变量的类更像 C 结构体而不是类；不使用通常的消息语法，而是需要使用 -> 指针运算符。例如：

```
Person *frank = [[Person alloc] init];
frank->job = @"Astronaut";
NSLog(@"%@", frank->job);
// NOT: [frank job];
```

但是，在大多数情况下，你会希望使用 @property 声明而不是公共实例变量来隐藏实现细节。此外，由于实例变量在技术上属于实现细节，许多程序员喜欢将所有实例变量保持私有。请记住，在 @implementation 中声明的 ivar 默认是私有的。因此，如果你将 _age 声明移到 Person.m 而不是头文件中：

```
@implementation Person {
    unsigned int _age;
}
```

_age 将被定义域为私有变量。在子类中使用实例变量时请牢记这一点，因为接口声明与实现声明的不同默认值可能会让 Objective-C 新手感到困惑。

## 自定义访问器

关于实例变量就说到这里；让我们回到属性。访问器方法可以使用多个属性声明属性进行自定义（例如，(copy)）。一些最重要的属性如下：

- getter=getterName – 自定义 getter 访问器方法的名称。请记住，默认值只是属性的名称。
- setter=setterName – 自定义 setter 访问器方法的名称。请记住，默认值是 set 加上属性的名称（例如，setName）。
- readonly – 将属性设为只读，这意味着只会合成 getter。默认情况下，属性是读写的。这不能与 setter 属性一起使用。
- nonatomic – 指示访问器方法不需要线程安全。属性默认是原子的，这意味着 Objective-C 将使用锁/保留（将在下一章中描述）从 getter/setter 返回完整值。但是请注意，这并不保证跨线程的数据完整性——仅保证 getter 和 setter 是原子的。如果你不在多线程环境中，非原子属性要快得多。

自定义 getter 名称的常见用例是用于布尔命名约定。许多程序员喜欢在布尔变量名前加上 is 前缀。这可以通过 getter 属性轻松实现：

```
@property (getter=isEmployed) BOOL employed;
```

在类内部，可以使用 employed 变量，但其他对象可以使用 isEmployed 和 setEmployed 访问器与对象交互：

```
Person *frank = [[Person alloc] init];
[frank setName:@"Frank"];
[frank setEmployed:YES];
if ([frank isEmployed]) {
    NSLog(@"Frank is employed");
} else {
    NSLog(@"Frank is unemployed");
}
```

许多其他属性属性与内存管理相关，将在即将到来的章节中讨论。也可以通过用逗号分隔来将多个属性应用于单个属性：

```
@property (getter=isEmployed, readonly) BOOL employed;
```

## 点语法

除了 getter/setter 方法外，还可以使用点表示法访问声明的属性。对于 C# 开发人员来说，这比 Objective-C 的方括号消息语法更熟悉：

```
Person *frank = [[Person alloc] init];
frank.name = @"Frank"; // Same as [frank setName:@"Frank"];
NSLog(@"%@", frank.name); // Same as [frank name];
```

请注意，这只是一种便利——它直接转换为之前描述的 getter/setter 方法。点表示法不能用于实例方法。

## 总结

属性是任何面向对象编程语言的重要组成部分。它们是方法操作的数据。@property 指令是配置属性行为的便捷方式，但它并没有手动创建 getter 和 setter 方法无法实现的功能。

在下一章中，我们将详细了解属性在内存中是如何存储的，以及一些用于控制此行为的新属性属性。之后，我们将深入探讨方法，这构成了 Objective-C 核心面向对象工具的完整集合。




# 第 4 章 内存管理

必须为应用程序使用的每个对象分配内存，并在应用程序使用完毕后将其释放，以确保应用程序尽可能高效地使用内存。了解 Objective-C 的内存管理环境非常重要，以确保您的程序不会泄漏内存或尝试引用不再存在的对象。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_49_0.png)

图 19：对对象的引用计数

与 C# 不同，Objective-C 不使用垃圾回收。相反，它使用引用计数环境来跟踪有多少个地方正在使用某个对象。只要对象至少有一个引用，Objective-C 运行时就会确保该对象驻留在内存中。但是，如果对象不再有任何引用，运行时被允许释放该对象并将内存用于其他用途。如果您在对象被释放后尝试访问它，您的程序很可能会崩溃。

在 Objective-C 中，有两种互斥的方式来管理对象引用：

- 1. 手动发送方法来递增/递减对象的引用数。
- 2. 让 Xcode 4.2（及更高版本）的新自动引用计数（ARC）方案为您完成工作。

ARC 是新应用程序中管理内存的首选方式，但了解底层发生了什么仍然很重要。本章的第一部分将向您展示如何手动跟踪对象引用，然后我们将讨论 ARC 的实际影响。

## 手动内存管理

要尝试本节中的任何代码，您需要关闭自动引用计数。您可以通过单击 Xcode 导航面板中的 HelloObjectiveC 项目来完成此操作：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_49_1.png)

图 20：导航面板中的 HelloObjectiveC 项目

这将打开一个窗口，让您调整项目的构建设置。我们将在本系列的后半部分讨论构建设置。目前，我们只需要找到 ARC 标志。在右上角的搜索字段中，键入 **自动引用计数**，您应该会看到以下设置出现：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_50_0.png)

图 21：禁用自动引用计数

单击 **是** 旁边的箭头并将其更改为 **否** 以为此项目禁用 ARC。这将允许您使用以下段落中讨论的内存管理方法。

手动内存管理（也称为手动保留-释放或 MMR）围绕对象“所有权”的概念展开。当您创建一个对象时，您被认为 **拥有** 该对象——在您使用完毕后，有责任释放该对象。这很合理，因为您不希望其他对象在您使用它时跑来释放该对象。

对象所有权通过引用计数实现。当您声明拥有一个对象时，您将其引用计数加一，当您放弃所有权时，您将其引用计数减一。通过这种方式，可以确保在另一个对象使用对象时，该对象永远不会从内存中释放。**NSObject** 和 **NSObject** 协议定义了支持对象所有权的四个核心方法：

- - **+(id)alloc** – 为新实例分配内存并声明对该实例的所有权。这会将对象的引用计数加一。它返回指向分配对象的指针。
- - **-(id)retain** – 声明对现有对象的所有权。一个对象可能有多个所有者。这也会递增对象的引用计数。它返回指向现有对象的指针。
- - **-(void)release** – 放弃对对象的所有权。这会递减对象的引用计数。
- - **-(id)autorelease** – 在当前自动释放池块结束时放弃对对象的所有权。这会递减对象的引用计数，但通过将实际释放推迟到稍后的时间点，让您继续使用该对象。它返回指向现有对象的指针。

对于您调用的每个 **alloc** 或 **retain** 方法，您需要在某个时候调用 **release** 或 **autorelease**。您声明对象的次数 **必须** 等于您释放它的次数。多次调用 **alloc/retain** 会导致内存泄漏，而多次调用 **release/autorelease** 将尝试访问不存在的对象，导致您的程序崩溃。

您的所有对象交互——无论您是在实例方法、getter/setter 还是独立函数中使用它们——都应遵循“声明/使用/释放”模式，如以下示例所示：

### 包含的代码示例：手动内存

```
int main(int argc, const char * argv[]) {
    // Claim the object.
    Person *frank = [[Person alloc] init];

    // Use the object.
    frank.name = @"Frank";
    NSLog(@"%@", frank.name);

    // Free the object.
    [frank release];

    return 0;
}
```

[Person alloc] 调用将 frank 的引用计数设置为一，而 [frank release] 将其递减到零，允许运行时将其释放。请注意，尝试再次调用 [frank release] 会导致崩溃，因为 frank 变量不再存在于内存中。

在函数中将对象用作局部变量时（例如，前面的示例），内存管理非常简单：只需在函数末尾调用 release。但是，在 setter 方法中分配属性时，事情可能会变得更棘手。例如，考虑名为 Ship 的新类的以下接口：

### 包含的代码示例：手动内存 – 弱引用

```
// Ship.h
#import "Person.h"

@interface Ship : NSObject

- (Person *)captain;
- (void)setCaptain:(Person *)theCaptain;

@end
```

这是一个非常简单的类，为 captain 属性手动定义了访问器方法。从内存管理的角度来看，setter 有多种实现方式。首先，考虑最简单的情况，即新值直接赋给实例变量：

```
// Ship.m
#import "Ship.h"

@implementation Ship {
    Person *_captain;
}

- (Person *)captain {
    return _captain;
}

- (void)setCaptain:(Person *)theCaptain {
    _captain = theCaptain;
}

@end
```

这会创建一个弱引用，因为 Ship 实例在分配时不会获取 theCaptain 对象的所有权。虽然这样做没有问题，您的代码仍然可以工作，但了解弱引用的影响很重要。请考虑以下代码片段：

```
#import <Foundation/Foundation.h>
#import "Person.h"
#import "Ship.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *frank = [[Person alloc] init];
        Ship *discoveryOne = [[Ship alloc] init];

        frank.name = @"Frank";
        [discoveryOne setCaptain:frank];
        NSLog(@"%@", [discoveryOne captain].name);

        [frank release];

        // [discoveryOne captain] is now invalid.
        NSLog(@"%@", [discoveryOne captain].name);

        [discoveryOne release];
    }
    return 0;
}
```

调用 [frank release] 将 frank 的引用计数递减到零，这意味着运行时被允许将其释放。这意味着 [discoveryOne captain] 现在指向一个无效的内存地址，尽管 discoveryOne 从未释放过它。

在提供的示例代码中，您会发现我们在 Person 类中添加了 dealloc 方法重写。当内存即将被释放时，会调用 dealloc。我们通常应该处理 dealloc 并释放我们持有的任何嵌套对象引用。在此示例中，我们将释放我们持有的嵌套 name 属性。我们将在下一章中详细介绍 dealloc。

如果您尝试访问该属性，您的程序很可能会崩溃。如您所见，在使用弱引用属性时，您需要非常小心地跟踪对象引用。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_53_0.png)

图 22：对 captain 值的弱引用

为了建立更可靠的对象关系，您可以使用强引用。这些引用通过在分配时使用 retain 调用来声明对象而创建：

### 包含的代码示例：手动内存 - 强引用

```
- (void)setCaptain:(Person *)theCaptain {
    [_captain autorelease];
    _captain = [theCaptain retain];
}
```

使用强引用时，其他对象对 theCaptain 对象做什么都无关紧要，因为 retain 确保只要 Ship 实例需要它，它就会保留。当然，您需要通过释放旧值来平衡 retain 调用——如果您不这样做，每当有人将新值分配给 captain 属性时，您的程序就会泄漏内存。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_53_1.png)


图 23: 对船长值的强引用

## 自动释放对象

autorelease 方法的工作方式与 release 非常相似，只不过对象的引用计数不会立即递减。相反，运行时会等到当前 @autoreleasepool 块结束时，才对对象调用普通的 release。这就是为什么 main.m 模板始终包裹在 @autoreleasepool 中——它可以确保所有使用 autorelease 调用排队的对象在程序结束时都被实际释放：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // Insert code to create and autorelease objects here.
        NSLog(@"Hello, World!");
    } // Any autoreleased objects are *actually* released here.
    return 0;
}
```

自动释放背后的理念是，赋予对象的所有者放弃所有权的能力，而无需实际销毁对象。在需要从工厂方法返回新对象的场景中，这是一个必不可少的工具。例如，考虑在 Ship.m 中定义的以下类方法：

```
+ (Ship *)shipWithCaptain:(Person *)theCaptain {
    Ship *theShip = [[Ship alloc] init];
    [theShip setCaptain:theCaptain];
    return theShip;
}
```

该方法创建、配置并返回一个新的 Ship 实例。但此实现存在一个严重问题：会导致内存泄漏。该方法从未放弃对对象的所有权，而 shipWithCaptain 的调用者不知道需要释放返回的对象（也不应该需要知道）。因此，theShip 对象永远不会从内存中释放。这就是 autorelease 设计的用途。正确的实现如下所示：

```
+ (Ship *)shipWithCaptain:(Person *)theCaptain {
    Ship *theShip = [[Ship alloc] init];
    [theShip setCaptain:theCaptain];
    return [theShip autorelease]; // Must relinquish ownership!
}
```

使用 autorelease 而非立即 release，可以让调用者使用返回的对象，同时在适当位置放弃对其的所有权。如果你还记得 Data Types 章节，我们使用类级别的工厂方法创建了所有 Foundation 数据结构。例如：

```
NSSet *crew = [NSSet setWithObjects:@"Dave", @"Heywood", @"Frank", @"HAL", nil];
```

setWithObjects 方法的工作方式与前一个示例中描述的 shipWithCaptain 方法完全相同。它返回一个自动释放的对象，以便调用者可以使用该对象而无需担心内存管理。请注意，初始化 Foundation 对象有等效的实例方法。例如，上一个示例中的 crew 对象可以手动创建如下：

```
// Create and claim the set.
NSSet *crew = [[NSSet alloc] initWithObjects:@"Dave", @"Heywood", @"Frank", @"HAL",
nil];
// Use the set...
// Release the set.
[crew release];
```

但是，通常更倾向于使用 setWithObjects、arrayWithCapacity 等类方法，而不是 alloc/init。

## 手动保留-释放属性

处理对象属性背后的内存可能是一项乏味且重复的任务。为了简化这一过程，Objective-C 包含几个属性属性，用于在访问器函数中自动化内存管理调用。以下列表中描述的属性定义了手动引用计数环境中的 setter 行为。不要尝试在自动引用计数环境中使用 assign 和 retain。

- assign – 存储指向新值的直接指针，不执行任何 retain/release 调用。这是弱引用的自动化等价物。
- retain – 存储指向新值的直接指针，但会对旧值调用 release，对新值调用 retain。这是强引用的自动化等价物。
- copy – 创建新值的副本。副本会声明对新实例的所有权，因此之前的值会收到一条 release 消息。这就像是对对象全新实例的强引用。通常，复制仅用于不可变类型，如 NSString。

作为一个简单的示例，请查看以下属性声明：

```
@property (retain) Person *captain;
```

retain 属性告诉关联的 @synthesize 声明创建一个类似如下的 setter：

```
- (void)setCaptain:(Person *)theCaptain {
 [_captain release];
 _captain = [theCaptain retain];
 }
```

可以想象，将内存管理属性与 @property 一起使用，比为您定义的每个自定义类的每个属性手动定义 getter 和 setter 要容易得多。

## 自动引用计数

现在您已经掌握了引用计数、对象所有权和 autorelease 块，可以完全忘记所有这些内容。从 Xcode 4.2 和 iOS 4 开始，Objective-C 支持自动引用计数（ARC），这是一个预编译步骤，会为您添加必要的内存管理调用。

如果您在上一节中碰巧关闭了 ARC，则应将其重新打开。请记住，您可以通过单击导航面板中的 HelloObjectiveC 项目，选择 Build Settings 选项卡，并搜索 automatic reference counting 来完成此操作。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_56_0.png)

图 24: 在项目的生成设置中启用自动引用计数

自动引用计数通过检查您的代码来确定对象需要保留多长时间，并插入 retain、release 和 autorelease 方法，以确保对象在不再需要时被释放，但在您使用它时不会被释放。为了不混淆 ARC 算法，您自己不得进行任何 retain、release 或 autorelease 调用。例如，使用 ARC 时，您可以编写以下方法，即使我们没有显式放弃对 theirShip 和 theCaptain 的所有权，它们也不会泄漏：

### 包含的代码示例：ARC

```
+ (Ship *)ship {
 Ship *theShip = [[Ship alloc] init];
 Person *theCaptain = [[Person alloc] init];
 [theShip setCaptain:theCaptain];
 return theShip;
 }
```

## ARC 属性

在 ARC 环境中，您不应再使用 assign 和 retain 属性属性。相反，您应该使用 weak 和 strong 属性：

- weak – 指定与目标对象的非拥有关系。这与 assign 非常相似；但是，它具有方便的功能，即如果值被释放，则将属性设置为 nil。这样，当您的程序尝试访问无效内存地址时，就不会崩溃。
- strong – 指定与目标对象的拥有关系。这是 retain 的 ARC 等价物。它确保只要对象分配给属性，就不会被释放。

您可以使用前一节中 ship 类方法的实现来查看 weak 和 strong 之间的区别。要创建对船船长的强引用，Ship 的接口应如下所示：

```
// Ship.h
#import "Person.h"

@interface Ship : NSObject

@property (strong) Person *captain;

+ (Ship *)ship;

@end
```

Ship 的实现应如下所示：

```
// Ship.m
#import "Ship.h"

@implementation Ship

@synthesize captain = _captain;

+ (Ship *)ship {
    Ship *theShip = [[Ship alloc] init];
    Person *theCaptain = [[Person alloc] init];
    [theShip setCaptain:theCaptain];
    return theShip;
}

@end
```

然后，您可以更改 main.m 以显示船的船长：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Ship *ship = [Ship ship];
        NSLog(@"%@", [ship captain]);
    }
    return 0;
}
```

这将在控制台输出类似 <Person: 0x7fd6c8c14560> 的内容，这告诉我们在 ship 类方法中创建的 theCaptain 对象仍然存在。

但是，尝试将 (strong) 属性属性更改为 (weak) 并重新编译程序。现在，您应该在输出面板中看到 (null)。弱引用不确保 theCaptain 变量保持存在，因此一旦到达 ship 类方法的末尾，ARC 算法就会认为可以处置 theCaptain。结果，captain 属性被设置为 nil。

## 摘要

内存管理可能令人头疼，但它是构建应用程序的重要组成部分。对于 iOS 应用程序，由于移动设备的内存资源有限，正确的对象分配/处置尤为重要。我们将在本系列的第二部分 _iOS Succinctly_ 中进一步讨论这一点。

幸运的是，新的 ARC 方案使平均开发人员的内存管理变得容易得多。在大多数情况下，可以将 ARC 项目视为 C# 程序中的垃圾回收——只需创建对象，并让 ARC 按其酌情处置它们。但是请注意，这仅仅是实际相似之处——ARC 实现比垃圾回收高效得多。





# 第 5 章 方法

在本章中，我们将比前几章更详细地探讨 Objective-C 方法。这包括对实例方法、类方法、重要内置方法、继承、命名约定和常见设计模式的深入讨论。

## Instance vs. Class Methods

在本书中，我们一直在使用实例方法和类方法，但让我们花点时间来形式化 Objective-C 中的两大方法类别：

- 实例方法 – 绑定到对象的函数。实例方法是与对象关联的“动词”。

- 类方法 – 绑定到类本身的函数。类的实例不能使用它们。这些类似于 C# 中的静态方法。

如我们多次所见，实例方法在方法名前加连字符表示，而类方法前加加号表示。例如，让我们看一下 Person.h 文件的简化版本：

```
@interface Person : NSObject

@property (copy) NSString *name;

- (void)sayHello;
+ (Person *)personWithName:(NSString *)name;

@end
```

同样，相应的实现方法也需要以连字符或加号开头。因此，一个最小的 Person.m 可能如下所示：

```
#import "Person.h"

@implementation Person

@synthesize name = _name;

- (void)sayHello {
    NSLog(@"HELLO");
}

+ (Person *)personWithName:(NSString *)name {
    Person *person = [[Person alloc] init];
    person.name = name;
    return person;
}
@end
```

sayHello 方法可以由 Person 类的实例调用，而 personWithName 方法只能由类本身调用：

```
Person *p1 = [Person personWithName:@"Frank"]; // class method.
[p1 sayHello]; // Instance method.
```

到现在为止，这些内容大部分应该对你很熟悉了，但现在我们有机会讨论 Objective-C 中的一些独特约定。

## The super Keyword

在任何面向对象环境中，能够访问父类方法都很重要。Objective-C 使用与 C# 非常相似的方案，只是使用 super 关键字而不是 base。例如，以下 sayHello 的实现会在输出面板中显示 HELLO，然后调用父类的 sayHello 版本：

```
- (void)sayHello {
    NSLog(@"HELLO");
    [super sayHello];
}
```

与 C# 不同，重写方法不需要显式标记。你将在下一节讨论的 init 和 dealloc 方法中看到这一点。尽管这些方法定义在 NSObject 类中，但当你在子类中创建自己的 init 和 dealloc 方法时，编译器不会报错。

## Initialization Methods

初始化方法对所有对象都是必需的——新分配的对象在调用其初始化方法之一之前不被视为“可用”。它们是设置实例变量默认值并以其他方式设置对象状态的地方。NSObject 类定义了一个不执行任何操作的默认 init 方法，但创建自己的方法通常很有用。例如，我们 Ship 类的自定义 init 实现可以为名为 _ammo 的实例变量分配默认值：

```
- (id)init {
    self = [super init];
    if (self) {
        _ammo = 1000;
    }
    return self;
}
```

这是定义自定义 `init` 方法的标准方式。`self` 关键字相当于 C# 的 `this`——它用于引用调用方法的实例，从而使对象能够向自身发送消息。如你所见，所有 `init` 方法都必须返回实例。这使得可以使用 `[[Ship alloc] init]` 语法将实例分配给变量。还要注意，因为 `NSObject` 接口声明了 `init` 方法，所以无需在 `Ship.h` 中添加 `init` 声明。

虽然像前面示例中所示的简单 `init` 方法对于设置默认实例变量值很有用，但向初始化方法传递参数通常更方便：

```
- (id)initWithAmmo:(unsigned int)theAmmo {
    self = [super init];
    if (self) {
        _ammo = theAmmo;
    }
    return self;
}
```

## A Brief Aside on Method Names

如果你来自 C# 背景，可能会对 `initWithAmmo` 方法名感到不适。你可能希望看到 `Ammo` 参数与实际方法名分开，例如 `void init(uint ammo)`；然而，Objective-C 方法命名基于完全不同的理念。

请记住，Objective-C 的目标是让 API 尽可能具有描述性，确保对方法调用将执行什么操作绝无混淆。你不能将方法视为与其参数分离的实体——它们是一个整体。这一设计决策实际上体现在 Objective-C 的实现中，它不区分方法及其参数。在内部，方法名称实际上是 *连接的参数列表*。

例如，考虑以下三个方法声明。请注意，第二个和第三个不是 `NSObject` 的内置方法，因此你 _确实_ 需要在实现之前将它们添加到类的接口中。

```
- (id)init;
- (id)initWithAmmo:(unsigned int)theAmmo;
- (id)initWithAmmo:(unsigned int)theAmmo captain:(Person *)theCaptain;
```

虽然这看起来像方法重载，但从技术上讲并非如此。这些不是 `init` 方法的变体——它们都是具有不同方法名称的完全独立的方法。这些方法的名称如下：

```
init
initWithAmmo:
initWithAmmo:captain:
```

这就是为什么你会在官方 Objective-C 文档（取自 `NSArray`）中看到类似 `indexOfObjectWithOptions:passingTest:` 和 `indexOfObjectAtIndexes:options:passingTest:` 的表示法来引用方法。

从实际角度来看，这意味着你的方法的第一个参数应始终由“主要”方法名称描述。Objective-C 程序员通常不赞成以下这种含糊的方法：

```
- (id)shoot:(Ship *)aShip;
```

相反，你应该使用介词将第一个参数包含在方法名中，例如：

```
- (id)shootOtherShip:(Ship *)aShip;
```

在方法定义中同时包含 `OtherShip` 和 `aShip` 可能看起来是多余的，但请记住，`aShip` 参数仅在内部使用。调用该方法的人会写类似 `shootOtherShip:discoveryOne` 的内容，其中 `discoveryOne` 是包含你想要射击的船只的变量。这正是 Objective-C 开发者所追求的那种冗长。

## Class Initialization

除了用于初始化 *实例* 的 `init` 方法外，Objective-C 还提供了一种设置 *类* 的方式。在调用任何类方法或实例化任何对象之前，Objective-C 运行时会调用相关类的 `initialize` 类方法。这让你有机会在任何人使用类之前定义任何静态变量。这种用法最常见的用例之一是设置单例：

```
static Ship *_sharedShip;

+ (void)initialize {
    if (self == [Ship class]) {
        _sharedShip = [[self alloc] init];
    }
}

+ (Ship *)sharedShip {
    return _sharedShip;
}
```

在第一次调用 [Ship sharedShip] 之前，运行时会调用 [Ship initialize]，以确保单例已定义。静态变量修饰符的作用与 C 中相同——它创建类级变量而不是实例变量。initialize 方法只被调用一次，但会在所有超类上调用，因此你必须注意不要多次初始化类级变量。这就是为什么我们包含了 self == [Ship class] 条件，以确保 _sharedShip 仅在 Ship 类中分配。

还要注意，在类方法内部，self 关键字指的是类本身，而不是实例。因此，上一个示例中的 [self alloc] 相当于 [Ship alloc]。

## Deallocation Methods

实例初始化方法的逻辑对应物是 dealloc 方法。当对象的引用计数达到零且其底层内存即将被释放时，会调用此方法。

## Deallocation in MMR

如果你使用手动内存管理（不推荐），则需要在 dealloc 方法中释放对象分配的任何实例变量。如果在对象超出作用域之前不释放实例变量，你将拥有指向实例变量的悬空指针，这意味着每次释放类的实例时都会泄漏内存。例如，如果我们的 Ship 类在其 init 方法中分配了名为 _gun 的变量，则需要在 dealloc 中释放它。以下示例演示了这一点（Gun.h 包含一个简单定义 Gun 类的空接口）：

```
#import "Ship.h"
#import "Gun.h"

@implementation Ship {
    BOOL _gunIsReady;
    Gun *_gun;
}

- (id)init {
    self = [super init];
    if (self) {
        _gun = [[Gun alloc] init];
    }
    return self;
}

- (void)dealloc {
    NSLog(@"Deallocating a Ship");
    [_gun release];
}
```





[super dealloc];
}
@end

你可以通过创建一个 Ship 并释放它来查看 dealloc 方法的实际运行情况，如下所示：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Ship *ship = [[Ship alloc] init];
        [ship autorelease];
        NSLog(@"Ship should still exist in autoreleasepool");
    }
    NSLog(@"Ship should be deallocated by now");
    return 0;
}
```

这也演示了自动释放对象的工作原理。dealloc 方法直到 @autoreleasepool 块结束时才会被调用，因此前面的代码应输出以下内容：

```
Ship should still exist in autoreleasepool
Deallocating a Ship
Ship should be deallocated by now
```

请注意，main() 中的第一条 NSLog() 消息会在 dealloc 方法中的消息之前显示，尽管它是在 autorelease 调用之后被调用的。

## ARC 中的对象释放

但是，如果你使用自动引用计数，所有实例变量都会自动释放，[super dealloc] 也会为你调用（你绝不应该显式调用它）。因此，你唯一需要担心的是非对象变量，例如使用 C 的 malloc() 创建的缓冲区。

与 init 类似，如果你的对象在释放前不需要任何特殊处理，就不必实现 dealloc 方法。在自动引用计数环境中，这通常是常态。

## 私有方法

对于从 C# 转向 Objective-C 的开发者来说，一个巨大的障碍是表面上缺乏私有方法。与 C# 不同，Objective-C 类中的所有方法都对第三方开放；但是，可以模拟私有方法的行为。

请记住，客户端只导入类的接口（即头文件）——它们永远不应该看到底层实现。因此，通过在实现文件中添加新方法而不将其包含在接口中，我们可以有效地对其他对象隐藏方法。诚然，这更多是基于约定而非“真正的”私有方法，但其本质功能相同：尝试调用接口中未声明的方法会导致编译器错误。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_65_0.png)

### 图 25：尝试调用“私有”方法

例如，假设你需要向 Ship 类添加一个名为 prepareToShoot 的私有方法。你只需在 Ship.h 中省略它，同时将其添加到 Ship.m 中即可：

```
// Ship.h
@interface Ship : NSObject
@property (weak) Person *captain;
- (void)shoot;
@end
```

这声明了一个名为 shoot 的公共方法，它将使用私有 prepareToShoot 方法。相应的实现可能如下所示：

```
// Ship.m
#import "Ship.h"
@implementation Ship {
    BOOL _gunIsReady;
}
@synthesize captain = _captain;
- (void)shoot {
    if (_gunIsReady) {
        [self prepareToShoot];
        _gunIsReady = YES;
    }
    NSLog(@"Firing!");
}
- (void)prepareToShoot {
    // Execute some private functionality.
    NSLog(@"Preparing the main weapon...");
}
@end
```

从 Xcode 4.3 开始，你可以在实现中的任何位置定义私有方法。如果在编译器看到私有方法之前就使用它（如前面的示例所示），编译器会检查实现块的其余部分以查找方法定义。在 Xcode 4.3 之前，你必须要么在文件中其他位置使用私有方法 _之前_ 定义它，要么使用类扩展进行前置声明。

类扩展是 **类别** 的一种特殊情况，将在即将到来的章节中介绍。正如无法将方法标记为私有一样，也无法将方法标记为受保护；但是，正如我们将在下一章中看到的，类别提供了一种强大的受保护方法替代方案。

## 选择器

选择器是 Objective-C 表示方法的方式。它们让你动态地“选择”对象的一个方法，该方法可用于在运行时引用方法、将方法传递给另一个函数，以及判断对象是否具有特定方法。就实际用途而言，你可以将选择器视为方法的替代名称。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_66_0.png)

图 26：开发者对方法的表示与 Objective-C 对方法的表示

在内部，Objective-C 使用一个唯一数字来标识程序中使用的每个方法名称。例如，名为 sayHello 的方法可能转换为 4984331082。这个标识符称为 **选择器**，它比方法的完整字符串表示更高效，是编译器引用方法的方式。重要的是要理解，选择器仅表示方法名称——而非特定的方法实现。换句话说，由 Person 类定义的 sayHello 方法与由 Ship 类定义的 sayHello 方法具有相同的选择器。

使用选择器的三个主要工具是：

- @selector() – 返回与源代码方法名称关联的选择器。
- NSSelectorFromString() – 返回与方法名称字符串表示关联的选择器。此函数使在运行时定义方法名称成为可能，但其效率低于 @selector()。
- NSStringFromSelector() – 从选择器返回方法名称的字符串表示。

如你所见，在 Objective-C 中有三种表示方法名称的方式：源代码、字符串或选择器。以下图形展示了这些转换函数：

### @selector()

![](img/4d54a0ce1dc13f2878faf89244b43ccd_67_0.png)

### NSSelectorFromString()

![](img/4d54a0ce1dc13f2878faf89244b43ccd_67_1.png)

### NSStringFromSelector()

![](img/4d54a0ce1dc13f2878faf89244b43ccd_67_2.png)

图 27：在源代码、字符串和选择器之间转换

选择器存储在一种名为 SEL 的特殊数据类型中。以下代码片段演示了前一图中所示三个转换函数的基本用法：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        SEL selector = @selector(sayHello);
        NSLog(@"%@", NSStringFromSelector(selector));
        if (selector == NSSelectorFromString(@"sayHello")) {
            NSLog(@"The selectors are equal!");
        }
    }
    return 0;
}
```

首先，我们使用 `@selector()` 指令来找出名为 `sayHello` 的方法的选择器，这是方法名称的源代码表示。请注意，你可以将 _任何_ 方法名称传递给 `@selector()`——它不必在程序的其他地方存在。接下来，我们使用 `NSStringFromSelector()` 函数将选择器转换回字符串，以便在输出面板中显示。最后，条件语句表明选择器与方法名称具有一对一的对应关系，无论你是通过硬编码的方法名称还是字符串来查找它们。

## 方法名称和选择器

前一个示例使用了一个不接受参数的简单方法，但能够传递 _确实_ 接受参数的方法很重要。请回顾，方法名称由主方法名称与所有参数名称连接而成。例如，具有 _签名_ 的方法

```
- (void)sayHelloToPerson:(Person *)aPerson
    withGreeting:(NSString *)aGreeting;
```

将具有方法 _名称_：

```
sayHelloToPerson:withGreeting:
```

这就是你要传递给 `@selector()` 或 `NSSelectorFromString()` 以返回该方法标识符的内容。选择器仅适用于方法 _名称_（而非 _签名_），因此选择器与签名之间 _不_ 具有一对一的对应关系。结果，上一个示例中的方法 _名称_ 也将匹配具有不同数据类型的签名，包括以下内容：

```
- (void)sayHelloToPerson:(NSString *)aName
    withGreeting:(BOOL)useGreeting;
```

Objective-C 命名约定的详尽性避免了大多数令人困惑的情况；但是，单参数方法的选择器仍然可能很棘手，因为在方法名称末尾追加冒号实际上会将其变成 _完全不同的_ 方法。例如，在以下示例中，第一个方法名称不接受参数，而第二个方法接受参数：

```
sayHello
sayHello:
```

同样，命名约定在很大程度上消除了混淆，但你仍需确保知道何时需要在方法名称末尾添加冒号。这是一个



如果你是初学者，使用选择器时常见的问题，而且难以调试，因为尾随冒号仍然会创建一个完全有效的方法名。

## 执行选择器

当然，在 SEL 变量中记录选择器如果没有以后执行的能力，则相对无用。由于选择器仅仅是一个方法 *名称*（而不是实现），在调用之前它始终需要与一个对象配对。**NSObject** 类为此目的定义了 **performSelector**: 方法。

```
[joe performSelector:@selector(sayHello)];
```

这相当于直接在 joe 上调用 sayHello：

```
[joe sayHello];
```

对于具有一个或两个参数的方法，你可以使用相关的 **performSelector:withObject:** 和 **performSelector:withObject:withObject:** 方法。以下方法实现：

```
- (void)sayHelloToPerson:(Person *)aPerson {
    NSLog(@"Hello, %@", [aPerson name]);
}
```

可以通过将 **aPerson** 参数传递给 **performSelector:withObject:** 方法来动态调用，如下所示：

```
[joe performSelector:@selector(sayHelloToPerson:) withObject:bill];
```

这相当于将参数直接传递给方法：

```
[joe sayHelloToPerson:bill];
```

同样，**performSelector:withObject:withObject:** 方法允许你向目标方法传递两个参数。唯一需要注意的是，所有参数和方法的返回值都必须是对象——它们不适用于原始 C 数据类型，如 **int**、**float** 等。如果你确实需要此功能，可以将原始类型装箱到 Objective-C 的许多包装类之一中（例如，**NSNumber**），或使用 **NSInvocation** 对象来封装完整的方法调用。

## 检查选择器是否存在

无法在未定义关联方法的对象上执行选择器。但与静态方法调用不同，无法在编译时确定 performSelector: 是否会引发错误。相反，你必须在运行时使用名为 respondsToSelector: 的方法来检查对象是否可以响应选择器。它根据对象是否可以执行选择器简单地返回 YES 或 NO：

```
SEL methodToCall = @selector(sayHello);
if ([joe respondsToSelector:methodToCall]) {
    [joe performSelector:methodToCall];
} else {
    NSLog(@"Joe doesn't know how to perform %@",
        NSStringFromSelector(methodToCall));
}
```

如果你的选择器是动态生成的（例如，methodToCall 从选项列表中选择），或者你无法控制目标对象（例如，joe 可以是几种不同类型的对象之一），那么在尝试调用 performSelector: 之前运行此检查非常重要。

## 使用选择器

选择器背后的整个想法是能够像传递对象一样传递方法。例如，这可以用于为 Person 对象动态定义一个“动作”以便在程序中稍后执行。例如，考虑以下接口：

包含的代码示例：选择器

```
@interface Person : NSObject

@property (copy) NSString *name;
@property (weak) Person *friend;
@property SEL action;

- (void)sayHello;
- (void)sayGoodbye;
- (void)coerceFriend;

@end
```

以及相应的实现：

```
#import "Person.h"

@implementation Person

@synthesize name = _name;
@synthesize friend = _friend;
@synthesize action = _action;

- (void)sayHello {
    NSLog(@"Hello, says %@.", _name);
}

- (void)sayGoodbye {
    NSLog(@"Goodbye, says %@.", _name);
}

- (void)coerceFriend {
    NSLog(@"%@ is about to make %@ do something.", _name, [_friend name]);
    [_friend performSelector:_action];
}

@end
```

如你所见，调用 **coerceFriend** 方法将强制一个 *不同* 的对象执行某个任意动作。这让你可以在程序早期配置友谊和行为，并等待特定事件发生后再触发动作：

```
#import <Foundation/Foundation.h>
#import "Person.h"

NSString *askUserForAction() {
    // In the real world, this would be capture some
    // user input to determine which method to call.
    NSString *theMethod = @"sayGoodbye";
    return theMethod;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // Create a person and determine an action to perform.
        Person *joe = [[Person alloc] init];
        joe.name = @"Joe";
        Person *bill = [[Person alloc] init];
        bill.name = @"Bill";
        joe.friend = bill;
        joe.action = NSSelectorFromString(askUserForAction());

        // Wait for an event...

        // Perform the action.
        [joe coerceFriend];
    }
    return 0;
}
```

这几乎正是 iOS 中用户界面组件的实现方式。例如，如果你有一个按钮，你会将其配置为带有目标对象（例如，*friend*）和动作（例如，*action*）。然后，当用户最终按下按钮时，它可以使用 **performSelector:** 在适当的对象上执行所需的方法。允许对象 *和* 方法独立变化提供了显著的灵活性——按钮可以字面意义上与任何对象执行任何动作，而无需以任何方式更改按钮的类。这也构成了 Target-Action 设计模式的基础，该模式在 iOS Succinctly 配套书中被大量依赖。

## 摘要

在本章中，我们介绍了实例方法和类方法，以及一些最重要的内置方法。我们密切使用了选择器，这是一种引用方法名称（无论是作为源代码还是字符串）的方式。我们还简要预览了 Target-Action 设计模式，这是 iOS 和 OS X 编程的一个组成部分。

下一章将讨论在 Objective-C 中创建私有和受保护方法的另一种方式。

# 第 6 章 类别和扩展

类别是 Objective-C 语言特性，允许你向现有类添加新方法，类似于 C# 扩展。但是，不要混淆 C# 扩展与 Objective-C 扩展。Objective-C 的扩展是类别的一种特殊情况，允许你定义必须在主实现块中声明的方法。

这些是具有许多潜在用途的强大功能。首先，类别使将类的接口和实现拆分为多个文件成为可能，这为大型项目提供了急需的模块化。其次，类别允许你在不需要子类化的情况下修复现有类（例如，`NSString`）中的错误。第三，它们为 C# 和其他 Simula 类语言中发现的受保护和私有方法提供了有效的替代方案。

## 类别

**类别**是类的一组相关方法，类别中定义的所有方法都可通过类使用，就好像它们定义在主接口文件中一样。以本书中一直使用的 **Person** 类为例。如果这是一个大型项目，**Person** 可能有几十种方法，从基本行为到与其他人的交互再到身份检查。API 可能要求所有这些方法都通过单个类提供，但如果将每组存储在单独的文件中，开发人员维护起来会容易得多。此外，类别消除了每次更改单个方法时重新编译整个类的需求，这对于非常大的项目来说可以节省时间。

让我们看看如何使用类别来实现这一点。我们从一个正常的类接口和相应的实现开始：

```
// Person.h
@interface Person : NSObject
@property (readonly) NSMutableArray* friends;
@property (copy) NSString* name;

- (void)sayHello;
- (void)sayGoodbye;

@end

// Person.m
#import "Person.h"

@implementation Person

@synthesize name = _name;
@synthesize friends = _friends;
```



```
-(id)init {
    self = [super init];
    if (self) {
        _friends = [[NSMutableArray alloc] init];
    }
    return self;
}

-(void)sayHello {
    NSLog(@"Hello, says %@.", _name);
}

-(void)sayGoodbye {
    NSLog(@"Goodbye, says %@.", _name);
}
@end
```

这里没有什么新内容——只是一个带有两个属性（friends 属性将由我们的类别使用）和两个方法的 Person 类。接下来，我们将使用类别来存储与其他 Person 实例交互的方法。创建一个新文件，但不要创建类，而是使用 Objective-C 类别模板。将类别名称设置为 Relations，并在“类别所属类”字段中使用 Person：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_74_0.png)

图 28：创建 Person+Relations 类

如预期，这将创建两个文件：一个用于存放接口的头文件和一个实现文件。不过，它们与我们之前使用的略有不同。首先，让我们来看看接口：

```
// Person+Relations.h
#import <Foundation/Foundation.h>
#import "Person.h"

@interface Person (Relations)

- (void)addFriend:(Person *)aFriend;
- (void)removeFriend:(Person *)aFriend;
- (void)sayHelloToFriends;

@end
```

与正常的 @interface 声明不同，我们在要扩展的类名后加上括号，括号内是类别名称。类别名称可以是任意名称，只要它不与同一类的其他类别冲突即可。类别的文件名应为类名，后跟加号，再后跟类别名称（例如，Person+Relations.h）。

因此，这定义了我们类别的接口。我们在此处添加的任何方法都将在运行时添加到原始 Person 类中。看起来 addFriend:、removeFriend: 和 sayHelloToFriends 方法都定义在 Person.h 中，但我们可以保持功能的封装性和可维护性。另请注意，必须导入原始类的头文件 Person.h。类别的实现遵循类似的模式：

```
// Person+Relations.m
#import "Person+Relations.h"

@implementation Person (Relations)

- (void)addFriend:(Person *)aFriend {
    [[self friends] addObject:aFriend];
}

- (void)removeFriend:(Person *)aFriend {
    [[self friends] removeObject:aFriend];
}

- (void)sayHelloToFriends {
    for (Person *friend in [self friends]) {
        NSLog(@"Hello there, %@!", [friend name]);
    }
}

@end
```

这实现了 Person+Relations.h 中的所有方法。与类别的接口一样，类别名称出现在类名后面的括号中。实现中的类别名称应与接口中的一致。

另外，请注意，无法在类别中定义其他属性或实例变量。类别必须引用主类中存储的数据（在此示例中为 friends）。

还可以通过在 Person+Relations.m 中简单地重新定义方法来覆盖 Person.m 中包含的实现。这可用于对现有类进行猴子补丁；但是，如果你有其他解决方案，则不推荐这样做，因为无法覆盖类别定义的实现。也就是说，与类层次结构不同，类别是一种扁平的组织结构——如果你在两个独立的类别中实现相同的方法，运行时无法确定使用哪一个。

使用类别所需做的唯一更改是导入类别的头文件。如下示例所示，Person 类可以访问 Person.h 中定义的方法以及类别 Person+Relations.h 中定义的方法：

```
// main.m
#import <Foundation/Foundation.h>
#import "Person.h"
#import "Person+Relations.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *joe = [[Person alloc] init];
        joe.name = @"Joe";
        Person *bill = [[Person alloc] init];
        bill.name = @"Bill";
        Person *mary = [[Person alloc] init];
        mary.name = @"Mary";

        [joe sayHello];
        [joe addFriend:bill];
        [joe addFriend:mary];
        [joe sayHelloToFriends];
    }

    return 0;
}
```

在 Objective-C 中创建类别就这么多。

## 受保护的方法

再次强调，所有 Objective-C 方法都是公共的——没有语言构造可以将其标记为私有或受保护。与使用“真正的”受保护方法不同，Objective-C 程序可以将类别与接口/实现范式相结合，以达到相同的结果。

这个想法很简单：在单独的头文件中将“受保护”方法声明为一个类别。这样，子类就可以“选择加入”受保护方法，而不相关的类则像往常一样使用“公共”头文件。例如，请看标准的 **Ship** 接口：

```
// Ship.h
#import <Foundation/Foundation.h>

@interface Ship : NSObject

- (void)shoot;

@end
```

如我们多次所见，这定义了一个名为 **shoot** 的公共方法。要声明一个 *受保护* 方法，我们需要在专用头文件中创建一个 **Ship** 类别：

```
// Ship_Protected.h
#import <Foundation/Foundation.h>
@interface Ship(Protected)
- (void)prepareToShoot;
@end
```

任何需要访问受保护方法的类（即超类和任何子类）都可以简单地导入 Ship_Protected.h。例如，Ship 的实现应该为受保护方法定义默认行为：

```
// Ship.m
#import "Ship.h"
#import "Ship_Protected.h"

@implementation Ship {
    BOOL _gunIsReady;
}

- (void)shoot {
    if (_gunIsReady) {
        [self prepareToShoot];
        _gunIsReady = YES;
    }
    NSLog(@"Firing!");
}

- (void)prepareToShoot {
    // Execute some private functionality.
    NSLog(@"Preparing the main weapon...");
}

@end
```

请注意，如果我们没有导入 Ship_Protected.h，则此 prepareToShoot 实现将是一个私有方法，如“方法”章节中所述。如果没有受保护的类别，子类将无法访问此方法。让我们对 Ship 进行子类化以了解其工作原理。我们将其命名为 ResearchShip：

```
// ResearchShip.h
#import "Ship.h"

@interface ResearchShip : Ship

- (void)extendTelescope;

@end
```

这是一个普通的子类接口——它不应导入受保护的头文件，因为这样会使任何导入 ResearchShip.h 的人都能访问受保护方法，而这正是我们想要避免的。最后，子类的实现导入受保护方法并（可选地）覆盖它们：

```
// ResearchShip.m
#import "ResearchShip.h"
#import "Ship_Protected.h"

@implementation ResearchShip

- (void)extendTelescope {
    NSLog(@"Extending the telescope");
}

// Override protected method
- (void)prepareToShoot {
    NSLog(@"Oh shoot! We need to find some weapons!");
}

@end
```

为了强制执行 Ship_Protected.h 中方法的受保护状态，其他类不允许导入它。它们只会导入超类和子类的正常“公共”接口：

```
// main.m
#import <Foundation/Foundation.h>
#import "Ship.h"
#import "ResearchShip.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Ship *genericShip = [[Ship alloc] init];
        [genericShip shoot];

        Ship *discoveryOne = [[ResearchShip alloc] init];
        [discoveryOne shoot];
    }
    return 0;
}
```

由于 main.m、Ship.h 和 ResearchShip.h 均未导入受保护方法，因此此代码无法访问它们。尝试添加 [discoveryOne prepareToShoot] 方法——它会抛出编译器错误，因为找不到 prepareToShoot 的声明。

总结来说，可以通过将受保护方法放在专用头文件中，并将该头文件导入需要访问受保护方法的实现文件来模拟受保护方法。其他文件不应导入受保护头文件。

尽管此处介绍的工作流是一种完全有效的组织工具，但请记住，Objective-C 从未打算支持受保护方法。请将此视为一种替代的 Objective-C 方法结构方式，而不是 C#/Simula 风格受保护方法的直接替代品。通常，最好寻找另一种方式来构建类，而不是强迫 Objective-C 代码像 C# 程序一样运行。

## 注意事项

类别最大的问题之一是，你无法可靠地覆盖为同一类定义的类别中的方法。例如，如果你在 **Person(Relations)** 中定义了一个 `addFriend:` 方法，后来决定通过 **Person(Security)** 类别更改 `addFriend:` 实现，则运行时无法知道应该使用哪个方法，因为类别按定义是一种扁平的组织结构。对于这类情况，你需要回归到传统的子类化范式。

另请注意，类别无法添加实例变量。这意味着你不能在类别中声明新属性，因为它们只能在主实现中合成。此外，虽然类别从技术上讲可以访问其类的实例变量，但最好通过公共接口访问它们，以保护类别免受主实现文件中潜在更改的影响。

## 扩展

**扩展**（也称为**类扩展**）是一种特殊的类别，它要求其方法在关联类的 _主_ 实现块中定义，而不是在类别中定义的实现。这可以用于覆盖公开声明的属性特性。例如，有时在类的实现中将只读属性更改为读写属性非常方便。请考虑 **Ship** 类的正常接口：

### 包含的代码示例：扩展

```
// Ship.h
#import <Foundation/Foundation.h>
#import "Person.h"

@interface Ship : NSObject

@property (strong, readonly) Person *captain;

- (id)initWithCaptain:(Person *)captain;

@end
```

可以在类扩展内部覆盖 **@property** 定义。这使你有机会在实现文件中将属性重新声明为 **readwrite**。从语法上看，扩展看起来像是一个空的类别声明：



// Ship.m
#import "Ship.h"

// The class extension.
@interface Ship()

@property (strong, readwrite) Person *captain;

@end

// The standard implementation.
@implementation Ship

@synthesize captain = _captain;

- (id)initWithCaptain:(Person *)captain {
    self = [super init];
    if (self) {
        // This WILL work because of the extension.
        [self setCaptain:captain];
    }
    return self;
}

@end

注意类名后面跟在 **@interface** 指令后面的 ( )。这正是将其标记为扩展而非普通接口或分类的地方。扩展中出现的任何属性或方法 **必须** 在类的主实现块中声明。在此示例中，我们并未添加任何新字段——我们只是重写了一个现有字段。但与分类不同，扩展 **可以** 向类添加额外的实例变量，这就是为什么我们能够在类扩展中声明属性，但在分类中不能。

由于我们使用 **readwrite** 属性重新声明了 **captain** 属性，**initWithCaptain:** 方法可以在自身上使用 **setCaptain:** 访问器。如果删除扩展，该属性将恢复为只读状态，编译器会报错。使用 **Ship** 类的客户端不应导入实现文件，因此 **captain** 属性将保持只读。

```objc
#import <Foundation/Foundation.h>
#import "Person.h"
#import "Ship.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *heywood = [[Person alloc] init];
        heywood.name = @"Heywood";
        Ship *discoveryOne = [[Ship alloc] initWithCaptain:heywood];

        NSLog(@"%@", [discoveryOne captain].name);

        Person *dave = [[Person alloc] init];
        dave.name = @"Dave";
        // This will NOT work because the property is still read-only.
        // [discoveryOne setCaptain:dave];
    }
    return 0;
}
```

## 私有方法

扩展的另一个常见用例是声明私有方法。在上一章中，我们看到私有方法可以通过在实现文件中的任何位置添加它们来声明。但在 Xcode 4.3 之前，情况并非如此。创建私有方法的标准方式是使用类扩展进行前置声明。让我们通过稍微修改上一示例中的 **Ship** 头文件来看看这一点：

```objc
// Ship.h
#import <Foundation/Foundation.h>

@interface Ship : NSObject

- (void)shoot;

@end
```

接下来，我们将重新创建在 **方法** 章节中讨论私有方法时使用的示例。我们不是简单地将私有 **prepareToShoot** 方法添加到实现中，而是需要在类扩展中对其进行前置声明。

```objc
// Ship.m
#import "Ship.h"

// The class extension.
@interface Ship()

- (void)prepareToShoot;

@end

// The rest of the implementation.
@implementation Ship {
    BOOL _gunIsReady;
}

- (void)shoot {
    if (!_gunIsReady) {
        [self prepareToShoot];
        _gunIsReady = YES;
        NSLog(@"Firing!");
    }
}
- (void)prepareToShoot {
    // Execute some private functionality.
    NSLog(@"Preparing the main weapon...");
}
@end
```

编译器确保扩展方法在主实现块中实现，这就是它充当前置声明的原因。然而，由于扩展被封装在实现文件中，其他对象不应了解它，这为我们提供了另一种模拟私有方法的方式。虽然较新的编译器为您省去了这些麻烦，但了解类扩展的工作原理仍然很重要，因为直到最近，它一直是 Objective-C 程序中利用私有方法的常见方式。

## 总结

本章介绍了 Objective-C 编程语言中两个更独特的概念：分类和扩展。分类是扩展现有类 API 的一种方式，而扩展是在主接口文件之外向 API 添加 *必需* 方法的一种方式。这两者最初都是为了减轻维护大型代码库的负担而设计的。

下一章将继续我们探索 Objective-C 组织结构的旅程。我们将学习如何定义协议，协议是一种可以由多种类实现的接口。

# 第 7 章 协议

在 Objective-C 中，**协议**是一组可以由任何类实现的方法。协议本质上与 C# 中的接口相同，两者都有相似的目标。它们可以用作伪数据类型，这对于确保动态类型对象可以响应某组消息非常有用。而且，因为任何类都可以“采用”协议，所以它们可以用于表示完全不相关的类之间的共享 API。

官方文档讨论了声明协议的非正式和正式两种方法，但非正式协议实际上只是分类的一种独特用法，并不提供与正式协议相比的诸多好处。考虑到这一点，本章仅关注 *正式* 协议。

## 创建协议

首先，让我们看看如何声明正式协议。在 Xcode 中创建新文件，并在 **Mac OS X > Cocoa** 下选择 Objective-C 协议图标：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_83_0.png)

图 29：协议文件的 Xcode 图标

像往常一样，这将提示您输入名称。我们的协议将包含用于计算对象坐标的方法，因此让我们将其命名为 **CoordinateSupport**：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_83_1.png)

图 30：命名协议

单击 **Next** 并为文件选择默认位置。这将创建一个看起来几乎与接口完全相同的空协议：

```objc
// CoordinateSupport.h
#import <Foundation/Foundation.h>

@protocol CoordinateSupport <NSObject>

@end
```

当然，它不使用 @interface 指令，而是使用 @protocol，后跟协议名称。<NSObject> 语法允许我们将另一个协议合并到 CoordinateSupport 中。在此示例中，我们表示 CoordinateSupport 还包含 NSObject 协议中声明的所有方法（请勿与 NSObject 类混淆）。

接下来，让我们向协议添加一些方法和属性。这与在接口中声明方法和属性的方式相同：

```objc
#import <Foundation/Foundation.h>

@protocol CoordinateSupport <NSObject>

@property double x;
@property double y;
@property double z;

- (NSArray *)arrayFromPosition;
- (double)magnitude;

@end
```

## 采用协议

采用此协议的任何类都保证会合成 x、y 和 z 属性，并实现 arrayFromPosition 和 magnitude 方法。虽然这并未说明它们将如何实现，但它确实为您提供了为任意一组类定义共享 API 的机会。

例如，如果我们希望 Ship 和 Person 都能响应这些属性和方法，可以通过在超类声明后的尖括号中放置协议来告诉它们采用该协议。还要注意，就像使用另一个类一样，您需要在使用协议之前导入协议文件：

```objc
#import <Foundation/Foundation.h>
#import "CoordinateSupport.h"

@interface Person : NSObject <CoordinateSupport>

@property (copy) NSString *name;
@property (strong) NSMutableSet *friends;

- (void)sayHello;
- (void)sayGoodbye;

@end
```

现在，除了此接口中定义的属性和方法之外，Person 类保证会响应 CoordinateSupport 定义的 API。Xcode 会提醒您，Person 实现不完整，直到您合成 x、y 和 z 并实现 arrayFromPosition 和 magnitude：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_85_0.png)

图 31：Person <CoordinateSupport> 的不完整实现警告

同样，分类可以通过在分类后添加协议来采用协议。例如，要告诉 Person 类在 Relations 分类中采用 CoordinateSupport 协议，您将使用以下行：

```objc
@interface Person(Relations) <CoordinateSupport>
```

而且，如果您的类需要采用多个协议，可以用逗号将它们分隔开：

```objc
@interface Person : NSObject <CoordinateSupport, SomeOtherProtocol>
```

## 协议的优势

如果没有协议，我们将有两种选择来确保 Ship 和 Person 都实现此共享 API：

- 1. 在两个接口中重新声明完全相同的属性和方法。
- 2. 在抽象超类中定义 API，并将 Ship 和 Person 定义为子类。

这两种选择都不太吸引人：第一种冗余且容易出错，第二种限制很大，尤其是当它们已经从不同的父类继承时。很明显，协议要灵活和可重用得多，因为它们使 API 不依赖于任何特定类。

任何类都可以轻松采用协议这一事实，使得可以在现有类层次结构之上定义水平关系：



![](img/4d54a0ce1dc13f2878faf89244b43ccd_86_0.png)

图 32: 使用协议关联不相关的类

由于协议的灵活性，各种 iOS 框架都很好地利用了它们。例如，用户界面控件通常使用委托设计模式进行配置，其中委托对象负责响应用户操作。iOS 不会将委托的职责封装在抽象类中并强制委托对象继承它，而是在协议中定义委托所需的 API。这样，*任何*对象都可以非常轻松地充当委托对象。我们将在本系列的后半部分（即 iOS Succinctly）中更详细地探讨这一点。

## 将协议作为伪数据类型

协议可以用作伪数据类型。与其确保变量是某个类的实例，不如使用协议作为类型检查工具，以确保变量始终符合任意 API。例如，以下 **person** 变量保证实现 CoordinateSupport API。

```
Person <CoordinateSupport> *person = [[Person alloc] init];
```

不过，当与 **id** 数据类型一起使用时，强制执行协议采用通常更有用。这让你可以假定某些方法和属性，而完全不考虑对象的类。

当然，相同的语法也可用于方法参数。以下代码片段向 API 添加了一个新的 **getDistanceFromObject:** 方法，其参数要求符合 **CoordinateSupport** 协议：

```
// CoordinateSupport.h
#import <Foundation/Foundation.h>

@protocol CoordinateSupport <NSObject>
@property double x;
@property double y;
@property double z;

- (NSArray *)arrayFromPosition;
- (double)magnitude;
- (double)getDistanceFromObject:(id <CoordinateSupport>)theObject;

@end
```

请注意，在定义协议的同一文件中使用该协议是完全可行的。

## 动态符合性检查

除了上一节讨论的静态类型检查外，你还可以使用 **NSObject** 协议定义的 **conformsToProtocol:** 方法，动态检查对象是否符合某个协议。这在处理动态对象（类型为 id 的对象）时非常有用，可防止出现错误。

以下示例假设 **Person** 类采用 **CoordinateSupport** 协议，而 **Ship** 类不采用。它使用一个名为 **mysteryObject** 的动态类型对象来存储 **Person** 的实例，然后使用 **conformsToProtocol:** 检查它是否具有坐标支持。如果有，则可以安全地使用 **x**、**y** 和 **z** 属性，以及 **CoordinateSupport** 协议中声明的其他方法：

```
// main.m
#import <Foundation/Foundation.h>
#import "Person.h"
#import "Ship.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        id mysteryObject = [[Person alloc] init];
        [mysteryObject setX:10.0];
        [mysteryObject setY:0.0];
        [mysteryObject setZ:7.5];

        // Uncomment next line to see the "else" portion of conditional.
        //mysteryObject = [[Ship alloc] init];

        if ([mysteryObject
            conformsToProtocol:@protocol(CoordinateSupport)]) {
            NSLog(@"Ok to assume coordinate support.");
            NSLog(@"The object is located at (%0.2f, %0.2f, %0.2f)",
                [mysteryObject x],
                [mysteryObject y],
                [mysteryObject z]);
        } else {
            NSLog(@"Error: Not safe to assume coordinate support.");
            NSLog(@"I have no idea where that object is...");
        }
    }
    return 0;
}
```

如果你取消注释那行将 mysteryObject 重新赋值给 Ship 实例的代码，conformsToProtocol: 方法将返回 NO，你将无法安全地使用 CoordinateSupport 定义的 API。如果你不确定变量会持有什么类型的对象，这种动态协议检查非常重要，可以防止在尝试调用不存在的方法时程序崩溃。

还要注意新的 @protocol() 指令。它的工作方式与 @selector() 非常相似，只不过它接受的是协议名称而不是方法名。它返回一个 Protocol 对象，可以传递给 conformsToProtocol: 等其他内置方法。@protocol() 工作不需要导入协议头文件。

## 前向声明协议

如果你最终要处理大量协议，最终会遇到两个协议相互依赖的情况。这种循环关系对编译器来说是个问题，因为它无法在没有另一个协议的情况下成功导入其中任何一个。例如，假设我们试图将一些 GPS 功能抽象为 GPSSupport 协议，但希望能够在现有 CoordinateSupport 的“普通”坐标与 GPSSupport 使用的坐标之间进行转换。GPSSupport 协议非常简单：

```
#import <Foundation/Foundation.h>
#import "CoordinateSupport.h"

@protocol GPSSupport <NSObject>
- (void)copyCoordinatesFromObject:(id <CoordinateSupport>)theObject;
@end
```

这本身没有任何问题，那就是，直到我们需要从 CoordinateSupport.h 引用 GPSSupport 协议：

```
#import <Foundation/Foundation.h>
#import "GPSSupport.h"

@protocol CoordinateSupport <NSObject>

@property double x;
@property double y;
@property double z;
- (NSArray *)arrayFromPosition;
- (double)magnitude;
- (double)getDistanceFromObject:(id <CoordinateSupport>)theObject;
- (void)copyGPSCoordinatesFromObject:(id <GPSSupport>)theObject;
@end
```

现在，CoordinateSupport.h 文件需要 GPSSupport.h 文件才能正确编译，反之亦然。这是一个鸡生蛋蛋生鸡的问题，编译器不会太喜欢：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_89_0.png)

图 33: 由循环协议引用引起的编译器错误

解决递归关系很简单。你只需要前向声明其中一个协议，而不是直接导入它：

```
#import <Foundation/Foundation.h>
@protocol CoordinateSupport;
@protocol GPSSupport <NSObject>
- (void)copyCoordinatesFromObject:(id <CoordinateSupport>)theObject;
@end
```

@protocol CoordinateSupport; 只是表明 CoordinateSupport 确实是一个协议，编译器可以假设它存在而无需导入它。注意语句末尾的分号。这可以在两个协议中的任何一个中完成；重点是消除循环引用。编译器不关心你如何做到这一点。

## 总结

协议是 Objective-C 中一个非常强大的特性。当无法通过共同父类连接类时，它们让你能够捕捉任意类之间的关系。我们将在 iOS Succinctly 中使用几个内置协议，因为 iPhone 或 iPad 应用的许多核心功能都定义为协议。

下一章将介绍异常和错误，这是编写 Objective-C 程序时不可避免会出现的问题管理的两个非常重要的工具。

# 第 8 章 异常和错误

在 Objective-C 中，程序运行时可能发生两种类型的错误。意外错误是“严重”的编程错误，通常会导致程序提前退出。这些被称为异常，因为它们代表程序中的异常状况。另一方面，预期错误在程序执行过程中自然发生，可用于确定操作是否成功。这些被称为错误。

你也可以将异常和错误之间的区别视为目标受众的差异。通常，异常用于向程序员报告出了什么问题，而错误用于向用户报告请求的操作无法完成。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_90_0.png)

图 34: 异常和错误的控制流

例如，尝试访问不存在的数组索引是异常（程序员错误），而无法打开文件是错误（用户错误）。在前一种情况下，程序流程中很可能出了严重问题，异常发生后程序可能很快就会关闭。在后一种情况下，你希望告诉用户文件无法打开，并可能要求重试该操作，但没有理由程序在错误发生后无法继续运行。

## 异常处理

Objective-C 异常处理能力的主要好处是能够将错误处理与错误检测分开。当一段代码遇到异常时，它可以将其“抛出”到最近的错误处理块，该块可以“捕获”特定异常并适当处理它们。异常可以从任意位置抛出这一事实



消除了需要不断检查参与特定任务的每个函数的成功或失败消息的需求。

@try、@catch() 和 @finally 编译器指令用于捕获和处理异常，而 @throw 指令用于检测它们。如果你在 C# 中使用过异常，这些异常处理构造应该对你很熟悉。

需要注意的是，在 Objective-C 中，异常相对较慢。因此，其使用应仅限于捕获严重的编程错误——而不是用于基本控制流。如果你正在尝试根据预期错误（例如，加载文件失败）来确定该做什么，请参阅错误处理部分。

## NSException 类

异常表示为 NSException 类或其子类的实例。这是封装与异常相关的所有必要信息的便捷方式。构成异常的三个属性如下：

- name – NSString 实例，用于唯一标识异常。
- reason – 包含异常人类可读描述的 NSString 实例。
- userInfo – 包含与异常相关的应用程序特定信息的 NSDictionary 实例。

Foundation 框架定义了几个定义“标准”异常名称的常量。这些字符串可用于检查捕获了哪种类型的异常。

你也可以使用 initWithName:reason:userInfo: 初始化方法使用自己的值创建新的异常对象。自定义异常对象可以使用即将介绍的章节中涵盖的相同方法来捕获和抛出。

## 生成异常

让我们先看看程序的默认异常处理行为。NSArray 的 objectAtIndex: 方法在尝试访问不存在的索引时被定义为抛出 NSRangeException（NSException 的子类）。因此，如果你请求仅包含三个元素的数组的第 10 个项目，你就会有一个可以实验的异常：

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSArray *crew = [NSArray arrayWithObjects:
            @"Dave",
            @"Heywood",
            @"Frank", nil];
    }

// This will throw an exception.
NSLog(@"%@", [crew objectAtIndex:10]);
}
return 0;
}
```

当它遇到未捕获的异常时，Xcode 会停止程序并指向导致问题的行。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_92_0.png)

接下来，我们将学习如何捕获异常并防止程序终止。

## 捕获异常

要处理异常，任何可能导致异常的代码都应放在 @try 块中。然后，你可以使用 @catch() 指令捕获特定异常。如果需要执行任何清理代码，可以选择将其放在 @finally 块中。以下示例展示了所有三个异常处理指令：

```
@try {
    NSLog(@"%@", [crew objectAtIndex:10]);
}
@catch (NSException *exception) {
    NSLog(@"Caught an exception");
    // We'll just silently ignore the exception.
}
@finally {
    NSLog(@"Cleaning up");
}
```

这应该在 Xcode 控制台中输出以下内容：

```
Caught an exception!
Name: NSRangeException
Reason: *** -[__NSArrayI objectAtIndex:]: index 10 beyond bounds [0 .. 2]
Cleaning up
```

当程序遇到 [crew objectAtIndex:10] 消息时，它会抛出 NSRangeException，该异常在 @catch() 指令中被捕获。@catch() 块内部是实际处理异常的地方。在这种情况下，我们只是显示一条描述性错误消息，但在大多数情况下，你可能希望编写一些代码来处理问题。

当在 @try 块中遇到异常时，程序会跳转到相应的 @catch() 块，这意味着异常发生后的任何代码都不会被执行。如果 @try 块需要进行一些清理（例如，如果它打开了一个文件，该文件需要关闭），这就会带来问题。@finally 块解决了这个问题，因为无论是否发生异常，它都保证会被执行。这使其成为处理 @try 块中任何未竟事宜的理想位置。

## 捕获自定义对象

@catch() 指令后面的括号允许你定义要捕获的异常类型。在这种情况下，它是 NSException，即标准异常类。但是，异常实际上可以是任何类——而不仅仅是 NSException。例如，以下 @catch() 指令将处理通用对象：

```
@catch (id genericException)
```

我们将在下一节中学习如何抛出 NSException 实例以及通用对象。

## 抛出异常

当你在代码中检测到异常情况时，你会创建一个 NSException 实例并用相关信息填充它。然后，你使用名副其实的 @throw 指令抛出它，提示最近的 @try/@catch 块来处理它。

例如，以下示例定义了一个在指定区间内生成随机数的函数。如果调用者传递无效区间，该函数会抛出自定义错误。

```
#import <Foundation/Foundation.h>

int generateRandomInteger(int minimum, int maximum) {
    if (minimum > maximum) {
        // Create the exception.
        NSException *exception = [NSException
                                  exceptionWithName:@"RandomNumberIntervalException"
                                  reason:@"*** generateRandomInteger(): "
                                  userInfo:nil];
        // Throw the exception.
        @throw exception;
    }
    // Return a random integer.
    return arc4random_uniform((maximum - minimum) + 1) + minimum;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int result = 0;
        @try {
            result = generateRandomInteger(0, 10);
        }
        @catch (NSException *exception) {
            NSLog(@"Problem!!! Caught exception: %@", [exception name]);
        }

        NSLog(@"Random Number: %i", result);
    }
    return 0;
}
```

由于此代码向 generateRandomInteger() 传递有效区间 (0, 10)，因此没有异常可捕获。但是，如果将区间更改为类似 (0, -10) 的内容，你将看到 @catch() 块的实际运行情况。这基本上就是框架类遇到异常时（例如，NSArray 引发的 NSRangeException）在底层发生的情况。

## 重新抛出异常

也可以重新抛出已经捕获的异常。如果你想被告知某个特定异常发生了，但不一定想自己处理它，这很有用。为方便起见，你甚至可以省略 @throw 指令的参数：

```
@try {
    result = generateRandomInteger(0, -10);
}
@catch (NSException *exception) {
    NSLog(@"Problem!!! Caught exception: %@", [exception name]);

    // Re-throw the current exception.
    @throw
}
```

这将捕获的异常传递给下一级处理程序，在本例中是顶级异常处理程序。这应该显示我们 @catch() 块的输出，以及默认的“由于未捕获异常，应用程序终止...”消息，随后是突然退出。

## 抛出自定义对象

@throw 指令不仅限于 NSException 对象——它可以抛出任何对象。以下示例抛出 NSNumber 对象而不是普通异常。还要注意，你可以通过在 @try 块后添加多个 @catch() 语句来定位不同的对象：

```
#import <Foundation/Foundation.h>

int generateRandomInteger(int minimum, int maximum) {
    if (minimum >= maximum) {
        // Generate a number using "default" interval.
        NSNumber *guess = [NSNumber
                           numberWithInt:generateRandomInteger(0, 10)];

        // Throw the number.
        @throw guess;
    }

    // Return a random integer.
    return arc4random_uniform((maximum - minimum) + 1) + minimum;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int result = 0;
        @try {
            result = generateRandomInteger(30, 10);
        }
        @catch (NSNumber *guess) {
            NSLog(@"Warning: Used default interval");
            result = [guess intValue];
        }
        @catch (NSException *exception) {
            NSLog(@"Problem!! Caught exception: %@", [exception name]);
        }

        NSLog(@"Random Number: %i", result);
    }
    return 0;
}
```

与其抛出 `NSException` 对象，`generateRandomInteger()` 尝试在某些“默认”边界之间生成一个新数字。该示例向你展示了 `@throw` 如何与不同类型的对象一起工作，但严格来说，这既不是最佳应用设计，也不是 Objective-C 异常处理工具最高效的用法。如果你真的只是打算像前面的代码那样使用 `throw` 值，那么使用 `NSError` 进行普通的条件检查会更好，如下一节所述。

此外，Apple 的一些核心框架 _期望_ 抛出 `NSException` 对象，因此在与标准库集成时，请小心使用自定义对象。

## 错误处理

与异常旨在让程序员知道事情何时出现严重错误不同，错误旨在以一种高效、直接的方式来检查操作是否成功。与异常不同，错误 _旨在_ 用于日常控制流语句中。





## NSError 类

错误和异常的共同点在于它们都被实现为对象。NSError 类封装了表示错误所需的所有信息：

- code – 表示错误唯一标识符的 NSInteger。
- domain – 定义错误域的 NSString 实例（下一节将详细说明）。
- userInfo – 包含与错误相关的应用程序特定信息的 NSDictionary 实例。这通常比 NSException 的 userInfo 字典使用得更多。

除了这些核心属性外，NSError 还存储了几个旨在帮助呈现和处理错误的值。这些值实际上都是前一列表中描述的 userInfo 字典的快捷方式。

- localizedDescription – 包含错误完整描述的 NSString，通常包括失败原因。此值通常在警告面板中显示给用户。
- localizedFailureReason – 包含错误原因独立描述的 NSString。仅供希望将错误原因与其完整描述隔离开来的客户端使用。
- recoverySuggestion – 指导用户如何从错误中恢复的 NSString。
- localizedRecoveryOptions – 用于错误对话框按钮标题的 NSArray。如果此数组为空，则显示单个确定按钮以关闭警告。
- helpAnchor – 当用户在警告面板中按下帮助锚点按钮时显示的 NSString。

与 NSException 类似，可以使用 initWithDomain:code:userInfo 方法初始化自定义 NSError 实例。

## 错误域

错误域就像错误代码的命名空间。代码在单个域内应保持唯一，但可以与其他域中的代码重叠。除了防止代码冲突外，域还提供关于错误来源的信息。四个主要的内置错误域为：NSMachErrorDomain、NSPOSIXErrorDomain、NSOSStatusErrorDomain 和 NSCocoaErrorDomain。NSCocoaErrorDomain 包含 Apple 许多标准 Objective-C 框架的错误代码；不过，有些框架会定义自己的域（例如，NSXMLParserErrorDomain）。

如果需要为库和应用程序创建自定义错误代码，应始终将其添加到自己的错误域中——绝不要扩展任何内置域。创建自己的域是一项相对简单的工作。由于域只是字符串，你只需定义一个与应用程序中其他任何错误域都不冲突的字符串常量即可。Apple 建议域采用 com.<company>.<project>.ErrorDomain 的形式。

## 捕获错误

没有专门的语言结构来处理 NSError 实例（尽管几个内置类旨在处理它们）。它们旨在与特别设计的函数配合使用，这些函数在成功时返回对象，在失败时返回 nil。捕获错误的一般步骤如下：

- 1. 声明一个 NSError 变量。无需分配或初始化它。
- 2. 将该变量作为双指针传递给 *可能* 导致错误的函数。如果出现问题，函数将使用此引用记录有关错误的信息。
- 3. 检查该函数的返回值以判断成功或失败。如果操作失败，你可以使用 NSError 自行处理错误或将其显示给用户。

如你所见，函数通常不会 *返回* NSError 对象——如果成功，它返回应返回的值，否则返回 nil。你应始终使用函数的返回值来检测错误——绝不要使用 NSError 对象的存在与否来检查操作是否成功。错误对象仅用于描述潜在错误，而不告知你是否发生了错误。

以下示例演示了 NSError 的实际用例。它使用了 NSString 的文件加载方法，这实际上超出了本书的范围。《iOS Succinctly》一书深入介绍了文件管理，但目前，让我们只关注 Objective-C 的错误处理功能。

首先，我们生成一个指向 ~/Desktop/SomeContent.txt 的文件路径。然后，我们创建一个 NSError 引用并将其传递给 stringWithContentsOfFile:encoding:error: 方法，以捕获加载文件时发生的任何错误的信息。请注意，我们传递的是对 *error 指针的引用，这意味着该方法正在请求指向指针的指针（即双指针）。这使得该方法能够用其自身内容填充变量。最后，我们检查 *返回值*（而非错误变量的存在）以查看 stringWithContentsOfFile:encoding:error: 是否成功。如果成功，则可以安全地使用 content 变量中存储的值；否则，我们使用错误变量显示有关出了什么问题的信息。

```
#import <Foundation/Foundation.h>
int main(int argc, const char * argv[]) {
@autoreleasepool {
// Generate the desired file path.
NSString *filename = @"SomeContent.txt";
NSArray *paths = NSSearchPathForDirectoriesInDomains(
NSDesktopDirectory, NSUserDomainMask, YES
);
NSString *desktopDir = [paths objectAtIndex:0];
NSString *path = [desktopDir
stringByAppendingPathComponent:filename];

// Try to load the file.
NSError *error;
NSString *content = [NSString stringWithContentsOfFile:path
                                          encoding:NSUTF8StringEncoding
                                             error:&error];

// Check if it worked.
if (content == nil) {
    // Some kind of error occurred.
    NSLog(@"Error loading file %@!", path);
    NSLog(@"Description: %@", [error localizedDescription]);
    NSLog(@"Reason: %@", [error localizedFailureReason]);
} else {
    // Content loaded successfully.
    NSLog(@"Content loaded!");
    NSLog(@"%@", content);
}
}
return 0;
}
```

由于 ~/Desktop/SomeContent.txt 文件在你的机器上可能不存在，此代码很可能会导致错误。要使加载成功，你只需在桌面上创建 SomeContent.txt 即可。

## 自定义错误

自定义错误可以通过接受指向 NSError 对象的双指针并自行填充它来配置。请记住，你的函数或方法应根据成功或失败返回对象或 nil（不要返回 NSError 引用）。

下一个示例使用错误而不是异常来缓解 generateRandomInteger() 函数中的无效参数。请注意，**error** 是双指针，这使我们能够从函数内部填充底层变量。使用 if (error != NULL) 检查用户是否实际传递了有效的 **error** 参数非常重要。在你自己的错误生成函数中，应始终这样做。由于 **error** 参数是双指针，我们可以通过 *error 为底层变量赋值。同样，我们使用返回值（if (result == nil)）而不是错误变量来检查错误。

```
#import <Foundation/Foundation.h>
NSNumber *(generateRandomInteger(int minimum, int maximum, NSError **error)) {
    if (minimum > maximum) {
        if (error != NULL) {
            // Create the error.
            NSString *domain = @"com.MyCompany.RandomProject.ErrorDomain";
            int errorCode = 4;
            NSMutableDictionary *userInfo = [NSMutableDictionary dictionary];
[userInfo setObject:@"Maximum parameter is not greater than minimum
parameter"
forKey:NSLocalizedDescriptionKey];

// Populate the error reference.
*error = [[NSError alloc] initWithDomain:domain
code:errorCode
userInfo:userInfo];
}
return nil;
}
// Return a random integer.
return [NSNumber
numberWithInt:arc4random_uniform((maximum - minimum) + 1) + minimum];
}
int main(int argc, const char * argv[]) {
@autoreleasepool {
NSError *error;
NSNumber *result = generateRandomInteger(0, -10, &error);
if (result == nil) {
// Check to see what went wrong.
NSLog(@"An error occurred!");
NSLog(@"Domain: %@ Code: %li", [error domain], [error code]);
NSLog(@"Description: %@", [error localizedDescription]);
} else {
// Safe to use the returned value.
NSLog(@"Random Number: %li", [result intValue]);
}
}
return 0;
}
```

`NSError` 的所有 `localizedDescription`、`localizedFailureReason` 及相关属性实际上都使用由 `NSLocalizedDescriptionKey`、`NSLocalizedFailureReasonErrorKey` 等定义的特殊键存储在其 `userInfo` 字典中。因此，要描述错误，我们只需向相应的键添加一些字符串，如上一个示例所示。

通常，你会希望为自定义错误域和代码定义常量，以便它们在类之间保持一致。

## 总结

本章详细讨论了异常和错误之间的区别。异常旨在向程序员通知程序中的致命问题，而错误表示用户操作失败。通常，生产就绪的应用程序不应 _抛出_



异常，除非是真正特殊的情况（例如，设备内存耗尽）。

我们介绍了 NSError 的基本用法，但请记住，有几个内置类专门用于处理和显示错误。不幸的是，这些都是图形组件，因此超出了本书的范围。《iOS Succinctly 续篇》有关于显示和从错误中恢复的专门章节。

在《Objective-C Succinctly》的最后一章中，我们将讨论 Objective-C 中较为令人困惑的主题之一。我们将发现块如何让我们像处理数据一样处理功能。这将对 Objective-C 应用程序中可能实现的内容产生深远影响。

# 第 9 章 块

**块**实际上是 C 编程语言的扩展，但 Apple 的 Objective-C 框架大量使用它们。它们与 C# 的 lambda 表达式相似，因为它们允许你内联定义一段语句，并像对象一样将其传递给其他函数。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_101_0.png)

图 36：使用函数处理数据与使用块执行任意操作

块对于定义回调方法非常方便，因为它们允许你在调用点而不是程序中的其他位置定义所需功能。此外，块作为闭包实现（就像 C# 中的 lambda 表达式一样），这使得无需任何额外工作即可捕获块周围的局部状态。

## 创建块

与本书中一直使用的 Objective-C 语法相比，块语法可能有点令人不安，所以如果需要一段时间才能熟悉它们，请不要担心。我们将从一个简单的示例开始：

```
^(int x) {
    return x * 2;
};
```

这定义了一个接受整数参数 x 并返回该值乘以二的块。除了插入符（^）之外，这类似于一个普通函数：它在括号中有一个参数列表，一个用花括号括起来的指令块，以及一个（可选的）返回值。在 C# 中，这写作：

```
x => x * 2;
```

但是，块不仅限于简单表达式——它们可以包含任意数量的语句，就像函数一样。例如，你可以在返回值之前添加一个 NSLog() 调用：

```
^(int x) {
    NSLog(@"About to multiply %i by 2.", x);
    return x * 2;
};
```

## 无参数块

如果你的块不接受任何参数，你可以完全省略参数列表：

```
^ {
    NSLog(@"This is a pretty contrived block.");
    NSLog(@"It just outputs these two messages.");
};
```

## 将块用作回调

单独来看，块并不十分有用。通常，你会将它们作为回调函数传递给另一个方法。这是一个非常强大的语言特性，因为它让你将功能作为参数，而不是局限于数据。你可以像传递任何其他字面量值一样将块传递给方法：

```
[anObject doSomethingWithBlock:^(int x) {
    NSLog(@"Multiplying %i by two");
    return x * 2;
}];
```

doSomethingWithBlock: 实现可以像运行函数一样运行块，这为许多新的组织范式打开了大门。

作为一个更实际的示例，让我们来看看 NSMutableArray 定义的 sortUsingComparator: 方法。它提供了与我们在数据类型章节中使用的 sortedArrayUsingFunction: 方法完全相同的功能，只是你在块中定义排序算法，而不是定义一个完整的函数：

### 包含的代码示例：SortUsingBlock

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray arrayWithObjects:
                                   [NSNumber numberWithFloat:3.0f],
                                   [NSNumber numberWithFloat:5.5f],
                                   [NSNumber numberWithFloat:1.0f],
                                   [NSNumber numberWithFloat:12.2f], nil];

        [numbers
         sortUsingComparator:^NSComparisonResult(id obj1, id obj2) {
             float number1 = [obj1 floatValue];
             float number2 = [obj2 floatValue];
             if (number1 < number2) {
                 return NSOrderedAscending;
             } else if (number1 > number2) {
                 return NSOrderedDescending;
             } else {
                 return NSOrderedSame;
             }
         }];

        for (int i=0; i<[numbers count]; i++) {
            NSLog(@"%i: %0.1f", i, [[numbers objectAtIndex:i] floatValue]);
        }

        return 0;
    }
}
```

同样，这是一个简单的升序排序，但能够在函数调用的同一位置定义排序算法，比在程序的其他地方定义独立函数更直观。还要注意，你可以在块中声明局部变量，就像在函数中一样。

标准 Objective-C 框架使用这种设计模式来处理从排序、枚举到动画的所有事情。事实上，你甚至可以用 NSArray 的 enumeratedObjectsUsingBlock: 方法替换上一个示例中的 for 循环，如下所示：

```
[sortedNumbers
 enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
     NSLog(@"%i: %0.1f", idx, [obj floatValue]);
     if (idx == 2) {
         // Stop enumerating at the end of this iteration.
         *stop = YES;
     }
 }];
```

obj 参数是当前对象，idx 是当前索引，*stop 是提前退出枚举的一种方式。将 *stop 指针设置为 YES 告诉方法在当前迭代后停止枚举。所有这些行为都由 enumeratedObjectsUsingBlock: 方法指定。

虽然动画对本书来说有点偏离主题，但简要解释一下仍然值得，以帮助理解块的实用性。UIView 是 iOS 编程中最常用的类之一。它是一个通用图形容器，允许你通过 animateWithDuration:animations: 方法对其内容进行动画处理。第二个参数是一个定义动画最终状态的块，该方法会自动使用第一个参数来确定如何动画化属性。这是定义过渡和其他基于计时器的行为的一种优雅、用户友好的方式。我们将在即将出版的《iOS Succinctly》一书中更详细地讨论动画。

## 存储和执行块

除了将块传递给方法之外，块还可以存储在变量中以供以后使用。这种用例本质上充当定义函数的一种替代方式：

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int (^addIntegers)(int, int);
        
        addIntegers = ^(int x, int y) {
            return x + y;
        };
        
        int result = addIntegers(24, 18);
        NSLog(@"%i", result);
    }
    return 0;
}
```

首先，让我们来看看声明块变量的语法：int (^addIntegers)(int, int)。这个变量的名称只是 addIntegers（不带插入符）。如果你使用块的时间不长，这可能会令人困惑。将插入符视为块版本的解引用运算符（*）会有所帮助。例如，名为 addIntegers 的指针会声明为 *addIntegers——同样，同名的块声明为 ^addIntegers。但是，请记住这仅仅是表面上的相似。

除了变量名之外，你还需要声明与块相关的所有元数据：参数的数量、它们的类型以及返回类型。这使编译器能够对块变量强制执行类型安全。请注意，插入符不是变量名的一部分——它只在声明中需要。

接下来，我们使用标准赋值运算符（=）将块存储在变量中。当然，块的参数 ((int x, int y)) 必须与变量声明的参数类型 ((int, int)) 匹配。块定义后面也需要一个分号，就像普通变量赋值一样。一旦变量被赋值，就可以像调用函数一样调用它：addIntegers(24, 18)。

## 无参数块变量

如果你的块不接受任何参数，你必须在变量中通过在参数列表中放置 void 来显式声明这一点：

```
void (^contrived)(void) = ^ {
    NSLog(@"This is a pretty contrived block.");
    NSLog(@"It just outputs these two messages.");
};
contrived();
```

## 使用变量

块内的变量行为与普通函数中的变量非常相似。你可以在块中创建局部变量，访问传递给块的参数，并使用全局变量和函数（例如，NSLog()）。但是，块还可以访问非局部变量，即封闭词法作用域中的变量。

```
int initialValue = 32;
int (^addToInitialValue)(int) = ^(int x) {
    return initialValue + x;
};
NSLog(@"%i", addToInitialValue(10)); // 42
```

在这种情况下，initialValue 在块中被视为非局部变量，因为它在块外部定义（相对于块来说不是局部的）。当然，非局部变量是只读的这一事实意味着你不能对它们进行赋值：

```
int initialValue = 32;
int (^addToInitialValue)(int) = ^(int x) {
    initialValue = 5; // This will throw a compiler error.
    return initialValue + x;
};
```

在将内联块用作方法参数时，能够访问周围（非局部）变量是一件大事。它提供了一种方便的方式来表示块中所需的任何状态。





例如，如果你正在为 UI 组件制作动画，而目标颜色是在块定义之前计算并存储在局部变量中的，你可以直接在块中使用该局部变量——无需额外工作。如果你无法访问非局部变量，你将不得不将颜色值作为额外的块参数传递。当你的回调功能依赖于周围状态的大部分内容时，这可能会非常麻烌。

## 块是闭包

但是，块不仅可以访问非局部变量——它们还确保这些变量永远不会改变，无论块在何时何地执行。在大多数编程语言中，这被称为闭包。

闭包的工作原理是对任何非局部变量制作一个常量、只读副本，并将其与构成块本身的语句一起存储在引用表中。每次执行块时都会使用这些只读值，这意味着即使原始非局部变量发生了变化，块使用的值也保证与块定义时相同。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_106_0.png)

图 37：将非局部变量存储在引用表中

我们可以通过为前一个示例中的 initialValue 变量赋予新值来看到这一点：

```
int initialValue = 32;
int (^addToInitialValue)(int) = ^(int x) {
    return initialValue + x;
};
NSLog(@"%i", addToInitialValue(10)); // 42
initialValue = 100;
NSLog(@"%i", addToInitialValue(10)); // Still 42.
```

无论你在何处调用 `addToInitialValue()`，块中使用的 `initialValue` 将 *始终* 是 32，因为创建时就是这样。就所有实际目的而言，就好像 `initialValue` 变量在块内部被转换为字面量一样。

因此，块的实用性体现在两个方面：

- 它们允许你将功能表示为对象。
- 它们允许你在功能旁边表示状态信息。

将功能封装在块中的整个想法是为了能够在程序中 *稍后* 使用它。闭包使得可以通过冻结周围状态来确保块 *无论何时* 执行时都具有可预测的行为。这使得它们成为块编程中不可或缺的方面。

## 可变块变量

在大多数情况下，使用闭包捕获状态是你对块的直观预期。然而，有时需要相反的行为。**可变块变量**是被指定为读写而非默认只读的非局部变量。要使非局部变量可变，你必须使用 `__block` 修饰符声明它，这在块外部使用的变量和块内部使用的变量之间创建了直接链接。这为使用块作为迭代器、生成器以及任何其他处理状态的对象打开了大门。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_107_0.png)

图 38：使用可变块变量创建直接链接

以下示例向你展示如何使非局部变量可变：

```
#import <Foundation/Foundation.h>
#import "Person.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        __block NSString *name = @"Dave";
        void (^generateRandomName)(void) = ^ {
            NSLog(@"Changing %@ to Frank", name);
            name = @"Frank";
        };

        NSLog(@"%@", name); // Dave

        // Change it from inside the block.
        generateRandomName(); // Changing Dave to Frank.
        NSLog(@"%@", name); // Frank

        // Change it from outside the block.
        name = @"Heywood";
        generateRandomName(); // Changing Heywood to Frank.
    }
    return 0;
}
```

这看起来几乎与前一个示例完全相同，但有两个非常显著的区别。首先，非局部 **name** 变量 *可以* 从块内部赋值。其次，在块外部更改变量 *确实* 会更新块内部使用的值。甚至可以创建多个块，它们都操作同一个非局部变量。

使用 `__block` 修饰符的唯一注意事项是它 *不能* 用于可变长度数组。

## 定义接受块的方法

可以说，创建接受块的方法比将块存储在局部变量中更有用。它让你有机会为自定义类添加自己的 `enumerateObjectsUsingBlock:`-style 方法。

考虑 **Person** 类的以下接口：

```
// Person.h

@interface Person : NSObject

@property int age;

- (void)celebrateBirthdayWithBlock:(void (^)(int))activity;

@end
```

`void (^)(int)` 代码是你要接受的块的数据类型。在此示例中，我们将接受一个没有返回值且带有单个整数参数的块。请注意，与块变量不同，这不需要为块命名——只需一个不带装饰的 `^` 字符。

你现在具备创建接受块作为参数的方法所需的所有技能。前一个示例中显示的 **Person** 接口的简单实现可能如下所示：

```
// Person.m
#import "Person.h"

@implementation Person

@synthesize age = _age;

- (void)celebrateBirthdayWithBlock:(void (^)(int))activity {
    NSLog(@"It's a party!!!");
    activity(self.age);
}

@end
```

然后，你可以像这样为 **Person** 的生日传递可自定义的活动：

```
// main.m
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *dave = [[Person alloc] init];
        dave.age = 37;

        [dave celebrateBirthdayWithBlock:^(int age) {
            NSLog(@"Woot! I'm turning %i", age + 1);
        }];
    }
    return 0;
}
```

显而易见，将块用作参数比我们迄今为止使用的标准数据类型灵活得多。你实际上可以指示实例做某事，而不仅仅是处理数据。

## 摘要

块允许你将语句表示为 Objective-C 对象，这使你能够将任意操作传递给函数，而不仅限于 *数据*。这对于从遍历对象序列到为 UI 组件制作动画的所有事情都很有用。块是 C 编程语言的多功能扩展，如果你打算使用标准 iOS 框架进行大量工作，它们是必不可少的工具。在本章中，我们学习了如何创建、存储和执行块，并了解了闭包和 `__block` 存储修饰符的复杂性。我们还讨论了块的一些常见用法范式。

## 结论

至此，我们的 Objective-C 之旅结束了。我们涵盖了从基本语法到核心数据类型、类、协议、属性、方法、内存管理、错误处理，甚至块的高级用法的所有内容。我们更多地关注语言特性而非创建图形应用程序，但这为 iOS 应用程序开发提供了坚实的基础。到现在，我希望你对 Objective-C 语言感到非常自如。

请记住，Objective-C 依赖于与其他 OOP 语言相同的许多面向对象概念。虽然本书只涉及了少数几种面向对象设计模式，但几乎所有其他语言可用的组织范式在 Objective-C 中也都是可能的。这意味着你可以轻松地利用前几章介绍的工具，发挥你现有的面向对象知识基础。

## iOS Succinctly

如果你准备开始构建功能完善的 iPhone 和 iPad 应用程序，请务必查看本系列的第二部分 iOS Succinctly。这本应用开发实践指南将本书中获得的所有 Objective-C 技能应用于现实世界的开发场景。我们将逐步介绍所有主要的 Objective-C 框架，并在过程中学习如何执行任务，包括：配置用户界面、捕获输入、绘制图形、保存和加载文件，以及更多、更多内容。

