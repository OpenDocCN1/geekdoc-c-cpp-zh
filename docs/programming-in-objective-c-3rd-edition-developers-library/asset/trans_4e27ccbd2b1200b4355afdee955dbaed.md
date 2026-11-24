

```
else
    NSLog (@"It's a special character.");
    [pool drain];
    return 0;
}
```

## 程序 6.7 输出

输入一个字符：
&
这是一个特殊字符。

## 程序 6.7 输出 (重新运行)

输入一个字符：
8
这是一个数字。

## 程序 6.7 输出 (重新运行)

输入一个字符：
B
这是一个字母字符。

## 注意

如程序示例所示，在 scanf 格式字符串中的 %c 前最好加上一个空格（如 " %c"）。这会导致 scanf “跳过”输入中任何所谓的空白字符（例如换行符、回车符、制表符、换进符）。省略该空格可能导致 scanf 读入你不希望的字符。虽然在本示例中这可能不是问题，但在本章处理其他示例（包括练习）时，每当想要读取单个字符，最好牢记这一点。

读取字符后进行的第一个测试用于确定 char 变量 c 是否为字母字符。这是通过测试字符是小写字母还是大写字母来完成的。前一个测试由以下表达式完成：

```
( c >= 'a' && c <= 'z' )
```

如果 c 在字符 'a' 到 'z' 的范围内，则该表达式为真；也就是说，如果 c 是小写字母。后一个测试由以下表达式完成：

```
( c >= 'A' && c <= 'Z' )
```

如果 c 在字符 'A' 到 'Z' 的范围内，则该表达式为真；也就是说，如果 c 是大写字母。这些测试适用于以称为 ASCII 的格式在机器内部存储字符的计算机系统。

如果变量 c 是字母字符，则第一个 if 测试成功，并显示消息 "It's an alphabetic character."。如果测试失败，则执行 else if 子句。

该子句确定字符是否为数字。请注意，此测试将字符 c 与字符 '0' 和 '9' 进行比较，而不是与整数 0 和 9 进行比较。这是因为从终端读入了一个字符，而字符 '0' 到 '9' 与数字 0–9 不同。事实上，在 ASCII 中，字符 '0' 内部实际上表示为数字 48，字符 '1' 表示为数字 49，依此类推。

如果 c 是数字，则显示短语 "It's a digit."。否则，如果 c 不是字母也不是数字，则执行最终的 else 子句并在终端显示短语 "It's a special character."。程序执行则完成。

请注意，尽管此处使用 scanf 仅读取一个字符，但在键入字符后仍必须按 Return 键将输入发送到程序。一般来说，每当从终端读取数据时，程序在按下 Return 键之前都看不到行上键入的任何数据。

假设在下一个示例中，你想要编写一个允许用户键入以下形式的简单表达式的程序：

数字 运算符 数字

程序将计算表达式并在终端显示结果。你希望识别的运算符是加法、减法、乘法和除法的常规运算符。这里使用第 4 章“数据类型和表达式”中的程序 4.6 的 Calculator 类。每个表达式都将交给计算器进行计算。

以下程序使用带有许多 else if 子句的大型 if 语句来确定要执行哪个操作。

> 注意
> 最好使用标准库中名为 islower 和 isupper 的例程，从而完全避免内部表示问题。为此，请在程序中包含行 #import <ctype.h>。但是，我们在此仅为了说明目的而放置此内容。

## 程序 6.8

```
// Program to evaluate simple expressions of the form
// number operator number

// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject
{
    double accumulator;
}

// accumulator methods
-(void) setAccumulator: (double) value;
-(void) clear;
-(double) accumulator;
```

```
// arithmetic methods
-(void) add: (double) value;
-(void) subtract: (double) value;
-(void) multiply: (double) value;
-(void) divide: (double) value;
@end

@implementation Calculator
-(void) setAccumulator: (double) value
{
    accumulator = value;
}

-(void) clear
{
    accumulator = 0;
}

-(double) accumulator
{
    return accumulator;
}

-(void) add: (double) value
{
    accumulator += value;
}

-(void) subtract: (double) value
{
    accumulator -= value;
}

-(void) multiply: (double) value
{
    accumulator *= value;
}

-(void) divide: (double) value
{
    accumulator /= value;
}
@end
```

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double value1, value2;
    char operator;
    Calculator *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");
    scanf ("%lf %c %lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];
    if ( operator == '+')
[deskCalc add: value2];
else if ( operator == '-' )
    [deskCalc subtract: value2];
else if ( operator == '*' )
    [deskCalc multiply: value2];
else if ( operator == '/' )
    [deskCalc divide: value2];

NSLog (@"%2.2f", [deskCalc accumulator]);
[deskCalc release];

[pool drain];
return 0;
}
```

## 程序 6.8 输出

键入你的表达式。
123.5 + 59.3
182.80

## 程序 6.8 输出 (重新运行)

键入你的表达式。
190.7 / 26
7.64

## 程序 6.8 输出 (重新运行)

键入你的表达式。
89.3 * 2.5
223.25

scanf 调用指定将三个值读入变量 value1、operator 和 value2。双精度值可以使用 %lf 格式字符读取。这是用于读取变量 value1 值的格式，value1 是表达式的第一个操作数。

接下来，你读取运算符。因为运算符是字符（'+'、'-'、'*'、'/' 或 '%'）而不是数字，所以你将其读入字符变量 operator。%c 格式字符告诉系统从终端读取下一个字符。格式字符串内的空格表示输入中允许任意数量的空格。这使你在键入这些值时可以用空格将操作数与运算符分开。

读取两个值和运算符后，程序将第一个值存储在计算器的累加器中。接下来，你将 operator 的值与四个允许的运算符进行比较。当匹配正确时，将相应的消息发送到计算器以执行操作。在最后的 NSLog 中，检索累加器的值以供显示。程序执行则完成。

此时，有必要就程序的完整性说几句话。尽管前面的程序确实完成了我们着手执行的任务，但该程序并不真正完整，因为它没有考虑用户错误。例如，如果用户错误地将 ? 键入为运算符，会发生什么？程序将简单地跳过 if 语句，终端上永远不会出现任何消息来提醒用户他错误地键入了表达式。

另一个被忽略的情况是，当用户输入除数为零的除法操作时。你现在知道，在 Objective-C 中绝不应该尝试将一个数除以零。程序应检查此情况。

尝试预测程序可能失败或产生不想要结果的方式，然后采取预防措施来处理此类情况，是制作优秀、可靠程序的必要部分。对程序运行足够数量的测试用例通常可以指出程序中未考虑某些情况的部分。但这还远远不够。在编写程序时，必须将其作为一种自律，始终问自己“如果……会怎样？”，并插入必要的程序语句来正确处理情况。

程序 6.8A 是程序 6.8 的修改版本，考虑了除以零和键入未知运算符的情况。

## 程序 6.8A

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double  value1, value2;
    char    operator;

    Calculator *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");

    scanf ("%lf %c %lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];

    if ( operator == '+' )
        [deskCalc add: value2];
    else if ( operator == '-' )
        [deskCalc subtract: value2];
    else if ( operator == '*' )
        [deskCalc multiply: value2];
    else if ( operator == '/' )
        if ( value2 == 0 )
            NSLog (@"Division by zero.");
        else
            [deskCalc divide: value2];
