
## 第 6 章：做出决策

术语，将其转换为程序语句就变得相对简单，如下所示：

```
if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
    NSLog (@"It's a leap year.");
```

以下子表达式周围的括号不是必需的：

```
rem_4 == 0 && rem_100 != 0
```

这是因为表达式无论如何都会以这种方式求值：请记住，&& 的优先级高于 ||。

事实上，在这个特定示例中，以下测试同样有效：

```
if ( rem_4 == 0 && ( rem_100 == 0 || rem_400 == 0 ) )
```

如果在测试前添加一些语句来声明变量并使用户能够从终端输入年份，你最终会得到一个程序，用于确定年份是否为闰年，如程序 6.5 所示。

### 程序 6.5

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  year, rem_4, rem_100, rem_400;

    NSLog (@"Enter the year to be tested: ");
    scanf ("%i", &year);

    rem_4   = year % 4;
    rem_100 = year % 100;
    rem_400 = year % 400;

    if ( rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
        NSLog (@"It's a leap year.");
    else
        NSLog (@"Nope, it's not a leap year.");

    [pool drain];

    return 0;
}
```

### 程序 6.5 输出

输入要测试的年份：
1955
不，这不是闰年。

### 程序 6.5 输出（重新运行）

```
Enter the year to be tested:
2000
It's a leap year.
```

### 程序 6.5 输出（重新运行）

```
Enter the year to be tested:
1800
Nope, it's not a leap year.
```

之前的示例使用了一个不是闰年的年份，因为它不能被 4 整除（1955），一个是闰年的年份，因为它能被 400 整除（2000），以及一个不是闰年的年份，因为它能被 100 整除但不能被 400 整除（1800）。为了完成测试用例的运行，你还应该尝试一个能被 4 整除但不能被 100 整除的年份。这留作练习由你完成。

我们提到，Objective-C 为程序员在形成表达式时提供了极大的灵活性。例如，在之前的程序中，你不必计算中间结果 rem_4、rem_100 和 rem_400——你可以直接在 if 语句中执行计算，如下所示：

```
if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

使用空格来分隔各个运算符仍然使前面的表达式可读。如果你决定忽略这一点并删除不必要的括号组，你可能会得到一个如下所示的表达式：

```
if (year%4==0&&year%100!=0)||year%400==0)
```

这个表达式完全有效，而且，信不信由你，它与紧随其后的表达式执行完全相同。显然，这些额外的空格在很大程度上有助于我们理解复杂的表达式。

### 嵌套 if 语句

在讨论 if 语句的一般格式时，我们指出，如果括号内表达式的求值结果为真，则会执行紧随其后的语句。这个程序语句完全可以是另一个 if 语句，如下面的语句所示：

```
if ( [chessGame isOver] == NO )
if ( [chessGame whoseTurn] == YOU )
[chessGame yourMove];
```

如果向 chessGame 发送 isOver 消息返回的值为 NO，则会执行以下语句；而该语句本身又是另一个 if 语句。这个 if 语句将 whoseTurn 方法返回的值与 YOU 进行比较。如果两个值相等，则向 chessGame 对象发送 yourMove 消息。因此，只有在游戏未结束且轮到你行动时，才会发送 yourMove 消息。事实上，这个语句也可以使用复合关系运算符以等价的方式表述，如下所示：

```
if ( [chessGame isOver] == NO || [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
```

嵌套 if 语句的一个更实际示例可能涉及向前面的示例添加 else 子句，如下所示：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
```

执行此语句的过程与之前描述的一样。但是，如果游戏未结束且不是你的回合，则会执行 else 子句。这会向 chessGame 发送 myMove 消息。如果游戏结束，则会跳过随后的整个 if 语句，包括其关联的 else 子句。

请注意，else 子句与测试 whoseTurn 方法返回值的 if 语句相关联，而不是与测试游戏是否结束的 if 语句相关联。一般规则是，else 子句始终与最后一个不包含 else 的 if 语句相关联。

你可以更进一步，向前面示例中最外层的 if 语句添加一个 else 子句。如果游戏结束，则会执行这个 else 子句：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
    else
        [chessGame myMove];
else
    [chessGame finish];
```

当然，即使你使用缩进来指示你认为语句在 Objective-C 语言中将如何被解释，它也不一定总是与系统实际解释语句的方式一致。例如，从前面的示例中删除第一个 else 子句，不会导致语句按其格式所示的方式被解释：

```
if ( [chessGame isOver] == NO )
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
else
    [chessGame finish];
```

相反，该语句将按以下方式解释：

```
if ( [chessGame isOver] == NO )
if ( [chessGame whoseTurn] == YOU )
    [chessGame yourMove];
else
    [chessGame finish];
```

这是因为 else 子句与最后一个未匹配的 if 相关联。当最内层的 if 不包含 else 但外层的 if 包含 else 时，你可以使用大括号来强制不同的关联。大括号的作用是结束 if 语句。因此，以下语句可以达到预期效果：

```
if ( [chessGame isOver] == NO ) {
    if ( [chessGame whoseTurn] == YOU )
        [chessGame yourMove];
}
else
    [chessGame finish];
```

### else if 构造

你已经看到，当需要针对两个可能条件进行测试时——要么数字是偶数，要么是奇数；要么年份是闰年，要么不是——else 语句就会发挥作用。但是，你需要做出的编程决策并不总是如此非黑即白。考虑编写一个程序的任务：如果用户输入的数字小于零，则显示 –1；如果数字等于零，则显示 0；如果数字大于零，则显示 1。（这实际上是通常所说的符号函数的一个实现。）显然，在这种情况下，你必须进行三次测试来确定输入的数字是负数、零还是正数。简单的 if-else 构造无法实现。当然，在这种情况下，你可以始终使用三个独立的 if 语句，但这种解决方案并不总是有效——尤其是当测试不是互斥的时候。

你可以通过在 else 子句中添加一个 if 语句来处理刚才描述的情况。我们提到，else 后面跟随的语句可以是任何有效的 Objective-C 程序语句，那么为什么不能是另一个 if 呢？因此，在一般情况下，你可以编写如下内容：

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

这实际上将 if 语句从二值逻辑决策扩展到了三值逻辑决策。你可以继续按照刚才所示的方式向 else 子句添加 if 语句，从而有效地将决策扩展到 n 值逻辑决策。
