
本可以不创建所有这些新文件，只需将实现和接口塞进现有文件中就轻松多了。我选择走“艰难”的路，是因为我希望你了解如何构建一个真正的应用程序。将来你会感谢我的。

- 8. 在 main.m 中 main 函数的 #import 组的某处，添加 #import "Destination+ATM.h"
- 9. 向下滚动，在 main.m 中 main 函数的 while 循环之后，添加以下代码行——这将是你唯一的 ATM 交易：

```
NSLog (@"Sending a $50.00 ATM transaction");
[europe useATM: 50];
NSLog (@"Remaining budget $%.2f", [europe leftToSpend]);
```

- 10. 删除任何之前的 balanceData.txt 文件——这样更容易看出你更新后的应用程序运行正确。

- 11. 单击项目窗口工具栏上的运行按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容。我将新交易加粗显示。

```
You have $1000.00 to spend in Europe
You have $2000.00 to spend in England
I’m off to Europe
I’m off to England
Sending a $100.00 cash transaction
Remaining budget $900.00
Sending a $100.00 cash transaction
Remaining budget $1900.00
Sending a $100.00 credit card transaction
Remaining budget €77.00
Sending a €100.00 credit card transaction
Remaining budget $1760.00
Sending a €200.00 credit card transaction
Remaining budget $510.00
Sending a €200.00 credit card transaction
Remaining budget $1480.00
Sending a €300.00 credit card transaction
Remaining budget $120.00
Sending a £300.00 credit card transaction
Remaining budget $1060.00
Sending a $50.00 ATM transaction
Remaining Budget $68.00
```

请务必删除 BalanceData.txt 文件，以便你的预算余额在代码中初始化，而不是来自之前的运行。

## 使用分类

你可以以以下方式使用分类：

- 扩展由其他实现者定义的类（而不是子类化——这正是你刚才为 Destination 做的）。
- 声明非正式协议——我告诉过你我会回到这个话题。你在这里已经绕了一圈，所以我来考察非正式协议。

## 定义非正式协议

除了正式协议，你还可以通过在分类声明中对方法进行分组来定义非正式协议：

```
@interface Transaction (TransactionDelegate)
- (void) spend;
@end
```

事实上，如果你将前面的代码添加到 Transaction.h 文件，并按如下方式更改 ATMTransactionDelegate.h

```
@interface ATMTransactionDelegate : NSObject/* <TransactionDelegate> */
```

你的程序将以相同的方式工作。

由于非正式，在分类中声明的协议不会获得太多语言支持。例如，你在编译时不会得到类型检查。

当所有方法都是可选的（例如用于委托）时，非正式协议可能很有用，但通常最好使用带有可选方法的正式协议。

我在这里包含非正式协议是因为它们被 Cocoa 使用，尤其是在 Mac 上的 AppKit 中。

## 添加 iPhone 用户界面

### 本章内容

- 将用户界面轻松添加到模型上
- 使用 Interface Builder 创建用户界面
- 向视图添加控件
- 创建视图控制器
- 在 iPhone 模拟器中启动应用程序

我一直在向你保证，至少从第 11 章开始，如果你创建了正确的类结构，添加用户界面将很容易。正如你所见，我当时说这话并没有夸大。唯一的挑战将是实际找出如何在本章中为 iPhone 创建用户界面，以及在第 18 章中为 Mac 创建用户界面。要做到这一点，你需要了解名为 Interface Builder（Xcode 的一部分）的程序的基础知识，你使用它来构建用户界面。

在此过程中，我还将我谈到的若干与创建可增强和可扩展应用程序相关的概念联系起来。框架，正如我一再说的那样，是可增强性和可扩展性的典范，现在你终于明白了原因。它们被创建为可重用，因此你可以将框架构建者构建的技术集成到你自己的程序中。框架也被创建为可扩展，因此你可以超越框架构建者的意图，添加你自己的创造性增强功能，使用框架使你的应用程序与其他每个应用程序不同。

不过，当你完成本章和第 18 章后，你会发现关于开发 iPhone 和 Mac OS X 应用程序的一件事：你需要更多地了解两者。因此，我建议你获取 Neal Goldstein 编写的 iPhone Application Development For Dummies，第 4 版 和 Karl Kowalski 编写的 Mac Application Development For Dummies（均由 John Wiley & Sons, Inc. 出版）的副本。

我先从 iPhone 开始，然后在下一章转到 Mac。即使你只对其中一个平台感兴趣，我也鼓励你阅读这两章，因为我在每一章中讨论了可扩展性的不同方面。

本章将侧重于 iPhone 开发，但你可以将在这里学到的经验应用于为 iPad 开发。

## 创建你的项目

要开发 iPhone 应用程序，你需要在 Xcode 项目中工作——就像你迄今所做的那样。唯一的区别是，这次你要创建一个 iPhone 项目。

那么，让我们开始吧。按照以下说明创建 iPhone 应用程序 Xcode 项目：

- 1. 如果 Xcode 未运行，请启动它。
- 2. 选择 文件 > 新建项目 来创建新项目，或按 Shift-⌘-N。
- 3. 在新建项目窗口（见图 17-1）中，在 iOS 标题下单击 应用程序。

和以前一样，当你选择模板时，主窗格下方会显示模板的简要描述。如你所知，这些选项中的每一个实际上都是一个生成一些代码的模板。在过去，当你使用基础命令行工具时，该代码非常少。然而，现在你将看到更多内容。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_395_0.png)

图 17-1：新建项目助理。

- 4. 从显示的选项中选择 单视图应用程序，然后单击 下一步。

Xcode 会显示一个屏幕，要求你输入更多信息。

在 产品名称 字段中输入名称 iVacation。在 公司标识符 字段中输入标识符，在 设备 弹出菜单中选择 iPhone，并将 类前缀 输入为 iVacation。确保 已启用自动引用计数 复选框被选中，其他项未被选中，然后单击 下一步。

公司标识符可以是你选择的任何内容，但 Apple 建议使用反向域名，就像我在图 17-2 中所做的那样。类前缀由 Xcode 用于为 Xcode 在创建项目时自动为你创建的类命名。我在这里不解释分镜图或单元测试。我会在第 13 章中介绍自动引用计数，为了保持简单，我在本项目中启用了它。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_396_0.png)

图 17-2 为你的 iPhone 项目选择选项。

- 5. 选择保存位置，然后单击 创建。

单击 创建 后，Xcode 会创建项目并在 工作区 窗口中打开它。

如果你此时浏览项目，你会看到为你生成的代码，这些代码完成了初始化应用程序所需的许多操作。你还会看到一些被注释掉的代码。我稍后会讲解与本应用程序相关的内容。

请注意，工作区窗口工具栏上的 方案 弹出菜单显示 iPhone 5.1 模拟器（或 iOS 的最新版本）。如果不是，请从弹出菜单中选择它。

在设置好项目后，你现在可以使用 Interface Builder 了——这是 Xcode 中用于设计和构建用户界面的部分。Interface Builder 使用 .xib 文件，当你选择项目模板来创建单视图应用程序时，Xcode 方便地为你创建了这些文件。

## 使用 Interface Builder 创建用户界面

以下是使用 Interface Builder 创建用户界面的方法：

- 1. 在 项目导航器（工作区窗口左侧）中，如果 iVacation 文件夹尚未打开，请单击其旁边的三角形以将其展开，如图 17-3 所示。

- 2. 单击 iVacationViewController.xib 文件。

这样做会使用 Interface Builder 打开 .xib 文件。如果你以前从未使用过这个程序，你会看到类似图 17-4 所示的内容。（如果你已经使用过 Interface Builder，你会看到你上次离开时的窗口。）

![](img/c8314d682c4965b9dbd970a67d5e0ed1_397_0.png)

图 17-3：iVacation 项目窗口。
