

```
// long value
myNumber = [NSNumber numberWithLong: 0xabcdef];
NSLog(@"%lx", [myNumber longValue]);

// char value
myNumber = [NSNumber numberWithChar: 'X'];
NSLog(@"%c", [myNumber charValue]);

// float value
floatNumber = [NSNumber numberWithFloat: 100.00];
NSLog(@"%g", [floatNumber floatValue]);

// double
myNumber = [NSNumber numberWithDouble: 12345e+15];
NSLog(@"%lg", [myNumber doubleValue]);

// Wrong access here
NSLog(@"%li", (long) [myNumber integerValue]);

// Test two Numbers for equality
if ([intNumber isEqualToNumber: floatNumber] == YES)
    NSLog(@"Numbers are equal");
else
    NSLog(@"Numbers are not equal");

// Test if one Number is <, ==, or > second Number
if ([intNumber compare: myNumber] == NSOrderedAscending)
    NSLog(@"First number is less than second");
}
return 0;
}
```

## 程序 15.1 输出

单击此处查看代码图像

```
100
abcdef
X
100
1.2345e+19
-9223372036854775808
0
Numbers are equal
First number is less than second
```

NSNumber 类包含许多方法，允许你使用初始值创建 NSNumber 对象。例如，下面这行

单击此处查看代码图像

```
intNumber = [NSNumber numberWithInteger: 100];
```

创建一个值为 100 的整数对象。

从 NSNumber 对象中检索的值必须与存储在其中的值类型一致。因此，在程序中接下来的语句中

单击此处查看代码图像

```
myInt = [intNumber integerValue];
```

检索 intNumber 内部存储的整数值，并将其存储在 NSInteger 变量 myInt 中。请注意，NSInteger 不是对象，而是基本数据类型的 typedef。它在 64 位构建中被 typedef 为 long，在 32 位构建中被 typedef 为 int。NSUInteger 也有类似的 typedef，用于在程序中处理无符号整数。

在 NSLog 调用中，我们将 NSInteger myInt 强制转换为 long，并使用格式字符 %li 来确保即使程序针对 32 位架构编译，值也能被正确传递和显示。

对于每种基本数据类型，都有一个类方法可以分配 NSNumber 对象并将其设置为指定值。这些方法以 numberWith 开头，后跟类型，例如 numberWithLong:、numberWithFloat: 等等。此外，还可以使用实例方法将先前 alloc'ed 的 NSNumber 对象设置为指定值。这些方法都以 initWith 开头，例如 initWithLong: 和 initWithFloat:。

表 15.1 列出了用于为 NSNumber 对象设置值的类方法和实例方法，以及用于检索其值的相应实例方法。

| 创建和初始化类方法 | 初始化实例方法 | 检索实例方法 |
| :--- | :--- | :--- |
| numberWithChar: | initWithChar: | charValue |
| numberWithUnsignedChar: | initWithUnsignedChar: | unsignedCharValue |
| numberWithShort: | initWithShort: | shortValue |
| numberWithUnsignedShort: | initWithUnsignedShort: | unsignedShortValue |
| numberWithInteger: | initWithInteger: | integerValue |
| numberWithUnsignedInteger: | initWithUnsignedInteger: | unsignedIntegerValue |
| numberWithInt: | initWithInt: | intValue |
| numberWithUnsignedInt: | initWithUnsignedInt: | unsignedIntValue |
| numberWithLong: | initWithLong: | longValue |
| numberWithUnsignedLong: | initWithUnsignedLong: | unsignedLongValue |
| numberWithLongLong: | initWithLongLong: | longLongValue |
| numberWithUnsignedLongLong: | initWithUnsignedLongLong: | unsignedLongLongValue |
| numberWithFloat: | initWithFloat: | floatValue |
| numberWithDouble: | initWithDouble: | doubleValue |
| numberWithBool: | initWithBool: | boolValue |

## 表 15.1 NSNumber 创建和检索方法

## 注意

在 Xcode 4.2 之前的版本中，你使用的方法版本更为重要。类方法会创建一个 *自动释放* 的对象，而 *alloc*'ed 版本创建的对象，你需要在使用完毕后负责释放其内存（在 iOS 下）。自动引用计数（ARC）引入 Objective-C 意味着，不再有强烈的动机去使用一种方法形式而非另一种，因为内存管理现在是自动处理的。

回到程序 15.1，程序接下来使用类方法创建 *long*、*char*、*float* 和 *double* NSNumber 对象。注意在使用下面这行创建 *double* 对象后会发生什么

单击此处查看代码图像

```
myNumber = [NSNumber numberWithDouble: 12345e+15];
```

然后尝试（不正确地）使用下面这行检索并显示其值：

单击此处查看代码图像

```
NSLog(@"%li", (long) [myNumber integerValue]);
```

我们显示的输出为 -9223372036854775808，但你可能会得到不同的结果，因为该访问无效。此外，系统不会给出任何错误消息。通常，由你来确保如果将值存储在 NSNumber 对象中，则以一致的方式检索它。

在 if 语句中，消息表达式

单击此处查看代码图像

```
`[intNumber isEqualToNumber: floatNumber]`
```

使用 isEqualToNumber: 方法在数值上比较两个 NSNumber 对象。程序测试返回的 BOOL 值，以查看两个数字是否相等。

你可以使用 compare: 方法来测试一个数值是否在数值上小于、等于或大于另一个数值。消息表达式

单击此处查看代码图像

```
`[intNumber compare: myNumber]`
```

如果 intNumber 中存储的数值小于 myNumber 中包含的数值，则返回 NSOrderedAscending；如果两个数字相等，则返回 NSOrderedSame；如果第一个数字大于第二个数字，则返回 NSOrderedDescending。这些值定义在头文件 NSObject.h 中，当你导入 Foundation.h 时会包含该头文件。

请注意，你不能更改先前创建的 NSNumber 对象的值。例如，下面的做法行不通：

单击此处查看代码图像

```
NSNumber *myNumber = [[NSNumber alloc] initWithInt: 50];
...
[myNumber initWithInt: 1000];
```

最后这条语句在运行时会导致程序崩溃。所有数字对象都必须是新创建的，这意味着你必须在 NSNumber 类上调用表 15.1 第一列中列出的方法之一，或使用 alloc 方法的结果调用第二列中列出的方法之一，如前面示例的第一行所示。

为了确保你理解使用 numberWithInt: 与 numberWithInteger: 的区别，请遵循以下规则：

- 1. 如果使用 numberWithInt: 创建整数，则应使用 intValue 检索其值，并可以使用 %i 作为格式字符显示其值。
- 2. 如果使用 numberWithInteger: 创建整数，则应使用 integerValue 检索其值，如果要显示它或使用类似 stringWithFormat: 的方法将其用于格式化字符串，则应将其强制转换为 long。在这种情况下，应使用的格式字符为 %li。

类似的讨论适用于使用 numberWithUnsignedInt: 与 numberWithUnsignedInteger:。

Objective-C 语言的最近扩展允许你在程序中使用 @expression 表示法创建数字对象。请查看程序 15.2，了解如何使用此语法。

## 程序 15.2

单击此处查看代码图像

```
// Working with Literal Number Objects

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber    *myNumber, *floatNumber, *intNumber;
        NSInteger   myInt;

        // integer
        intNumber = @100;
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);

        // long value
        myNumber = @0xabcdefL;
        NSLog (@"%lx", [myNumber longValue]);

        myNumber = @'X';
        NSLog (@"%c", [myNumber charValue]);

        // float value
        floatNumber = @100.0f;
        NSLog (@"%g", [floatNumber floatValue]);
    }

    return 0;
}
```

## 程序 15.2 输出

```
100
abcdef
X
100
```

程序 15.2 显示了从简单对象创建的数字对象，但你也可以编写如下表达式：

单击此处查看代码图像

```
NSNumber *center = @((start + end) / 2.0);
```

请注意，如果 @ 后面跟的是表达式或变量，则需要在 @ 后使用括号。在本章余下的程序中，你会再次遇到 NSNumber 对象。在进入下一节之前，你可能希望查看 NSDecimalNumber 类的文档。该类是 NSNumber 的子类，并提供用于执行

