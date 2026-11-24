

程序 15.7 设置一个数组来存储一年中的月份名称，然后将其打印。

## Program 15.7

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int i;
    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = [NSArray arrayWithObjects:
                               @"January", @"February", @"March", @"April",
                               @"May", @"June", @"July", @"August", @"September",
                               @"October", @"November", @"December", nil];

        // Now list all the elements in the array

        NSLog (@"Month Name");
        NSLog (@"==== ====");

        for (i = 0; i < 12; ++i)
            NSLog (@" %2i %@", i + 1, [monthNames objectAtIndex: i]);
    }
    return 0;
}
```

### Program 15.7 Output

| 月份 | 名称 |
|------|------|
| 1 | 一月 |
| 2 | 二月 |
| 3 | 三月 |
| 4 | 四月 |
| 5 | 五月 |
| 6 | 六月 |
| 7 | 七月 |
| 8 | 八月 |
| 9 | 九月 |
| 10 | 十月 |
| 11 | 十一月 |
| 12 | 十二月 |

你可以使用类方法 arrayWithObjects: 来创建一个以对象列表为元素的数组。在这种情况下，对象按顺序列出，并用逗号分隔。这是可接受可变数量参数的方法所使用的特殊语法。要标记列表的末尾，必须将 nil 指定为列表中的最后一个值；它实际上并未存储在数组内。

在程序 15.7 中，monthNames 被设置为 arrayWithObjects: 参数所指定的 12 个字符串值。

数组中的元素通过其索引号进行标识。类似于 `NSString` 对象，索引从零开始。因此，包含 12 个元素的数组具有有效的索引号 0–11。要使用索引号检索数组中的元素，你使用 `objectAtIndex:` 方法。

该程序只是执行一个 `for` 循环，使用 `objectAtIndex:` 方法从数组中提取每个元素。每个检索到的元素都使用 `NSLog` 显示。

Objective-C 使你能够使用以下语法轻松设置对象的 `NSArray`：

```
@[elem1, elem2, ... elemn]
```

在这种情况下，你不在元素列表的末尾放置 `nil`。

Objective-C 允许你使用以下语法引用数组元素：

```
array[index]
```

这等同于编写以下表达式：

```
[array objectAtIndex: index]
```

你也可以使用以下语法在数组中存储对象的引用：

```
array[index] = object
```

这与编写以下内容相同：

![](img/5c938370611bc26a999128688b854a97_324_0.png)

```
[array setObject: object forIndex: index]
```

程序 15.8 是程序 15.7 的重写，说明了定义数组和引用元素的替代语法。

## Program 15.8

单击此处查看代码图像

![](img/5c938370611bc26a999128688b854a97_324_1.png)

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int  i;

    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = @[@"January", @"February", @"March", @"April",
                                @"May", @"June", @"July", @"August", @"September",
                                @"October", @"November", @"December"];

        // Now list all the elements in the array

        NSLog (@"Month  Name");
        NSLog (@"=====  =====");

        for (i = 0;  i < 12;  ++i)
            NSLog (@" %2i    %@",
                   i + 1, monthNames[i]);
    }

    return 0;
}
```

## Program 15.9

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray array];
        int i;

        // Create an array with the numbers 0-9
        for (i = 0; i < 10; ++i )
            numbers[i] = @(i);

        // Sequence through the array and display the values
        for (i = 0; i < 10; ++i )
            NSLog (@"%@", numbers[i]);

        // Look how NSLog can display it with a single %@ format
        NSLog (@"===== Using a single NSLog");
        NSLog (@"%@", numbers);
    }
    return 0;
}
```

### Program 15.9 Output

单击此处查看代码图像

```
2013-11-12 15:25:42.701 prog15.7[6379:903] 0
2013-11-12 15:25:42.704 prog15.7[6379:903] 1
2013-11-12 15:25:42.704 prog15.7[6379:903] 2
2013-11-12 15:25:42.704 prog15.7[6379:903] 3
2013-11-12 15:25:42.705 prog15.7[6379:903] 4
2013-11-12 15:25:42.705 prog15.7[6379:903] 5
2013-11-12 15:25:42.705 prog15.7[6379:903] 6
2013-11-12 15:25:42.706 prog15.7[6379:903] 7
2013-11-12 15:25:42.706 prog15.7[6379:903] 8
2013-11-12 15:25:42.706 prog15.7[6379:903] 9
2013-11-12 15:25:42.707 prog15.7[6379:903] ===== Using a single NSLog
2013-11-12 15:25:42.707 prog15.7[6379:903] (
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

（此处我们保留了所有 NSLog 输出，仅为了区分第一组和第二组输出在外观上的差异。）

NSMutableArray 方法 array 只是为你创建一个空的可变数组对象。数组中的元素数量未指定，数组可以增长到你喜欢的任何大小。

请记住，你不能将整数等基本数据类型存储到数组这样的集合中。因此，我们将 i 的每个值（范围从 0 到 9）都转换为一个 NSNumber 对象。

如果你想在数组末尾添加一个对象，可以使用 addObject: 方法。因此，在程序 15.9 中，我们本可以编写

```
[numbers addObject: @(i)];
```

以依次将创建的每个 NSNumber 对象添加到数组 numbers 的末尾。

然后程序进入一个 for 循环，以显示数组中存储的每个数字对象。

最后，在程序 15.9 中，你将看到如何在 NSLog 的格式字符串中使用单个 %@ 来一次性显示整个 numbers 数组。

### 注

NSLog 如何知道如何显示数组中存储的对象？对于数组中的每个元素，NSLog 使用该元素所属类的 description 方法。如果它是从 NSObject 继承的默认方法，如前所述，你只能得到对象的类和地址。然而，在这种情况下，你会得到一个有意义的显示，这表明 NSNumber 类中已实现自定义的 description 方法。

用于处理数组的 Foundation 类提供了许多便利。然而，在使用复杂算法操作大型数字数组的情况下，学习如何使用底层 C 语言提供的较低级别数组构造来执行此类任务，在内存使用和执行速度方面可能更高效。有关更多信息，请参阅第 13 章中标题为“数组”的部分。

## 制作通讯录

让我们来看一个示例，该示例通过创建通讯录开始结合你迄今所学的许多内容。2 你的通讯录将包含地址卡。为了简单起见，你的地址卡将仅包含一个人的姓名和电子邮件地址。将此概念扩展到其他信息（例如地址和电话号码）是简单的，但我们将此作为本章末尾的练习留给你。

2 OS X 和 iOS 提供了一个完整的通讯录框架，用于处理通讯录，提供了极其强大的功能。

我们创建的两个类，AddressBook 和 AddressCard 类，以及两者之间的关系在图 15.5 中有所描绘。

![](img/5c938370611bc26a999128688b854a97_327_0.png)

图 15.5 包含 AddressCards 的 AddressBook

## 创建地址卡

我们首先定义 AddressCard 类。你希望能够创建新地址卡、设置其姓名和电子邮件字段、检索这些字段并打印卡片。在图形环境中，你可以使用一些方便的方法在计算机屏幕或 iOS 设备窗口上绘制卡片。但在这里，你将使用简单的控制台界面来显示地址卡。

程序 15.8 显示了新 AddressCard 类的接口文件。我们暂时不会合成访问器方法；亲自编写它们可以提供宝贵的教训。

### Program 15.10 Interface File AddressCard.h

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject

- (void) setName: (NSString *) theName;
- (void) setEmail: (NSString *) theEmail;
- (NSString *) name;
- (NSString *) email;

- (void) print;

@end
```

这很简单，程序 15.10 中的实现文件也是如此。

### Program 15.10 Implementation File AddressCard.m

单击此处查看代码图像

