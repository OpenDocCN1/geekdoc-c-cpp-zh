

-(void) setSlogan:(NSString*) slogan;
-(NSString*) slogan;
...
@end

你可以为 SloganTeeShirt 类实现 copyWithZone:，如清单 6.6 所示。

### 清单 6.6 SloganTeeShirt copyWithZone:

```
1 - (id) copyWithZone:(NSZone*) zone
2 {
3 // This is a BUG because the superclass copyWithZone is
4 // incorrectly coded
5
6 id copiedSloganTeeShirt = [super copyWithZone: zone];
7 [copiedSloganTeeShirt setSlogan:[self slogan]];
8 return copiedSloganTeeShirt;
9 }
```

然而，存在一个问题：当执行第 6 行时，会导致未识别选择器异常而崩溃。问题出在 TeeShirt 对 copyWithZone: 的实现中（参见清单 6.5）。当在清单 6.6 的第 6 行调用 [super copyWithZone: zone] 时，TeeShirt 的 copyWithZone: 返回的是一个 TeeShirt 对象，而不是 SloganTeeShirt 对象。

当执行第 6 行时，copiedSloganTeeShirt 中持有的 TeeShirt 对象会收到一条 setSlogan: 消息。由于 TeeShirt 没有实现 setSlogan: 方法，此行会导致崩溃。

解决方案是修改清单 6.5，使得 TeeShirt 的 copyWithZone: 返回一个与调用时使用的接收器相同类的对象：如果以 TeeShirt 对象作为接收器调用，它将返回一个完整的 TeeShirt 副本；如果以 SloganTeeShirt 对象作为接收器调用，它将返回一个填充了父类实例变量的 SloganTeeShirt 对象。

TeeShirt 的 copyWithZone: 的修正版本如清单 6.7 所示。

### 清单 6.7 TeeShirt copyWithZone:（版本 2）

```
1 - (id) copyWithZone:(NSZone*) zone
2 {
3 id copiedTeeShirt =
4 [[self class] allocWithZone: zone]
5 initWithShirtSize: [self shirtSize] color: [self shirtColor]];
6
7 return copiedTeeShirt;
8 }
```

关键在于第 4 行。[self class] 是一条消息，用于返回 self 指向的对象的类。当以 TeeShirt 对象作为接收器调用 TeeShirt 的 copyWithZone: 实现时，[self class] 返回 TeeShirt，该方法返回的对象是一个 TeeShirt 对象。但是，当以 SloganTeeShirt 对象作为接收器调用 TeeShirt 的 copyWithZone: 实现时（如清单 6.6 的第 6 行所示），self 是一个 SloganTeeShirt 的实例。[self class] 产生 SloganTeeShirt。（回想一下，当使用 super 调用方法时，该方法是父类的实现，但接收器是原始对象。）新创建的对象是一个 SloganTeeShirt，准备好设置其 slogan 实例变量。

最后，如果你使用引用计数，作为 Objective-C 命名约定的一部分，你拥有任何由名称中包含 "copy" 单词的方法返回给你的对象。因此，当你使用完复制的对象后，必须向其发送一条 release 消息。在编写自己的 copyWithZone: 方法时，你应该小心遵守这一约定，确保返回的对象的保留计数为一。在常见情况下，当你为复制返回一个新分配的对象（如清单 6.7 所示）或从另一个复制方法获得的对象（如清单 6.6 所示）时，即可满足此要求。

## 摘要

阅读本章后，你应该了解如何定义类以及如何分配、初始化、销毁和复制对象。本章和上一章关于消息传递的内容构成了 Objective-C 的核心。到此时，你应该能够编写一个简洁但完整的 Objective-C 程序。

## 练习

- 1. 创建 RockStar 类和 Band 类的骨架版本。RockStar 类应有一个类型为 Band 的实例变量，Band 类应有一个类型为 RockStar 的实例变量。
  - 验证如果将 Band.h 导入 RockStar.h 并将 RockStar.h 导入 Band.h，这些类将无法编译。
  - 验证你可以通过将一个或两个导入替换为 @class 指令来修复此情况。

- 2. 创建一个小型测试程序，并使用它来验证 NamedAccumulator 类是否按预期工作。（你需要将清单 6.1、6.2、6.3 和 6.4 中的代码添加到你的项目中。）

- 3. 为 NamedAccumulator 类定义并编写一些初始化方法。一个初始化方法应带有一个 NSString 参数来设置名称，以及一个 int 参数来将总数设置为初始值。第二个初始化方法应接受一个用于名称的 NSString 参数，但将总数设置为默认值零。确保你的初始化方法遵循 Objective-C 命名约定。
  - 你的新初始化方法中必须有一个是类的指定初始化方法。应该是哪一个？
  - 确保所有初始化方法最终都调用指定初始化方法。
  - 不要忘记修复 init。
  - 使用练习 2 中的测试程序来验证你的初始化方法是否正确工作。

- 4. 为 Accumulator 和 NamedAccumulator 类实现复制功能。使用练习 2 中的测试程序来验证你的复制方法是否正确工作。

- 5. 创建一个名为 AveragingAccumulator 的 Accumulator 新子类。AveragingAccumulator 应保存其 addToTotal: 方法被调用次数的运行总数。它还应具有一个返回该数字的方法，以及一个名为 averagePerTransaction 的方法，用于报告所有 addToTotal: 事务的平均值。使用测试程序验证你的新类是否正确工作。

## 类对象

在 Objective-C 中，与 Java 或 C++ 不同，类本身就是对象。Objective-C 类是名为 class 的特殊类的实例。你可以向类发送消息，它们可以执行方法。本章将探讨类对象和类方法的技术细节，然后简要介绍一些类方法示例。本章的最后一部分将深入探讨如何实现对给定类的所有实例都全局的变量。

## 类对象

Objective-C 程序中的每个类都由一个单一的类对象表示，该对象包含定义类的信息。你不需要做任何事情来实例化类对象；编译器会根据类定义中的信息为你创建它们。

类对象可以接收消息并执行称为类方法的方法。你已经见过最常见的示例，即 alloc 类方法：

```
[SomeClass alloc]
```

类消息中的接收器是一个类对象。类名可以用于在消息表达式中表示类对象，如前面的示例所示。

**注意**
类消息表达式中的接收器是类名可以替代其对应类对象的唯一位置。

类对象不是它们所代表的类的实例。你不能将类对象用作类的任何实例方法的接收器。例如，count 是 NSArray 类的一个实例方法。它返回 NSArray 中的对象数量。如果你尝试将 NSArray 类对象作为接收器来使用 count：

```
[NSArray count];
```

你会得到以下编译器警告：

```
testbed.m:6: warning: 'NSArray' may not respond to '-count'.
testbed.m:6: warning: (Messages without a matching method signature
testbed.m:6: warning: will be assumed to return 'id' and accept
testbed.m:6: warning: '...' as arguments.)
```

如果你忽略警告并执行代码，程序将崩溃：

```
*** Terminating app due to uncaught exception
'NSInvalidArgumentException',
reason: '-[NSArray count]:
unrecognized selector sent to class 0x7ff7f07edb28'
```

虽然 Objective-C 类是对象，但类对象没有实例变量。Objective-C 没有其他面向对象语言中类变量的等价物。

**注意**

类变量（在拥有它们的语言中）是对类全局的变量。与普通实例变量相反，类变量只有一份副本，由类的所有实例共享。

但是，在本章后面的“模拟类变量”部分中，你将学习如何使用普通的 C 外部变量来模仿类变量的功能。

## 类类型

类型为 Class 的变量用于指向类对象的指针。你可以通过以类名作为接收器调用类方法 class 来获取类对象的指针。1

```
Class aClass = [NSString class];
```

```
// aClass now holds a pointer to the NSString class object
```

**注意**

Class 本质上是指针类型。声明 Class 变量时不需要 *：

`Class *someClass; // WRONG!`

同样，你可以使用类方法 superclass 来获取类的超类的类对象：

```
Class aClass = [NSString superclass];
```

```
// aClass now holds a pointer to NSString's superclass, NSObject
```

1. 为本句中不得不过度使用 "class" 一词而道歉。这也让我头疼。

