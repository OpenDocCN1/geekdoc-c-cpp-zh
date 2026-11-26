

## 注意

## 使用 id

id 在本节中被用作 Objective-C 中对象的最基本类型。静态类型（即将属性或变量声明为 UIWindow 之类的类型，而不是 id）在大多数情况下更受青睐。

您可以通过声明多个使用相同类型的标识符来扩展基本声明，如下所示：

```
id currencyConverter, somethingElse;
```

数组声明可以增加更多复杂性，如下所示：

```
id currencyConverter[15], somethingElse[100];
```

但这基本上就是 C 中变量声明的全部内容。因为 C 是 Objective-C 代码中有效的语法，所以它们都可以在 Objective-C 中使用。

除了声明之外，您还应该考虑面向对象的基本原则——封装。许多人认为类的实例变量不应该直接访问。他们更倾向于隐藏实例变量本身，以强制使用访问器——用于获取实例变量值（getter）或设置实例变量值（setter）的实用方法。

因为在这些情况下使用访问器是实现标准，访问器是根据项目需求设计的。一个非常常见的标准（也是许多 Objective-C 项目中使用的标准）是声明如下的访问器：

- (int)value //getter
- (void)setValue: (int)newValue; //setter

然后您可以编写以下代码：

```
int localValue = [myObject value]; //use the getter
[localObject setValue: localValue]; //use the setter
```

但这种使用访问器来实现封装目标的做法是一种约定或标准，并没有以任何方式强制执行。您可以编写所有想要的访问器，但如果以这种方式声明了实例变量，

```
id currencyConverter;
```

您可以直接使用它。您可以编写

```
currencyConverter = nil;
```

或

```
currencyConverter = myObject;
```

### 提示
请记住，声明使用 id，因此任何类型都是兼容的。

这些代码行绕过了访问器并打破了封装概念。

## 创建声明属性：基础知识

从最简单的角度来看，声明属性使您能够要求使用访问器，从而强制执行封装，而不是依赖编码约定或标准。本节向您展示了这种最简单的场景；后面的节“使用声明属性的属性”将向您展示各种高级功能。

## 亲自试一试

## 声明和合成属性

声明属性有两个基本组成部分：接口中的 @property 声明和实现中的相应指令，该指令告诉应用程序在运行时如何创建属性。您必须执行本任务中的步骤 1 和 2 来声明属性。步骤 3 和 4 创建相应的实现指令，并且如本任务中所述，现在可能由 Xcode 自动完成。

这些步骤向您展示如何对其进行编码：

- 1. 在接口中声明一个 `currencyConverter` 属性。
  它由标准声明中的类型和标识符组成，前面加上 @property 指令。（最终它将被声明为 CurrencyConverter 类型。）
  @property id currencyConverter;
- 2. 如果需要，您可以声明多个属性并用逗号分隔。
  您必须具有相同的类型和属性。
  @property id currencyConverter, anotherProperty;
- 3. 除非 Xcode 为您自动完成（见下文），否则在实现文件中使用 @synthesize 指令。
  @synthesize currencyConverter;
- 4. 如果需要，您可以用一个指令合成多个声明属性。
  @synthesize currencyConverter, anotherDeclaredProperty, yetAnotherOne;

## 使用超出 @synthesize 的内容

@synthesize 是实现声明属性的几种方式之一。本节后面将在“实现属性”中描述其他指令和选项，但 @synthesize 是最基本的指令。这就是 Xcode 可以为您自动并在幕后提供基本 @synthesize 代码的原因之一。在本节中，您将开始了解如何创建超出基础的自定义 @synthesize 语句。

清单 9.1 显示了第 8 小时中的声明，使用传统实例变量以及 getter 和 setter 访问器。

### 清单 9.1 实例变量声明

```
#import <UIKit/UIKit.h>
#import "CurrencyConverter.h"

@interface AppDelegate : UIResponder <UIApplicationDelegate>{
	CurrencyConverter *currencyConverter;
}

- (CurrencyConverter *)currencyConverter; //getter
- (void)setCurrencyConverter: (CurrencyConverter *)newValue; //setter

@end
```

清单 9.2 显示了将实例变量声明转换为声明属性。Xcode 现在有足够的信息来生成传统的实例变量声明，以及您可以在清单 9.1 中为自己编写的相同访问器。如前所述，这现在会自动发生，因此您只需编写清单 9.2 中的代码；但访问器和实例变量在幕后存在。

### 清单 9.2 实例声明属性

```
#import <UIKit/UIKit.h>
#import "CurrencyConverter.h"

@interface AppDelegate : UIResponder <UIApplicationDelegate>

@property CurrencyConverter *currencyConverter;

@end
```

### 提示
请注意，在清单 9.2 中没有实例变量。括住实例变量的括号已被删除。如您在下一节中所见，情况并非总是如此。

## 处理对象的内存

这些声明（`type` 和 `identifier`）的简单性在处理对象时可能成为弱点。开发面向对象语言和编译器的挑战之一始终是内存管理。如果您在代码段（如函数或块）中声明一个 `int`，当控制权传出该块时，`int` 将未定义。在大多数实现中，块中声明的每个变量都分配了内存位置；这些变量通常存储在堆栈中。当控制权传出块时，由于这些变量未定义，为块的变量分配的整个堆栈部分将被删除。

### 注意
Cut back 是一个术语，尤其用于 Burroughs 大型系统——第一个用高级语言编写的主要操作系统。

因为您知道局部变量在退出块时会消失，如果您想保留它们的值，需要在离开块之前以某种方式保留它们。一种常见的做法是将块外部的变量设置为即将被削减的变量的值，可能通过函数调用将值作为结果传递出去。

对象不是像 `int` 或 `float` 这样的简单变量。在内存中移动它们可能需要大量操作来为这些通常很大的对象查找空间。更重要的是，在大多数面向对象语言中，在块中声明的对象（如类实例）不会自动被削减。因此，在许多面向对象语言中，仅声明变量是不够的：如果它是对象，您还需要创建它并删除它。

您已经在对 `alloc` 和 `init` 的调用中看到了此代码。如果您不使用自动引用计数 (ARC)，则会向标准 `alloc` 和 `init` 调用添加对 `dealloc` 的调用来处理对象的内存释放。（虽然 ARC 当前是标准，但您可能在旧代码中遇到其他内存管理技术。）

### 注意
在块中声明的 `int` 可能会根据语言、操作系统和编译器初始化为 nil 或保持未定义。但是，无论是 nil 还是未定义，它在未初始化或初始化为某个值时通常占用相同的空间。

## 使用声明属性的属性

在开始处理内存问题后，您会看到传统声明的一个弱点：仅指定类型和标识符是不够的。在处理对象时，您需要提供其他信息，例如它们将如何在内存中管理。声明属性语法允许将属性放在括号中，您可以使用它们来指定正在声明的属性的多个属性。

与 ARC 一起使用的一个属性是 strong。您将在本节后面的“设置器语义”中看到它的定义。目前，请按如下方式在声明中使用它（这可以避免编译器错误）。

```
@property (strong) CurrencyConverter *currencyConverter;
```

## 使用声明属性

请记住，如果您正在修改旧代码，需要在实现文件中添加 @synthesize 指令。按照惯例，它放置在实现文件顶部，紧跟在 @implementation 之后。

```
@synthesize myCurrencyConverter;
```

## 向代码添加属性和方法

您可以用两种方式使用声明属性。要探索这两种方式，请向 CurrencyCalculator 添加一个方法，向 AppDelegate 添加两个属性，如以下步骤所示：

- 1. 向 CurrencyCalculator.h 添加一个 calculate 方法。

```
@interface CurrencyConverter : NSObject
- (void)calculate;
@end
```

- 2. 您可以将方法的框架添加到 CurrencyCalculator.m 的实现中。

```
@implementation CurrencyConverter
- (void)calculate {
}
@end
```

