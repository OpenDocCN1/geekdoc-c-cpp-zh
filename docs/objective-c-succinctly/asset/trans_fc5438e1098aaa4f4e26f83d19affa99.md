

![](img/4d54a0ce1dc13f2878faf89244b43ccd_86_0.png)

图 32: 使用协议关联不相关的类

由于协议的灵活性，各种 iOS 框架都很好地利用了它们。例如，用户界面控件通常使用委托设计模式进行配置，其中委托对象负责响应用户操作。iOS 不会将委托的职责封装在抽象类中并强制委托对象继承它，而是在协议中定义委托所需的 API。这样，*任何*对象都可以非常轻松地充当委托对象。我们将在本系列的后半部分（即 iOS Succinctly）中更详细地探讨这一点。

## 将协议作为伪数据类型

协议可以用作伪数据类型。与其确保变量是某个类的实例，不如使用协议作为类型检查工具，以确保变量始终符合任意 API。例如，以下 **person** 变量保证实现 CoordinateSupport API。

```
Person <CoordinateSupport> *person = [[Person alloc] init];
```

不过，当与 **id** 数据类型一起使用时，强制执行协议采用通常更有用。这让你可以假定某些方法和属性，而完全不考虑对象的类。

当然，相同的语法也可用于方法参数。以下代码片段向 API 添加了一个新的 **getDistanceFromObject:** 方法，其参数要求符合 **CoordinateSupport** 协议：

```
// CoordinateSupport.h
#import <Foundation/Foundation.h>

@protocol CoordinateSupport <NSObject>
@property double x;
@property double y;
@property double z;

- (NSArray *)arrayFromPosition;
- (double)magnitude;
- (double)getDistanceFromObject:(id <CoordinateSupport>)theObject;

@end
```

请注意，在定义协议的同一文件中使用该协议是完全可行的。

## 动态符合性检查

除了上一节讨论的静态类型检查外，你还可以使用 **NSObject** 协议定义的 **conformsToProtocol:** 方法，动态检查对象是否符合某个协议。这在处理动态对象（类型为 id 的对象）时非常有用，可防止出现错误。

以下示例假设 **Person** 类采用 **CoordinateSupport** 协议，而 **Ship** 类不采用。它使用一个名为 **mysteryObject** 的动态类型对象来存储 **Person** 的实例，然后使用 **conformsToProtocol:** 检查它是否具有坐标支持。如果有，则可以安全地使用 **x**、**y** 和 **z** 属性，以及 **CoordinateSupport** 协议中声明的其他方法：

```
// main.m
#import <Foundation/Foundation.h>
#import "Person.h"
#import "Ship.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        id mysteryObject = [[Person alloc] init];
        [mysteryObject setX:10.0];
        [mysteryObject setY:0.0];
        [mysteryObject setZ:7.5];

        // Uncomment next line to see the "else" portion of conditional.
        //mysteryObject = [[Ship alloc] init];

        if ([mysteryObject
            conformsToProtocol:@protocol(CoordinateSupport)]) {
            NSLog(@"Ok to assume coordinate support.");
            NSLog(@"The object is located at (%0.2f, %0.2f, %0.2f)",
                [mysteryObject x],
                [mysteryObject y],
                [mysteryObject z]);
        } else {
            NSLog(@"Error: Not safe to assume coordinate support.");
            NSLog(@"I have no idea where that object is...");
        }
    }
    return 0;
}
```

如果你取消注释那行将 mysteryObject 重新赋值给 Ship 实例的代码，conformsToProtocol: 方法将返回 NO，你将无法安全地使用 CoordinateSupport 定义的 API。如果你不确定变量会持有什么类型的对象，这种动态协议检查非常重要，可以防止在尝试调用不存在的方法时程序崩溃。

还要注意新的 @protocol() 指令。它的工作方式与 @selector() 非常相似，只不过它接受的是协议名称而不是方法名。它返回一个 Protocol 对象，可以传递给 conformsToProtocol: 等其他内置方法。@protocol() 工作不需要导入协议头文件。

## 前向声明协议

如果你最终要处理大量协议，最终会遇到两个协议相互依赖的情况。这种循环关系对编译器来说是个问题，因为它无法在没有另一个协议的情况下成功导入其中任何一个。例如，假设我们试图将一些 GPS 功能抽象为 GPSSupport 协议，但希望能够在现有 CoordinateSupport 的“普通”坐标与 GPSSupport 使用的坐标之间进行转换。GPSSupport 协议非常简单：

```
#import <Foundation/Foundation.h>
#import "CoordinateSupport.h"

@protocol GPSSupport <NSObject>
- (void)copyCoordinatesFromObject:(id <CoordinateSupport>)theObject;
@end
```

这本身没有任何问题，那就是，直到我们需要从 CoordinateSupport.h 引用 GPSSupport 协议：

```
#import <Foundation/Foundation.h>
#import "GPSSupport.h"

@protocol CoordinateSupport <NSObject>

@property double x;
@property double y;
@property double z;
- (NSArray *)arrayFromPosition;
- (double)magnitude;
- (double)getDistanceFromObject:(id <CoordinateSupport>)theObject;
- (void)copyGPSCoordinatesFromObject:(id <GPSSupport>)theObject;
@end
```

现在，CoordinateSupport.h 文件需要 GPSSupport.h 文件才能正确编译，反之亦然。这是一个鸡生蛋蛋生鸡的问题，编译器不会太喜欢：

![](img/4d54a0ce1dc13f2878faf89244b43ccd_89_0.png)

图 33: 由循环协议引用引起的编译器错误

解决递归关系很简单。你只需要前向声明其中一个协议，而不是直接导入它：

```
#import <Foundation/Foundation.h>
@protocol CoordinateSupport;
@protocol GPSSupport <NSObject>
- (void)copyCoordinatesFromObject:(id <CoordinateSupport>)theObject;
@end
```

@protocol CoordinateSupport; 只是表明 CoordinateSupport 确实是一个协议，编译器可以假设它存在而无需导入它。注意语句末尾的分号。这可以在两个协议中的任何一个中完成；重点是消除循环引用。编译器不关心你如何做到这一点。

## 总结

协议是 Objective-C 中一个非常强大的特性。当无法通过共同父类连接类时，它们让你能够捕捉任意类之间的关系。我们将在 iOS Succinctly 中使用几个内置协议，因为 iPhone 或 iPad 应用的许多核心功能都定义为协议。

下一章将介绍异常和错误，这是编写 Objective-C 程序时不可避免会出现的问题管理的两个非常重要的工具。

## 第 8 章 异常和错误

在 Objective-C 中，程序运行时可能发生两种类型的错误。意外错误是“严重”的编程错误，通常会导致程序提前退出。这些被称为异常，因为它们代表程序中的异常状况。另一方面，预期错误在程序执行过程中自然发生，可用于确定操作是否成功。这些被称为错误。

你也可以将异常和错误之间的区别视为目标受众的差异。通常，异常用于向程序员报告出了什么问题，而错误用于向用户报告请求的操作无法完成。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_90_0.png)

图 34: 异常和错误的控制流

例如，尝试访问不存在的数组索引是异常（程序员错误），而无法打开文件是错误（用户错误）。在前一种情况下，程序流程中很可能出了严重问题，异常发生后程序可能很快就会关闭。在后一种情况下，你希望告诉用户文件无法打开，并可能要求重试该操作，但没有理由程序在错误发生后无法继续运行。

## 异常处理

Objective-C 异常处理能力的主要好处是能够将错误处理与错误检测分开。当一段代码遇到异常时，它可以将其“抛出”到最近的错误处理块，该块可以“捕获”特定异常并适当处理它们。异常可以从任意位置抛出这一事实

