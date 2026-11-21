# NSHipster：Cocoa 与 Objective C 的冷门话题







## 我的书

欢迎阅读我的书！

## #pragma

### 1. 组织你的代码

在你的 @implementation 中使用 #pragma mark 将代码划分为逻辑部分。这些部分不仅让代码本身更易于阅读，还为 Xcode 源代码导航器添加了视觉提示。

以短横线 (-) 开头的 #pragma mark 声明前面会带有水平分隔线。

### 2. 抑制警告

特别是第三方代码。很少有事情比那个编译需要很长时间，最后却伴随着 200 多个警告的供应商库更令人恼火了。即使只带一个警告就发布代码也是不妥的。

尝试在构建设置中设置 -Weverything 标志并勾选“将警告视为错误”复选框。这会在 Xcode 中开启“困难模式”。

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
OSStatus status = SecItemExport(...);
NSCAssert(status == errSecSuccess, @"%d", status);
#pragma clang diagnostic pop
```

你可以在 Clang 编译器用户手册中阅读更多关于 LLVM 对 #pragma 的使用。

## nil / Nil / NULL / NSNull

| 符号 | 值 | 含义 |
|---|---|---|
| NULL | (void *)0 | C 指针的字面空值 |
| nil | (id)0 | Objective-C 对象的字面空值 |
| Nil | (Class)0 | Objective-C 类的字面空值 |
| NSNull | [NSNull null] | 用于表示空的单例对象 |

### NULL

C 语言将原始值表示为 0，将指针表示为 NULL（在指针上下文中等同于 0）。

### nil

Objective-C 在 C 表示“无”的基础上添加了 nil。nil 是指向无的对象指针。尽管在语义上与 NULL 不同，但它们彼此等价。

### NSNull

在框架层面，Foundation 定义了 NSNull 类，该类定义了一个单一的类方法 +null，返回一个单例 NSNull 实例。NSNull 与 nil 或 NULL 不同，因为它是一个实际对象，而不是零值。

### Nil

此外，在 Foundation/NSObjCRuntime.h 中，Nil 被定义为指向无的类指针。这个鲜为人知的 nil 的大写表亲不常出现，但至少值得注意。

## BOOL / bool / Boolean / NSCFBoolean

| 名称 | 类型 | 头文件 | 真 | 假 |
| :--- | :--- | :--- | :--- | :--- |
| BOOL | signed char / bool | objc.h | YES | NO |
| bool | _Bool (int) | stdbool.h | TRUE | FALSE |
| Boolean | unsigned char | MacTypes.h | TRUE | FALSE |
| NSNumber | __NSCFBoolean | Foundation.h | @(YES) | @(NO) |

### BOOL

Objective-C 定义 BOOL 来编码真值。它是 signed char 的 typedef，带有宏 YES 和 NO，分别表示 true 和 false。

### Boolean

**布尔值用于条件语句**，例如 if 或 while 语句，以有条件地执行逻辑或重复执行。在评估条件语句时，值 0 被视为“假”，而任何其他值都被视为“真”。因为 NULL 和 nil 的值为 0，它们也被视为“假”。

*在 Objective-C 中，对于处理真值的参数、属性和实例变量，请使用 BOOL 类型。在赋予字面值时，请使用 YES 和 NO 宏。*

### 错误问题的错误答案

- 1. 错误

```objc
if ([a isEqual:b] == YES) { ... }

static BOOL different (int a, int b)
{
    return a - b;
}

different(11, 10) == YES / YES
different(10, 11) == YES / NO (!)
different(512, 257) == YES / NO (!)
```

然而，因为在 32 位架构上 BOOL 被 typedef 为 signed char，这将不会按预期行为：

在 64 位 iOS 上，BOOL 被定义为 bool，而不是 signed char，这阻止了运行时出现这些类型转换错误。

- 2. 正确

```objc
if ([a isEqual:b]) { ... }

static BOOL different (int a, int b)
{
    return a != b;
}

different(11, 10) == YES / YES
different(10, 11) == YES / YES (!)
different(512, 256) == YES // YES (!)
```

直接从算术运算中推导真值从来不是个好主意。使用 == 运算符，或使用 !（或 !!）运算符将值转换为布尔值。

### 关于 NSNumber 和 BOOL 的真相

```
NSLog(@"%@", [@(YES) class]);
__NSCFBoolean
```

一直以来，我们都被引导相信 NSNumber 将原始类型装箱为对象表示。任何其他整数或浮点数派生的 NSNumber 对象都显示其类为 __NSCFNumber。这是怎么回事？

NSCFBoolean 是 NSNumber 类簇中的一个私有类。它是 CFBooleanRef 类型的桥接，用于为 Core Foundation 集合和属性列表包装布尔值。CFBoolean 定义了常量 kCFBooleanTrue 和 kCFBooleanFalse。因为 CFNumberRef 和 CFBooleanRef 在 Core Foundation 中是不同的类型，所以它们在 NSNumber 中由不同的桥接类表示是合理的。

## 相等性

### 相等性与标识性

- 1. 在代码中，对象的标识与其内存地址相关联。

- 2. 如果两个对象共享一组共同属性，它们可能相互相等或等效。然而，这两个对象仍可能被认为是不同的，各自拥有自己的标识。

### isEqualTo_ :

| NSAttributedString | -isEqualToAttributedString: |
|---|---|
| NSData | -isEqualToData: |
| NSDate | -isEqualToDate: |
| NSDictionary | -isEqualToDictionary: |
| NSHashTable | -isEqualToHashTable: |
| NSIndexSet | -isEqualToIndexSet: |
| NSNumber | -isEqualToNumber: |
| NSOrderedSet | -isEqualToOrderedSet: |
| NSSet | -isEqualToSet: |
| NSString | -isEqualToString: |
| NSTimeZone | -isEqualToTimeZone: |
| NSValue | -isEqualToValue: |

### NSString 相等性的奇特案例

```
NSString *a = @"Hello";
NSString *b = @"Hello";
BOOL wtf = (a == b); // YES (!)

NSString *a = @"Hello";
NSString *b = [NSString stringWithFormat:@"%@%@", @"", @"Hello"];
BOOL wtf = (a == b); // NO (!)
```

要非常清楚：比较两个 NSString 对象的正确方法是 -isEqualToString:。绝不应该使用 == 运算符比较 NSString 对象。

这里发生了什么？为什么这段代码有效，而同样的代码用于 NSArray 或 NSDictionary 字面量却不会这样做？

这全都与一种称为字符串驻留（string interning）的优化技术有关，即不可变字符串值只保留一份副本。NSString a 和 b 指向驻留字符串值 @"Hello" 的同一份副本。

同样，这仅适用于静态定义的不可变字符串。使用 NSString +stringWithFormat: 构建相同的字符串将创建具有不同指针的对象。

有趣的是，Objective-C 的选择器名称也作为驻留字符串存储在共享字符串池中。

## 哈希基础

- 1. 对象相等性具有交换性
  - (a isEqual:b) == (b isEqual:a)

- 2. 如果对象相等，则其哈希值也必须相等
  - (a isEqual:b) == (a hash) == (b hash)

- 3. 然而，逆命题不成立：两个对象不需要相等，其哈希值才相等
  - (a hash) == (b hash) -/=> (a isEqual:b)

### 在子类中实现 -isEqual: 和 hash





## 类型编码

| Code | Meaning |
| --- | --- |
| c | 一个 char |
| i | 一个 int |
| s | 一个 short |
| l | 一个 long，在 64 位程序中被视为 32 位数量 |
| q | 一个 long long |
| C | 一个 unsigned char |
| I | 一个 unsigned int |
| S | 一个 unsigned short |
| L | 一个 unsigned long |
| Q | 一个 unsigned long long |
| f | 一个 float |
| d | 一个 double |
| B | 一个 C++ bool 或 C99 _Bool |
| v | 一个 void |
| * | 一个字符串（char *） |
| @ | 一个对象（无论是静态类型还是类型为 id） |
| # | 一个类对象（Class） |
| : | 一个方法选择器（SEL） |
| [数组类型] | 一个数组 |
| {名称=类型...} | 一个结构体 |
| (名称=类型...) | 一个联合体 |
| bnum | 一个 num 位的位字段 |
| ^type | 指向 type 的指针 |
| ? | 未知类型（其中，此代码也用于函数指针等） |

```
NSLog(@"^int : %s", @encode(int));
NSLog(@"^float : %s", @encode(float));
NSLog(@"^float * : %s", @encode(float *));
NSLog(@"^const float * : %s", @encode(const float *));
NSLog(@"^char * : %s", @encode(char *));
NSLog(@"^BOOL : %s", @encode(BOOL));
NSLog(@"^id : %s", @encode(id));
NSLog(@"^void : %s", @encode(void));
NSLog(@"^void * : %s", @encode(void *));

NSLog(@"^NSObject * : %s", @encode(NSObject *));
NSLog(@"^NSObject : %s", @encode(NSObject));
NSLog(@"^NSObject : %s", @encode(NSObject));
NSLog(@"^NSError ** : %s", @encode(NSError **));
```

```
int intArray[5] = { 1, 2, 3, 4, 5};
NSLog(@"[int] : %s", @encode(typeof(intArray)));
float floatArray[3] = {0.1f, 0.2f, 0.3f};
NSLog(@"[float] : %s", @encode(typeof(floatArray)));
typedef struct _struct {
    short a;
    long long b;
    unsigned long long c;
} Struct;
NSLog(@"struct : %s", @encode(typeof(Struct)));
```

| Expression | Encoding |
| --- | --- |
| int | i |
| float | f |
| float * | ^f |
| char | c |
| char * | * |
| BOOL | ? |
| void | v |
| id | * |
| void * | ^v |
| NSObject * | # |
| NSObject | # |
| NSObject() | (NSObject)# |
| NSError ** | ^@ |
| int[] | [5i] |
| float[] | [5f] |
| struct | {struct=qq} |

这里有一些有趣的要点：

- 1. 指针的标准编码是前置 ^，而 char 有自己的代码：*。从概念上讲，这很合理，因为 C 字符串被视为独立的实体，而非指向其他东西的指针。
- 2. BOOL 是 c，而不是人们可能预期的 i。原因是 char 比 int 小，而且在 20 世纪 80 年代 Objective-C 最初设计时，位（就像美元一样）比今天更宝贵。
- 3. 直接传递 NSObject 得到 #。但是，传递 [NSObject class] 会得到一个名为 NSObject 的结构体，其中包含一个名为 class 的字段。当然，这就是 isa 字段，所有 NSObject 实例都有该字段以表明其类型。

## 方法编码

如苹果《Objective-C 运行时编程指南》中所述，有一些类型编码在内部使用，但无法通过 @encode 返回。

这些是协议中声明的方法的类型限定符：

| Code | Meaning |
| --- | --- |
| r | const |
| n | in |
| N | inout |
| o | out |
| O | bycopy |
| R | byref |
| V | oneway |

## C 存储类

### auto

你很可能从未在实际代码中见过这个关键字。这是因为 auto 是默认存储类，因此很少需要显式指定。

当程序进入一个块时，自动变量的内存会自动分配，并在程序离开该块时释放。对自动变量的访问仅限于声明它们的块以及任何嵌套块。

### register

大多数 Objective-C 程序员可能也不熟悉 register，因为它在 NS 世界中并不广泛使用。

register 的行为与 auto 类似，只不过变量不是分配在栈上，而是存储在寄存器中。

寄存器的访问速度比 RAM 快，但由于内存管理的复杂性，将变量放入寄存器并不总能保证程序运行更快——事实上，它可能因不必要地占用寄存器空间而减慢执行速度。可以说，使用 register 只不过是对编译器的一个建议；实现可以选择是否遵循此建议。

register 在 Objective-C 中不受欢迎这一事实颇具启示性：最好不要费心使用它。它更可能带来麻烦，而不是任何明显的速度提升。

### static

### extern

## 实例变量可见性

- 1. @public：实例变量可以直接读写，使用 person->age = 32 的表示法
- 2. @package：实例变量是公共的，除了在指定它的框架之外（仅限 64 位架构）
- 3. @protected：实例变量仅可由其类和派生类访问
- 4. @private：实例变量仅可由其类访问

## 异常处理

```
@try
{
    // attempt to execute the following statements
    //'self getValue=&value error=&error']);
    // if an exception is raised, or explicitly thrown...
    if (error)
    {
        @throw exception;
    }
}
@catch(NSException *e)
{
    // ... handle the exception here
}
@finally
{
    // always execute this at the end of either the @try or @catch block;
    [self cleanup];
}
```

## Objective-C 字面量

- 1. @selector()：返回指向指定名称的选择器的 SEL 指针。用于诸如 - performSelector:withObject: 的方法。
- 2. @protocol()：返回指向指定名称的协议的 Protocol 指针。用于诸如 * conformsToProtocol: 的方法。

## C 字面量

- 1. @encode()：返回类型的类型编码。此类型值可用作 NSCoder -encodeValueOfObjCType:at 的第一个参数。
- 2. @defs()：返回 Objective-C 类的布局。例如，要声明一个与 NSObject 具有相同字段的结构体，只需执行以下操作：

```
struct
{
    @defs(NSObject)
}
```

@defs 在现代 Objective-C 运行时中不可用。

## 优化

- 1. @autoreleasepool{}：如果代码中包含创建大量临时对象的紧凑循环，可以使用 @autorelease 指令进行优化，以更积极的方式释放这些短生命周期、局部作用域的对象。@autoreleasepool 取代并改进了旧的 NSAutoreleasePool，后者要慢得多，且与 ARC 不兼容。
- 2. @synchronized(){}：此指令提供了一种便捷的方式，以保证在指定上下文（通常是 self）中安全执行特定代码块。然而，这种加锁方式代价高昂，因此对于以特定线程安全级别为目标的类，建议使用专用的 NSLock 属性或使用 OSAtomicCompareAndSwap32(3) 等低级加锁函数。

## 兼容性

- 1. @compatibility_alias：允许用不同的名称为现有类创建别名。

@compatibility_alias 可用于显著改善跨主要操作系统版本使用类的体验，允许开发者在不改变类在应用中使用方式的情况下，将新功能的自定义实现回移到旧版本。

## 属性

**attribute** 是编译器指令，用于在声明上指定特性。它们允许编译器执行高级优化，并为分析器启用新的警告类型。

此关键字的语法是 **attribute** 后跟两组括号。**attribute 指令放置在函数、变量和类型声明之后。括号内是逗号分隔的属性列表。**

## GCC

- 1. format

format 属性指定函数采用 printf、scanf、strftime 或 strfmon 风格的格式参数。

```
extern int my_printf (void *my_object, const char *my_format, ...) __attribute__((format(printf, 2, 3)));
```

- 2. nonnull

nonnull 属性指定某些函数参数应为非空指针。

```
extern void * my_memcpy (void *dest, const void *src, size_t len) __attribute__((nonnull (1, 2)));
```

使用 nonnull 将对值的期望编码为显式契约，有助于捕捉任何调用代码中潜伏的 NULL 指针错误。

- 3. noreturn

```
static BOOL different (NSString *a, NSString *b) __attribute__((noreturn))
```

- 4. pure / const

  - i. pure 属性指定函数除了返回值外没有副作用。也就是说，纯函数的返回值仅取决于参数和/或全局变量。
  - ii. const 属性指定函数不检查除参数以外的任何值，并且除了返回值外没有副作用。请注意，带有指针参数或调用非 const 函数的函数通常不应声明为 const。

```
int square(int n) __attribute__((const));
```

- 5. unused

当此属性附加到函数时，表示该函数不打算使用。GCC 不会为该函数生成警告。

*相同的效果可以通过 __unused 关键字实现。*

## LLVM

__attribute__



### 1. 可用性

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

### 2. 支持的平台

- ios: Apple 的 iOS 操作系统。最小部署目标由 -mios-version=min-version 或 -miphoneos-version-min=version 命令行参数指定。
- macosx: Apple 的 Mac OS X 操作系统。最小部署目标由 -mmacosx-version-min=version 命令行参数指定。

### 3. 可重载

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



{
    NSLog(@"%@", error);
}

根据 Cocoa 约定，返回 BOOL 以指示成功或失败的方法，如果有多个失败条件需要区分，鼓励将最终的 NSError ** 参数作为最后一个参数。

一个很好的准则是，你是否能想象 NSError 向上冒泡，并呈现给用户。

- 生成

```
- (BOOL)validateObject:(id)object error:(NSError * __autoreleasing *)error
{
    BOOL success = // ...
    if (!success && error)
    {
        *error = [NSError errorWithDomain:NSHipsterErrorDomain code:42 userInfo:nil];
        return NO;
    }
    return YES;
}
```

## NSOperation

## NSSortDescriptor

```
NSMutableArray *people = [NSMutableArray array];

[firstNames enumerateObjectsUsingBlock:
^(id obj, NSUInteger idx, BOOL *stop)
{
    Person *person = [[Person alloc] init];
    person.firstName = [firstNames objectAtIndex:idx];
    person.lastName = [lastNames objectAtIndex:idx];
    person.age = [ages objectAtIndex:idx];
    [people addObject:person];
}];

NSSortDescriptor *ageSortDescriptor = [NSSortDescriptor sortDescriptorWithKey:@"age" ascending:NO];

NSLog(@"By age: %@", [people sortedArrayUsingDescriptors:@[ageSortDescriptor]]);
```

## NSPredicate

```
NSMutableArray *people = [NSMutableArray array];

[firstNames enumerateObjectsUsingBlock:^(id obj,
    NSUInteger idx, BOOL *stop) {
    Person *person = [[Person alloc] init];
    person.firstName = [firstNames objectAtIndex:idx];
    person.lastName = [lastNames objectAtIndex:idx];
    person.age = @(arc4random() % 100);
    [people addObject:person];
}];

NSPredicate *bobPredicate = [NSPredicate predicateWithFormat:@"firstName = 'Bob'"];
NSPredicate *smithPredicate = [NSPredicate predicateWithFormat:@"lastName = %@", @"Smith"];
NSPredicate *thirtiesPredicate = [NSPredicate predicateWithFormat:@"age >= 30"];
```

- 1. 将 NSPredicate 与集合一起使用

- 2. 将 NSPredicate 与 Core Data 一起使用

### 谓词语法

#### 1. 替换

- %@ 是对象值的可变参数替换——通常是字符串、数字或日期。

- %K 是键路径的可变参数替换。

```
NSPredicate *ageIs33Predicate = [NSPredicate predicateWithFormat:@"%K = %@", @"age", @33];
```

- $VARIABLE_NAME 是一个可以使用 NSPredicate -predicateWithSubstitutionVariables: 替换的值。

```
NSPredicate *namesBeginningWithLetterPredicate = [NSPredicate predicateWithFormat:@"firstName BEGINSWITH[c] $letter"];
NSLog(@"'A' Names: %@", [people filteredArrayUsingPredicate:
    [namesBeginningWithLetterPredicate predicateWithSubstitutionVariables:@{@"letter": @"A"}]
]);
```

#### 2. 基本比较

- = , ==：左侧表达式等于右侧表达式。

- >=, =>：左侧表达式大于或等于右侧表达式。

- <=, =<：左侧表达式小于或等于右侧表达式。

- >, >>：左侧表达式大于右侧表达式。

- <, <<：左侧表达式小于右侧表达式。

- !=, <>：左侧表达式不等于右侧表达式。

- BETWEEN：左侧表达式介于右侧指定的值之间，或等于其中任一值。右侧是一个两值数组（需要数组来指定顺序），给出上界和下界。例如，1 BETWEEN { 0 , 33 } 或 $INPUT BETWEEN { $LOWER, $UPPER }。

#### 3. 基本复合谓词

- AND, &&：逻辑 AND。

- OR, ||：逻辑 OR。

- NOT, !：逻辑 NOT。

#### 4. 字符串比较

- BEGINSWITH：左侧表达式以右侧表达式开头。

- CONTAINS：左侧表达式包含右侧表达式。

- ENDSWITH：左侧表达式以右侧表达式结尾。

- LIKE：左侧表达式等于右侧表达式：? 和 * 可作为通配符，其中 ? 匹配 1 个字符，* 匹配 0 个或多个字符。

- MATCHES：左侧表达式使用正则表达式风格的比较等于右侧表达式（根据 ICU v3，更多详情请参阅 ICU 正则表达式用户指南）。

#### 5. 关系运算

- ANY, SOME：指定以下表达式中的任意元素。例如，ANY children.age < 18。

- ALL：指定以下表达式中的所有元素。例如，ALL children.age < 18。

- NONE：指定以下表达式中没有任何元素。例如，NONE children.age < 18。这在逻辑上等同于 NOT (ANY ...) 。

- IN：等效于 SQL IN 操作，左侧必须出现在右侧指定的集合中。例如，name IN { 'Ben', 'Melissa', 'Nick' }。

### NSCompoundPredicate

AND & OR 可用于谓词格式字符串中以创建复合谓词。不过，使用 NSCompoundPredicate 也可以完成相同的操作。

例如，以下谓词是等价的：

```
[NSCompoundPredicate
andPredicateWithSubpredicates:@[
[NSPredicate predicateWithFormat:@"age > 25"],
[NSPredicate predicateWithFormat:
@"firstName == %@", @"Quentin"]
];

[NSPredicate predicateWithFormat:@"(age > 25) AND (firstName == %@)", @"Quentin"];
```

### NSComparisonPredicate

### 块谓词

```
NSPredicate *shortNamePredicate = [NSPredicate predicateWithBlock:
^BOOL(id evaluatedObject, NSDictionary *bindings) {
    return [[evaluatedObject firstName] length] <= 5;
}];

NSLog(@"Short Names: %@", [people filteredArrayUsingPredicate:shortNamePredicate]);
// ["Alice Smith", "Bob Jones"]
```

由于块可以封装任何类型的计算，因此存在一整类无法使用 NSPredicate 格式字符串表达的查询（例如，针对在运行时动态计算的值进行求值）。

使用 predicateWithBlock: 创建的 NSPredicate 不可用于由 SQLite 存储支持的 Core Data 获取请求。

## NSExpression

### 求值数学

```
NSExpression *expression = [NSExpression expressionWithFormat:@"4 + 5 - 2**3"];
id value = [expression expressionValueWithObject:nil context:nil];
// 1
```

### 函数

- 1. 统计
  - average:
  - sum:
  - count:
  - min:
  - max:
  - median:
  - mode:
  - stddev:
- 2. 基本算术
  - addTo:
  - from:subtract:
  - multiplyBy:
  - divideBy:
  - modulusBy:
  - abs:
- 3. 高级算术
  - sqrt:
  - log:
  - ln:
  - raiseToPower:
  - exp:
- 4. 界限函数
  - ceiling: - 数组中不小于该值的最小整数值
  - trunc: - 不大于该值的最近整数值
- 5. 遮蔽 math.h 函数的函数
  - floor:
- 6. 随机函数
  - random
  - random:
- 7. 二进制算术
  - bitwiseAnd:with:
  - bitwiseOr:with:
  - bitwiseXor:with:
  - leftshift:by:
  - rightshift:by:
  - onesComplement:

- 8. 日期函数
  - now

- 9. 字符串函数
  - lowercase:
  - uppercase:

### 自定义函数

首先，在分类中定义相应的方法：

```
@interface NSNumber (Factorial)
- (NSNumber *)factorial;
@end

@implementation NSNumber (Factorial)
- (NSNumber *)factorial
{
    return @(tgamma([self doubleValue] + 1));
}
@end
```

然后，这样使用该函数：

```
NSExpression *expression = [NSExpression expressionWithFormat:@"FUNCTION(4.2, 'factorial')"];
id value = [expression expressionValueWithObject:nil context:nil];
// 32.578...
```

## NSFileManager

### 确定文件是否存在

```
NSFileManager *fileManager = [NSFileManager defaultManager];

NSString *documentsPath =
    [[NSSearchPathForDirectoriesInDomains(
     NSDocumentDirectory, NSUserDomainMask, YES) firstObject];

NSString *filePath = [documentsPath stringByAppendingPathComponent:@"file.txt"];

BOOL fileExists = [fileManager
    fileExistsAtPath:filePath];
```

### 列出目录中的所有文件

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSURL *bundleURL = [[NSBundle mainBundle] bundleURL];
NSArray *contents =
    [fileManager contentsOfDirectoryAtURL:bundleURL
    includingPropertiesForKeys:@[]
    options:NSDirectoryEnumerationSkipsHiddenFiles
    error:nil];

NSPredicate *predicate =
    [NSPredicate predicateWithFormat:
     @"pathExtension ENDSWITH \"png\""];
for (NSString *path in
     [contents filteredArrayUsingPredicate:predicate])
{
    // Enumerate each .png file in directory
}
```

### 递归枚举目录中的文件

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSURL *bundleURL = [[NSBundle mainBundle] bundleURL];
NSDirectoryEnumerator *enumerator =
    [fileManager enumeratorAtURL:bundleURL
    includingPropertiesForKeys:@[NSURLNameKey,
                                 NSURLIsDirectoryKey]
    options:NSDirectoryEnumerationSkipsHiddenFiles
    errorHandler:^BOOL(NSURL *url, NSError *error)
    {
        NSLog(@"[Error] %@ %@", error, url);
        return YES;
    }];

NSMutableArray *usableFileURLs = [NSMutableArray array];
for (NSURL *fileURL in enumerator)
{
    NSNumber *isDirectory;
    [fileURL getResourceValue:&isDirectory forKey:NSURLIsDirectoryKey error:nil];
    NSNumber *isHiddenFile;
    [fileURL getResourceValue:&isHiddenFile forKey:NSURLIsHiddenKey error:nil];
    // Skip directories with "." prefix, for example
    // (isDirectory boolValue) &&
    //     [[fileName hasPrefix:@"."]]
    {
        [enumerator skipDescendants];
        continue;
    }
}
```





}
if ([isDirectory boolValue]) {
    [mutableFileURLs addObject:fileURL];
}
}

### 创建目录

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSString *documentsPath =
    [NSSearchPathForDirectoriesInDomains(
        NSDocumentDirectory, NSUserDomainMask, YES)
    firstObject];
NSString *imagesPath = [documentsPath
    stringByAppendingPathComponent:@"images"];
if (![fileManager fileExistsAtPath:imagesPath]) {
    [fileManager createDirectoryAtPath:imagesPath
              withIntermediateDirectories:NO
                           attributes:nil
                            error:nil];
}
```

### 删除文件

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSString *documentsPath =
    [NSSearchPathForDirectoriesInDomains(
        NSDocumentDirectory, NSUserDomainMask, YES)
    firstObject];
NSString *filePath = [documentsPath stringByAppendingPathComponent:@"image.png"];
NSError *error = nil;
if (![fileManager removeItemAtPath:filePath
                           error:&error]) {
    NSLog(@"[Error] %@ (%@)", error, filePath);
}
```

### 确定文件的创建日期

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSString *documentsPath =
    [NSSearchPathForDirectoriesInDomains(
        NSDocumentDirectory, NSUserDomainMask, YES)
    firstObject];
NSString *filePath = [documentsPath stringByAppendingPathComponent:@"Document.pages"];
NSDate *creationDate;
if ([fileManager fileExistsAtPath:filePath]) {
    NSDictionary *attributes =
        [fileManager attributesOfItemAtPath:filePath
                                   error:nil];
    creationDate = attributes[NSFileCreationDate];
}
```

### NSFileManagerDelegate

- fileManager:shouldMoveItemAtURL:toURL:
- fileManager:shouldCopyItemAtURL:toURL:
- -fileManager:shouldRemoveItemAtURL:
- -fileManager:shouldLinkItemAtURL:toURL:

## NSValue

NSValue 是单个 C 或 Objective-C 数据值的容器。它可以保存标量和值类型，以及指针和对象 ID。

### valueWithBytes:objCType:

- value: 新 NSValue 对象的值。
- type: value 的 Objective-C 类型。type 应该使用 Objective-C @encode() 编译器指令创建；不应将其硬编码为 C 字符串。

### valueWithNonretainedObject:

简而言之，valueWithNonretainedObject: 允许将对象添加到集合中，而无需满足保留要求。

## NSDataDetector

NSDataDetector 是 NSRegularExpression 的子类，但它不是匹配 ICU 模式，而是检测半结构化信息：日期、地址、链接、电话号码和交通信息。

```
NSError *error = nil;
NSDataDetector *detector =
    [NSDataDetector dataDetectorWithTypes:NSTextCheckingTypeAddress | NSTextCheckingTypePhoneNumber error:&error];
NSString *string = @"123 Main St. / (555) 555-5555";
[detector enumerateMatchesInString:string
                           options:NSMatchingOptions(
                           range:NSMakeRange(0, [string length])
                        usingBlock:^(NSTextCheckingResult *result,
                                     NSMatchingFlags flags,
                                     BOOL *stop)
{
    if (result.resultType == NSTextCheckingTypePhoneNumber)
    {
        NSLog(@"Match: %@", result.phoneNumber);
    }
}])];
```

初始化 NSDataDetector 时，请务必仅指定感兴趣的类型。每增加一种要检查的类型，都会带来不可忽略的性能开销。

## NSCache

## NSHashTable & NSMapTable

## UIAppearance

UIAppearance 允许在整个应用程序中一致地自定义视图和控件的外观。

为了使其在现有的 UIKit 结构中工作，Apple 设计了一个相当巧妙的解决方案：UIAppearance 是一个协议，它返回一个代理，该代理将任何配置转发给特定类的每个实例。

*为什么使用代理而不是直接在 UIView 上定义属性或方法？因为存在非 UIView 对象，例如 UIBarButtonItem，它们会渲染自己的组合视图。*

### +appearance

要自定义类所有实例的外观，请使用 appearance 获取该类的外观代理。例如，要修改所有 UINavigationBar 实例的着色颜色：

```
[[UINavigationBar appearance] setTintColor:myColor];
```

### +appearanceWhenContainedIn:

要以适应包含在容器类实例中或层级中实例的方式自定义外观，请使用 appearanceWhenContainedIn: 获取该类的外观代理：

```
[[UIBarButtonItem appearanceWhenContainedIn:[UINavigationBar class], nil] setTintColor:myNavBarColor];
[[UIBarButtonItem appearanceWhenContainedIn:[UINavigationBar class], nil] setTintColor:myPopoverNavBarColor];
[[UIBarButtonItem appearanceWhenContainedIn:[UIToolbar class], nil] setTintColor:myToolbarColor];
[[UIBarButtonItem appearanceWhenContainedIn:[UIToolbar class], [UIPopoverController class], nil] setTintColor:myPopover
```

### 在自定义 UIView 子类中实现

TODO

### 确定哪些属性适用于 UIAppearance

要了解哪些方法适用于 UIAppearance，不得不在头文件中进行 grep 搜索：

```
$ cd /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS*.sdk/System/Library/
$ grep -H UI_APPEARANCE_SELECTOR ./* | sed 's/ _OSX_AVAILABLE_STARTING(__MAC_NA, __IPHONE_5_0) UI_APPEARANCE_SELECTOR;/;
```

## NSLocalizedString

