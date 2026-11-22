

```objc
#import "Transaction.h"

@implementation Destination

- (id) initWithCountry: (NSString*) theCountry andBudget:
(double) budgetAmount withExchangeRate:
(double) theExchangeRate{
if (self = [super init]) {
transactions = [[NSMutableArray alloc]
initWithCapacity:10];
}
// theBudget = [[Budget alloc] initWithAmount:
// budgetAmount withExchangeRate: theExchangeRate];
thebudget = [[Budget alloc]
initWithAmount:budgetAmount forDestination:self];
// exchangeRate = theExchangeRate;
self.exchangeRate = theExchangeRate;
// country = theCountry;
[self setCountry:theCountry];
NSLog (@"I'm off to %@", theCountry);

return self;
}

- (void) spendCash: (double)amount{
Transaction *aTransaction = [[CashTransaction alloc]
initWithAmount: amount forBudget: thebudget];
[transactions addObject:aTransaction];
[aTransaction spend];
}

- (void) chargeCreditCard: (double) amount{
Transaction *aTransaction = [[CreditCardTransaction
alloc] initWithAmount: amount forBudget:
thebudget];
[transactions addObject:aTransaction];
[aTransaction spend];
}

- (double) leftToSpend {
return [thebudget returnBalance];
}

@end
```

你对 Destination 执行了以下操作：

- 1. 你更改了 Budget 的 init 方法，该方法将在下一节中解释。

你不得不更改 Budget 的 init 方法，以传入对 Destination 对象的引用。Budget 需要它来发送消息以获取 exchangeRate。

- 2. 你使用访问器将 initWithCountry:andBudget:withExchangeRate: 方法中的 theExchangeRate 参数通过点语法赋值给 exchangeRate 实例变量：

```objc
self.exchangeRate = theExchangeRate;
```

- 3. 你使用访问器将 initWithCountry:andBudget:withExchangeRate: 方法中的 theCountry 参数通过 Objective-C 消息赋值给 country 实例变量：

```objc
[self setCountry:theCountry];
```

## 使用访问器从对象获取数据

既然你已经创建了这些访问器，现在可以使用它们了。你需要对 Budget.m 和 Budget.h 进行一些更改，如清单 14-3 和 14-4 所示。请按以下步骤操作，使 Budget 类满足 Destination 类的要求：

- 1. 首先删除清单 14-3 中加粗、斜体、加下划线的代码，并将加粗的代码添加到 Budget.m 中

### 清单 14-3：Budget.m

```objc
#import "Budget.h"
#import "Destination.h"

@implementation Budget

//- (id)initWithAmount: (double) aBudget
withExchangeRate: (double) anExchangeRate {
// if (self = [super init]) {
// exchangeRate = anExchangeRate;
// budget = aBudget;
// }
}

// return self.//
//

- (id) initWithAmount: (double) aBudget forDestination: (Destination*) aDestination {
    if (self = [super init]) {
    self.destination = aDestination;
    budget = aBudget;
    }
    return self;
}

- (void) spendDollars: (double) dollars {
    budget -= dollars;
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
//exchangeTransaction = foreignCurrency*exchangeRate;
    [self setExchangeRate];
    budget -= transaction;
}

- (double) returnBalance {
    return budget;
}

@end
```

你添加了 #import "Destination.h"，以便编译器在看到发送给 Destination 对象的消息时不会报错。你还做了以下操作：

- a. 修改了 init 方法，将指向 Destination 对象的指针作为参数添加进去，并删除了 anExchangeRate 参数。你还将指向 Destination 对象的指针存储在一个新属性 destination 中，你将稍后将其添加到 Budget.h 中。

- b. 修改了 chargeForeignCurrency:，以使用 getter 访问器 exchangeRate 从 Destination 对象获取汇率。

你可能还注意到，你保留了之前编写的 returnBalance，而不是用访问器替换它。为什么我没有让你把它也设为属性呢？

我（如你所料）对属性有一些明确的看法和真正复杂的感受，我将在下一节中解释。不过，现在你先完成对 Budget.h 的更改。

- 2. 删除清单 14-4 中加粗、斜体、加下划线的代码，并将加粗的代码添加到 Budget.h 中。

### 清单 14-4：Budget.h

```objc
#import <Foundation/Foundation.h>
@class Destination;
@interface Budget : NSObject {
    float    exchangeRate;
    double   budget;
    double   exchangeTransaction;
}
@property (nonatomic) Destination *destination;
//(id) initWithAmount: (double) aBudget withExchangeRate:
//    (double) anExchangeRate;
- (id) initWithAmount: (double) aBudget
    forDestination: (Destination*) aDestination;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) euros;
- (double) returnBalance;
@end
```

这里没有什么意外。你添加了 @class 语句以让编译器满意；添加了新属性 destination；并对 init 方法声明做了与实现部分相同的更改。

现在，查看清单 14-5，它显示了对 main.m 的更改，以便你按需设置汇率。

- 3. 将清单 14-5 中加粗的代码添加到 main（文件 main.m）中。

### 清单 14-5：在 main.m 中修改 main

```objc
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
@autoreleasepool {
NSString* europeText = [[NSString alloc]
initWithFormat:@"%@ %@", @"Europe"]];
Destination* europe = [[Destination alloc]
    initWithCountry:europeText andBudget:1000.00
    withExchangeRate:1.25];
[europeText release];
NSLog(@"Remaining budget %.2f", [europe
    leftToSpend]);
NSString* englandText = [[NSString alloc]
    initWithFormat:@"%@ %@", @"England"]];
Destination* england = [[Destination alloc]
    initWithCountry:englandText andBudget:2000.00
    withExchangeRate:1.50];
[englandText release];

for (int n = 1; n < 2; n++) {
    double transaction = n*100.00;
    NSLog(@"Sending a %.2f cash transaction",
        transaction);
    [europe spendCash:transaction];
    NSLog(@"Remaining budget %.2f", [europe
        leftToSpend]);
    NSLog(@"Sending a %.2f cash transaction",
        transaction);
    [england spendCash:transaction];
    NSLog(@"Remaining budget %.2f", [england
        leftToSpend]);
}
[europe setExchangeRate:1.30];
[england setExchangeRate:1.40];

int n = 1;
while (n < 4) {
    double transaction = n*100.00;
    NSLog(@"Sending a %.2f credit card transaction",
        transaction);
    [europe chargeCreditCard:transaction];
    NSLog(@"Remaining budget %.2f", [europe
        leftToSpend]);
    NSLog(@"Sending a %.2f credit card transaction",
        transaction);
    [england chargeCreditCard:transaction];
    NSLog(@"Remaining budget %.2f", [england
        leftToSpend]);
    n++;
}
return 0;
}
```

在 main 中你所做的就是重新添加 @autorelease 池块，它有助于 ARC 管理程序将经历的一些内存分配。你还向 europe 和 england 两个对象发送了 setExchangeRate: 消息，以更新各自的汇率，替换掉你最初初始化它们时的 exchangeRate 值。

注意这一切是多么容易。

- 4. 单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
I'm off to Europe
I'm off to England
Sending a 100.00 cash transaction
Remaining budget: 900.00
Sending a 100.00 cash transaction
Remaining budget: 1900.00
Sending a 100.00 credit card transaction
Remaining budget: 770.00
Sending a 100.00 credit card transaction
Remaining budget: 1760.00
Sending a 200.00 credit card transaction
Remaining budget: 510.00
Sending a 200.00 credit card transaction
Remaining budget: 1480.00
Sending a 300.00 credit card transaction
Remaining budget: 120.00
Sending a 300.00 credit card transaction
Remaining budget: 1060.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_341_0.png)

你可以在网站的 Example 14 文件夹中找到完成的项目，该文件夹位于 Chapter 14 文件夹中。

## 正确使用属性

你刚才在 Destination 对象中对汇率和国家数据所做的操作，乍一看可能有点没意义。如果面向对象编程的目的是封装数据，那么是允许直接访问数据，还是强迫数据的使用者发送消息并让提供者编写 @property 语句，真的有什么区别吗？这看起来真的像是多余的代码，而整个数据封装的事情似乎是个骗局。

