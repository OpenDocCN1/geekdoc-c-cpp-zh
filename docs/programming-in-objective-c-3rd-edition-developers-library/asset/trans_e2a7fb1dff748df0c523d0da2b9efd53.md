
功能，”运算符的前置或后置特性在更复杂的表达式中确实会起作用。

你可能已经注意到，程序5.3输出的最后一行没有对齐。

你可以通过用以下NSLog语句替换程序5.3中的相应语句来纠正这个小烦恼：

```
NSLog(@"%2i %i", n, triangularNumber);
```

要验证此更改是否解决了问题，以下是修改后的程序（称为程序5.3A）的输出。

## 程序5.3A输出

| n | 1到n的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

对NSLog语句所做的主要更改是包含字段宽度说明。字符%2i不仅告诉NSLog例程你想在该特定点显示一个整数的值，还告诉它要显示的整数在显示中应至少占用两列。任何通常占用少于两列的整数（即整数0–9）都将带有一个前导空格显示。这称为右对齐。

因此，通过使用%2i的字段宽度说明，你保证至少将使用两列来显示n的值；你还确保triangularNumber的值将对齐。

## 键盘输入

程序5.2仅计算第200个三角数，除此之外什么也不做。如果你想改为计算第50个或第100个三角数怎么办？好吧，如果是这种情况，你将不得不修改程序，使for循环执行正确的次数。你还将不得不更改NSLog语句以显示正确的消息。

一个更简单的解决方案可能是以某种方式让程序询问你想要计算哪个三角数。然后，在你给出答案后，程序可以计算所需的三角数。你可以通过使用一个名为scanf的例程来实现这样的解决方案。

scanf例程在概念上与NSLog例程相似。而NSLog例程用于显示值，scanf例程的目的是使程序员能够将值键入程序。当然，如果你正在编写使用图形用户界面（UI）的Objective-C程序，例如Cocoa或iOS应用程序，那么你在程序中很可能根本不会使用NSLog或scanf。

程序5.4询问用户应该计算哪个三角数，计算该数字，然后显示结果。

## 程序5.4

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, number, triangularNumber;

    NSLog (@"What triangular number do you want?");
    scanf ("%i", &number);
    triangularNumber = 0;

    for ( n = 1; n <= number; ++n )
        triangularNumber += n;

    NSLog ("Triangular number %i is %i\n", number, triangularNumber);

    [pool drain];
    return 0;
}
```

在以下程序输出中，用户键入的数字（100）设置为粗体，以将其与程序显示的输出区分开来。

## 程序5.4输出

```
What triangular number do you want?
100
Triangular number 100 is 5050
```

根据输出，用户键入了数字100。然后程序计算了第100个三角数，并在终端上显示了结果5050。例如，如果用户想要计算那些特定的三角数，他或她同样可以轻松地键入数字10或30。

程序5.4中的第一个NSLog语句用于提示用户键入一个数字。当然，提醒用户你想要输入什么总是很好的。消息打印后，将调用scanf例程。传递给scanf的第一个参数是格式字符串，它不以@字符开头。与NSLog不同，NSLog的第一个参数始终是NSString对象，传递给scanf的第一个参数是C样式字符串。如前文所述，C样式字符串前面没有@字符。

格式字符串告诉scanf要从控制台（或终端窗口，如果你使用终端应用程序编译程序）读取哪些类型的值。与NSLog一样，%i字符用于指定整数值。

传递给scanf例程的第二个参数指定存储用户键入的值的位置。在这种情况下，变量number前面的&字符是必要的。我们不是提供变量number的值，而是指定我们希望存储输入值的位置。现在不用担心这个。当我们在第13章讨论指针时，将详细讨论这个字符，它实际上是一个运算符。

根据前面的讨论，你现在可以看到，程序5.4中的scanf调用指定要读取一个整数值并将其存储到变量number中。这个值表示用户想要计算的特定三角数。

在用户键入这个数字（并按下键盘上的Enter键以表明数字输入完成）后，程序计算所请求的三角数。这与程序5.2的做法相同；唯一的区别是，不再使用200作为限制，而是使用number作为限制。

注意
按下带有数字小键盘的键盘上的Enter键可能不会导致你输入的数字被发送到程序。请改用键盘上的Return键。

## 嵌套for循环

程序5.4让用户可以灵活地让程序计算任何所需的三角数。但是，假设用户有一个包含五个三角数的列表需要计算？在这种情况下，用户可以简单地执行五次程序，每次键入列表中要计算的下一个三角数。

实现相同目标的另一种方法，就学习Objective-C而言，是一种更有趣的方法，即让程序处理这种情况。最好的方法是在程序中插入一个循环，以重复整个计算系列五次。你可以使用for语句来设置这样的循环。程序5.5及其相关输出说明了这种技术。

## 程序5.5

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, number, triangularNumber, counter;

    for ( counter = 1; counter <= 5; ++counter ) {
        NSLog (@"What triangular number do you want?");
        scanf ("%i", &number);
        triangularNumber = 0;
        for ( n = 1; n <= number; ++n )
            triangularNumber += n;
    }
    NSLog (@"Triangular number %i is %i", number, triangularNumber);
    [pool drain];
    return 0;
}
```

## 程序5.5输出

你想要计算哪个三角数？
12
三角数12是78
你想要计算哪个三角数？
25
三角数25是325
你想要计算哪个三角数？
50
三角数50是1275
你想要计算哪个三角数？
75
三角数75是2850
你想要计算哪个三角数？
83
三角数83是3486

该程序由两个级别的for语句组成。最外层的for语句如下：

```
for ( counter = 1; counter <= 5; ++counter )
```

这指定程序循环将精确执行五次。counter的值最初设置为1，并以1递增，直到它不再小于或等于5（换句话说，直到它达到6）。

与之前的程序示例不同，变量counter在程序的其他任何地方都没有使用。它的功能仅作为for语句中的循环计数器。尽管如此，因为它是一个变量，你必须在程序中声明它。

程序循环实际上由所有剩余的程序语句组成，如大括号所示。如果你将此程序概念化如下，你可能更容易理解该程序的运行方式：

```
For 5 times
{
 Get the number from the user.
```
