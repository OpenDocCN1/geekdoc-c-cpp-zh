

**注意** 你也可以通过重写`doesNotRecognize:`方法来捕获错误。每当向类发送未识别的消息时，都会调用此方法，并将未识别的选择器作为其参数传递。

你也可以采用其他策略。你可以使用`forward:`方法将消息转发给其他人来处理，或者你可以尝试无论如何都发送该方法，并在发生时捕获异常。我们稍后将介绍后一种技术。

程序9.3询问了第8章“继承”中定义的Square和Rectangle类的一些问题。在查看实际输出之前，尝试预测此程序的结果（不要偷看！）。

## Program 9.3

```
#import "Square.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Square *mySquare = [[Square alloc] init];

    // isMemberOf:
    if ([mySquare isMemberOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a member of Square class");

    if ([mySquare isMemberOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a member of Rectangle class");

    if ([mySquare isMemberOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a member of NSObject class");

    // isKindOf:
    if ([mySquare isKindOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a kind of Square");

    if ([mySquare isKindOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a kind of Rectangle");

    if ([mySquare isKindOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a kind of NSObject");

    // respondsTo:

    if ( [mySquare respondsToSelector: @selector (setSide:)] == YES )
        NSLog (@"mySquare responds to setSide: method");

    if ( [mySquare respondsToSelector: @selector (setWidth:andHeight:)] == YES )
        NSLog (@"mySquare responds to setWidth:andHeight: method");

    if ( [Square respondsToSelector: @selector (alloc)] == YES )
        NSLog (@"Square class responds to alloc method");

    // instancesRespondTo:

    if ( [Rectangle instancesRespondToSelector: @selector (setSide:)] == YES )
        NSLog (@"Instances of Rectangle respond to setSide: method");

    if ( [Square instancesRespondToSelector: @selector (setSide:)] == YES )
        NSLog (@"Instances of Square respond to setSide: method");

    if ( [Square isSubclassOfClass: [Rectangle class]] == YES )
        NSLog (@"Square is a subclass of a rectangle");

    [mySquare release];
    [pool drain];

    return 0;
}
```

确保使用第8章“继承”中介绍的Square、Rectangle和XYPoint类的实现文件来构建此程序。

## Program 9.3 Output

```
mySquare is a member of Square class
mySquare is a kind of Square
mySquare is a kind of Rectangle
mySquare is a kind of NSObject
mySquare responds to setWidth:andHeight: method
Square class responds to alloc method
Instances of Square respond to setSide: method
Square is a subclass of a rectangle
```

程序9.3的输出应该很清楚。请记住，isMemberOfClass:测试类中的直接成员身份，而isKindOfClass:检查继承层次结构中的成员身份。因此，mySquare是Square类的成员——但它也是Square、Rectangle和NSObject的“一种”，因为它存在于该类层次结构中（显然，所有对象在NSObject类上的isKindOf:测试中都应该返回YES，除非你定义了新的根对象）。

测试

```
if ( [Square respondsToSelector: @selector (alloc)] == YES )
```

检查类Square是否响应类方法alloc，它确实如此，因为它是从根对象NSObject继承的。请注意，你始终可以在消息表达式中直接使用类名作为接收者，并且不需要在前面的表达式中编写此内容（当然，如果你愿意也可以）：

```
[Square class]
```

这是你可以这样做的唯一地方。在其他地方，你需要应用类方法来获取类对象。

## 使用@try的异常处理

良好的编程实践要求你尝试预见程序中可能出现的问题。你可以通过测试可能导致程序异常终止的条件并处理这些情况来做到这一点，例如记录一条消息并优雅地终止程序或采取其他纠正措施。例如，你在本章前面已经看到如何测试对象是否响应特定消息。在错误避免的情况下，在程序执行期间执行此测试使你能够避免向对象发送未识别的消息。当尝试发送此类未识别的消息时，你的程序通常会立即抛出所谓的异常并立即终止。

查看程序9.4。Fraction类中没有定义名为noSuchMethod的方法。编译程序时，你会收到相关的警告消息。

## Program 9.4

```
#import "Fraction.h"

int main (int argc, char * argv []) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];
    [f noSuchMethod];
    NSLog (@"Execution continues!");
    [f release];
    [pool drain];
    return 0;
}
```

尽管收到警告消息，你仍可以运行程序。如果这样做，你可以预期程序会异常终止，并出现类似以下的错误：

## Program 9.4 Output

```
-[Fraction noSuchMethod]: unrecognized selector sent to instance 0x101280
*** Terminating app due to uncaught exception 'NSInvalidArgumentException',
reason: '*** -[Fraction noSuchMethod]: unrecognized selector sent
to instance 0x101280'
Stack: (
2482177003,
2489756859,
2482746186,
2482139332,
2482799730
)
Trace/BPT trap
```

为了避免在这种情况下程序异常终止，你可以将一个或多个语句放入一个特殊的语句块中，其格式如下：

```
@try {
	statement
	statement
	...
}
@catch (NSException *exception) {
	statement
	statement
	...
}
```

@try块中的每个语句都按正常顺序执行。但是，如果块中的某个语句抛出异常，执行不会终止，而是立即转到@catch块并继续执行。在该块中，你可以处理异常。这里一种合理的操作序列是记录错误消息、清理资源并终止执行。

程序9.5说明了异常处理。其后是程序的输出。

## Program 9.5 Exception Handling

```
#import <Foundation/Foundation.h>
int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f = [[Fraction alloc] init];

    @try {
        [f noSuchMethod];
    }
    @catch (NSException *exception) {
        NSLog(@"Caught %@: %@", [exception name], [exception reason]);
        NSLog(@"%@ execution continues!", [exception name]);
        [pool drain];
        return 0;
    }
}
```

## Program 9.5 Output

```
*** [Fraction noSuchMethod]: unrecognized selector sent to instance 0x103280
caught NSInvalidArgumentException: *** -[Fraction noSuchMethod]:
unrecognized selector sent to instance 0x103280
Execution continues!
```

当异常发生时，@catch块会被执行。一个包含异常信息的NSException对象会作为参数传入此块。如你所见，name方法获取异常的名称，reason方法提供原因（运行时系统也之前自动打印过）。

在@catch块中的最后一条语句执行完毕后（这里我们只有一条），程序将继续执行紧随块之后的语句。在此例中，我们执行一个NSLog调用来验证执行已继续且未终止。

这是一个非常简单的示例，用于说明如何在程序中捕获异常。@finally块可用于包含无论@try块中的语句是否抛出异常都要执行的代码。

@throw指令允许你抛出自己的异常。你可以使用它来抛出特定异常，或者在@catch块内抛出将你带入该块的同一异常，如下所示：

```
@throw;
```

在你自己处理完异常后（例如执行清理工作后），你可能希望这样做。然后你可以让系统处理其余工作。最后，你可以有多个按顺序排列的@catch块来捕获和处理不同类型的异常。

