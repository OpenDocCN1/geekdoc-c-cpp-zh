

## 创建事务对象

为了开始构建一个能够管理我访问过的所有国家交易的单一数组，我想先回顾一下当前程序的工作方式。

我先为欧洲创建一笔美元交易

```
NSNumber *europeDollarTransaction = @100.00;
```

然后将其添加到 europeTransactions 数组中。目前，这个数组实际上只能持有美元交易，而且还是欧洲交易，因为当我遍历数组时，我向 europeBudget 对象发送 spendDollars: 消息：

```
for (NSNumber *aTransaction in europeTransactions) {
    [europeBudget spendDollars: aTransaction];
}
```

这种 for-in 语句的编码方式带来两个问题：

- 我需要知道数组中是什么类型的交易，以便向 Budget 对象发送正确的消息。目前，当我遍历数组时，我知道这些是美元交易，并发送 spendDollars: 消息。要使用数组处理信用卡交易，我必须创建一个新数组，然后向 europeBudget 发送 chargeForeignCurrency: 消息，如下所示：

```
for (NSNumber *aTransaction in englandTransactions) {
    [englandBudget spendDollars: aTransaction];
}
```

- 我需要知道应该向哪个 Budget 对象发送消息。当我遍历数组时，因为我知道这些是欧洲的美元交易，我向 europeBudget 对象发送 spendDollars: 消息。要使用数组处理英格兰交易，我必须创建一个新数组，然后向 englandBudget 发送 spendDollars: 消息，如下所示：

```
for (NSNumber *aTransaction in englandTransactions) {
    [englandBudget spendDollars: [aTransaction doubleValue]];
}
```

如你所见，这可能相当麻烦。我需要为每种交易类型和每个国家创建一个数组。每当我决定添加新交易或去另一个国家时，这都需要写一些代码。

未来可不太光明，是吧？这几乎让你想待在家里。

## 管理所有这些对象

这种情况并非独一无二——管理一组相似对象是你在许多应用程序中都需要做的事情。

如你所见，使用面向对象编程语言（如 Objective-C）提供的功能，可以让你在单个数组中管理所有这些对象。为此，你将使用继承来创建不同类型的交易对象（你还没有见过这个，但在下一章会看到），并利用多态性——这是我在第 3 章中提到的创建可扩展程序的方法之一。

但在此之前，我想向你展示一个使用名为 switch 语句（或 switch）的 C 控制语句来解决数组增多问题的临时“方案”。这个方案仍然需要为每个国家创建一个数组，但你可以在同一个数组中存储现金和信用卡交易。

为此，你需要扩展基于 NSNumber 的交易对象，以存储其交易类型（美元或信用卡）。然后，我将向你展示如何在 main 中使用 switch 语句，根据交易类型确定应该向 Budget 发送哪条“消费”消息（spendDollars: 或 chargeForeignCurrency:）以及金额是多少。

## 添加 Transaction 类

我首先让你将当前基于 NSNumber 的交易对象从一个包装器（主要用于将某物转换为对象的对象）更改为具有自己的实例变量和方法的真正的 Transaction 对象。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_234_0.png)

如果你一直跟随我学习，我将在第 7 章的基础上进行扩展。如果你想从你离开的地方开始使用项目的干净副本，可以使用第 9 章文件夹中第 9 章 Start Here 文件夹里网站上的项目。

我让你先向项目中添加一个新文件。（我在第 6 章中详细解释了如何操作。）请按照以下步骤操作：

- 1. 在项目导航器中选择 Classes 文件夹。

这会告诉 Xcode 将新文件放在 Classes 文件夹中。

- 2. 选择 File > New File（或按 ⌘+N）以打开新文件对话框。

- 3. 在对话框的最左侧列中，先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 类模板。单击 Next。你会看到一个要求提供更多信息的新屏幕。

- 4. 在 Class 字段中输入 Transaction，并确保在下拉菜单的 Subclass of 中选择了 NSObject。然后单击 Next。Xcode 会显示通常的文件保存屏幕。默认位置即可。

- 5. 单击 Create。

现在是阅读第 2 章（“了解 Xcode 文本编辑器”部分）的好时机。我解释的许多功能现在对你更有意义，尤其是 Counterpart 按钮，它可以在头文件（或接口文件 .h）和实现文件（.m）之间切换。

我发现此时双击 Transaction.h 在新窗口中打开它很有用。

要添加新的 Transaction 类，你需要做三件事：

- 1. 添加 Transaction 类接口。
- 2. 添加 Transaction 类实现。
- 3. 更新 Budget 类。

### 添加 Transaction 类接口

导航到 Transaction.h 文件，并添加清单 9-1 中显示的粗体代码。（我删除了，并将继续删除 Xcode 在创建 .h 和 .m 文件开头时插入的注释——如果你喜欢，可以随意保留你的注释。）

### 清单 9-1：新的 Transaction 类接口

```
#import <Foundation/Foundation.h>

typedef enum { cash, charge } transactionType;

@interface Transaction : NSObject
{
    transactionType type;
    NSNumber *amount;
}

- (void) createTransaction: (double) theAmount
ofType: (transactionType) atype;
- (NSNumber *) returnAmount;
- (transactionType) returnType;
@end
```

这个 Transaction 类完成了你需要的功能——它同时存储金额和类型。为此，你做了以下事情：

- 1. 为了知道是什么类型的交易，你使用 typedef 创建了一个新类型 TransactionType（我在第 5 章中解释 typedef，如果你对我的操作有些模糊，可以参考该章），以及一个实例变量 type。你将对美元交易使用 cash，对信用卡交易使用 charge：

```
typedef enum { cash, charge } transactionType;
transactionType type;
```

- 2. 你添加了一个实例变量 amount，即交易的值。

- 3. 你声明了三个新方法：

```
- (void) createTransaction: (double) theAmount
ofType: (transactionType) atype;
- (NSNumber *) returnAmount;
- (transactionType) returnType;
```

第一个方法只是用类型和金额初始化对象。（我在第 12 章中详细解释初始化。）第二个和第三个方法分别返回交易的金额和交易类型（cash 或 charge）。如你现在可能知道的，你不应该直接访问对象的实例变量，这两个方法允许 main 获取所需的数据。在第 14 章中，我将向你展示一种让 Objective-C 为你创建此类方法的方法（使用声明属性）。

### 添加 Transaction 类实现

现在你已经创建了类接口，需要实现它。

在 Transaction.m 文件中，添加清单 9-2 中显示的粗体代码。

### 清单 9-2：新的 Transaction 类实现

```
#import "Transaction.h"
@implementation Transaction
- (void) createTransaction: (double) theAmount ofType:
(transactionType) aType{
    type = aType;
    amount = @( theAmount );
}
- (NSNumber *) returnAmount {
    return amount;
}
- (transactionType) returnType {
    return type;
}
@end
```

这实现了我在接口中声明的方法。

现在我已经创建了具有金额并知道交易类型的交易对象，我可以将现金和信用卡交易放在同一个数组中，并使用 switch 语句来确保向 Budget 对象发送正确的消息。

## 使用 switch 语句

switch 语句是一种控制语句。控制语句用于在出现特定条件时确定该做什么。我在第 4 章中介绍了其中一种，即 if 语句。本章稍后，在“飞跃：跳转语句”部分，我将向你介绍其余的 C 语句。虽然这类语句在面向对象编程中可能很有用，但你需要特别小心如何使用它们。

不过目前，你将使用 switch 语句。

我想回顾你将添加的实现 switch 语句的代码：

```
switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
        [aTransaction returnAmount]];
        break;
    case charge:
```

