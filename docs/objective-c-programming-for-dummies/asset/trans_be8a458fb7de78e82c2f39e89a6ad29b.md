

## 使用协议

Objective-C 语言提供了一种方式，可以将方法列表（包括声明的属性）正式声明为协议。该语言和运行时系统支持正式协议。例如，编译器可以根据对象采用的协议来检查类型，对象可以报告是否符合某个协议。

## 声明协议

你使用 @protocol 指令来声明正式协议。如果你想创建一个 TransactionDelegate 协议，要求其代理实现 spend 消息（如其子类一样），你可以编写以下代码：

```
@protocol TransactionDelegate
@required
- (void) spend: (Transaction *) aTransaction;
@optional
- (void) transaction: (Transaction *) transaction spend:
    (double) amount;
@end
```

方法可以是可选的或必需的。如果你没有将方法标记为可选，则默认认为它是必需的；但你可以通过使用 @required 关键字来明确此指定。

我使用了一个必需方法 spend: 和一个可选方法 transaction:spend: 来声明 TransactionDelegate 协议。

更正式的表示形式是

```
@protocol ProtocolName
method declarations
@end
```

方法 transaction: (Transaction*) transaction spend: (double) amount 可能看起来有点奇怪。方法名是 transaction:spend:，你在一些框架协议中会看到这种示例，其中委托对象的指针是方法的第一个参数。

在第 17 章中，你将看到可以使用 Interface Builder 将对象连接到其代理。或者，你可以通过委托对象的 `setDelegate:` 方法或 `delegate` 属性以编程方式设置连接。在本章中，我将向你展示如何以编程方式设置连接。

通常，协议声明位于定义它的类的文件中。因此，你将在其自己的文件 `TransactionDelegate.h` 中创建 `TransactionDelegate` 协议声明。

## 创建协议

你从定义协议开始，因为这是最简单的步骤。你不会影响项目中当前的类；你只是添加一些将来会用到的东西。

如果你一直跟随我学习，我现在将扩展你在第 15 章中所做的内容。如果你想从干净的副本开始，可以使用网站上第 16 章 Start Here 文件夹中的项目。

要创建 `TransactionDelegate` 协议，请执行以下操作：

- 1. 在项目导航器中选择 `Classes` 组，然后选择 File>New File（或按 ⌘+N）以打开新文件对话框。
- 2. 在对话框最左侧的列中，首先在 Mac OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 协议，如图 16-1 所示。单击 Next。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_381_0.png)

- 3. 在 Protocol 字段中输入 TransactionDelegate，然后单击 Next。
- 4. 单击 Create 将文件添加到项目并将其保存在默认位置。

你现在已将单个文件 TransactionDelegate.h 添加到项目中。每当你想要创建可以作为 Transaction 对象代理的类时，都会使用此协议作为起点。

- 5. 将清单 16-1 中粗体显示的代码添加到 TransactionDelegate.h。

## 清单 16-1：TransactionDelegate 协议

```
#import <Foundation/Foundation.h>
@class Transaction;

@protocol TransactionDelegate <NSObject>

@required
- (void) spend: (Transaction*) aTransaction;

@optional
- (void) transaction: (Transaction*) aTransaction
    spend: (double) anAmount;

@end
```

你已创建代理协议——即代理对象必须实现的一组方法，以及使用该代理的类可以执行的方法。接下来，你将向 Transaction 类添加代码，以使其在分配了 TransactionDelegate 对象时能够调用该对象。

## 向 Transaction 添加代理

到目前为止，你已创建一个协议，该协议定义了 Transaction 类应如何处理 spend: 方法。现在，委托 Transaction 的责任是调用其代理中的 spend: 方法。以下是在 Transaction 中执行此操作的方法：

- 1. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 Transaction.h 文件中。

```
#import <Foundation/Foundation.h>
#import "TransactionDelegate.h"
@class Budget;

@interface Transaction : NSObject {
//Budget *budget1;
//(NSNumber *amount;
NSString *name;
}
- (id) initWithAmount: (double) theAmount forBudget:
    (Budget*) aBudget;
- (void) spend;
@property (nonatomic) Budget *budget;
@property (nonatomic, id<TransactionDelegate> delegate);
@property (nonatomic,readonly) NSNumber *amount;
@end
```

你在这里做了几件事：

- a. 添加了实例变量 delegate。这是实现你在协议中指定的行为的对象。该对象声明为 id<TransactionDelegate>，以便编译器知道该对象实现了 TransactionDelegate 协议，并且 Xcode 可以在你尝试分配未实现该协议的对象时通知你。
- b. 删除了 budget 和 amount 实例变量。这些变量将重新创建为属性。
- c. 添加了三个属性：一个用于设置代理，另外两个用于允许代理访问 amount 和 budget 实例变量。这样做意味着你需要更改 CashTransaction.m 和 CreditCardTransaction.m 中的代码，但更改非常简单，你可以在更改 Transaction.m 后处理。

- 2. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 Transaction.m 文件中。

```
#import "Transaction.h"
#import "Budget.h"

@implementation Transaction
- (void) spend {
    if (self.delegate)
    {
    [self.delegate spend:self];
    }
}

- (id) initWithAmount: (double) theAmount forBudget:
    (Budget*) aBudget {
    if (self = [super init]) {
        //budget = aBudget;
        //amount = @(theAmount);
        self.budget = aBudget;
        self.amount = @(theAmount);
        return self;
    }
}

@end
```

你修改了 budget 和 amount 值的赋值语句，因为你将它们更改为属性，因此现在你的代码必须将其用作属性。将 budget 和 amount 更改为属性使其他类（例如 ATMTransactionDelegate）能够直接访问它们。

为了确保 Transaction 的子类尊重将 budget 和 amount 实现为属性，你需要按以下方式修改 CashTransaction.m 和 CreditCardTransaction.m：

- 1. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 CashTransaction.m 文件中。

```
- (void) spend {
    //[budget spendDollars: amount];
    [self.budget spendDollars: self.amount];
}
```

- 2. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 CreditCardTransaction.m 文件中。

```
- (void) spend {
    //[budget chargeForeignCurrency: [amount
    doubleValue]];
    [self.budget chargeForeignCurrency: [self.amount
    doubleValue]];
}
```

对 CashTransaction.m 和 CreditCardTransaction.m 的更改只是确保你的代码在父类中正式遵守将 budget 和 amount 实现为属性的要求。

到目前为止，Destination 从未创建过 Transaction 对象，其 spend: 方法也从未被调用过。然而，使用代理需要创建 Transaction 对象，这些对象在 Transaction 对象的 spend: 方法中调用代理的 spend: 方法。

由于这是正式协议，我可以假设，因为 spend: 是 @required，代理对象会实现它——如果类声明采用协议但未实现必需方法，编译器将拒绝构建你的程序。对于可选方法，我需要在执行前确定消息是否已实现。要了解可选方法 transaction:spend: 是否已由代理实现，我可以向代理发送此消息：

```
if ([delegate respondsToSelector:
    @selector(transaction:spend:)])
```

respondsToSelector: 是 NSObject 方法，用于告知是否已实现某个方法。因为我将 spend: 方法设为 @required，并且代理对象必须采用协议 TransactionDelegate，所以我不需要确定这一点。然而，我想向你展示 Objective-C 运行时可用的信息量有多大，以及如何为正式协议的可选方法和非正式协议的所有方法实现代理。

## 采用协议

采用协议在某些方面类似于声明超类。在这两种情况下，你都在向类添加方法。当你使用超类时，你添加的是继承的方法；当你使用协议时，你添加的是协议列表中声明的方法。类通过在超类名称后的尖括号中列出协议来采用正式协议：

```
@interface ClassName : ItsSuperclass < protocol list >

```

类可以采用多个协议，如果是这种情况，协议列表中的名称由逗号分隔：

```
@interface Translator : NSObject < English, Italian >

```

与其他任何类一样，你可以向采用协议的类添加实例变量、属性，甚至非协议方法。

在以下代码中，你将创建一个新类 ATMTransactionDelegate，它采用你刚才创建的 TransactionDelegate 协议。

使用以下步骤将类 ATMTransactionDelegate（将采用 TransactionDelegate 协议）添加到你的项目中：

