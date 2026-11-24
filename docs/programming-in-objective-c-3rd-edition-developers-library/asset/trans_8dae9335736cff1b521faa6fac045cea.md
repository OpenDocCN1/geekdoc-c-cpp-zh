

rem_4 = year % 4;
rem_100 = year % 100;
rem_400 = year % 400;

if ( ( rem_4 == 0 && rem_100 != 0 ) || rem_400 == 0 )
    NSLog (@"It's a leap year.");
else
    NSLog (@"Nope, it's not a leap year.");

[pool drain];
return 0;
}

### 程序 6.5 输出

Enter the year to be tested:
1955
Nope, it's not a leap year.

### 程序 6.5 输出（重新运行）

Enter the year to be tested:
2000
It's a leap year.

### 程序 6.5 输出（重新运行）

Enter the year to be tested:
1800
Nope, it's not a leap year.

之前的示例使用了一年不是闰年的情况，因为它不能被 4 整除（1955），一年是闰年因为它能被 400 整除（2000），以及一年不是闰年因为它能被 100 整除但不能被 400 整除（1800）。为了完成测试用例的运行，你还应该尝试一年能被 4 整除但不能被 100 整除的情况。这留作练习由你完成。

我们提到过，Objective-C 为程序员在形成表达式时提供了极大的灵活性。例如，在前面的程序中，你不必计算中间结果 rem_4、rem_100 和 rem_400——你可以直接在 if 语句中执行计算，如下所示：

```
if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

使用空格来分隔各个运算符仍然使前面的表达式可读。如果你决定忽略这一点并删除不必要的括号，你可能会得到一个如下所示的表达式：

```
if(year%4==0&&year%100!=0||year%400==0)
```

这个表达式完全有效，而且，信不信由你，它与紧挨着它前面显示的表达式执行完全相同。显然，那些额外的空格在很大程度上有助于我们理解复杂表达式。

## 嵌套 if 语句

在讨论 if 语句的一般格式时，我们指出，如果括号内表达式的求值结果为真，则紧随其后的语句会被执行。这个程序语句本身可以是另一个 if 语句，这是完全有效的，如下面的语句所示：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
```

如果向 chessGame 发送 isOver 消息返回的值是 NO，则执行以下语句；而这个语句又是另一个 if 语句。这个 if 语句将 whoseTurn 方法返回的值与 YOU 进行比较。如果两个值相等，则向 chessGame 对象发送 yourMove 消息。因此，yourMove 消息仅在游戏未结束且轮到你时才会发送。事实上，这个语句也可以使用复合关系等价地表述，如下所示：

```
if ( [chessGame isOver] == NO && [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
```

嵌套 if 语句的一个更实际示例可能涉及向前面的示例添加一个 else 子句，如下所示：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
```

执行此语句的过程如前所述。但是，如果游戏未结束且不是你的回合，则执行 else 子句。这会向 chessGame 发送 myMove 消息。如果游戏结束，则跳过紧随其后的整个 if 语句，包括其关联的 else 子句。

请注意，else 子句与测试 whoseTurn 方法返回值的 if 语句相关联，而不是与测试游戏是否结束的 if 语句相关联。一般规则是，else 子句始终与最后一个不包含 else 的 if 语句相关联。

你可以进一步在前面示例的最外层 if 语句中添加一个 else 子句。如果游戏结束，则执行此 else 子句：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame finish];
```

当然，即使你使用缩进来指示你认为 Objective-C 语言中语句会如何解释，也可能不总与系统实际解释语句的方式一致。例如，从前面的示例中删除第一个 `else` 子句，不会导致语句按其格式所示的方式被解释：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

相反，该语句将被解释如下：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

这是因为 `else` 子句与最后一个未被 `else` 包含的 `if` 相关联。当最内层的 `if` 不包含 `else` 但外层的 `if` 包含 `else` 时，你可以使用大括号来强制不同的关联。大括号的作用是关闭 `if` 语句。因此，下面的语句达到了预期效果：

```
if ( [chessGame isOver] == NO ) {
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
}
else
    [chessGame finish];
```

## else if 构造

你已经看到，当针对两个可能条件进行测试时——要么数字是偶数，要么是奇数；要么年份是闰年，要么不是——`else` 语句就会发挥作用。然而，你需要做出的编程决策并不总是如此非黑即白。考虑编写一个程序的任务：如果用户输入的数字小于零，则显示 -1；如果数字等于零，则显示 0；如果数字大于零，则显示 1。（这实际上就是通常所说的 _符号_ 函数的实现。）显然，在这种情况下，你必须进行三次测试来确定输入的数字是负数、零还是正数。简单的 `if`-`else` 结构在这里不起作用。当然，在这种情况下，你可以始终使用三个独立的 `if` 语句，但这个解决方案并不总是有效——尤其是当测试不是互斥的时候。

你可以通过在 else 子句中添加一个 if 语句来处理刚才描述的情况。我们提到过，else 后面跟随的语句可以是任何有效的 Objective-C 程序语句，那么为什么不能是另一个 if 呢？因此，在一般情况下，你可以编写如下内容：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

这实际上将 if 语句从二值逻辑决策扩展到了三值逻辑决策。你可以继续按照刚才所示的方式向 else 子句添加 if 语句，从而有效地将决策扩展到 n 值逻辑决策。

前面的结构使用非常频繁，因此通常被称为 else if 构造，并且通常与之前所示的格式不同：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

后一种格式化方法提高了语句的可读性，并清楚地表明正在进行三路决策。

下一个程序通过实现前面讨论的 sign 函数来说明 else if 构造的使用。

### 程序 6.6

```
// Program to implement the sign function

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int number, sign;

    NSLog (@"Please type in a number: ");
    scanf ("%i", &number);

    if ( number < 0 )
        sign = -1;
    else if ( number == 0 )
        sign = 0;      // Must be positive
    else
        sign = 1;

    NSLog (@"Sign = %i", sign);
    [pool drain];
    return 0;
}
```

### 程序 6.6 输出

```
Please type in a number:
1121
Sign = 1
```

### 程序 6.6 输出（重新运行）

```
Please type in a number:
-158
Sign = -1
```

### 程序 6.6 输出（重新运行）

```
Please type in a number:
0
Sign = 0
```

如果输入的数字小于零，则 sign 被赋值为 -1；如果数字等于零，则 sign 被赋值为 0；否则，数字必须大于零，因此 sign 被赋值为 1。

下一个程序分析从终端输入的字符，并将其分类为字母字符（a–z 或 A–Z）、数字（0–9）或特殊字符（其他任何内容）。要从终端读取单个字符，scanf 调用中使用格式字符 %c。

### 程序 6.7

```
// This program categorizes a single character
// that is entered from the keyboard
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
char c;
NSLog (@"Enter a single character:");
scanf (" %c", &c);
if ( ( c >= 'a' && c <= 'z' ) || ( c >= 'A' && c <= 'Z' ) )
NSLog (@"It's an alphabetic character.");
else if ( c >= '0' && c <= '9' )
NSLog (@"It's a digit.");
```

