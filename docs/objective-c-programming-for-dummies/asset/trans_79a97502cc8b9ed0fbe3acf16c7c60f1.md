

![](img/c8314d682c4965b9dbd970a67d5e0ed1_434_0.png)

图 18-8: 将对象添加到 Main Menu.xib 中。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_434_1.png)

图 18-9: 创建 mVacationController。

你可以通过选择查看 > 助理编辑器，并选择希望助理编辑器在屏幕上如何显示来配置助理编辑器。我更喜欢将助理编辑器放在右侧，如图 18-10 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_435_0.png)

图 18-10: 使用助理编辑器建立连接。

- 5. 从文本框 Control-拖动到助理编辑器，位置在 @end 语句上方。确保 Type 下拉菜单显示 NSTextField，并将 Name 设置为 transactionField。保持 Storage 设置为 weak，然后单击 Connect。

让我试了几次才做对。Interface Builder 会为窗口中的每个 UI 组件自动添加一些布局对象，我一直选择那些对象而不是文本框。确保点击正确项目的一种方法是，从 Interface Builder 编辑器左侧的文档大纲窗格中的项目 Control-拖动到助理编辑器窗格。

你将剩余的 UI 组件连接到 mVacationController 类的方法如下：

- 1. 从 100,000.00 标签 Control-拖动到助理编辑器，位置在 @end 语句上方。确保 Type 下拉菜单显示 NSTextField，并将 Name 设置为 balanceField。保持 Storage 设置为 weak，然后单击 Connect。

- 2. 从 Cash 按钮 Control-拖动到助理编辑器，位置在 @end 语句上方。将 Connection 下拉菜单更改为 Action，并在 Name 字段中输入 spendDollars。单击 Connect。

- 3. 从 Charge 按钮 Control-拖动到助理编辑器，位置在 @end 语句上方。将 Connection 下拉菜单更改为 Action，并在 Name 字段中输入 chargeCreditCard。单击 Connect。

### 实现方法

好了，你现在已在头文件和实现文件中为 mVacationController 创建了方法和出口。接下来你需要做的是，在实现文件 mVacationController.m 中向 spendDollars: 和 chargeCreditCard: 方法添加代码。请执行以下步骤：

- 1. 返回项目导航器中的 mVacation 文件夹，选择 mVacationController.m（即 mVacationController 的实现文件）。

- 2. 在实现文件中查找以下代码行：

```
#import "mVacationController.h"
@implementation mVacationController
```

- 3. 在 #import "mVacationController.h" 之后添加以下内容：

```
#import "Destination.h"
```

- 4. 将粗体代码添加到两个操作方法中：

```
- (IBAction)spendDollars:(id)sender {
    NSLog(@"Sending a %.2f cash transaction",
    [transactionField stringValue floatValue]);
    [europe spendCash:
    [transactionField stringValue doubleValue]];
    [balanceField setStringValue:
    [[NSString alloc] initWithFormat:@"%.2f",
    [europe leftToSpend]]];
}
- (IBAction)chargeCreditCard:(id)sender {
    NSLog(@"Sending a %.2f credit card transaction",
    [transactionField stringValue floatValue]);
    [europe chargeCreditCard:
    [transactionField stringValue floatValue]];
    [balanceField setStringValue:
    [[NSString alloc] initWithFormat:@"%.2f",
    [europe leftToSpend]]];
}
```

这基本上与你在第 17 章中为 iPhone 实现所做的相同（如果对这个主题还不太熟悉，可以参考它）。不同之处在于，你不再使用 iPhone 上的 balanceField.text 和 transactionField.text，而是使用 balanceField.stringValue 和 transactionField.stringValue。还要注意，这次你不是使用点语法，而是以“常规方式”向 getter 和 setter 发送消息。

这就是连接模型和用户界面所需的所有逻辑。当然，就像 iPhone 一样，这里还有一些管道工作要做。当程序处于所有 UI 组件都已创建的阶段时，你需要创建 Destination 对象。你可以通过在 mVacationController.m 中添加以下代码来实现，位置在 @end 语句之前：

```
-(void)awakeFromNib {

   [super awakeFromNib];
   NSString* europeText = [[NSString alloc]
   initWithFormat:@"%@\n", @"Europe"];
   europe = [[Destination alloc]
   initWithCountry:europeText andBudget:10000.00
   withExchangeRate:1.25];
   [balanceField setStringValue:[[NSString alloc]
   initWithFormat:@"%*.2f",
   [europe leftToSpend]]];
}
```

这几乎与你在第 17 章中添加到 viewDidLoad: 方法的代码相同。你不是使用需要重写的 viewDidLoad，而是使用 awakeFromNib。这实际上是一个非正式协议方法，类实现此方法以便在对象从 Interface Builder .nib 文件加载后初始化应用程序信息。在归档中的所有对象都已加载和初始化后，awakeFromNib 消息会发送到从 .nib 文件加载的每个对象。这就是我在第 16 章解释非正式协议的原因之一。

### 在 Mac 上运行 mVacation

你的 OS X 应用程序现在已准备就绪。

单击运行按钮来编译并构建应用程序。

你可以在事务字段中单击以输入事务，然后单击其中一个按钮。在图 18-11 中，你看到我输入了 100 然后单击了 Cash 按钮——数学计算果然正确。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_438_0.png)

图 18-11: Mac 版本的应用程序。

你可以在网站上的示例 18 文件夹中找到完成的项目，该文件夹位于第 18 章文件夹中。

### 还剩下什么要做

就像 iPhone 应用程序一样，除了美化和额外的应用程序功能之外，你还有少量工作要做——例如，Mac 应用程序用户期望的菜单和其他用户界面功能。

### 开始的结束

现在你已经读完了《Objective-C For Dummies》，你的冒险才刚刚开始。

去写程序吧，并告诉我你的进展。你可以在 Neal 的网站 www.nealgoldstein.com 上找到关于编程和设计的信息和想法。你也可以联系 Karl，邮箱是 kgkfordummies@gmail.com。

在那之前——祝编程愉快，下次见。

## 第五部分

## 十个部分

![](img/c8314d682c4965b9dbd970a67d5e0ed1_440_0.png)

> 我已经尝试过其他所有调试方法。我们就扔扔鸡骨头，看看会发生什么。

### 本部分内容……

一路上，我一直根据我自己和其他开发者的集体经验，撒下一些智慧之言。在本部分中，我将其中一些加以系统化。

首先，我谈谈调试，并给你一些关于如何避免错误以及在哪里和如何查找错误的提示。错误是不可避免的，因此最好采取一种禅宗般的态度，与调试过程“合而为一”。

最后，我通过给你一些关于如何避免大多数新开发者在其前几个应用程序中遇到的问题的想法来结束。你可以把这看作是一张地图，标出了当你独自一人在深夜的陌生城市时应避免的地方。

## 第 19 章

### 十个调试提示

### 本章内容

- 检查分号
- 注意小写与大写术语
- 关注第一个语法错误
- 认识编译器警告的有用性
- 了解调试器的功能
- 检查发送给 nil 的消息
- 将消息发送给正确的对象
- 使用 NSLog
- 增量测试
- 解决逻辑错误

在开发应用程序时，你会发现有些事情并不完全按计划进行。这意味着你需要通读代码，找出发生了什么，更重要的是，该如何处理。

### 检查分号

分号是 Objective-C 语句的核心，漏掉一个可能会造成巨大混乱。不知何故，忘记在语句末尾加上分号是我擅长的事。因此，当我看到大量错误和警告时，尤其是在刚刚添加了几行代码后，分号是我首先检查的事项之一。如果你使用 Fix-It，Xcode 会协助你完成此操作。

