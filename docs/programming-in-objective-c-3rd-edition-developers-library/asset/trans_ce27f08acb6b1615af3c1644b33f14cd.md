

## 程序 15.13 测试程序

由于你正在对地址簿中的两个名称进行字符串比较，你可以使用 NSString compare: 方法来完成这项工作。

如果你将 sort 方法添加到 AddressBook 类，并将 compareNames: 方法添加到 AddressCard 类，你就可以编写一个测试程序来测试它（参见程序 15.13）。

```
#import "AddressBook.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"julia317@aol.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.Iannino@techfitness.com";
    NSString *cName = @"Joe Carpenter";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"James Baker";
    NSString *dEmail = @"jbaker@classroomM.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc]];

    // First set up four address cards

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book

    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // List the unsorted book

    [myBook list];

    // Sort it and list it again

    [myBook sort];
    [myBook list];

    [card1 release];
    [card2 release];
    [card3 release];
    [card4 release];
    [myBook release];
    [pool drain];
    return 0;
}
```

## 程序 15.13 输出

```
============ Contents of: Linda's Address Book ============
Julia Kochan    julia317@aol.com
Tony Iannino    tony.iannino@techfitness.com
Joe Carpenter   steve@classroomM.com
James Baker     jbaker@classroomM.com
===========================================================

============ Contents of: Linda's Address Book ============
James Baker     jbaker@classroomM.com
Julia Kochan    julia317@aol.com
Joe Carpenter   steve@classroomM.com
Tony Iannino    tony.iannino@techfitness.com
===========================================================
```

请注意，排序是升序排列。但是，你可以通过修改 AddressCard 类中的 compareNames: 方法来轻松执行降序排列，以反转返回值的含义。

## 使用块进行排序

NSArray 和 NSMutableArray 类中有排序方法，它们以块作为参数来比较数组中的元素，而不是使用选择器。

NSArray 方法的一般格式如下：

```
-(NSArray *) sortedArrayUsingComparator: (NSComparator) block
```

而原地排序的 NSMutableArray 方法的格式如下：

```
-(void) sortUsingComparator: (NSComparator) block
```

NSComparator 在某个系统头文件中定义为如下的 typedef：

```
typedef NSComparisonResult (^NSComparator)(id obj1, id obj2);
```

用自然语言描述，它表示 NSComparator 是一个以两个对象作为参数并返回 NSComparisonResult 类型值的块。由于该方法使用块，对大型数组进行排序可能运行得更快。因此，出于这个原因，请考虑在你的应用程序中使用它。

因此，块将要比较的两个对象作为其参数，并预期返回一个指示器，指示第一个对象应被视为小于、等于或大于第二个对象。这与数组排序方法的非块版本调用的方法一致。

我们作为 sortUsingComparator: 方法参数提供的块可以直接调用我们的 compareNames: 方法来比较地址卡，如下所示：

```
- (void) sort
{
    [book sortUsingComparator:
    ^(id obj1, id obj2) {
        return [obj1 compareNames: obj2];
    }];
}
```

这可以工作，但仔细想想，它根本不会带来任何性能改进，因为我们指定的块调用的 compareNames: 方法与 sortUsingSelector: 方法调用的相同。因此，更好的方法是在块内部完成所有工作；这可能有助于加快速度：

```
- (void) sort
{
    [book sortUsingComparator:
    ^(id obj1, id obj2) {
        return [obj1.name compare: obj2.name];
    }];
}
```

回到程序 15.13，将 AddressBook 的 sort 方法替换为我们刚刚开发的方法。验证程序仍然运行并正确排序你的地址簿。块版本 sort 方法的一个好处是，你不需要向被比较对象的类添加比较方法。那就是 AddressCard 类，你还记得我们在那里放置了之前版本 sort 方法所使用的 compareNames: 方法。

另一个好处是，如果你决定更改地址卡的比较方式，可以直接在 sort 方法中进行更改，这意味着你不需要修改 AddressCard 类。

有超过 50 个方法可用于处理数组对象。表 15.4 和 15.5 分别列出了一些用于处理不可变数组和可变数组的常用方法。由于 NSMutableArray 是 NSArray 的子类，前者继承了后者的方法。

在表 15.4 和 15.5 中，obj、obj1 和 obj2 是任意对象；i 是表示数组中有效索引号的 NSUInteger 整数；selector 是类型为 SEL 的选择器；size 是 NSUInteger 整数。

## 表 15.4 常用 NSArray 方法

| 方法 | 描述 |
| :--- | :--- |
| `+ (id) arrayWithObjects: obj1, obj2, ... nil` | 使用 obj1、obj2、... 作为其元素创建一个新数组 |
| `- (BOOL) containsObject: obj` | 确定数组是否包含 obj（使用 isEqual: 方法） |
| `- (NSUInteger) count` | 指示数组中的元素数量 |
| `- (NSUInteger) indexOfObject: obj` | 指定包含 obj 的第一个元素的索引号（使用 isEqual: 方法） |
| `- (NSUInteger) indexOfObjectPassingTest: BOOL(^)(id obj, NSUInteger idx, BOOL *stop) block` | 将每个对象 obj（带有索引号 idx）传递给块 block，如果 obj 通过测试则应返回 YES，否则返回 NO。将 stop 指向的变量设置为 YES 以结束处理。 |
| `- (id) lastObject` | 返回数组中的最后一个对象 |
| `- (id) objectAtIndex: i` | 指示存储在元素 i 中的对象 |
| `- (void) makeObjectsPerformSelector: (SEL) selector` | 将 selector 指示的消息发送到数组的每个元素 |
| `- (void) enumerateObjectsUsingBlock: void (^)(id obj, NSUInteger idx, BOOL *stop) block` | 为数组中的每个元素执行块，传入数组对象 obj 及其索引号 idx。处理将持续到所有元素都已枚举或 stop 指向的变量设置为 YES。 |
| `- (NSArray *) sortedArrayUsingSelector: (SEL) selector` | 根据 selector 指定的比较方法对数组进行排序 |
| `- (NSArray *) sortedArrayUsingComparator: (NSComparator) block` | 根据块 block 执行的比较对数组进行排序 |
| `- (BOOL) writeToFile: atomically: (BOOL) flag` | 将数组写入指定文件，如果 flag 为 YES，则先创建一个临时文件 |

## 表 15.5 常用 NSMutableArray 方法

| 方法 | 描述 |
| :--- | :--- |
| `+ (id) array` | 创建一个空数组 |
| `+ (id) arrayWithCapacity: size` | 创建具有指定初始大小的数组 |
| `- (id) initWithCapacity: size` | 用指定的初始大小初始化新分配的数组 |
| `- (void) addObject: obj` | 将 obj 添加到数组末尾 |
| `- (void) insertObject: obj atIndex: i` | 将 obj 插入数组的元素 i 中 |
| `- (void) replaceObjectAtIndex: i withObject: obj` | 用 obj 替换数组的元素 i |
| `- (void) removeObject: obj` | 从数组中删除 obj 的所有出现 |
| `- (void) removeObjectAtIndex: i` | 从数组中删除元素 i，并将元素 i+1 到末尾的元素向下移动 |
| `- (void) sortUsingSelector: (SEL) selector` | 根据 selector 指示的比较方法对数组进行排序 |
| `- (void) sortUsingComparator: (NSComparator) block` | 根据块 block 执行的比较对数组进行排序 |

## NSValue 类

正如我们所见，像数组这样的 Foundation 集合只能存储对象。这意味着你不能在其中存储像 `int` 这样的基本数据类型。为了解决这个问题，你可以创建 `NSNumber` 对象的数组，而不是 `int` 的数组。

在开始开发 iOS 应用程序时，你会想在集合中存储其他类型。这些类型是结构体，是 C 语言的派生数据类型，而不是对象。例如，你将使用 `CGPoint`（一个 typedef 名称）来定义应用程序中的 (x, y) 坐标。例如，这就是你指定矩形原点的方式。事实上，矩形是 `CGRect` 类型，它本身是一个包含两个其他结构体的结构体：一个定义矩形原点的 `CGPoint` 结构体，以及一个定义宽度和高度的 `CGSize` 结构体。

此次讨论的要点是让你注意到，这些是你可能想要存储在集合中的结构体。你不能直接这样做。`NSValue` 类来解围，允许将这些结构体之一转换为对象，从而允许你将其存储在集合中。将结构体等数据类型转换为对象的过程有时称为 *包装*。正如你所料，将对象提取其底层数据类型的逆过程通常称为 *解包*。

表 15.6 显示了一些用于将 C 数据类型转换为对象的包装器方法以及相应的逆方法来解包对象。有关更多信息，请查看 `NSValue` 类的文档。

