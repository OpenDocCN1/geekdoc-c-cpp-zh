

你在此类中声明的方法和实例变量将使你能够执行以下操作：

- 1. `createWithCountry:andBudget:withExchangeRate:` 的参数将使你能够使用你要前往的国家（如你所见，在重构代码时，我让你添加可使用的额外功能）、你想要预算的金额以及当前汇率来初始化一个新的 `Destination`。

- 2. 创建之前在 `main` 中创建的 Budget 对象。这是“退出/进入 main”部分的第一个目标。

- 3. 创建并管理一个 `Transaction` 数组。这支持本章前面“退出/进入 main”部分中的第二个目标。

- 4. 使 `main`（控制器代理）能够通过发送 `spendCash:` 和 `chargeCreditCard:` 消息将交易金额发送给 `Destination` 对象。然后，`Destination` 对象又可以创建并管理相应的 `Transaction` 对象，并向它们发送 `spend:` 消息。这是“退出/进入 main”部分中第二个目标的其余部分。

- 5. 使 `main`（通过发送 `leftToSpend` 消息）能够向模型请求其需要交付给代理用户界面的信息。这将显示预算中还剩多少钱。

注意引用其他对象的实例变量——`transactions` 数组和 `theBudget`。这是构成复合对象及其工作方式的模型——使用其他对象来分配工作。

面向对象程序员喜欢将像 `Destination` 这样的复合对象视为与其部分具有“has a”关系。例如，目的地“has a”预算。

现在，是时候来看看如何实现这些方法了。

## 实现这些方法

将清单 11-3 中的粗体代码输入到 `Destination.m` 文件中。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_286_0.png)

### 清单 11-3: Destination.m

```objective-c
#import "Destination.h"

#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
#import "Transaction.h"

@implementation Destination

- (void) createWithCountry: (NSString*) theCountry
        andBudget: (double) budgetAmount
        withExchangeRate: (double) theExchangeRate{
    transactions = [[NSMutableArray alloc]
        initWithCapacity:10];

    theBudget = [Budget new];
    [theBudget createBudget:budgetAmount
        country: theCountry
        withExchangeRate:theExchangeRate];
    NSLog (@"I'm off to %@", theCountry);
}

- (void) spendCash: (double) amount {
    Transaction *aTransaction = [CashTransaction new];
    [aTransaction createTransaction:amount
        forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

- (void) chargeCreditCard: (double) amount {
    Transaction *aTransaction = [CreditCardTransaction new];
    [aTransaction createTransaction:amount
        forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

- (double) leftToSpend {
    return [theBudget returnBalance];
}

@end
```

这一切都相当简单直接。它要么是之前在 `main` 中完成的工作，要么是实现新功能的新代码。

此新功能如下：

- - 新方法 leftToSpend：正如我所说，它是为了向用户界面提供显示所需的数据。（这也要求向 Budget 添加一个新方法，如你接下来所见。）

- - 新的 NSLog 语句：

```objective-c
NSLog (@"I'm off to %@", theCountry);
```

Destination 中的此语句不打算成为用户界面的一部分——你只是将其包含在内以跟踪程序执行（我也用它来在第 13 章中说明一些关于内存管理的要点）。它使用我新定义的 country 实例变量。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_288_0.png)

你可能会注意到 Xcode 将 leftToSpend 方法中的一行代码标记为错误。Xcode 是正确的：语句 return [theBudget returnBalance]; 正在尝试向 Budget 对象发送 returnBalance 消息，但你尚未修改 Budget.h 或 Budget.m 文件。Xcode 是你忠实的仆人，指出它看到的是一个错误。你可以安全地忽略此问题，因为接下来我会让你输入对 Budget 的修改。

## 修改 Budget 类

完成 Destination 对象作为模型接口的功能实现需要对 Budget 类进行更改。因为 Destination 对象负责向控制器报告剩余可花费金额，它需要从 Budget 对象获取该金额，因此你需要向 Budget 添加一个名为 returnBalance 的新方法。并且，与将所有代码重构以将所有用户界面功能从模型对象中移出一致，你还需要从 Budget 中删除“用户界面”——即 NSLog 语句。你可以通过执行以下步骤来完成所有这些操作：. .

- 1. 删除 Budget.m 文件中清单 11-4 的粗体、斜体、下划线代码。然后添加粗体代码。

### 清单 11-4: Budget.m

```objective-c
#import "Budget.h"

@implementation Budget

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate {

exchangeRate = anExchangeRate;
budget = aBudget;
}

- (void) spendDollars: (double) dollars {
budget -= dollars;
//NSLog(@"Converting %.2f US dollars into foreign currency leaves $.2f", dollars, budget);
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
exchangeTransaction = foreignCurrency*exchangeRate;
budget -= exchangeTransaction;
//NSLog(@"Charging %.2f in foreign currency leaves $.2f", foreignCurrency, budget);
}

- (double) returnBalance {
return budget;
}

@end
```

- 2. 将清单 11-5 中的粗体代码添加到 Budget.h 文件。

### 清单 11-5: Budget.h

```objective-c
#import <Foundation/Foundation.h>

@interface Budget : NSObject {
float exchangeRate;
double budget;
double exchangeTransaction;
}

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) foreignCurrency;
- (double) returnBalance;
@end
```

## 从 Transaction 对象中删除 UI 类型功能

由于你正在将所有用户界面功能从模型中移出，因此可以删除 CashTransaction 和 CreditCardTransaction 使用的 Transaction 的 trackSpending 消息。你在 `main` 中实现可比功能。

删除清单 11-6 到 11-9 中的粗体、斜体、下划线代码。

### 清单 11-6: Transaction.h

```objective-c
#import <Foundation/Foundation.h>
@class Budget;
@interface Transaction : NSObject {
    Budget *budget;
    NSNumber *amount;
}
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget;
- (void) spend;
//- (void) trackSpending: (double) theAmount;
@end
```

### 清单 11-7: Transaction.m

```objective-c
#import "Transaction.h"
#import "Budget.h"
@implementation Transaction
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget {
    budget = aBudget;
    amount = @( theAmount );
}

- (void) spend {
}

//- (void) trackSpending: (double) theAmount {
//-     NSLog(@"You are about to spend another %.2f",
//-             theAmount);
//- }

@end
```

### 清单 11-8: CashTransaction.m

```objective-c
#import "CashTransaction.h"
#import "Budget.h"

@implementation CashTransaction

- (void) spend {

//[self trackSpending:[amount doubleValue]];
[budget spendDollars:[amount doubleValue]];
}

@end
```

### 清单 11-9: CreditCardTransaction.m

```objective-c
#import "CreditCardTransaction.h"
#import "Budget.h"

@implementation CreditCardTransaction

- (void) spend {

//[super trackSpending:[amount doubleValue]];
[budget chargeForeignCurrency:[amount doubleValue]];
}

@end
```

## 编写新的 main

这就只剩下 `main` 了。正如我所说，那里剩余的功能充当用户界面和控制器的代理。

因为你需要对 `main` 进行的更改非常重大，因此更容易删除 `main` 中的所有内容并从头开始。因此，在 `main.m` 文件中，用清单 11-10 替换 `main`。（请注意，你不再需要 `main` 中那个长长的 #imports 列表，如以下代码所示，因为现在它与模型的唯一接口是通过 `Destination`。）

```objective-c
#import "Budget.h"
#import "Transaction.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
```

### 清单 11-10: Vacation.m 中的新 main 函数

```objective-c
#import <Foundation/Foundation.h>
#import "Destination.h"

int main (int argc, const char * argv[]) {
 Destination* europe = [Destination new];
 NSString* europeText = [[NSString alloc]
 initWithFormat:@"%@, %@Europe"];
 [europe createWithCountry:europeText andBudget:1000.00
 withExchangeRate:1.25];
 Destination* england = [Destination new];
 NSString* englandText = [[NSString alloc]
 initWithFormat:@"%@, %@England"];
 [england createWithCountry:englandText andBudget:2000.00
 withExchangeRate:1.50];

 for (int n = 1; n < 2; n++) {
 double transaction = n*100.00;
 NSLog(@"Sending a %.2f cash transaction", transaction);
 [europe spendCash:transaction];
 NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
 NSLog(@"Sending a %.2f cash transaction", transaction);
 [england spendCash:transaction];
 NSLog(@"Remaining budget %.2f", [england leftToSpend]);
 }

 int n = 1;
```

