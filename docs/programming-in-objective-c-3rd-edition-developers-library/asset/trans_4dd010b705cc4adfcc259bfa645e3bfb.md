

## 程序 4.1

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int        integersVar = 100;
    float      floatingVar = 331.79;
    double     doubleVar = 8.44e+11;
    char       charVar = 'W';

    NSLog (@"integersVar = %i", integersVar);
    NSLog (@"floatingVar = %f", floatingVar);
    NSLog (@"doubleVar = %e", doubleVar);
    NSLog (@"doubleVar = %g", doubleVar);
    NSLog (@"charVar = %c", charVar);

    [pool drain];
    return 0;
}
```

## 程序 4.1 输出

```
integersVar = 100
floatingVar = 331.790009
doubleVar = 8.440000e+11
doubleVar = 8.44e+11
charVar = W
```

在程序输出的第二行中，请注意，分配给 floatingVar 的值 331.79 实际上显示为 331.790009。这种不准确的原因在于计算机内部表示数字的特殊方式。你在使用计算器处理数字时，很可能也遇到过同样的不准确情况。如果你在计算器上用 1 除以 3，你会得到 .33333333 的结果，末尾可能还会附加一些 3。这串 3 是计算器对三分之一的近似值。理论上，应该有无限多个 3。但计算器只能容纳有限的位数，因此机器存在固有的不准确性。同样的不准确性也适用于此：某些浮点值无法在计算机内存中精确表示。

## 限定符：long、long long、short、unsigned 和 signed

如果将限定符 long 直接放在 int 声明之前，那么在某些计算机系统上，声明的整数变量将具有扩展范围。long int 声明的示例如下：

```
long int factorial;
```

这将变量 factorial 声明为长整型变量。与 float 和 double 类似，long 变量的特定范围取决于你的计算机系统。

要使用 NSLog 显示 long int 的值，字母 l 用作整数格式字符之前的修饰符。这意味着可以使用格式字符 %li 以十进制格式显示 long int 的值。

你也可以定义 long long int 变量，甚至 long double 变量来存储范围更大的浮点数。

当将限定符 short 放在 int 声明前面时，它告诉 Objective-C 编译器，正在声明的特定变量用于存储相当小的整数值。使用 short 变量的主要动机是节省内存空间，当程序需要大量内存且可用内存有限时，这可能是一个问题。

可以放在 int 变量前面的最后一个限定符用于当整数变量仅用于存储正数时。以下向编译器声明变量 counter 仅用于包含正值：

```
unsigned int counter;
```

将整数变量的使用限制为仅存储正整数，扩展了整数变量的范围。

## 类型 id

id 数据类型用于存储任何类型的对象。从某种意义上说，它是一种通用对象类型。例如，这一行将 graphicObject 声明为 id 类型的变量：

```
id graphicObject;
```

方法可以声明为返回 id 类型的值，如下所示：

```
- (id) newObject: (int) type;
```

这声明了一个名为 newObject 的实例方法，它接受一个名为 type 的单个整数参数，并返回 id 类型的值。

id 数据类型是本书中经常使用的重要数据类型。这里为了完整起见顺便提及它。id 类型是 Objective-C 中非常重要的特性（称为多态性和动态绑定）的基础，第 9 章“多态性、动态类型和动态绑定”将广泛讨论这些内容。

## 表 4.1 基本数据类型

| 类型 | 常量示例 | NSLog 字符 |
| :--- | :--- | :--- |
| unsigned short int | – | %hu, %hx, %ho |
| int | 12, -97, 0xFFEE, 0177 | %i, %x, %o |
| unsigned int | 12u, 100U, 0XFFu | %u, %x, %o |
| long int | 12L, -2001, 0xFFFFL | %li, %lx, %lo |
| unsigned long int | 12UL, 100uL, 0xffeEUL | %lu, %lx, %lo |
| long long int | 0xeeeSeSeLL, 50011 | %lli, %llx, %llo |
| unsigned long long int | 12uLL, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34f, 3.1e-5, 0x1.5p10, 0X1P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.34L, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

在表中，整数常量前的前导零表示该常量采用八进制（基数 8）表示法，而前导 0x（或 0X）表示它采用十六进制（基数 16）表示法。写作 0xLp3 的数表示十六进制浮点常量。不要担心这些格式，它们在此表中仅为了完整起见而汇总。此外，后缀如 f、l、u、ul、lu 和 ll（LL）也可用于显式地将常量表示为 float、long、unsigned 和 long long。

## 算术表达式

在 Objective-C 中，如同在几乎所有编程语言中一样，加号（+）用于相加两个值，减号（-）用于相减两个值，星号（*）用于相乘两个值，斜杠（/）用于相除两个值。这些运算符被称为二元算术运算符，因为它们作用于两个值或项。

## 运算符优先级

你已经看到如何在 Objective-C 中执行诸如加法之类的简单操作。下面的程序进一步说明了减法、乘法和除法的操作。程序中执行的最后两个操作引入了这样一个概念：一个运算符可以比另一个运算符具有更高的优先级或优先权。事实上，Objective-C 中的每个运算符都有与之关联的优先级。

这种优先级用于确定包含多个运算符的表达式如何求值：优先级较高的运算符首先求值。包含相同优先级运算符的表达式，根据运算符不同，要么从左到右求值，要么从右到左求值。这被称为运算符的*结合性*属性。

## 程序 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;     // subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;     // multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;     // division
    NSLog (@"a / c = %i", result);

    result = a * b + c * d;   // precedence
    NSLog (@"a * b + c * d = %i", result);

    NSLog (@"a * b + c * d = %i", a * b + c * d);

    [pool drain];
    return 0;
}
```

## 程序 4.2 输出

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b * c * d = 300
```

声明整数变量 a、b、c、d 和 result 后，程序将用 a 减 b 的结果赋给 result，然后通过适当的 NSLog 调用显示其值。

下一条语句的作用是将 b 的值乘以 c 的值，并将乘积存储在 result 中：

```
result = b * c;
```

然后使用你现在应该很熟悉的 NSLog 调用显示乘法的结果。

下一条程序语句引入了除法运算符，即斜杠。NSLog 语句显示将 100 除以 25 得到的结果 4，紧随 a 除以 c 之后。

尝试将整数除以零会导致在尝试除法时出现异常终止或异常。即使程序没有异常终止，这种除法得到的结果也是无意义的。在第 6 章“做决策”中，你将看到如何在执行除法操作之前检查除以零的情况。如果确定除数为零，可以采取适当措施并避免除法操作。

该表达式不会产生 2550（102 × 25）的结果；相反，相应的 NSLog 语句显示的结果为 150：

```
a + b / c
```

这是因为 Objective-C 像大多数其他编程语言一样，有关于表达式中多个操作或项的求值顺序的规则。表达式的求值通常从左到右进行。但是，乘法和除法运算优先于加法和减法运算。因此，系统按以下方式求值表达式

```
a + b * c
```

如下：

```
a + (b * c)
```

（如果应用基本代数规则，该表达式的求值方式也是如此。）

如果你想改变表达式内部项的求值顺序，可以使用括号。事实上，前面列出的表达式是完全有效的 Objective-C 表达式。因此，以下语句本可以替换到程序 4.2 中以达到相同的结果：

```
result = a + (b * c);
```

但是，如果改用括号，则分配给 result 的值将是 2550：

```
result = (a + b) * c;
```

这是因为 a 的值（100）将在乘以 c 的值（25）之前先加上 b 的值（2）。括号也可以嵌套，在这种情况下，表达式的求值将从最内层的一组括号向外进行。只需确保右括号的数量与左括号的数量相同即可。

从程序 4.2 的最后一条语句可以看出，将表达式作为参数传递给 NSLog 是完全有效的，无需先将表达式求值结果赋给变量。表达式

```
a * b + c * d
```

