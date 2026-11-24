
| 对象 | 你对它做什么 |
| :--- | :--- |
| [你的车] | 开它 |
| | 给它加油 |
| | 洗它 |
| | 保养它 |

表 3.1 中列出的操作可以用于你的汽车，也可以用于其他汽车。例如，你的姐姐开她的车，洗它，给它加油，等等。

## 实例和方法

类的唯一出现称为实例，对实例执行的操作称为*方法*。在某些情况下，方法可以应用于类的实例或类本身。例如，洗你的车适用于实例（事实上，表 3.1 中列出的所有方法都可以视为实例方法）。查明制造商生产多少种汽车适用于类，因此它将是类方法。

假设你有两辆从装配线下来的看似相同的汽车：它们拥有相同的内饰、相同的漆色，等等。它们可能开始时是一样的，但随着每辆车由其各自的车主使用，其独特特征或*属性*会发生变化。例如，一辆车可能最终上面有一道划痕，而另一辆车可能行驶了更多里程。每个实例或对象不仅包含从工厂获得的初始特征信息，还包含其当前特征。这些特征可以动态变化。当你开你的车时，油箱会耗尽，车会变脏，轮胎会更磨损一些。

对对象应用方法可以影响该对象的*状态*。如果你的方法是“给我的车加满油”，执行该方法后，你的车的油箱就会加满。该方法随后将影响汽车油箱的状态。

这里的关键概念是，对象是类的唯一表示，每个对象包含一些通常私有于该对象的信息（数据）。方法提供了访问和更改该数据的手段。

Objective-C 编程语言对类和实例应用方法有以下特定语法：

```
[ClassOrInstance method];
```

在此语法中，左括号后跟类或该类实例的名称，后跟一个或多个空格，后跟你想要执行的方法。最后，用右括号和终止分号将其闭合。当你请求类或实例执行某个操作时，你可以说你正在向它发送消息；该消息的接收者称为接收者。因此，以前描述的通用格式的另一种看法如下：

```
[receiver message];
```

让我们回到之前的列表，用这种新语法写下所有内容。不过，在此之前，你需要先得到你的新车。为此去工厂，如下所示：

```
yourCar = [Car new]; // get a new car
```

你向 Car 类（消息的接收者）发送一条 new 消息，要求它给你一辆新车。生成的对象（代表你的独特汽车）随后存储在变量 yourCar 中。从现在起，yourCar 可以用来引用你从工厂获得的汽车实例。

因为你去工厂取车，方法 new 被称为工厂方法或类方法。你新车上的其余操作将是实例方法，因为它们适用于你的车。以下是你可能为你的车编写的一些示例消息表达式：

```
[yourCar prep]; // get it ready for first-time use
[yourCar drive]; // drive your car
[yourCar wash]; // wash your car
[yourCar getGas]; // put gas in your car if you need it
[yourCar service]; // service your car
```

```
[yourCar topDown]; // if it's a convertible
[yourCar topUp];
currentMileage = [yourCar odometer];
```

最后一个示例显示一个返回信息的实例方法——大概是当前里程，如里程表所示。这里我们将该信息存储在程序中名为 currentMileage 的变量内。

以下是一个示例，其中方法接受一个参数，该参数指定一个特定值，该值可能在不同的方法调用之间有所不同：

```
[yourCar setSpeed: 55]; // set the speed to 55 mph
```

你的妹妹 Sue 可以对她自己的汽车实例使用相同的方法：

```
[sueCar drive];
[sueCar wash];
[sueCar getGas];
```

将相同的方法应用于不同对象是面向对象编程的关键概念之一，你将在以后了解更多相关内容。

你可能不需要在程序中处理汽车。你的对象可能是面向计算机的东西，例如窗口、矩形、文本片段，或者甚至是计算器或歌曲播放列表。就像用于你的汽车的方法一样，你的方法可能看起来相似，如下所示：

| 代码 | 描述 |
|---|---|
| `[myWindow erase];` | 清除窗口 |
| `theArea = [myRect area];` | 计算矩形的面积 |
| `[userText spellCheck];` | 拼写检查一些文本 |
| `[deskCalculator clearEntry];` | 清除最后一项 |
| `[favoritePlaylist showSongs];` | 显示收藏播放列表中的歌曲 |
| `[phoneNumber dial];` | 拨打电话号码 |
| `[myTable reloadData];` | 显示更新后的表格数据 |
| `n = [aTouch tapCount];` | 存储显示被点击的次数 |

## 用于处理分数的 Objective-C 类

现在是时候在 Objective-C 中定义一个实际类并学习如何处理该类的实例了。

再次，你将先学习过程。因此，实际程序示例可能看起来不太实际。我们稍后会深入更实际的内容。

假设你需要编写一个程序来处理分数。也许你需要处理加法、减法、乘法等等。如果你不了解类，你可能会从一个看起来像这样的简单程序开始：

## 程序 3.1

```
// Simple program to work with fractions
#import <Foundation/Foundation.h>
int main (int argc, char argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int numerator = 1,
        denominator = 3;
    NSLog (@"The fraction is %i/%i", numerator, denominator);
    [pool drain];
    return 0;
}
```

## 程序 3.1 输出

分数是 1/3

在程序 3.1 中，分数以其分子和分母来表示。创建自动释放池后，main 中的两行都将变量 numerator 和 denominator 声明为整数，并分别将它们初始值设置为 1 和 3。这相当于以下行：

```
int numerator, denominator;
numerator = 1;
denominator = 3;
```

我们通过将 1 存储在变量 numerator 中、将 3 存储在变量 denominator 中来表示分数 1/3。如果你需要在程序中存储大量分数，这可能会很麻烦。每次你想引用分数时，都必须引用相应的分子和分母。对这些分数执行操作也同样笨拙。

如果你能将分数定义为单个实体，并用单个名称（例如 myFraction）共同引用其分子和分母，那将更好。你可以在 Objective-C 中这样做，它从定义一个新类开始。

程序 3.2 使用名为 Fraction 的新类复制了程序 3.1 的功能。下面是该程序，随后是有关其工作原理的详细说明。

## 程序 3.2

```
// Program to work with fractions - class version
#import <Foundation/Foundation.h>
//---- @interface section ----
@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end
//---- @implementation section ----
@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}
-(void) setNumerator: (int) n
{
    numerator = n;
}
-(void) setDenominator: (int) d
{
    denominator = d;
}
@end
//---- program section ----
