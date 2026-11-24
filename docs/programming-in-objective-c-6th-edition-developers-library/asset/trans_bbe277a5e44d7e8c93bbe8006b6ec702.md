

方法中定义的 pt。现在 pt 和 myPoint 都引用内存中存储的相同数据。图 8.6 说明了这一点。

![](img/5c938370611bc26a999128688b854a97_175_0.png)

### 图 8.6 将矩形的原点传递给方法

当在方法中将 origin 变量设置为 pt 时，pt 中存储的指针会被复制到实例变量 origin 中，如图 8.7 所示。

![](img/5c938370611bc26a999128688b854a97_175_1.png)

### 图 8.7 设置矩形的原点

因为 myPoint 和 myRect 中存储的 origin 变量引用内存中的同一区域（局部变量 pt 也是如此），当你随后将 myPoint 的值更改为 (50, 50) 时，矩形的原点也会随之更改。

你可以通过修改 setOrigin: 方法来避免此问题，使其分配自己的点并将 origin 设置为该指针。如下所示：

点击此处查看代码图像

```
-(void) setOrigin: (XYPoint *) pt
{
    if (! origin)
        origin = [[XYPoint alloc] init];

    origin.x = pt.x;
    origin.y = pt.y;
}
```

该方法首先测试实例变量 origin 是否为非零。（确保你理解该测试以及所使用的逻辑否定运算符 !。）回顾一下，所有实例变量最初都设置为零。因此，当分配新的 Rectangle 对象时，其包括 origin 在内的实例变量都将被设置为零。

如果 origin 为零，setOrigin: 方法将分配并初始化一个新的 XYPoint 对象，并将其引用存储在 origin 中。

然后，该方法将新分配的 XYPoint 对象设置为方法参数的 x、y 坐标。请研究此方法，直到你完全理解其工作原理。

对 setOrigin: 方法的更改意味着每个 Rectangle 实例现在拥有其 XYPoint 实例。尽管它现在负责为该 XYPoint 分配内存，但也应当负责释放该内存。一般来说，当一个类包含其他对象时，有时你希望它拥有其中一些或全部对象。在矩形的情况下，Rectangle 类拥有其原点是合理的，因为这是矩形的基本属性。只有类的访问器方法才能设置或检索该原点。这与数据封装的概念一致。

使用你修改后的方法，重新编译并重新运行程序 8.5 会产生图 8.8 所示的错误消息。

```
[origin setX: pt.x andY: pt.y];

error: request for member 'x' in something not a structure or union
error: request for member 'y' in something not a structure or union
warning: no '-setXandY:' method found
(Messages without a matching method signature will be assumed to return 'id' and accept '...' as arguments.)
```

### 图 8.8 编译器错误消息

哎呀！这里的问题是，你在修改后的方法中引用了 XYPoint 类的一些实例变量，因此编译器需要比 @class 指令提供的更多关于它的信息。在这种情况下，你必须返回到 Rectangle.h 头文件，并用 import 替换该指令，如下所示：

```
#import "XYPoint.h"
```

### 程序 8.5B 输出

```
Origin at (100, 200)
Origin at (100, 200)
```

这就好多了。这次，在 main 中将 myPoint 的值更改为 (50, 50) 对矩形的原点没有影响，因为在 Rectangle 的 setOrigin: 方法中创建了一个点的副本。

顺便说一句，我们在这里没有合成 origin 方法，因为合成的 setter setOrigin: 方法的行为将与你最初编写的方法一样。也就是说，默认情况下，合成 setter 的操作只是简单地复制对象指针，而不是对象本身。

你可以合成另一种类型的 setter 方法，它确实会复制对象。

但是，要做到这一点，你需要学习如何编写一个特殊的复制方法。我们将在第 18 章“复制对象”中重新讨论这个话题。

在离开本节之前，让我们考虑一下 `Rectangle` 类的 getter 方面。假设在你的程序 8.4 测试程序中，在设置好 `Rectangle` 的值后，你插入了以下行：

点击此处查看代码图像

```
XYPoint *theOrigin = myRect.origin;

theOrigin.x = 200;
theOrigin.y = 300;
```

执行此代码后，你认为 `myRect` 的原点会发生什么？没错，它的原点将更改为 (200, 300)。getter 返回的原点对象是“易受攻击”的。任何更改其 x 或 y 值的人都会相应地更改矩形的 x 或 y 值。出于这个原因，编写返回对象的 getter 的最安全方法是实际复制该对象并返回该副本。这样，你就可以防止实例变量被意外更改。我们不会在这里做出该更改，而是将其作为练习留给你。请注意，如果在返回对象之前复制它们，你会面临性能惩罚。在设计类时，你需要判断这种权衡是否值得。

## 重写方法

我们在本章前面曾指出，你无法通过继承来删除或减少方法。但是，你可以通过重写来更改继承方法的定义。

回到你的两个类 `ClassA` 和 `ClassB`，假设你想为 `ClassB` 编写自己的 `initVar` 方法。你已经知道 `ClassB` 将继承在 `ClassA` 中定义的 `initVar` 方法，但你能否定义一个同名的新方法来替换继承的方法？答案是肯定的，你只需定义一个同名的新方法即可。与父类同名定义的方法将替换或重写继承的定义。你的新方法必须具有与你要重写的方法相同的返回类型，并接受相同数量和类型的参数。

程序 8.6 显示了一个简单示例来说明此概念。

### 程序 8.6

点击此处查看代码图像

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
}

-(void) initVar;
@end
//////////////////////////////////////////////////
// Implementation ClassA
- (void) initVar
{
    x = 100;
}
@end
// ClassB declaration and definition
@interface ClassB: ClassA
- (void) initVar;
- (void) printVar;
@end
//////////////////////////////////////////////////
// Implementation ClassB
- (void) initVar     // added method
{
    x = 200;
}
- (void) printVar
{
    NSLog (@"x = %i", x);
}
@end
//////////////////////////////////////////////////
int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];
        [b initVar];     // uses overriding method in B
        [b printVar];    // reveal value of x;
    }
    return 0;
}
```

### 程序 8.6 输出

x = 200

显然，消息 [b initVar]; 导致使用在 ClassB 中定义的 initVar 方法，而不是在 ClassA 中定义的方法，就像之前的示例中那样。图 8.9 说明了这一点。

| 类 | 实例变量 | 方法 |
|---|---|---|
| Object | | |
| ClassA | x | initVar |
| ClassB | x | initVar printVar |

### 图 8.9 重写 initVar 方法

## 选择哪个方法？

我们介绍了系统如何向上搜索层次结构以查找要应用于对象的方法。如果你在不同类中具有同名的方法，则根据消息接收者的类来选择正确的方法。程序 8.7 使用与之前相同的 ClassA 和 ClassB 类定义。

### 程序 8.7

点击此处查看代码图像

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassA *a = [[ClassA alloc] init];
        ClassB *b = [[ClassB alloc] init];

        [a initVar]; // uses ClassA method
        [a printVar]; // reveal value of x;

        [b initVar]; // use overriding ClassB method
        [b printVar]; // reveal value of x;
    }
    return 0;
}
```

构建此程序时，你会收到此警告消息：

点击此处查看代码图像

```
warning: 'ClassA' may not respond to '-printVar'
```

发生了什么？我们在前一节中讨论过这一点。请看一下 ClassA 的声明：

点击此处查看代码图像

```
// ClassA declaration and definition

@interface ClassA: NSObject
{
```

