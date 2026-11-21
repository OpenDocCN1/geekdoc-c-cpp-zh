

## 1. 可用性

Clang 引入了 availability 属性，该属性可放置在声明上，以指示特定操作系统版本的可用性。请考虑假设函数 f 的函数声明：

```
void f(void) __attribute__((availability(macosx, introduced=10.4, deprecated=10.6, obsoleted=10.7)));
```

Clang 使用此信息来确定何时可以安全地使用 f。如果指示 Clang 为 Mac OS X 10.5 编译代码，则对 f() 的调用将成功。如果指示 Clang 为 Mac OS X 10.6 编译代码，则调用将成功，但 Clang 会发出警告，指明该函数已弃用。最后，如果指示 Clang 为 Mac OS X 10.7 编译代码，则调用将失败，因为 f() 不再可用。

- introduced: 首次引入此声明的版本。
- deprecated: 首次弃用此声明的版本，这意味着用户应当远离此 API。
- obsoleted: 首次废弃此声明的版本，这意味着它已被完全移除，不再可用。
- unavailable: 此声明在此平台上永远不可用。
- message: Clang 在发出关于使用已弃用或已废弃声明的警告或错误时将提供的附加消息文本。这对于将用户引导至替代 API 很有用。

## 2. 支持的平台

- ios: Apple 的 iOS 操作系统。最小部署目标由 -mios-version=min-version 或 -miphoneos-version-min=version 命令行参数指定。
- macosx: Apple 的 Mac OS X 操作系统。最小部署目标由 -mmacosx-version-min=version 命令行参数指定。

## 3. 可重载

Clang 通过 overloadable 属性为 C 语言提供了对 C++ 函数重载的支持。

```
#include <math.h>
float __attribute__((overloadable)) tgsin(float x)
{
    return sinf(x);
}

double __attribute__((overloadable)) tgsin(double x)
{
    return sin(x);
}

long double __attribute__((overloadable)) tgsin(long double x)
{
    return sinl(x);
}
```

## NS_ENUM & NS_OPTIONS

Apple 此前将其所有枚举类型定义为：

```
typedef enum
{
    UITableViewCellStyleDefault,
    UITableViewCellStyleValue1,
    UITableViewCellStyleValue2,
    UITableViewCellStyleSubtitle
};
typedef NSInteger UITableViewCellStyle;
```

在前面的枚举情况下，这只需是一个 char（1 字节）

### NS_ENUM

```
typedef NS_ENUM(NSInteger, UITableViewCellStyle)
{
    UITableViewCellStyleDefault,
    UITableViewCellStyleValue1,
    UITableViewCellStyleValue2,
    UITableViewCellStyleSubtitle
};
```

NS_ENUM 的第一个参数是新类型的存储类型。在 64 位环境中，UITableViewCellStyle 将为 8 字节长——与 NSInteger 相同。如果指定的大小无法容纳所有定义的值，编译器将生成错误。第二个参数是新类型的名称。在代码块内，值按常规方式定义。

### NS_OPTIONS

```
typedef NS_OPTIONS(NSUInteger, UIViewAutoresizing)
{
    UIViewAutoresizingNone                 = 0,
    UIViewAutoresizingFlexibleLeftMargin   = 1 << 0,
    UIViewAutoresizingFlexibleWidth        = 1 << 1,
    UIViewAutoresizingFlexibleRightMargin  = 1 << 2,
    UIViewAutoresizingFlexibleTopMargin    = 1 << 3,
    UIViewAutoresizingFlexibleHeight       = 1 << 4,
    UIViewAutoresizingFlexibleBottomMargin = 1 << 5
};
```

语法与 NS_ENUM 完全相同，但 NS_OPTIONS 会提醒编译器，值可以通过位掩码 | 进行组合。

## 键值编码集合运算符

```
double totalSalary = 0.0;
for (Employee *employee in employees)
{
    totalSalary += [employee.salary doubleValue];
}
double averageSalary = totalSalary / [employees count];
```

幸运的是，键值编码提供了一种更简洁——近乎 Ruby 风格——的方法来完成此操作：

```
[employees valueForKeyPath:@"@avg.salary"];
```

### 摘要

集合运算符根据其返回值的类型分为三个不同的类别：

- 简单集合运算符根据运算符返回字符串、数字或日期。
- 对象运算符返回一个数组。
- 数组和集合运算符根据运算符返回数组或集合。

### 简单集合运算符

- @count: 返回集合中对象的数量。
- @sum: 将集合中每个对象转换为 double，计算总和，并返回总和。
- @avg: 获取集合中每个对象的 double 值，并返回平均值。
- @max: 使用 compare: 确定最大值。对象必须支持相互比较才能使其工作。
- @min: 与 @max 相同，但返回最小值。

```
@interface Product : NSObject
@property NSString *name;
@property double price;
@property NSDate *launchedOn;
@end

[products valueForKeyPath:@"count"]; // 4
[products valueForKeyPath:@"@sum.price"]; // 3526.00
[products valueForKeyPath:@"@avg.price"]; // 881.50
[products valueForKeyPath:@"@max.price"]; // 1699.00
[products valueForKeyPath:@"@min.launchedOn"]; // June 11, 2012
```

要获取 NSNumber 数组或集合的聚合值，只需在运算符后将 self 作为键路径传递，例如：

```
[@[@(1), @(2), @(3)] valueForKeyPath:@"@max.self"]
```

### 对象运算符

- @unionOfObjects / @distinctUnionOfObjects: 返回运算符右侧键路径指定的属性中对象的数组。@distinctUnionOfObjects 会删除重复项，而 @unionOfObjects 不会。

```
NSArray *inventory = @[@"iPhones", @"iPhones", @"iPhone5", @"iPadMini", @"macBookPro", @"macBookPro"];
[inventory valueForKeyPath:@"@unionOfObjects.name"];
// @"iPhone 5", @"iPhone 5", @"iPhone 5", @"iPad mini", @"MacBook Pro", @"MacBook Pro"

[inventory valueForKeyPath:@"@distinctUnionOfObjects.name"];
// @"iPhone 5", @"iPad mini", @"MacBook Pro"
```

### 数组和集合运算符

- @distinctUnionOfArrays / @unionOfArrays: 返回一个数组，包含集合中每个数组的合并值，由运算符右侧的键路径指定。去重版本会删除重复值。
- @distinctUnionOfSets: 与 @distinctUnionOfArrays 类似，但它期望一个包含 NSSet 对象的 NSSet，并返回一个 NSSet。由于集合本身不能包含重复值，因此只有去重运算符。

```
telecomStoreInventory = @[@"iPhone5", @"iPhone5", @"iPadMini"];

@[@[appleStoreInventory, telecomStoreInventory] valueForKeyPath:@"@distinctUnionOfArrays.name"];
// @"iPhone 5", @"MacBook Pro"
```

## NSError

### 简介

NSError 是 Foundation 框架中默默无闻的英雄。它英勇地在危险的方法调用中传递，是我们能够为失败提供上下文的信使。

*NSError 与 CFError 免费桥接，但不太可能找到理由降级到其 Core Foundation 对应物。*

- 代码与域

这些状态码在特定的错误域中定义，以避免重叠和混淆。这些状态码通常由枚举中的常量定义。

- userInfo

赋予 NSError 特殊魅力的是大家最喜欢的万能属性：userInfo。作为 Cocoa 中的惯例，userInfo 是一个包含任意键值对的字典，无论是出于子类化还是示意图简洁的原因，都不适合作为完整的属性。

以下是使用 userInfo 字典构造 NSError 的方法：

```
NSDictionary *userInfo =
@{
NSLocalizedDescriptionKey: NSLocalizedString(@"Operation was unsuccessful.", nil),
NSLocalizedFailureReasonErrorKey: NSLocalizedString(@"The operation timed out.", nil),
NSLocalizedRecoverySuggestionErrorKey: NSLocalizedString(@"Have you tried turning it off and on again?", nil)
};
NSError *error = [NSError errorWithDomain:NSHipsterErrorDomain code:57 userInfo:userInfo];
```

### 为完整起见：以下是标准 NSError userInfo 键列表：

- NSLocalizedDescriptionKey
- NSLocalizedFailureReasonErrorKey
- NSLocalizedRecoverySuggestionErrorKey
- NSLocalizedRecoveryOptionsErrorKey
- NSFilePathErrorKey
- NSStringEncodingErrorKey
- NSUnderlyingErrorKey
- NSRecoveryAttempterErrorKey
- NSHelpAnchorErrorKey

### 使用 NSError

- 消费

```
NSError *error = nil;
BOOL success = [[NSFileManager defaultManager]
moveItemAtPath:@"path/to/target"
toPath:@"path/to/destination"
error:&error];
if (!success) { /* handle error */ }
```

