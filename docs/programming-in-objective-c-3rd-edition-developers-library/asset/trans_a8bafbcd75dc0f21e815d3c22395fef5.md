
你可以使用类方法 `arrayWithObjects:` 创建一个以对象列表为元素的数组。在这种情况下，对象按顺序列出，并用逗号分隔。这是可接受可变数量参数的方法所使用的特殊语法。要标记列表的末尾，必须将 `nil` 指定为列表中的最后一个值——它实际上并不存储在数组内部。

在程序 15.6 中，`mainNames` 被设置为 `arrayWithObjects:` 参数所指定的 12 个字符串值。

数组中的元素通过其索引编号进行索引。与 `NSString` 对象类似，索引从零开始。因此，包含 12 个元素的数组的有效索引编号为 0–11。要使用索引编号检索数组中的元素，请使用 `objectAtIndex:` 方法。

该程序只需执行一个 `for` 循环，即可使用 `objectAtIndex:` 方法从数组中提取每个元素。每个检索到的元素都使用 `NSLog` 显示。

程序 15.7 只需创建一个包含 10 个数字对象的数组，其值范围从 0 到 9。这些值使用简单的 `for` 循环检索以供显示，然后再次使用 `NSLog` 格式字符串中的 `%@` 格式字符显示整个数组。

本章稍后你将学习另一种称为快速枚举的技术，你也可以使用它来遍历数组中的元素。

## Program 15.7

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *numbers = [NSMutableArray array];
    NSNumber *myNumber;
    int i;

    // Create an array with the number 0-9
    for (i = 0; i < 10; ++i) {
        myNumber = [NSNumber numberWithInteger: i];
        [numbers addObject: myNumber];
    }

    // Sequence through the array and display the values
    for (i = 0; i < 10; ++i) {
        myNumber = [numbers objectAtIndex: i];
        NSLog (@"%@", myNumber);
    }

    // Look how NSLog can display it with a single @ format
    NSLog (@"======= Using a single NSLog");
    NSLog (@"%@", numbers);
    [pool drain];

    return 0;
}
```

## Program 15.7 Output

```
2010-11-12 15:25:42.701 prog15.7[6379:903] 0
2010-11-12 15:25:42.704 prog15.7[6379:903] 1
2010-11-12 15:25:42.704 prog15.7[6379:903] 2
2010-11-12 15:25:42.704 prog15.7[6379:903] 3
2010-11-12 15:25:42.705 prog15.7[6379:903] 4
2010-11-12 15:25:42.705 prog15.7[6379:903] 5
2010-11-12 15:25:42.705 prog15.7[6379:903] 6
2010-11-12 15:25:42.706 prog15.7[6379:903] 7
2010-11-12 15:25:42.706 prog15.7[6379:903] 8
2010-11-12 15:25:42.706 prog15.7[6379:903] 9
2010-11-12 15:25:42.707 prog15.7[6379:903] ====== Using a single NSLog
2010-11-12 15:25:42.707 prog15.7[6379:903] (
    0,
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9
)
```

（此处我们保留了所有 `NSLog` 输出，仅为了区分第一组和第二组输出在外观上的差异。）

`NSMutableArray` 方法 `array` 只是为你创建一个空的可变数组对象。数组中的元素数量未指定，数组可以随意增长。

请记住，你不能将整数等基本数据类型存储到数组等集合中。因此，我们为 `i` 的每个值（范围从 0 到 9）创建一个 `NSNumber` 对象。

`addObject:` 方法将一个对象添加到数组的末尾。在这里，你将从整数值 `i` 创建的每个 `NSNumber` 对象添加进去。

然后程序进入一个 `for` 循环，以显示数组中存储的每个数字对象。

最后，在程序 15.7 中，你将看到如何在 `NSLog` 的格式字符串中使用单个 `%@` 来一次性显示整个 `numbers` 数组。

## 注意

`NSLog` 如何知道如何显示数组中存储的对象？对于数组中的每个元素，`NSLog` 将使用该元素所属类的 `description` 方法。如果它是从 `NSObject` 继承的默认方法，你将只得到对象的类和地址，如前所述。但是，在这种情况下，你会得到一个有意义的显示——这表明 `NSNumber` 类中已实现自定义的 `description` 方法。

用于处理数组的 Foundation 类提供了许多便利。但是，在使用复杂算法操作大型数字数组的情况下，学习使用底层 C 语言提供的较低级别数组构造来执行此类任务可能更高效，无论是内存使用还是执行速度方面。有关更多信息，请参阅第 13 章中标题为“Arrays”的部分。

## 创建通讯录

让我们来看一个示例，该示例通过创建通讯录开始结合你迄今所学的大量内容。² 你的通讯录将包含地址卡。为了简单起见，你的地址卡将仅包含一个人的姓名和电子邮件地址。将此概念扩展到其他信息（例如地址和电话号码）很简单，但我们将此作为本章末尾的练习留给你。我们将创建的两个类（AddressBook 和 AddressCard 类）及其之间的关系如图 15.5 所示。

![](img/5fde706c2403471710635b881cbb8ab4_350_0.png)

## 创建地址卡

我们首先定义 AddressCard 类。你需要能够创建新地址卡、设置其姓名和电子邮件字段、检索这些字段以及打印卡片。在图形环境中，你可以使用许多方便的方法在计算机屏幕或 iOS 设备窗口上绘制卡片。但在这里，我们将坚持使用简单的控制台界面来显示地址卡。程序 15.8 显示了新 AddressCard 类的接口文件。我们暂时不会合成访问器方法；亲自编写它们可以提供宝贵的教训。

² Mac OS X 和 iOS 提供了一个完整的通讯录框架，用于处理通讯录，提供了极其强大的功能。

## 程序 15.8 接口文件 AddressCard.h

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject
{
    NSString *name;
    NSString *email;
}

- (void) setName: (NSString *) theName;
- (void) setEmail: (NSString *) theEmail;

- (NSString *) name;
- (NSString *) email;

- (void) print;

@end
```

这很简单，程序 15.8 中的实现文件也是如此。

## 程序 15.8 实现文件 AddressCard.m

```
#import "AddressCard.h"

@implementation AddressCard

- (void) setName: (NSString *) theName
{
    name = [[NSString alloc] initWithString: theName];
}

- (void) setEmail: (NSString *) theEmail
{
    email = [[NSString alloc] initWithString: theEmail];
}

- (NSString *) name
{
    return name;
}

- (NSString *) email
{
    return email;
}

- (void) print
{
    NSLog (@"==============================");
    NSLog (@"|");
    NSLog (@" %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"| O       O");
    NSLog (@"| ------------------------------------------------");
}
@end
```

你可以让 `setName:` 和 `setEmail:` 方法使用如下方法定义将对象直接存储在各自的实例变量中：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}

-(void) setEmail: (NSString *) theEmail
{
    email = theEmail;
}
```

但是，`AddressCard` 对象将不拥有其成员对象（它只会包含传递给方法的参数的引用）。我们在第 8 章“Inheritance”中讨论了对象获取所有权的动机，即 `Rectangle` 类拥有其原点对象。

以以下方式定义这两种方法也是一种错误的方法，因为 `AddressCard` 方法仍然不会拥有其名称和电子邮件对象：

```
-(void) setName: (NSString *) theName
{
    name = [NSString stringWithString: theName];
}

-(void) setEmail: (NSString *) theEmail
{
    email = [NSString stringWithString: theEmail];
}
```

在这里，这些对象由 `NSString` 类 *自动释放*。你可以通过保留它们来“留住”它们。但我们将把该讨论留到第 17 章。

> **注意**
> 
> 如果你不留住这些对象，当自动释放池被耗尽时，你可能会丢失它们。在本书中我们查看过的示例中，这发生在 `main` 的末尾。但是，一旦你开始编写 iOS 应用程序，你就会想记住，自动释放池会在每次事件循环（也称为 *运行* 循环）结束时被耗尽。
