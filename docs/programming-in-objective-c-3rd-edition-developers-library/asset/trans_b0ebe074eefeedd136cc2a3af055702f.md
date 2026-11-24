

你首先定义 b 为一个 ClassB 对象。在分配和初始化 b 之后，你向其发送一条消息，应用 initVar 方法。但是回顾 ClassB 的定义，你会发现你从未定义过这样的方法。initVar 是在 ClassA 中定义的，因为 ClassA 是 ClassB 的父类，ClassB 可以使用 ClassA 的所有方法。因此，对于 ClassB 来说，initVar 是一个继承方法。

### 注释

到目前为止，我们简要地提到过，alloc 和 init 是你一直在使用的方法，它们从未在你的类中定义。这是因为你利用了它们是从 NSObject 类继承而来的方法这一事实。

在向 b 发送 initVar 消息后，你调用 printVar 方法来显示实例变量 x 的值。x = 100 的输出证实了 printVar 能够访问这个实例变量。这是因为，与 initVar 方法一样，它也是继承的。

请记住，继承的概念贯穿整个链条。因此，如果你定义了一个名为 ClassC 的新类，其父类为 ClassB，如下所示

```
@interface ClassC: ClassB;
...
@end
```

那么 ClassC 将继承 ClassB 的所有方法和实例变量，而 ClassB 又继承了 ClassA 的所有方法和实例变量，ClassA 又继承了 NSObject 的所有方法和实例变量。

请务必理解，类的每个实例都有自己的实例变量，即使它们是继承的。因此，ClassC 对象和 ClassB 对象各自都有自己不同的实例变量。

## 找到正确的方法

当你向对象发送消息时，你可能会想知道如何为该对象选择正确的方法。规则实际上非常简单。首先，检查对象所属的类，看是否在该类中明确定义了具有特定名称的方法。如果是，则使用该方法。如果没有在那里定义，则检查父类。如果方法在那里定义，则使用该方法。如果没有，搜索继续。

在检查父类时，直到发生以下两种情况之一：要么你找到包含指定方法的类，要么在一直追溯到根类后仍未找到该方法。如果是第一种情况，一切就绪；如果是第二种情况，你就有问题了，并且会生成如下所示的警告消息：

warning: 'ClassB' may not respond to '-initY'

在这种情况下，你无意中试图向类型为 ClassB 的变量发送名为 initY 的消息。编译器告诉你，该类的对象不知道如何响应这样的方法。同样，这是在检查 ClassB 的方法及其父类的方法直到根类（在此例中为 NSObject）后确定的。你将在第 9 章“多态、动态类型和动态绑定”中了解系统如何检查要执行的正确方法的更多信息。

### 通过继承进行扩展：添加新方法

继承通常用于扩展类。例如，假设你刚刚被分配开发一些用于处理 2D 图形对象（如矩形、圆形和三角形）的类的任务。目前，我们只关心矩形。让我们回到第 4 章“数据类型和表达式”的练习 7，并从该示例的 @interface 部分开始：

```
@interface Rectangle: NSObject
{
    int width;
    int height;
}
```

```
@property int width, height;
-(int) area;
-(int) perimeter;
@end
```

你将拥有合成方法来设置矩形的宽度和高度并返回这些值，以及你自己的方法来计算其面积和周长。让我们添加一个方法，允许你用同一条消息调用设置矩形的宽度和高度，如下所示：

```
-(void) setWidth: (int) w andHeight: (int) h;
```

假设你将这个新类声明输入到名为 Rectangle.h 的文件中。以下是实现文件 Rectangle.m 可能的样子：

```
#import "Rectangle.h"
```

```
@implementation Rectangle
@synthesize width, height;
-(void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}
```

```
-(int) area
{
    return width * height;
}
```

```
-(int) perimeter
{
    return (width + height) * 2;
}
@end
```

每个方法定义都足够简单。程序 8.2 显示了一个用于测试它的 main 例程。

### 程序 8.2

```
#import "Rectangle.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Rectangle *myRect = [[Rectangle alloc] init];

    [myRect setWidth: 5 andHeight: 8];

    NSLog (@"Rectangle: w = %i, h = %i", myRect.width, myRect.height);
    NSLog (@"Area = %i, Perimeter = %i", [myRect area],
             [myRect perimeter]);

    [myRect release];

    [pool drain];

    return 0;
}
```

### 程序 8.2 输出

```
Rectangle: w = 5, h = 8
Area = 40, Perimeter = 26
```

myRect 被分配和初始化；然后其宽度设置为 5，高度设置为 8。输出的第一行验证了这一点。接下来，使用适当的消息调用计算矩形的面积和周长，并将返回的值交给 NSLog 进行显示。

假设你现在需要处理正方形。你可以定义一个名为 Square 的新类，并在其中定义与 Rectangle 类中类似的方法。或者，你可以认识到正方形只是矩形的一个特例，其宽度和高度碰巧相同。

因此，处理此问题的一个简单方法是创建一个名为 Square 的新类，并使其成为 Rectangle 的子类。这样，你可以使用 Rectangle 的所有方法和变量，同时定义自己的方法。目前，你可能想要添加的唯一方法是将正方形的边设置为特定值并检索该值。程序 8.3 显示了新 Square 类的接口和实现文件。

### 程序 8.3 Square.h 接口文件

```
#import "Rectangle.h"
@interface Square: Rectangle
-(void) setSide: (int) s;
-(int) side;
@end
```

### 程序 8.3 Square.m 实现文件

```
#import "Square.h"
@implementation Square: Rectangle
-(void) setSide: (int) s
{
[self setWidth: s andHeight: s];
}
-(int) side
{
return width;
}
@end
```

注意你在这里所做的。你将 Square 类定义为 Rectangle 的子类，后者在头文件 Rectangle.h 中声明。你不需要在这里添加任何实例变量，但你确实添加了名为 setSide: 和 side 的新方法。

正方形只有一条边，但你在内部将其表示为两个数字——这没关系。所有这些对 Square 类的用户都是隐藏的。如果有必要，你随时可以稍后重新定义 Square 类；该类的任何用户都不必担心内部细节，因为之前讨论过的数据封装概念。

setSide: 方法利用了你已经从 Rectangle 类继承了一个设置矩形宽度和高度值的方法这一事实。因此，setSide: 调用 Rectangle 类中的 setWidth:andHeight: 方法，将参数 s 作为宽度和高度的值传递。你不需要再做其他事情。使用 Square 对象的人现在可以使用 setSide: 设置正方形的尺寸，并可以利用 Rectangle 类中的方法来计算正方形的面积、周长等。程序 8.3 显示了新 Square 类的测试程序和输出。

### 程序 8.3 测试程序

```
#import "Square.h"
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Square *mySquare = [[Square alloc] init];
    [mySquare setSide: 5];
    NSLog (@"Square s = %i", [mySquare side]);
    NSLog (@"Area = %i, Perimeter = %i",
           [mySquare area], [mySquare perimeter]);
    [mySquare release];
    [pool drain];
    return 0;
}
```

### 程序 8.3 输出

```
Square s = 5
Area = 25, Perimeter = 20
```

你定义 `Square` 类的方式是使用 Objective-C 处理类的基本技术——扩展你或其他人已经完成的工作以满足你的需求。此外，一种称为 **类别** 的机制使你能够以模块化的方式向现有类定义添加新方法——也就是说，无需不断向相同的接口和实现文件添加新定义。当你想要对没有源代码访问权限的类执行此操作时，这尤其方便。你将在第 11 章“类别和协议”中了解类别。

## 点类和内存分配

`Rectangle` 类仅存储矩形的尺寸。在现实世界的图形应用程序中，你可能需要跟踪各种额外信息，例如矩形的填充颜色、线条颜色、窗口内的位置（原点）等等。你可以轻松扩展类以实现此功能。目前，让我们处理矩形原点的概念。假设“原点”是指矩形左下角在某个笛卡尔坐标系 (x, y) 中的位置。如果你正在编写绘图应用程序，这个点可能表示矩形在窗口内的位置，如图 8.4 所示。

