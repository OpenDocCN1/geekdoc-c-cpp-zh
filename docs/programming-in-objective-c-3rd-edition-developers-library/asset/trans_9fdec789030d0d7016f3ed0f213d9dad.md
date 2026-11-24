

![](img/5fde706c2403471710635b881cbb8ab4_183_0.png)

### 图 8.7 设置矩形的原点

因为 myPoint 和 myRect 中存储的 origin 变量引用内存中的同一区域（局部变量 pt 也是如此），当你随后将 myPoint 的值更改为 (50, 50) 时，矩形的原点也会随之更改。

你可以通过修改 setOrigin 方法来避免这个问题，使其分配自己的点并将原点设置为该点。如下所示：

```
-(void) setOrigin: (XYPoint *) pt
{
    if ( ! origin )
        origin = [[XYPoint alloc] init];

    origin.x = pt.x;
    origin.y = pt.y;
}
```

该方法首先测试实例变量 origin 是否为非零（确保你理解这个测试以及所使用的逻辑否定运算符 !）。回顾一下，所有实例变量最初都设置为零。因此，当分配新的 Rectangle 对象时，其包括 origin 在内的实例变量将被设置为零。

如果 origin 为零，setOrigin 方法将分配并初始化一个新的 XYPoint 对象，并将其引用存储在 origin 中。

然后，该方法将新分配的 XYPoint 对象设置为方法参数的 x、y 坐标。请研究此方法，直到你完全理解其工作原理。

对 setOrigin 方法的更改意味着每个 Rectangle 实例现在拥有其 XYPoint 实例。尽管它现在负责为该 XYPoint 分配内存，但也应该负责释放该内存。一般来说，当一个类包含其他对象时，有时你会希望它拥有其中一些或全部对象。在矩形的情况下，Rectangle 类拥有其原点是合理的，因为这是矩形的基本属性。只有类的访问器方法才能设置或检索该原点。这与数据封装的概念一致。

但是，你如何释放 origin 所使用的内存呢？释放矩形对象的内存不会同时释放你为 origin 分配的内存。它会释放对该对象数据的引用，但不会释放数据本身。释放内存的一种方法是在 main 中插入如下行：

```
[[myRect origin] release];
```

这将释放 origin 方法返回的 XYPoint 对象。你必须在释放 Rectangle 对象本身的内存之前执行此操作，因为对象的内存释放后，对象中包含的任何变量都无效。因此，正确的代码序列如下：

```
[[myRect origin] release]; // Release the origin's memory
[myRect release]; // Release the rectangle's memory
```

自己记住要释放 origin 的内存有点麻烦。毕竟，分配它的人不是你，而是 Rectangle 类。在下一节“重写方法”中，你将学习如何让 Rectangle 类释放内存。

使用修改后的方法重新编译并重新运行程序 8.5 会产生如图 8.8 所示的错误消息。

![](img/5fde706c2403471710635b881cbb8ab4_184_0.png)

### 图 8.8 编译器错误消息

哎呀！这里的问题是，你在修改后的方法中引用了 XYPoint 类的一些实例变量，因此编译器需要比 @class 指令提供的更多关于它的信息。在这种情况下，你必须返回 Rectangle.h 头文件，并用导入替换该指令，如下所示：

```
#import "XYPoint.h"
```

| 程序 8.5B 输出 |
|---|
| 原点位于 (100, 200) |
| 原点位于 (100, 200) |

好多了。这次，在 main 中将 myPoint 的值更改为 (50, 50) 对矩形的原点没有影响，因为在 Rectangle 的 setOrigin: 方法中创建了点的副本。

顺便说一句，我们在这里没有合成 origin 方法，因为合成的 setOrigin: 方法的行为将与你最初编写的方法一样。也就是说，默认情况下，合成 setter 的操作只是简单地复制对象指针，而不是对象本身。

你可以合成另一种类型的 setter 方法，它确实会复制对象。但是，要做到这一点，你需要学习如何编写特殊的复制方法。我们将在第 17 章“内存管理”中重新讨论这个话题。

在离开本节之前，让我们考虑一下 Rectangle 类的 getter 方面。假设在你的程序 8.4 测试程序中，在设置 Rectangle 的值后插入了以下行：

```
XYPoint *theOrigin = myRect.origin;
theOrigin.x = 200;
theOrigin.y = 300;
```

你认为执行此代码后 myRect 的原点会发生什么？没错，它的原点将更改为 (200, 300)。getter 返回的 origin 对象是“脆弱的”。任何人更改其 x 或 y 值都会相应地更改矩形的 x 或 y 值。出于这个原因，编写返回对象的 getter 的最安全方法是实际复制对象并返回该副本。这样，你就可以防止实例变量被意外更改。我们不会在这里做这个更改，而是将其作为练习留给你。请注意，在返回对象之前复制对象会带来性能损失。在设计类时，你需要判断这种权衡是否值得。

## 重写方法

我们在本章前面提到过，你无法通过继承来删除或减少方法。但是，你可以通过重写来更改继承方法的定义。回到你的两个类，ClassA 和 ClassB，假设你想为 ClassB 编写自己的 initVar 方法。你已经知道 ClassB 将继承在 ClassA 中定义的 initVar 方法，但你能定义一个同名的新方法来替换继承的方法吗？答案是肯定的，你只需定义一个同名的新方法即可。与父类同名的方法定义将替换或重写继承的定义。你的新方法必须具有与你要重写的方法相同的返回类型，并采用相同数量和类型的参数。程序 8.6 显示了一个简单示例来说明这个概念。

程序 8.6

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end
////////////////////////////////////////////
@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
// ClassB declaration and definition
@interface ClassB: ClassA
-(void) initVar;
-(void) printVar;
@end
////////////////////////////////////////////
@implementation ClassB
-(void) initVar     // added method
{
    x = 200;
}
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end
////////////////////////////////////////////
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    ClassB *b = [[ClassB alloc] init];
    [b initVar];    // overrides overriding method in B
    [b printVar];   // reveal value of x;
    [pool drain];
    return 0;
}
```

### 程序 8.6 输出

```
x = 200
```

显然，消息 [b initVar]; 导致使用在 ClassB 中定义的 initVar 方法，而不是在 ClassA 中定义的方法，就像之前的示例那样。图 8.9 说明了这一点。

![](img/5fde706c2403471710635b881cbb8ab4_187_0.png)

## 哪个方法会被选中？

我们介绍了系统如何在层次结构中向上搜索以应用于对象的方法。如果你在不同类中有同名的方法，则根据消息接收者的类来选择正确的方法。程序 8.7 使用与之前相同的 ClassA 和 ClassB 类定义。

### 程序 8.7

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassA *a = [[ClassA alloc] init];
    ClassB *b = [[ClassB alloc] init];

    [a printVar]; // uses ClassA method
    [a printVar]; // reveal value of x

    [b initVar]; // overriding ClassB method
    [b printVar]; // reveal value of x
    [a release];
    [b release];

    [pool drain];
    return 0;
}
```

构建此程序时，你会收到此警告消息：

> warning: 'ClassA' 可能不响应 '-printVar'。

发生了什么？我们在前一节中讨论过这个问题。请看一下 ClassA 的声明：

