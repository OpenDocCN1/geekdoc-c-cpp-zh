

好了，你已经声明了方法：接下来你要做的是将 spendDollars: 和 chargeCreditCard: 方法添加到实现文件 iVacationViewController.m 中。请按照以下步骤操作：

- 1. 返回项目导航器中的 Classes 文件夹，并选择 iVacationViewController.m — 即 iVacation ViewController 的实现文件。

你也可以通过单击“显示标准编辑器”按钮来隐藏助理编辑器，以腾出更多空间。

- 2. 在实现文件中查找以下代码行：

```
#import "iVacationViewController.h"
@implementation iVacationViewController
```

- 3. 在 #import "iVacationViewController.h" 之后添加以下内容：

```
#import "Destination.h"
```

- 4. 将以下加粗行添加到 spendDollars: 方法中：

```
-(IBAction)spendDollars:(id)sender{
    NSLog(@"Sending a %.2f cash transaction",
        [transactionField.text
        floatValue]);
    [europe spendCash:[transactionField.text
        doubleValue]];
    balanceField.text = [[NSString alloc] initWithFormat:
        @"%.2f",[europe
        leftToSpend]];
}
```

- 5. 将以下加粗行添加到 chargeCreditCard: 方法中：

```
-(IBAction)chargeCreditCard:(id)sender {
    NSLog(@"Sending a %.2f credit card transaction",
        [transactionField.text floatValue]);
    [europe chargeCredit:[transactionField.text
        doubleValue]];
    balanceField.text = [[NSString alloc] initWithFormat:
        @"%.2f",[europe
        leftToSpend]];
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_419_0.png)

请注意，我仍在调试器控制台中跟踪程序的运行情况。

balanceField.text 是 UILabel 对象中的一个属性，指向标签应显示的文本。在此示例中，你让它显示的是你创建的用于显示余额的字符串：

```
[[NSString alloc] initWithFormat:
 @"$%.2f", [europe leftToSpend]];
```

我想提醒你，当以这种方式（使用点语法）为属性赋值时，你实际上是在调用 setter 方法。你本可以将该语句编写为

```
[balanceField setText:[[NSString alloc] initWithFormat:
 @"$%.2f", [europe leftToSpend]]];
```

transactionField.text 也是如此。本可以将其编写为

```
[europe spendCash:[[transactionField text] floatValue]];
```

这段代码应该很熟悉，因为这基本上就是你在过去几章中用来向 Destination 对象发送事务的方式。此处的唯一区别是事务金额。不再使用你一直使用的固定值，而是获取用户输入的事务金额。你可以通过向视图中的 TransactionField 对象发送消息来获取它，使用在接口文件中声明的出口来检索用户输入的文本。（请注意，使用 NSString 方法将字符串转换为浮点数是多么容易。）

同样，不再使用你过去用来显示剩余余额的 NSLog 语句，而是通过 balanceField 出口向 UILabel 发送消息以更新其文本并在视图中显示它。

这就是连接模型和用户界面所需的全部逻辑——当然，还有一些收尾工作要做，所以我开始动手。请按照以下步骤实现剩余代码，以便你的 iVacation 应用可以在 iPhone 模拟器中运行：

- 1. 向下滚动 iVacationViewController.m 的代码，直到到达以下行：

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view,
    // typically from a nib.
}
```

- 2. 添加以下加粗代码行：

```
- (void)viewDidLoad {
[super viewDidLoad];
// Do any additional setup after loading the view,
typically from a nib.
NSString *europeText = [[NSString alloc]
initWithFormat: @"%@%@", @"Europe"];
europe = [[Destination alloc]
initWithCountry:europeText andBudget:10000.00
initWithCurrency:@"%@,%.2f", [europe leftToSpend]];
NSString *balanceFieldText = [[NSString alloc]
initWithFormat: @"balanceFieldText";
balanceField.text = balanceFieldText;
}
```

viewDidLoad 是你正在重写的视图控制器方法。同样，代码中没有什么意外之处。唯一的区别是，我向 balanceField 添加了一条消息，用起始预算对其进行初始化，你可能已经注意到，我将其提高到了 10,000 美元。当然，在“真实”的应用程序中，你会提供一种方式让用户在视图中输入起始预算。

- 3. 选择“文件”>“保存”或按 ⌘+S 保存你所做的更改。

## 在模拟器中运行 iVacation

你的 iVacation 应用现在已准备好运行。你创建了用户界面，将按钮、标签和文本字段与管理一切的视图控制器连接起来，并添加了之前所有章节中的代码，以便使用 iPhone 在度假预算上创建和执行事务。

返回 Xcode 项目窗口，单击项目窗口工具栏上的“运行”按钮。

这将启动 iPhone 模拟器。图 17-26 显示了如果你在文本字段中单击、输入 100（单击模拟器键盘或使用 Mac 键盘），然后单击“现金”按钮时会发生什么。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_421_0.png)

你可以在网站上的 Example 17 文件夹中找到完成的项目，该文件夹位于 Chapter 17 文件夹中。

坦率地说，我本可以在这个用户界面的美观性上做得好得多，在向用户展示之前，我会改进的。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_422_0.png)

图 17-26：在文本字段中单击以输入事务。

## 最后的说明

这就结束了！对于那些以前从未编程过的人来说，你可能会觉得，正如你所期望（我也承诺的那样），本书中描述的编程相当容易。但对于那些有编程经验的人来说，使用面向对象编程完成事情的便捷程度可能会让人真正叹为观止。当我以这种方式编码时，我仍然感觉自己像个在糖果店里的孩子。

虽然要将 iVacation 转变为实用应用程序，你还有很多工作要做，包括保存数据，但你现在拥有探索独立扩展此应用程序的知识和技能——所以大胆去做吧！

## 添加 Mac 用户界面

### 本章内容

- 轻松地为模型添加用户界面
- 使用 Interface Builder 创建用户界面
- 向视图添加控件
- 创建视图控制器
- 在 Mac 上运行应用程序

在本章中，我将兑现自第 11 章以来一直在谈论的承诺的第二部分——如果你创建了正确的类结构，添加用户界面将非常容易。

既然你已经看到将应用程序组件添加 iPhone 用户界面是多么容易，我将向你展示如何为 Mac OS 做同样的事情。虽然基本思路相同，但你会发现一些细节上的差异，我将在本章中解释。

### 创建你的项目

与 iPhone 一样，你将在 Xcode 项目中工作。请按照以下步骤创建 Mac 应用程序项目：

- 1. 如果 Xcode 未运行，请启动它。
- 2. 选择“文件”>“新建”>“项目”以创建新项目。你也可以按 Shift+⌘+N。
- 3. 在“新建项目”窗口中（参见图 18-1），单击 OS X 标题下的“应用程序”。

与之前一样，当你选择模板时，主窗格下方会显示模板的简要描述。如你所知，这些选项中的每一个实际上都是生成一些代码的模板。在过去，当你使用命令行工具时，该代码非常少。然而，现在你将看到更多代码。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_425_0.png)

图 18-1：新建项目助理。

- 4. 从显示的选项中选择“Cocoa 应用程序”，然后单击“下一步”。

Xcode 随后会要求提供更多信息。

- 5. 在“产品名称”字段中输入名称 mVacation，类前缀也设为 mVacation。将“App Store 类别”保留为“None”，确保选中“使用自动引用计数”复选框，其余所有复选框均取消选择，如图 18-2 所示。然后单击“下一步”。

Xcode 会询问你将项目保存在何处。

- 6. 单击“创建”以将项目保存到默认位置。

- 7. 在项目导航器窗格中（项目窗口左侧），单击 mVacation 和 Supporting Files 文件夹旁边的三角形以展开它们。

图 18-3 显示了你创建 OS X 项目后 Xcode 打开的项目窗口。你只注意到一个 mVacationAppDelegate 类，而没有对应 iVacationViewController 的内容。这是 iPhone 和 OS X 模板之间的一个区别。你将创建一个类来完成上一章中 iVacationViewController 所做的相同事情，但目前，你将使用 Interface Builder 添加用户界面。

