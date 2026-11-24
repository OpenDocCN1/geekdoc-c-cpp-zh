

@selector (alloc)

以下表达式为你在 `Fraction` 类中实现的 `setTo:over:` 方法生成一个选择器。（请记住方法名称中的那些冒号字符。）

```
@selector (setTo:over:)
```

要查看 `Fraction` 类的实例是否响应 `setTo:over:` 方法，可以测试该表达式的返回值，如下所示：

```
[Fraction instancesRespondToSelector: @selector (setTo:over:)]
```

请记住，该测试涵盖继承的方法，而不仅仅是类定义中直接定义的方法。

`performSelector:` 方法及其变体（未在表 9.1 中显示）使你能够向对象发送消息，其中消息可以是存储在变量中的选择器。例如，请考虑以下代码序列：

```
SEL     action;
id      graphicObject;
...
action = @selector (draw);
...
[graphicObject performSelector: action];
```

在此示例中，由 `SEL` 变量 `action` 指示的方法会发送到存储在 `graphicObject` 中的任何图形对象。presumably，该操作在程序执行期间可能会有所变化——也许基于用户的输入——尽管我们将该操作显示为 `draw`。首先要确保对象可以响应该操作，你可能希望使用类似以下的内容：

```
if ([graphicObject respondsToSelector: action] == YES)
    [graphicObject performSelector: action]
else
    // error handling code here
```

## 注意

`respondsToSelector:` 方法在 iOS 中被广泛用于实现 *委托* 的概念。如你在第 10 章“更多关于变量和数据类型”中将学到的，系统通常会让你在类中实现一个或多个方法来处理某些事件或提供某些信息（例如表格中的节数）。为了确定你是否确实实现了特定方法，系统会使用 `respondsToSelector:` 来查看是否可以将事件的处理委托给你的方法。如果你没有实现该方法，系统会自行处理该事件，执行定义的默认行为。

你还可以采用其他策略：可以使用 `forwardInvocation:` 方法将消息转发给另一个对象来处理，但介绍如何做到这一点超出了本文的范围。

## 程序 9.3

```
#import "Square.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Square *mySquare = [[Square alloc] init];

        // isMemberOf:

        if ( [mySquare isMemberOfClass: [Square class]] == YES )
            NSLog (@"mySquare is a member of Square class");

        if ( [mySquare isMemberOfClass: [Rectangle class]] == YES )
            NSLog (@"mySquare is a member of Rectangle class");

        if ( [mySquare isMemberOfClass: [NSObject class]] == YES )
            NSLog (@"mySquare is a member of NSObject class");

        // isKindOf:

        if ( [mySquare isKindOfClass: [Square class]] == YES )
            NSLog (@"mySquare is a kind of Square");

        if ( [mySquare isKindOfClass: [Rectangle class]] == YES )
            NSLog (@"mySquare is a kind of Rectangle");

        if ( [mySquare isKindOfClass: [NSObject class]] == YES )
            NSLog (@"mySquare is a kind of NSObject");

        // respondsTo:

        if ( [mySquare respondsToSelector: @selector (setSide:)] == YES )
            NSLog (@"mySquare responds to setSide: method");

        if ( [mySquare respondsToSelector: @selector (setWidth:andHeight:)] == YES )
            NSLog (@"mySquare responds to setWidth:andHeight: method");

        if ( [Square respondsToSelector: @selector (alloc)] == YES )
            NSLog (@"Square responds to alloc method");

        // instancesRespondTo:

        if ([Rectangle instancesRespondToSelector: @selector (setSide:)] == YES)
            NSLog (@"Instances of Rectangle respond to setSide: method");

        if ([Square instancesRespondToSelector: @selector (setSide:)] == YES)
            NSLog (@"Instances of Square respond to setSide: method");

        if ([Square isSubclassOfClass: [Rectangle class]] == YES)
            NSLog (@"Square is a subclass of a rectangle");
    }
    return 0;
}
```

请确保使用在第 8 章中介绍的 Square、Rectangle 和 XYPoint 类的实现文件来构建此程序。

### 程序 9.3 输出

```
mySquare is a member of Square class
mySquare is a kind of Square
mySquare is a kind of Rectangle
mySquare is a kind of NSObject
mySquare responds to setSide: method
mySquare responds to setWidth:andHeight: method
Square class responds to alloc method
Instances of Square respond to setSide: method
Square is a subclass of a rectangle
```

程序 9.3 的输出应该很清楚。请记住，isMemberOfClass: 测试类中的直接成员身份，而 isKindOfClass: 检查继承层次结构中的成员身份。因此，mySquare 是 Square 类的成员——但它也是 Square、Rectangle 和 NSObject 的“一种”，因为它存在于该类层次结构中。（显然，所有对象在对 NSObject 类进行 isKindOf: 测试时都应该返回 YES，除非你定义了新的根对象。）

测试

```
if ( [Square respondsToSelector: @selector (alloc)] == YES )
```

测试 Square 类是否响应类方法 alloc，它确实响应，因为它是从根对象 NSObject 继承的。请注意，你始终可以在消息表达式中直接使用类名作为接收者，在前面的表达式中不必这样写（当然，如果你愿意也可以）：

```
[Square class]
```

这是唯一可以这样做的地方。在其他地方，你需要应用类方法来获取类对象。

## 使用 @try 进行异常处理

良好的编程实践要求你尝试预见程序中可能出现的问题。你可以通过测试可能导致程序异常终止的条件并处理这些情况来做到这一点，例如记录一条消息并优雅地终止程序或采取其他纠正措施。例如，你在本章前面已经了解了如何测试对象是否响应特定消息。在错误避免的情况下，在程序执行期间执行此测试可以使你避免向对象发送无法识别的消息。当尝试发送此类无法识别的消息时，你的程序通常会立即终止，抛出所谓的异常。

请查看程序 9.4。Fraction 类中没有定义名为 noSuchMethod 的方法。当你编译程序时，会收到相关警告消息。

### 程序 9.4

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *f = [[Fraction alloc] init];
        [f noSuchMethod];
        NSLog (@"Execution continues!");
    }
    return 0;
}
```

尽管收到警告消息，你仍可以运行程序。如果这样做，你可以预期程序会异常终止，并显示与程序 9.4 中类似的错误。

### 程序 9.4 输出

```
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason:
'-[Fraction noSuchMethod]: unrecognized selector sent to instance 0x103f00'
*** Call stack at first throw:
```

为了避免在这种情况下程序异常终止，你可以将一条或多条语句放入特殊语句块中，其格式如下：

```
@try {
    statement
    statement
    ...
}
@catch (NSException *exception) {
    statement
```

