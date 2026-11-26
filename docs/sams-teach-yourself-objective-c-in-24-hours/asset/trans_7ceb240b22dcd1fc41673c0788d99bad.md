

## 为转换因子添加声明属性

这种对类和方法进行重构和修改的类型在开发过程中很常见。你已经见过多个 init 方法的使用，实现此新功能所需的所有语法之前都已描述过。因此，改进 Converter 类的以下步骤提供了一个方便的复习：

- 1. 向 Converter.h 添加一个用于因子的属性：
@property (strong) NSNumber *exchangeFactor;

- 2. 向现有的 convertUnits:withFactor: 方法添加 initWithFactor: 方法和 convertUnits: 方法。请记住，init 方法返回 id。
```
- (id) initWithFactor: (NSNumber *)factor;
- (NSNumber *) convertUnits: (NSNumber *)units;
- (NSNumber *) convertUnits: (NSNumber *)units withFactor: (NSNumber *)factor;
```

- 3. 在 Converter.m 中实现 initWithFactor:。请记住，[super init] 的调用位于子类实现的开头。以下是 Apple 建议的样板代码，用于在超类 init 失败时返回 nil：
```
- (id) initWithFactor: (NSNumber *)factor{
 if (self = [super init]) { // equivalent to "self does not equal nil"
 self.exchangeFactor = factor;
 }
 return self;
}
```

- 4. 在 Converter.m 中实现 convertUnits:。
```
- (NSNumber *) convertUnits: (NSNumber *)units
{
 return [NSNumber numberWithFloat:
 [units floatValue] * [self.exchangeFactor floatValue]];
}
```

- 5. 修改 applicationDidFinishLaunchingWithOptions: 以使用新的初始化器和方法。你可能希望在末尾添加一个调试变量，以便检查结果。另外，请注意，通过使用类方法 alloc，你不需要将返回结果强制转换为 Converter 类：
```
- (void)applicationDidFinishLaunchingWithOptions: (NSNotification *)
 notification
{
 // Override point for customization after application launch
 NSNumber * myFactor = [NSNumber numberWithFloat:8];
 _converter = [[Converter alloc] initWithFactor:myFactor];
 NSNumber * myUnits = [NSNumber numberWithFloat:5];
 NSNumber *result = [self.converter convertUnits:myUnits];
}
```

## 总结

本小时向你展示了如何在实现（.m）文件中定义类及其方法。它带你了解了典型新代码调试的细节，以及你在处理类和方法时它们如何演变的真实示例。

## 问答

问：为什么在方法标题中考虑和重新考虑关键字和方法名很重要？

答：你希望它们清晰易懂。此外，当你和其他人使用你的新类及其方法时，你正在创建简短的短语，这些短语在很大程度上能够自我文档化。你希望避免给方法及其功能带来错误印象的方法和关键字。暗示它做得比实际更多或更少，可能会在未来导致混淆和错误。

问：你能在 convertUnits:withFactor: 和 units: 中找到潜在的运行时错误吗？

答：如果没有传入 exchangeFactor 的值，或者没有使用 initWithFactor: 方法设置它，结果是未定义的。

## 工作坊

## 测验

- 1. [super init] 放在你的重写中的什么位置？
- 2. 关于调试变量的警告，你该怎么办？

## 测验答案

- 1. [super init] 放在你的重写的开头。
- 2. 忽略它们。

## 活动

你会如何处理第二个问题中识别的问题（如果未定义转换因子则出错）？请记住，此代码设计为在无需用户交互的情况下运行，因此你不能弹出对话框。

## 使用集合组织数据

### 本小时你将学到

- 使用集合对象
- 复习属性列表
- 创建集合
- 枚举集合
- 测试集合中的成员身份
- 访问集合成员

### 收集对象

Objective-C 尽可能少地对 C 语言本身进行扩展来添加对象。这与那些会大幅改变和扩展 C 的其他语言形成对比，也与那些不基于 C 的面向对象语言形成对比（Smalltalk 是 Objective-C 开发中最重要的影响之一，便是如此）。

C 类型（通常称为 _原始类型_），如 `int`、`float` 等，可在 Objective-C 中使用。但是，作为其类的一部分，Objective-C 声明了经常用于替代原始类型的对象。其中许多对象在 Cocoa 和 Cocoa Touch 的 Foundation 框架中声明和实现。

使用 Objective-C 对象而非原始类型的一个优势是，对象包含了你通常需要用代码（并反复重写）来操作原始类型时所实现的大部分功能。例如，你在 C 中遍历数组时，像清单 15.1 所示编写代码，做过多少次？

### 清单 15.1 遍历 C 数组

```
int counter = 0;
int limit = 100;
float myCArray [limit];
// fill the array

for (counter = 0; counter < limit; counter++ )
{
    //do something with myCArray [counter]
}
```

即使数组由对象组成（例如 `NSString *s[100]`），你仍然需要编写代码来遍历数组。

集合对象既能像 C 数组一样存储和组织数据，又包含了你否则需要编写代码（可能已经反复编写）的最常见功能。以 `NSArray` 为例，数组对象可以创建 `NSEnumerator` 的实例，它可以将上面显示的代码转换为清单 15.2 中的代码。

### 清单 15.2 遍历 NSArray

```
NSArray *myArray;
// initialize the array
myArray = @[@"Obj1", @"Obj2", @"Obj3", @"Obj4"];

NSEnumerator *enumerator = [myArray objectEnumerator];
id anObject;
myArray = [NSArray array];
while (anObject = [enumerator nextObject]) {
    //do something with anObject
}
```

转到 > 第 19 小时，“使用关联引用和快速枚举”，第 249 页，了解遍历集合的更简洁方法。

代码大致可比，但你不必担心设置计数器和限制：当 `NSArray` 对象创建其 `NSEnumerator` 对象时，它们会自动设置。另外，请注意，Objective-C 版本的代码必须通过编译器检查。如果你将 `enkmorator` 输入为 `enumerator`，编译器会报错，但如果你将 C 语言版本中的限制设置为 1000 而不是 100，编译器则没有问题。

这绝对是一个小点，但对象处理其自身常规操作所带来的效率和保障，使你的代码更不容易出错，也更易于维护。

转到 第 16 小时，“管理内存和运行时对象”，第 221 页，了解将对象添加到集合中的影响。

集合是 Foundation 框架类：NSSet、NSArray 和 NSDictionary。它们共享常见功能：

- 枚举——集合可以枚举其对象。有些人更喜欢使用“迭代”这一术语。在这两种情况下，该过程都会根据某些规则，一次返回集合中的一个对象。
- 成员身份——集合可以快速确定给定对象是否在集合中。
- 访问——集合可以根据条件返回其一个对象。

集合成对出现，其中一个是可变的。在可变集合的情况下，你可以向其中添加和删除对象。有些人主要基于在其他语言中使用数组的经验来接触集合的概念。在许多语言中，可变集合和不可变集合的概念并不存在，因此你可能会发现自己倾向于只使用可变集合而排斥其他集合。探索所有集合，因为你会发现内置功能可以减少你编写的代码量，并且或许更重要的是，可以提升你的应用功能。

**注意**
在大多数情况下，不可变集合相对于可变集合具有显著的性能优势。

### 集合：NSSet、NSArray 和 NSDictionary

在本小时中，你将了解如何使用集合类。在探索它们之前，需要注意的是，不存在 NSCollection 类。集合类本身是 NSObject 的直接子类，在 Cocoa 类层次结构中彼此无关。但是，它们共享此处描述的基本功能。另外，如所述，它们每一个都有可变和不可变两种变体（可变变体是不可变基类的子类）。

### 熟悉属性列表

属性列表在 Cocoa 和 Cocoa Touch 中广泛使用。你在项目中见过属性列表文件（扩展名为 .plist），并且在项目中查看过属性列表，如图 15.1 所示。

