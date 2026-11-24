

第二个原因，如前所述，是 iOS 运行时环境不支持垃圾回收，因此在为该平台开发程序时你没有选择。

第三个原因适用于你，如果你计划编写库例程、插件或共享代码。由于该代码可能被加载到支持垃圾回收或不支持垃圾回收的进程中，因此它必须能够在两种环境下工作。这意味着，你需要使用本书中描述的内存管理技术来编写代码。这也意味着你需要在启用和禁用垃圾回收的情况下测试你的代码。

如果你决定使用垃圾回收，则在使用 Xcode 构建程序时必须将其打开。你可以通过“项目，编辑项目设置”菜单来完成此操作。在“GCC 4.x—代码生成”设置下，你会看到一个名为 Objective-C 垃圾回收的设置。将其从默认值“不支持”更改为“必需”指定你的程序将启用自动垃圾回收进行构建（参见图 17.1）。

![](img/5fde706c2403471710635b881cbb8ab4_432_0.png)

图 17.1 启用垃圾回收。

启用垃圾回收后，你的程序仍然可以发出 retain、autorelease、release 和 dealloc 方法调用。但是，它们都会被忽略。这样一来，你可以开发出既能在内存管理环境下运行，也能在垃圾回收环境下运行的程序。然而，这也意味着，如果你的代码需要在两种环境下运行，那么你在提供的 dealloc 方法中就不能执行任何操作。这是因为，如前所述，启用垃圾回收时，dealloc 调用会被忽略。

> **注意**
> 
> 本章描述的内存管理技术足以应对大多数应用程序。然而，在更高级的情况下，例如编写多线程应用程序时，你可能需要做更多。

## 练习

- 1. 编写一个程序，测试在字典中添加和删除条目对你添加和删除的对象的引用计数的影响。

- 2. 你认为 NSArray 的 replaceObjectAtIndex:withObject: 方法对数组中被替换对象的引用计数会有什么影响？它对放入数组中的对象会有什么影响？编写一个程序来测试。然后查阅有关此方法的文档以验证你的结果。

- 3. 回到你在第一部分“Objective-C 语言”中使用过的 Fraction 类。为方便起见，它列在第 21 章“编写 iOS 应用程序”中。修改各种 MathOps 类别方法，将每个操作产生的分数添加到自动释放池中。完成后，你能写出类似这样的语句吗：[fractionA add: fractionB] print；而不泄漏内存？解释你的答案。

- 4. 选择本书中的任意两个程序，在启用垃圾回收的情况下使用 Xcode 构建并运行它们。验证当垃圾回收开启时，retain、autorelease 和 release 等方法调用会被忽略。

*此页故意留空*

## 复制对象

本章讨论复制对象所涉及的一些细微差别。我们介绍浅拷贝与深拷贝的概念，并讨论如何在 Foundation 框架下制作副本。

第 8 章“继承”讨论了当你使用简单的赋值语句将一个对象赋给另一个对象时会发生什么，例如：

```
origin = pt;
```

在此示例中，origin 和 pt 都是我们这样定义的 XYPoint 对象：

```
@interface XYPoint: NSObject
{
    int x;
    int y;
}
...
@end
```

请记住，赋值的效果只是将对象 pt 的地址复制到 origin。在赋值操作结束时，两个变量都指向内存中的同一位置。使用诸如下面的消息更改实例变量时：

```
[origin setX: 100 andY: 200];
```

这会更改 origin 和 pt 变量所引用的 XYPoint 对象的 x、y 坐标，因为它们都引用内存中的同一个对象。

同样的情况也适用于 Foundation 对象：将一个变量赋给另一个变量只是创建对另一个对象的引用（但不会增加引用计数，如第 17 章“内存管理”中所述）。因此，如果 dataArray 和 dataArray2 都是 NSMutableArray 对象，以下语句将从两个变量都引用的同一数组中删除第一个元素：

```
dataArray2 = dataArray;
[dataArray2 removeObjectAtIndex: 0];
```

## copy 和 mutableCopy 方法

Foundation 类实现了名为 copy 和 mutableCopy 的方法，你可以使用它们来创建对象的副本。这是通过实现符合 <NSCopying> 协议的方法来完成的，用于制作副本。如果你的类需要区分对象的可变副本和不可变副本，你还必须根据 <NSMutableCopying> 协议实现一个方法。你将在本节稍后学习如何做到这一点。

回到 Foundation 类的 copy 方法，给定前一节中描述的两个 NSMutableArray 对象 dataArray2 和 dataArray，语句，

```
dataArray2 = [ dataArray mutableCopy ];
```

在内存中创建 dataArray 的新副本，复制其所有元素。随后，执行语句，

```
[dataArray2 removeObjectAtIndex: 0];
```

这会从 dataArray2 中删除第一个元素，但不会从 dataArray 中删除。程序 18.1 说明了这一点。

## 程序 18.1

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [[NSMutableArray arrayWithObjects:
    @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray )
    NSLog (@" %@", elem);

    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    // try a copy, then remove the first element from the copy
    dataArray2 = [dataArray mutableCopy];
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
for ( NSString *elem in dataArray )
    NSLog( @" %@ ", elem );
NSLog(@"dataArray2: ");
for ( NSString *elem in dataArray2 )
    NSLog( @" %@ ", elem );
[dataArray2 release];
[pool drain];
return 0;
}
```

## 程序 18.1 输出

```
dataArray:
two
three
four
dataArray2:
two
three
four
dataArray:
two
three
four
dataArray2:
three
four
```

该程序定义可变数组对象 dataArray，并将其元素设置为字符串对象 @"one"、@"two"、@"three" 和 @"four"。如我们所讨论的，赋值 dataArray2 = dataArray；

只是在内存中创建对同一数组对象的另一个引用。当你从 dataArray2 中删除第一个对象，然后打印两个数组对象的元素时，第一个元素（字符串 @"one"）从两个数组对象引用中消失，这不足为奇。

接下来，你创建 dataArray 的可变副本，并将生成的副本赋给 dataArray2。这在内存中创建了两个不同的可变数组，都包含三个元素。现在，当你从 dataArray2 中删除第一个元素时，它不会影响 dataArray 的内容，正如 dataArray2 的最后输出所验证的那样。

请注意，对象的可变副本并不要求被复制的对象本身是可变的。不可变副本也是如此。你可以对可变对象制作不可变副本。

另外，在复制数组时，请注意复制操作会自动递增数组中每个元素的 retain 计数。因此，如果你复制一个数组，随后释放原始数组，副本仍然包含有效元素。

由于程序使用 mutableCopy 方法创建了 dataArray 的副本，你有责任释放其内存。上一章介绍了这样一条规则：你有责任释放使用 copy 方法创建的对象。这解释了为什么在程序 18.1 末尾附近包含了这一行：

```
[dataArray2 release];
```

## 浅拷贝与深拷贝

程序 18.1 用不可变字符串填充 dataArray 的元素（请记住，常量字符串对象是不可变的）。在程序 18.2 中，你将改用可变字符串填充，以便可以更改数组中的一个字符串。请看程序 18.2，看看你是否理解其输出。

## 程序 18.2

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import "Foundation/NSAutoreleasePool.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
    [NSString stringWithString: @"one"],
    [NSString stringWithString: @"two"],
    [NSString stringWithString: @"three"],
    nil];
    NSMutableArray *dataArray2;
    NSMutableString *mStr;
    NSLog (@"dataArray:  ");
    for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);

    // make a copy, then change one of the strings
    dataArray2 = [dataArray mutableCopy];

    mStr = [dataArray objectAtIndex: 0];
    [mStr appendString: @" ONE"];

    NSLog (@"dataArray:  ");
    for ( NSString *elem in dataArray )
    NSLog (@" %@", elem);
    NSLog (@"dataArray2:  ");
    for ( NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    [dataArray2 release];
    [pool drain];
    return 0;
}
```

