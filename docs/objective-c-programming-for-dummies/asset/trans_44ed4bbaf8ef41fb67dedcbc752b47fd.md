
## 实现用户界面

如前所述，将用户界面连接起来所需的编码工作量很小。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_406_0.png)

图 17-14：用户界面的全部风采。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_406_1.png)

在本节中，我将扩展你在第 16 章中所做的工作。如果你想从你上次停止的地方开始使用项目的干净副本，可以使用第 17 章文件夹中第 17 章 Start Here 文件夹网站上的项目。

首先要做的是将度假项目（来自第 16 章）的 Groups & Files 列表中 Classes 文件夹里的所有类复制到 iVacation 项目中。我在第 11 章中向你展示了如何操作——你可以在图 17-15 中看到如何操作。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_407_0.png)

图 17-15：将类复制到新项目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_407_1.png)

请务必选中“将项目复制到目标组文件夹”复选框，并在复制对话框弹出时，确保“添加到目标”部分中 iVacation 的复选框已被选中。

我也可以选择“项目”->“添加到项目”，或按 ⌘+Option+A，导航到度假项目文件夹，然后选择要添加的类。

虽然为 iPhone 和 Mac OS 开发非常相似，但仍存在一些差异。

迄今为止，你一直使用 Foundation 头文件。但对于 iPhone 开发，你需要更改这一点。你需要将类的 .h 文件中的 #import <Foundation/Foundation.h> 替换为 #import <UIKit/UIKit.h>。你可以用两种方法之一来完成。

你可以逐个检查所有 .h 文件并逐个替换语句。或者，你可以执行全局查找和替换。因为我基本上很懒，所以我更喜欢后者。

要执行全局查找和替换，请执行以下步骤：

- 1. 按 ⌘+Option+Shift+F 或选择“编辑”->“查找”->“在工作区中查找和替换”。这会将项目导航器窗格更改为图 17-16 中所示的内容。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_408_0.png)

图 17-16：使用查找和替换。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_408_1.png)

图 17-17：查找 #import 语句。

- 2. 在“替换”字段中输入 #import <Foundation/Foundation.h>（如果尚未存在），然后按 Return。这将列出所有出现项。你应该看到六个，如图 17-17 所示。

- 3. 在“替换”字段下方的文本字段中输入 #import <UIKit/UIKit.h>，然后单击“全部替换”。

你会看到一个对话框，询问是否要让 Xcode 为你的项目创建快照。Xcode 正在努力保护你和你的工作安全，但你目前不需要此功能。

- 4. 单击“禁用”以关闭对话框，Xcode 将执行全局查找和替换。图 17-18 显示了结果。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_409_0.png)

图 17-18：已查找并替换。

创建项目时，Xcode 会为你提供两个类作为起点。第一个是 iVacationAppDelegate 类。这是一个使用我在第 16 章中讨论的那种正式协议实现的委托。如果你单击 iVacationAppDelegate.h 文件，可以看到以下内容：

```
@interface iVacationAppDelegate : NSObject <UIApplicationDelegate>
```

如果你查看 iVacationAppDelegate.m 文件，会发现 application:didFinishLaunchingWithOptions: 是由模板自动实现的。在此处添加代码可以让你有机会执行应用程序级初始化。例如，你可能想要在此处恢复一直保存的余额数据。你可以看到，这里的代码对 `viewController` 和 `window` 进行了一些巧妙的操作。你还经常会实现 `applicationWillTerminate:`，它让你在应用程序关闭前执行必要的操作。你很可能会在此处保存余额数据。本书不深入讨论这一点，但欢迎你自己尝试。

这是使用第 16 章中解释的 Objective-C 特性创建可扩展应用程序的一个绝佳示例。框架知道如何创建和运行“通用” iPhone 应用程序所需的一切，但它无法知道你针对特定应用程序需要做什么。为了解决这个问题，框架设计者创建了一个（正式的）UIApplicationDelegate 协议供你采用，其中包含多种方法，你可以实现这些方法来参与应用程序运行过程。正如我在第 16 章中解释的，这是一种框架必须依赖你的代码的情况，因为它不知道你想如何初始化或关闭应用程序。这里不适用子类化（应用程序对象在启动时创建，在你的单个应用程序甚至还没出现雏形之前）。

你现在要关注的是 `iVacationViewController`。在第 11 章中，我解释了模型-视图-控制器（MVC）模式。如果你打算开发 iOS 应用，理解它至关重要，所以如果你对这个话题还不太清楚，请参阅第 11 章。`iVacationViewController` 在 MVC 模式中扮演控制器的角色。事实上，你在 Interface Builder 中创建的视图是模式的视图部分，你刚刚添加的所有类都是模型，Destination 对象充当控制器到模型的接口。看，一切最终都吻合了。

`iVacationViewController` 负责将数据从模型传递到视图（你在 Interface Builder 中创建的视图）以进行显示（例如那个 `Balance` 标签），并负责向模型发送消息以使用新信息（例如事务）更新自身。`iVacationViewController` 还负责视图控制操作（文本字段输入和现金与收费按钮）。

你首先输入实现这些视图控制器职责所需的部分。你通过编辑 Objective-C 文件添加一些内容，并通过使用 Interface Builder 添加一些内容。

我从你需要添加到 `iVacationViewController.h` 文件的一些内容开始：

- 1. 转到 Xcode 项目窗口，在项目导航器窗格中，单击 `iVacation` 旁边的三角形以展开文件夹。
- 2. 从 `iVacation` 文件夹中选择 `iVacationViewController.h` — `iVacationViewController` 的头文件。
- 3. 在头文件中查找以下代码行：

```
#import <UIKit/UIKit.h>
@interface iVacationViewController : UIViewController
@end
```

- 4. 将以下四行代码（以粗体表示）键入到 iVacationViewController.h 文件中：

```
#import <UIKit/UIKit.h>
@class Destination;
@interface iVacationViewController : UIViewController
{
    Destination    *europe;
}
@end
```

@class Destination 声明 Destination 类，与之前一样。iVacationViewController 创建 Destination 对象，Destination *europe 是 iVacationViewController 用于向 Destination（模型接口）发送消息的实例变量。我向你展示如何在此示例中仅实现一个目标。在实际应用程序中，你可能会有一个目标数组。

## 添加 Outlet

以下是将你的可视化界面与 ViewController 代码连接的方法：

- 1. 在项目导航器窗格中，选择 iVacationViewController.xib 以打开 Interface Builder。
- 2. 单击“显示助理编辑器”按钮，并调整项目窗口大小，以便可以看到完整的 iPhone 屏幕，如图 17-19 所示。

助理编辑器将帮助你在用户界面元素（即 .xib 文件）与 iVacationViewController 的 Objective-C 头文件和源文件之间建立连接。助理编辑器在单独的编辑器中打开 iVacationViewController.h 文件。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_412_0.png)

图 17-19：助理编辑器。

- 3. 单击并按住文本字段，按住 Control 键，然后将文本字段拖动到助理编辑器中显示的 iVacationViewController.h 文件中，位于文件中 @end 语句的上方，如图 17-20 所示。

你正在为应用程序添加一个 outlet，它将 Objective-C 文件中的代码与 .xib 文件中的用户界面项目连接起来。iVacationViewController 类现在可以使用此 outlet 引用 iPhone 屏幕上的文本字段。Xcode 会显示一个小对话框，你需要填写以标识此连接的组件，如图 17-21 所示。

- 4. 输入 transactionField 作为连接的名称，然后单击“连接”按钮。
- 5. 对 100,000.00 标签重复上述两个步骤，并输入 balanceField 作为连接的名称。
