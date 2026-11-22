
## 清单 15-2: 新的改进版 plist

```
//NSString* appDataPath = @"/Users/Karl/Desktop/Example
    15A/AppData.plist";
NSString* appDataPath = @"/Users/Karl/Desktop/Example 15B/
    AppData.plist";
NSMutableDictionary* appDictionary = [NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
NSDictionary* europeDictionary = appDictionary[@"Europe"];
NSDictionary* englandDictionary = europeDictionary[@"England"];
//NSString* europeSymbol = [NSString alloc]
    initWithFormat:@"%s",
    [appDictionary valueForKey:@"Europe"];
NSString* europeSymbol = [NSString alloc] initWithFormat:
    @"%s", europeDictionary[@"Symbol"];
//NSString* englandSymbol = [NSString alloc]
    initWithFormat:@"%s",
    [englandDictionary valueForKey:@"England"];
NSString* englandSymbol = [NSString alloc] initWithFormat:
    @"%s", englandDictionary[@"Symbol"];
```

- 3. 单击项目窗口工具栏上的运行按钮，以构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
I'm off to Europe
I'm off to England
Sending a $100.00 cash transaction
Remaining budget $900.00
Sending a $100.00 cash transaction
Remaining budget $1900.00
Sending a €100.00 credit card transaction
Remaining budget $770.00
Sending a £100.00 credit card transaction
Remaining budget $1760.00
Sending a €200.00 credit card transaction
Remaining budget $510.00
Sending a £100.00 credit card transaction
Remaining budget $1480.00
Sending a €300.00 credit card transaction
Remaining budget $120.00
Sending a £100.00 credit card transaction
Remaining budget $1060.00
```

你可以在网站上的示例 15B 文件夹中找到完成的项目，该文件夹位于第 15 章文件夹中。

### 修改 plist

关于 plist 有一点是，它们可以被修改。虽然你不想直接修改将要使用的系统级文件（如偏好设置——你应该改用提供的 API），但对你自己的文件可以随意修改。

如我所说，此应用程序的一个局限是，每次运行时，你都从一个干净的预算开始。虽然从幻想角度来看这很有趣，但它无法帮助你管理资金。所以，因为美好的事物总有结束，你开始跟踪剩余预算。每次运行程序时，你都从上次停止的地方继续。

你可以用几种方法来做到这一点。你可以向之前创建的现有容器（AppData）添加新条目，也可以创建一个新文件来存储预算中剩余的部分。我将向你展示这两种方法。

你首先要向 AppData plist 列表添加一个新条目，即一个名为 Budgets 的字典。该字典将包含欧洲和英格兰的键。每个键的值将是剩余预算的金额。

当然，你本可以使用 Xcode 的属性列表编辑器来添加新条目，但我想向你展示如何在程序中完成此类操作。

### 向 plist 添加新条目

要保存预算数据，你首先要声明两个变量来保存欧洲和英格兰的预算余额：

```
double europeBudget = 1000;
double englandBudget = 2000;
```

### 检查字典是否存在

你必须初始化这些变量，因为第一次运行程序时，AppData plist 中没有 Budgets 键及其对应的字典。这为你提供了一个起点。

就像我处理欧洲和英格兰键的值一样，我获取 Budgets 键的值，并将其赋给指向该字典的指针：

```
NSMutableDictionary* budgetsDictionary =
appDictionary[@"Budgets"];
```

这个字典必须是可变的，因为我稍后会用新余额更新其中的值。

因为第一次运行应用程序时，plist 中没有 Budgets 字典，所以你需要创建它。你可以通过检查查找 Budgets 键值时赋值语句是否返回 nil 来确定它是否已经存在：

```
if (budgetsDictionary) {
    // dictionary is there
    ...
} else {
    // dictionary is not there
    ...
}
```

### 如果不存在则创建新条目

如果 appDictionary[@"Budgets"] 返回 nil，你就用默认值创建新字典并将其添加到 plist 中：

```
NSNumber* europeBalance = @( europeBudget );
NSNumber* englandBalance = @( englandBudget );
budgetsDictionary = [[NSMutableDictionary alloc] initWithObjectsAndKeys:europeBalance, @"Europe", englandBalance, @"England", nil];
```

如果你记得，这正是本章前面我第一次向你展示如何以编程方式创建字典时所做的。在此示例中，你创建一个 budgetsDictionary，并用 europeBalance 对象（我们的老朋友 NSNumber）和欧洲键，以及 englandBalance 对象和英格兰键来初始化它。

因为字典要求每个条目都必须是对象，所以你要为每个余额创建 NSNumber 对象——这在第 7 章中有介绍。（是的，编程有时与电影《土拨鼠日》有着惊人的相似之处。）

![](img/c8314d682c4965b9dbd970a67d5e0ed1_367_0.png)

### 如果字典存在，获取其中存储的数据

但是，如果字典存在，你就使用这些键查找欧洲和英格兰的剩余余额，并将这些值赋给你之前声明的两个变量：

```
if (budgetsDictionary) {
    europeBudget = [budgetsDictionary[@"Europe"] doubleValue];
    englandBudget = [budgetsDictionary[@"England"] doubleValue];
}
```

然后，为了让每个人都了解情况，你显示剩余可花费的金额：

```
NSLog(@"You have $%.2f to spend in Europe",
 europeBudget);
NSLog(@"You have $%.2f to spend in England",
 englandBudget);
```

你还在创建目标对象时使用这些余额：

```
Destination* europe = [[Destination alloc]
 initWithCountry: europeText
 andBudget: europeBudget withExchangeRate:1.25];
Destination* england = [[Destination alloc]
 initWithCountry: englandText
 andBudget: englandBudget withExchangeRate:1.50];
```

### 更新字典

每次运行程序时，你都会使用 setObject:forKey: 保存预算中剩余的部分。如果你在已存在的键上使用 setObject:forKey:，它会用新值替换旧值。（如果你想从可变字典中删除一个键，请使用 removeObjectForKey: 方法。）请记住，这些方法仅适用于 NSMutableDictionary 对象。

首先，你将 europeBalance 和 englandBalance 创建为对象：

```
NSNumber* europeBalance = @( [europe leftToSpend] );
NSNumber* englandBalance = @( [england leftToSpend] );
```

现在你有了 europeBalance 和 englandBalance 作为对象，你可以更新在读取 plist 时之前创建的字典：

```
budgetsDictionary[@"Europe"] = europeBalance;
budgetsDictionary[@"England"] = englandBalance;
```

你再次使用括号表示法（[]），只是这次是相反的：你将 europeBalance 作为对象分配给 budgetsDictionary 中的键 @"Europe"。你也可以按以下方式编写相同的代码：

```
[budgetsDictionary setObject:europeBalance forKey:
 @"Europe"];
[budgetsDictionary setObject:englandBalance forKey:
 @"England"];
```

现在进入激动人心的部分。更新 Budgets 字典后，你使用之前定义的路径（appDataPath）将整个文件写回 plist 文件：

```
[appDictionary writeToFile:appDataPath atomically:YES];
```

嗯，其实你并没有写入它；事实上，你不需要做任何工作。writeToFile:atomically: 是一个 NSDictionary 方法，它会按字面意思执行操作。你实际上是在指示字典将自身写入文件。atomically 参数告诉它先将数据写入辅助文件，成功后再将其重命名为你指定的路径。这保证了即使在写入操作期间系统崩溃，文件也不会损坏。

既然我已经把它写出来了，我在读取时将使用这个新的更新后的字典。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_369_0.png)

你可以根据已完成的工作继续，也可以将网站上第 15 章文件夹中示例 15B 文件夹里的项目作为基础。

要添加在 plist 的新字典中保存运行余额的代码，请对 main.m 文件中的 main 函数进行清单 15-3 中的以下更改：

- 1. 在清单 15-3 中，删除 main.m 中 main 函数里粗体、斜体、带下划线的代码，并添加粗体代码。

- 2. 确保将 appDataPath 更改为此项目的文件夹名称。我复制了我的项目并将其放入名为示例 15C 的新文件夹中，但请在此处使用你自己的项目文件夹名称。

## 清单 15-3: 修改字典和 plist

```
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
@autoreleasepool {
//NSString* appDataPath = @"/Users/Karl/Desktop/Example 15B/AppData.plist";
NSString* appDataPath = @"/Users/Karl/Desktop/Example 15C/AppData.plist";
NSMutableDictionary* appDictionary = [NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
```
