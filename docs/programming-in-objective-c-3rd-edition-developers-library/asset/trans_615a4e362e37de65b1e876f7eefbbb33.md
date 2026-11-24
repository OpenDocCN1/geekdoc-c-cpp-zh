
根据先前说明的规则进行求值，如下所示

(a * b) + (c * d)

或

(100 * 2) + (25 * 4)

结果 300 传递给了 NSLog 例程。

## 整数运算与一元减运算符

程序 4.3 加强了我们刚才讨论的内容，并介绍了整数运算的概念。

### 程序 4.3

```
// More arithmetic expressions

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  a = 25;
    int  b = 2;
    float c = 25.0;
    float d = 2.0;

    NSLog (@"%i + %i * %i = %i", 6 + a / 5 * b);
    NSLog (@"%i / %i * %i = %i", a / b * b);
    NSLog (@"%i / %i * %i = %i", c / d * d);
    NSLog (@"%i - %i = %i", -a);

    [pool drain];
    return 0;
}
```

### 程序 4.3 输出

```
6 + a / 5 * b = 16
a / b * b = 24
c / d * d = 25.000000
-a = -25
```

我们在前三条语句中，在 int 与变量 a、b 和 result 的声明之间插入了额外的空格，以对齐每个变量的声明。这有助于使程序更易读。你可能还注意到，在迄今为止展示的每个程序中，每个运算符周围都放置了空格。这同样不是必需的，仅出于美观考虑。一般来说，你可以在允许使用单个空格的几乎任何位置添加额外空格。如果最终程序更易读，多按几次空格键是值得的。

程序 4.3 中第一个 NSLog 调用中的表达式加强了运算符优先级的概念。该表达式的求值过程如下：

- 1. 因为除法的优先级高于加法，所以先将 a（25）的值除以 5。这得到中间结果 5。

- 2. 因为乘法的优先级也高于加法，接下来将中间结果 5 乘以 2（即 b 的值），得到新的中间结果 10。

- 3. 最后，执行 6 和 10 的加法，得到最终结果 16。

第二个 NSLog 语句引入了一个新的转折。你可能会期望，先将 a 除以 b，再乘以 b，应该返回 a 的值（已设置为 25）。但情况似乎并非如此，输出显示为 24。难道计算机在某个地方丢失了一位？非常不可能！事实是，这个表达式是使用整数运算求值的。

如果你回头看看变量 a 和 b 的声明，你会回忆起两者都被声明为 int 类型。每当表达式中要求求值的项由两个整数组成时，Objective-C 系统就会使用整数运算执行操作。在这种情况下，数字的所有小数部分都会丢失。因此，当 a 的值除以 b 的值，或 25 除以 2 时，你得到的中间结果是 12，而不是你可能期望的 12.5。将这个中间结果乘以 2，得到最终结果 24，从而解释了“丢失”的数字。

正如你从程序 4.3 中倒数第二个 NSLog 语句可以看到的，如果使用浮点值而不是整数执行相同的操作，你将得到预期的结果。

是使用 float 变量还是 int 变量，应根据变量的预定用途来决定。如果不需要任何小数位，请使用整数变量。生成的程序将更高效——也就是说，在许多计算机上执行速度会更快。另一方面，如果你需要小数位精度，选择就很明确。你随后必须回答的唯一问题是使用 float 还是 double。这个问题的答案取决于你正在处理的数字所需的精度，以及它们的数量级。

在最后一个 NSLog 语句中，变量 a 的值通过使用一元减运算符进行取反。一元运算符是作用于单个值的运算符，与作用于两个值的二元运算符相对。减号实际上有双重作用：作为二元运算符时，它用于减去两个值；作为一元运算符时，它用于对值取反。

一元减运算符的优先级高于所有其他算术运算符，除了与其具有相同优先级的一元加运算符（+）。因此，以下表达式会导致 -a 与 b 相乘：

```
c = -a * b;
```

## 取模运算符

本章要介绍的最后一个算术运算符是取模运算符，它由百分号（%）表示。尝试通过分析程序 4.4 的输出来确定该运算符的工作原理。

### 程序 4.4

```
// The modulus operator

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int a = 25, b = 5, c = 10, d = 7;

    NSLog (@"a %% b = %i", a % b);
    NSLog (@"a %% c = %i", a % c);
    NSLog (@"a %% d = %i", a % d);
    NSLog (@"a / d * d + a %% d = %i", a / d * d + a % d);

    [pool drain];
    return 0;
}
```

### 程序 4.4 输出

```
a % b = 0
a % c = 5
a % d = 4
a / d * d + a % d = 25
```

请注意 main 内部在单个语句中定义并初始化变量 a、b、c 和 d 的语句。

如你所知，NSLog 使用紧跟在百分号后面的字符来确定如何打印其下一个参数。但是，如果后面跟着的是另一个百分号，NSLog 例程会将其视为你确实打算显示百分号的指示，并在程序输出的适当位置插入一个百分号。

如果你得出结论，取模运算符 % 的功能是返回第一个值除以第二个值的余数，那么你是正确的。在第一个示例中，25 除以 5 后的余数显示为 0。如果将 25 除以 10，你得到的余数是 5，如第二行输出所示。将 25 除以 7 得到的余数是 4，如第三行输出所示。

现在让我们将注意力转向最后一条语句中求值的最后一个算术表达式。你会回想起，在 Objective-C 中，两个整数值之间的任何操作都使用整数运算执行。因此，两个整数值相除产生的任何余数都会被简单地丢弃。如表达式 a / d 所示，将 25 除以 7 得到的中间结果是 3。将此值乘以 d 的值（即 7），得到中间结果 21。最后，如表达式 a % d 所示，将 a 除以 d 的余数相加，得到最终结果 25。这个值与变量 a 的值相同并非巧合。一般来说，这个表达式始终等于 a 的值，当然，前提是 a 和 b 都是整数值：

```
a / b * b + a % b
```

事实上，取模运算符 % 定义为仅适用于整数值。就优先级而言，取模运算符与乘法和除法运算符具有相同的优先级。这当然意味着，诸如下面这样的表达式

```
table + value % TABLE_SIZE
```

将被求值为

```
table + (value % TABLE_SIZE)
```

## 整数与浮点数转换

要有效地开发 Objective-C 程序，你必须了解 Objective-C 中用于浮点值和整数值隐式转换的规则。程序 4.5 演示了数值数据类型之间的一些简单转换。

### 程序 4.5

```
// Basic conversions in Objective-C

#import <Foundation/Foundation.h>

int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    float   f1 = 123.125, f2;
    int     i1, i2 = -150;

    i1 = f1;  // floating to integer conversion
    NSLog (@"%f assigned to an int produces %i", f1, i1);

    f1 = i2;  // integer to floating conversion
    NSLog (@"%i assigned to a float produces %f", i2, f1);

    f1 = i2 / 100;  // integer divided by integer
    NSLog (@"%i divided by 100 produces %f", i2, f1);

    f2 = i2 / 100.0;  // integer divided by a float
    NSLog (@"%i divided by 100.0 produces %f", i2, f2);

    f2 = (float) i2 / 100;  // type cast operator
    NSLog (@"(float) %i divided by 100 produces %f", i2, f2);

    [pool drain];
    return 0;
}
```
