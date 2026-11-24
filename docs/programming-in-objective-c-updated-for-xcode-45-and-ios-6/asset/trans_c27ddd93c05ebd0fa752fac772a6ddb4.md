

计算器以执行该操作。在最后的 NSLog 中，累加器的值被取出以供显示。程序执行至此即告完成。

此时，有必要就程序的严谨性说几句话。虽然前面的程序确实完成了我们着手执行的任务，但该程序并不真正完整，因为它没有考虑用户的错误操作。例如，如果用户错误地将 7 输入为运算符会怎样？程序将简单地跳过 if 语句，终端上永远不会出现任何消息来提醒用户他输入的表达式有误。

另一个被忽略的情况是，当用户输入除数为零的除法运算时。到目前为止，你已经知道在 Objective-C 中绝不应该尝试将一个数除以零。程序应该检查这种情况。

试图预测程序可能失败或产生不想要结果的方式，然后采取预防措施来应对这种情况，是编写优质可靠程序的必要部分。对程序运行足够数量的测试用例，通常可以指出程序中未考虑某些情况的部分。但这还远远不够。在编写程序时，必须将其作为一种自律，始终问自己“如果……会怎样？”，并插入必要的程序语句来正确处理情况。

程序 6.8A 是程序 6.8 的修改版，它考虑了除以零和输入未知运算符的情况。

## 程序 6.8A

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    double      value1, value2;
    char        operator;
    Calculator  *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");
    scanf ("%lf %c%lf", &value1, &operator, &value2);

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
    else
        NSLog (@"Unknown operator.");
    NSLog (@"%.2f", [deskCalc accumulator]);
    [deskCalc release];
    [pool drain];
    return 0;
}
```

## 程序 6.8A 输出

```
Type in your expression.
123.5 + 59.3
182.80
```

## 程序 6.8A 输出（重运行）

```
Type in your expression.
198.7 / 0
Division by zero.
198.7
```

## 程序 6.8A 输出（重运行）

```
Type in your expression.
125 $ 28
Unknown operator.
125
```

当输入的运算符是用于除法的斜杠时，会进行另一项测试以确定 value2 是否为 0。如果是，则在终端上显示适当的消息；否则，执行除法运算并显示结果。请仔细注意此处 if 语句的嵌套及其关联的 else 子句。

程序末尾的 else 子句会捕获任何遗漏的情况。因此，任何与所测试的四个字符都不匹配的 operator 值都会导致执行此 else 子句，从而在终端上显示“未知运算符。”。

处理除以零问题的更好方法是在处理除法的方法内部执行测试。你可以按如下所示修改你的 divide: 方法：

```
-(void) divide: (double) value
{
    if ( value != 0.0 )
        accumulator /= value;
    else
    {
        NSLog (@"Division by zero.");
        accumulator = 99999999.;
    }
}
```

如果 value 非零，则执行除法；否则，显示消息并将累加器设置为 9999999。这是任意的；你也可以将其设置为零，或者设置一个特殊变量来指示错误条件。一般来说，让方法处理特殊情况比依赖使用该方法的程序员的机智要好。

## switch 语句

你在上一个程序示例中遇到的这种 if-else 语句链——一个变量的值依次与不同的值进行比较——在程序开发中使用非常普遍，以至于 Objective-C 语言中存在一种专门的程序语句来执行此功能。该语句的名称是 switch 语句，其一般格式如下：

```
switch ( expression )
{
    case value1:
        program statement
        program statement
        ...
        break;
    case value2:
        program statement
        program statement
        break;
    ...
    case valueN:
        program statement
        program statement
        break;
    default:
        program statement
        program statement
        ...
}
```

括号内的表达式将依次与值 value1、value2、...、valuen 进行比较，这些值必须是简单常量或常量表达式。如果找到一个值等于 expression 值的 case，则执行该 case 后面的程序语句。请注意，当包含多个此类程序语句时，它们不必用大括号括起来。

break 语句标志着特定 case 的结束，并导致 switch 语句的执行终止。请记住在每个 case 的末尾包含 break 语句。如果忘记为某个 case 这样做，那么每当执行该 case 时，程序执行将继续进入下一个 case。有时这是故意如此；如果你选择这样做，请务必插入注释以提醒他人你的目的。

名为 default 的特殊可选 case 会在 expression 的值与任何 case 值都不匹配时执行。这在概念上等同于前面示例中使用的兜底 else。实际上，switch 语句的一般形式可以等价地表示为 if 语句，如下所示：

```
if ( expression == value1 )
{
    program statement
    program statement
    ...
}
else if ( expression == value2 )
{
    program statement
    program statement
    ...
}
...
else if ( expression == valuen )
{
    program statement
    program statement
    ...
}
else
{
    program statement
    program statement
    ...
}
```

牢记前面的代码，你可以将程序 6.8A 中的大型 if 语句转换为等价的 switch 语句。这在程序 6.9 中所示。

## 程序 6.9

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    double value1, value2;
    char operator;

    Calculator *deskCalc = [[Calculator alloc] init];

    NSLog (@"Type in your expression.");

    scanf ("%lf %c %lf", &value1, &operator, &value2);

    [deskCalc setAccumulator: value1];

    switch (operator) {
        case '+':
            [deskCalc add: value2];
            break;

        case '-':
            [deskCalc subtract: value2];
            break;

        case '*':
            [deskCalc multiply: value2];
            break;

        case '/':
            [deskCalc divide: value2];
            break;

        default:
            NSLog (@"Unknown operator.");
            break;
    }

    NSLog (@"%.2f", [deskCalc accumulator]);

    [deskCalc release];

    [pool drain];
    return 0;
}
```

## 程序 6.9 输出

```
Type in your expression.
178.99 - 326.8
-147.81
```

读取表达式后，operator 的值将依次与每个 case 指定的值进行比较。找到匹配项时，将执行 case 内部包含的语句。然后 break 语句将执行发送到 switch 语句之外，程序执行在此完成。如果没有任何 case 匹配 operator 的值，则执行 default case（显示“未知运算符。”）。

在前面的程序中，default case 中的 break 语句实际上是不必要的，因为 switch 内部此 case 后面没有语句。尽管如此，记住在每个 case 的末尾包含 break 仍然是一个良好的编程习惯。

编写 switch 语句时，请记住没有两个 case 值可以相同。但是，你可以将多个 case 值与特定的一组程序语句关联起来。只需在要执行的公共语句之前列出多个 case 值（每个 case 在值之前使用关键字 case，在值之后使用冒号）即可。例如，在以下 switch 语句中，如果 operator 等于星号或小写字母 x，则执行 multiply: 方法：

```
switch ( operator )
{
...
case '*':
case 'x':
[deskCalc multiply: value2];
break;
...
}
```

## 布尔变量

几乎每个学习编程的人很快都会面临编写程序生成素数表的任务。为了刷新你的记忆，正整数 p 是素数，如果它不能被 1 和它本身以外的任何其他整数整除。第一个素数定义为 2。下一个素数是 3，因为它不能被 1 和 3 以外的任何整数整除；4 不是素数，因为它能被 2 整除。

生成素数表有多种方法。例如，如果你的任务是生成 50 以内的所有素数，那么生成此类表最直接（也是最简单）的算法就是对每个整数 p，从 2 到 p - 1 的所有整数进行可除性测试。如果任何这样的整数能整除 p，那么 p 就不是素数；否则，它就是素数。

程序 6.10 生成 2 到 50 的素数列表。

