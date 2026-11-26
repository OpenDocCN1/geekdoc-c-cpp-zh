

## LISTING 5.8 AppDelegate.m (OS X)

```objc
}
- (void)applicationWillEnterForeground:(UIApplication *)application
{
/*
 Called as part of the transition from the background to the inactive state; here
 you can undo many of the changes made on entering the background.
 */
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
/*
 Restart any tasks that were paused (or not yet started) while the application
 was inactive. If the application was previously in the background, optionally
 refresh the user interface.
 */
}

- (void)applicationWillTerminate:(UIApplication *)application
{
/*
 Called when the application is about to terminate.
 Save data if appropriate.
 See also applicationDidEnterBackground:.
 */
}

@end
```

在清单 5.8 中，你可以看到 OS X 的 .m AppDelegate 文件。

```objc
#import "AppDelegate.h"

@implementation AppDelegate

- (void)applicationDidFinishLaunching:
    (NSNotification *)aNotification
{
// Insert code here to initialize your application
}

@end
```

## 使用 Objective-C 编译器指令

Objective-C 编译器指令以 @ 开头。你常使用它们来描述文件的部分内容。例如，在 .h 文件中，@interface 标记头部接口代码的开始。该部分由 @end 终止。

在 .m 文件中，@implementation 标记实现的开始，并由 @end 终止。

其他常见的 Objective-C 编译器指令用于引入前向声明，例如 @class MyClass 或 @protocol MyProtocol，它们在代码的其他部分定义。（前向声明是承诺稍后会声明某物；但在此期间，你可以在正在编写的代码中使用它。）

Objective-C 中的字符串用 @"this is a string" 界定

其中 @ 提醒编译器后面跟着一个字符串。

### 总结

在本小时中，你已经了解了允许你与预处理器通信的编译器指令。你还了解了接口（.h）和消息（.m）文件的基本结构。

### 问答

问：前缀头文件有什么作用？

答：它们通常包含定义，用于确定编译的内容。它们经常根据安装的 SDK 版本控制条件编译。

问：如何在 Objective-C 项目中包含 C 代码？

答：C 代码放在扩展名为 .m 的文件中，就像你编写的任何其他 Objective-C 源代码一样，用于实现方法。你也可以在其他文件中使用它。C 代码在 Xcode 使用的编译器中可以无问题编译（前提是没有语法错误）。

## 工作坊

### 测验

- 1. #include 和 #import 有什么区别？
- 2. 如何在 Objective-C 中指定字符串常量？
- 3. 项目导航器中显示为红色的文件有什么意义？

### 测验答案

- 1. #include 包含指定的文件，而不考虑它是否已被包含。如果文件被包含两次，这可能导致重复声明，而 #import 只导入文件一次，并忽略对同一文件的后续 #import 指令。
- 2. 使用 Objective-C 编译器指令符号 @，如 x = @"mystring";。
- 3. 红色显示的文件缺失。它们可能在磁盘上被移动了，或者可能是尚未构建的项目文件。

### 活动

探索 iOS 或 OS X 的其他模板之一。构建并运行它以查看会发生什么。测试内置了哪些命令。

## 探索消息传递和测试应用

### 你将在本小时学到的内容

- 设置测试应用
- 创建用于测试的分支
- 向界面元素发送消息

### 设置测试应用

现在你已经对 Objective-C 和开发环境有了高层次的了解，本书的这部分将帮助你编写和运行代码，以便你可以探究事物的工作原理。因为你已不再生活在可以编写几行 Hello World 代码来测试事物的世界里，你需要一个可以进行实验的应用。幸运的是，创建一个应用很容易，而这就是本小时要做的第一件事。

创建应用如此容易是件好事，因为你将创建两个测试应用——一个用于 iOS，一个用于 OS X。Objective-C 在两种操作系统上是相同的。OS X 上的 Cocoa 和 iOS 上的 Cocoa Touch 非常相似，但它们不同。因此，为了准备好用于测试的测试应用，你需要创建两者，或者选择你最感兴趣的那个。对许多人来说，只实现其中一个应用，然后在想要探索另一个应用时再回来，会更容易。

然而，在开始之前，请记住，你正在创建一个包含数千行代码的应用。不过，你的手指不会酸痛，因为这些代码被打包到你在应用中使用的各种框架中。两个测试应用都非常简单：它们会弹出一个窗口。

这是一个非常简单的任务，但它是你需要执行的大量任务的原型。如果你想尝试设置对象的颜色，将其添加到窗口并编写着色代码。然后将该应用搁置一边，尝试更改文本字段中的字体。一旦你设置好测试应用，你就有了一个平台，可以在本书的其余部分中探索 Objective-C 语法。

重复使用测试应用的一个简单方法是使用 Git 源代码仓库，正如你在第 4 小时“使用 Xcode 5”中看到的那样，你可以通过 Xcode 创建和管理它。你可以创建一个基本项目，它只在 OS X 或 iOS 上弹出一个空窗口。然后，每次你想尝试某事时，只需创建一个新分支来测试该代码。例如，在这种情况下，第一个分支是添加文本字段并将文本着色为蓝色的分支。稍后，你可以添加其他分支进行其他探险。这种用于实验的基础的技术术语是测试平台，而这个项目就是这么命名的。

### 亲自动手

### 在 iOS 上构建基本测试应用

第一步是构建基本应用并设置其仓库。按照以下步骤操作：

- 1. 基于 iOS Single View Application 模板创建新的 Xcode 项目。
- 2. 使用图 6.1 所示的设置。（替换为你自己的姓名。如果你没有自己的域名，只要你只为自己使用该应用，可以编造一个。）

项目名称为 Testbed iOS。为 Devices 选择 Universal。即使你只实现 iPad 或 iPhone 版本，如果你以后想实现另一个版本，你也会准备好代码。

![](img/9da407f2ae297f36af759d609f6f9e9f_99_0.png)

图 6.1 为 iOS 创建 Testbed 项目。

- 3. 将项目保存到你想要的任何位置。
- 4. 测试项目。从工具栏左侧运行按钮右侧的方案菜单中选择模拟器，如图 6.2 所示。可能会出现关于缺少代码签名身份的警告：忽略它。然后，单击构建并运行项目。模拟器启动需要几秒钟。你不会看到太多——只是一个空白窗口。如果你滚动到顶部，你会看到带有当前日期的状态栏。这不算什么，但你的第一个应用正在运行！

![](img/9da407f2ae297f36af759d609f6f9e9f_100_0.png)

图 6.2 运行应用。

### 亲自动手

### 在 OS X 上构建基本测试应用

对于 OS X 版本，步骤类似：

- 1. 基于 OS X Cocoa Application 模板创建新的 Xcode 项目。
- 2. 使用图 6.3 所示的设置。项目名称为 Testbed OS X，你不需要任何其他选项。但是，你确实需要输入你自己的身份。

**提示**

如果你没有自己的域名，只要你只为自己使用该应用，可以编造一个。

![](img/9da407f2ae297f36af759d609f6f9e9f_101_0.png)

图 6.3 创建 Testbed OS X 项目。

- 3. 将项目保存到你想要的任何位置。确保在保存时勾选复选框以创建本地 Git 仓库。
- 4. 测试项目。单击 Xcode 窗口左上角的运行以构建并运行项目。你应该会看到一个空白窗口和一个默认菜单栏，如图 6.4 所示。

