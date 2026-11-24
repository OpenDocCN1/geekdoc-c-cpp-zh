

尝试预测程序可能失败或产生不想要结果的方式，然后采取预防措施来应对这种情况，是编写优秀、可靠程序的必要部分。

对程序运行足够数量的测试用例，通常可以指出程序中未考虑某些情况的部分。

但这还不仅如此。

在编写程序时，这必须成为一种自律：始终自问“如果……会怎样？”，并插入必要的程序语句来妥善处理这种情况。

程序 6.8A 是程序 6.8 的修改版本，它考虑了除以零以及输入未知运算符的情况。

## 程序 6.8A

点击此处查看代码图片

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double      value1, value2;
        char        operator;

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
            if ( value2 == 0.0 )
                NSLog (@"Division by zero.");
            else
                [deskCalc divide: value2];
        else
            NSLog (@"Unknown operator.");

        NSLog (@"%.2f", [deskCalc accumulator]);
    }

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

当输入的运算符是用于除法的斜杠时，会进行另一项测试以确定 `value2` 是否为 0。如果是，则在终端上显示适当的消息；否则，将执行除法操作并显示结果。请仔细注意此处 `if` 语句的嵌套及其关联的 `else` 子句。

程序末尾的 `else` 子句会捕获任何未匹配的情况。因此，任何与所测试的四个字符都不匹配的 `operator` 值都会导致执行此 `else` 子句，从而在终端上显示“未知运算符。”。

处理除以零问题的更好方法是在处理除法的方法内部执行测试。您可以按如下所示修改 `divide:` 方法：

点击此处查看代码图片

```
-(void) divide: (double) value
{
    if (value != 0.0)
        accumulator /= value;
    else {
        NSLog (@"Division by zero.");
        accumulator = NAN;
    }
}
```

如果 `value` 非零，则执行除法；否则，显示消息并将累加器设置为 NAN 值。一般来说，让方法来处理特殊情况，比依赖使用该方法的程序员的机智更好。

## switch 语句

您在上一个程序示例中遇到的这种 if-else 语句链——一个变量的值依次与不同的值进行比较——在程序开发中使用非常普遍，以至于 Objective-C 语言中存在一种专门的程序语句来精确实现此功能。该语句的名称是 `switch` 语句，其一般格式如下：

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
        ...
        break;
    ...
    case valuen:
        program statement
        program statement
        ...
        break;
    default:
        program statement
        program statement
        ...
        break;
}
```

括号内的 `expression` 将依次与值 `value1`、`value2`、...、`valuen` 进行比较，这些值必须是简单常量或常量表达式。如果找到某个 case，其值等于 `expression` 的值，则执行该 case 后面的程序语句。请注意，当包含多个这样的程序语句时，它们 _不_ 必须用大括号括起来。

`break` 语句标志着某个特定 case 的结束，并导致 `switch` 语句的执行终止。请记住在每个 case 的末尾包含 `break` 语句。如果对某个 case 忘记这样做，那么每当执行该 case 时，程序执行将继续进入下一个 case。有时这是有意为之；如果您选择这样做，请务必插入注释以提醒他人您的意图。

名为 `default` 的特殊可选 case 会在 `expression` 的值与任何 case 值都不匹配时执行。这在概念上等同于前一个示例中使用的兜底 `else`。事实上，`switch` 语句的一般形式可以等价地表示为 `if` 语句，如下所示：

[点击此处查看代码图片](link)

```
if ( expression == value1 )
{
    program statement
    program statement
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

牢记前面的代码，您可以将程序 6.8A 中的大型 if 语句转换为等效的 switch 语句，如程序 6.9 所示。

## 程序 6.9

点击此处查看代码图片

```
// Program to evaluate simple expressions of the form
//     value operator value
#import <Foundation/Foundation.h>
// Insert interface and implementation sections for
// Calculator class here
int main (int argc, char * argv[])
{
   @autoreleasepool {
      double value1, value2;
      char operator;
      Calculator *deskCalc = [[Calculator alloc] init];
      NSLog (@"Type in your expression.");
      scanf ("%lf %c %lf", &value1, &operator, &value2);
      [deskCalc setAccumulator: value1];
      switch ( operator ) {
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
   }
   return 0;
}
```

## 程序 6.9 输出

请输入您的表达式。
178.99 - 326.8
-147.81

读入表达式后，`operator` 的值将依次与每个 case 指定的值进行比较。找到匹配项时，将执行 case 内部包含的语句。`break` 语句随后将执行发送到 `switch` 语句之外，程序执行随之完成。如果没有任何 case 匹配 `operator` 的值，则会执行 `default` case，该 case 显示“未知运算符。”。

前面程序中 `default` case 内的 `break` 语句实际上是不必要的，因为 `switch` 内部此 case 后面没有语句。尽管如此，养成在每个 case 末尾包含 `break` 的良好编程习惯仍然很重要。

编写 `switch` 语句时，请记住，没有两个 case 值可以相同。但是，您可以将多个 case 值与特定的一组程序语句关联起来。只需在要执行的公共语句之前列出多个 case 值（每个 case 值前使用关键字 `case`，后跟冒号）即可。例如，在以下 `switch` 语句中，如果 `operator` 等于星号或小写字母 x，则会执行 `multiply:` 方法：

点击此处查看代码图片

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

