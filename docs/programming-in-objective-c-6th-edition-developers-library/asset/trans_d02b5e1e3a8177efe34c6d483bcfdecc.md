

## 类型 char

可以使用 char 变量来存储单个字符。字符常量是通过将字符用一对单引号括起来形成的。所以 'a'、';' 和 '0' 都是字符常量的有效示例。第一个常量表示字母 a，第二个是分号，第三个是字符零——它与数字零不同。不要将字符常量（用单引号括起来的单个字符）与 C 风格字符串（用双引号括起来的任意数量字符）混淆。如前一章所述，以 @ 字符开头并用一对双引号括起来的字符串是一个 NSString 字符串对象。

字符常量 '\n'（即换行符）是一个有效的字符常量，尽管它看似与前面引用的规则相矛盾。这样做的原因是反斜杠字符被识别为特殊字符。换句话说，Objective-C 编译器将字符 '\n' 视为单个字符，尽管它实际上由两个字符组成。其他特殊字符均以反斜杠字符开头。格式字符 %c 可用于 NSLog 调用中以显示 char 变量的值。

## 程序 4.1

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int    integerVar = 100;
        float  floatingVar = 331.79;
        double doubleVar = 8.44e+11;
        char   charVar = 'W';

        NSLog (@"integerVar = %i", integerVar);
        NSLog (@"floatingVar = %f", floatingVar);
        NSLog (@"doubleVar = %e", doubleVar);
        NSLog (@"doubleVar = %g", doubleVar);
        NSLog (@"charVar = %c", charVar);

        return 0;
    }
}
```

## 程序 4.1 输出

```
integerVar = 100
floatingVar = 331.790009
doubleVar = 8.440000e+11
doubleVar = 8.44e+11
charVar = W
```

在程序输出的第二行中，请注意，分配给 floatingVar 的值 331.79 实际上显示为 331.790009。这种不准确的原因在于计算机内部表示数字的特殊方式。你在计算器上处理数字时很可能遇到过同类不准确的情况。如果在计算器上用 1 除以 3，你会得到结果 .33333333，末尾可能还会附加一些 3。这一串 3 是计算器对三分之一的近似值。理论上，应该有无限多个 3。但计算器只能容纳有限的位数，因此机器存在固有的不准确性。此处也适用同类不准确性：某些浮点值无法在计算机内存中精确表示。

## 限定符：long、long long、short、unsigned 和 signed

如果将限定符 long 直接放在 int 声明之前，则在某些计算机系统上，声明的整数变量具有扩展范围。long int 声明的示例可能如下：

```
long int factorial;
```

这将变量 factorial 声明为长整型变量。与 float 和 double 类似，long 变量的特定范围取决于你的特定计算机系统。

要使用 NSLog 显示 long int 的值，字母 l 用作整数格式字符前的修饰符。这意味着可以使用格式字符 %li 以十进制格式显示 long int 的值。

你也可以定义 long long int 变量，甚至 long double 变量来存储范围更大的浮点数。

当将限定符 short 放在 int 声明前面时，它告诉 Objective-C 编译器，正在声明的特定变量用于存储相当小的整数值。使用 short 变量的主要动机是节省内存空间，当程序需要大量内存且可用内存有限时，这可能是一个问题。

可以放在 int 变量前面的最后一个限定符用于整数变量仅存储正数的情况。以下向编译器声明变量 counter 仅用于包含正值：

```
unsigned int counter;
```

将整数变量的使用限制为仅存储正整数，扩展了整数变量的范围。

## 类型 id

id 数据类型用于存储任何类型的对象。从某种意义上说，它是一种通用对象类型。例如，此行将 graphicObject 声明为 id 类型的变量：

```
id graphicObject;
```

方法可以声明为返回 id 类型的值，如下所示：

```
-(id) newObject: (int) type;
```

这声明了一个名为 newObject 的实例方法，它接受一个名为 type 的单个整数参数并返回 id 类型的值。

id 数据类型是本书中经常使用的重要数据类型。此处顺便提及它，以确保内容完整。id 类型是 Objective-C 中称为多态性和动态绑定的非常重要特性的基础，第 9 章“多态性、动态类型和动态绑定”对此进行了广泛讨论。

表 4.1 总结了基本数据类型和限定符。

| 类型 | 常量示例 | NSLog 字符 |
|---|---|---|
| char | 'a', '\n' | %c |
| short int | – | %hi, %hx, %ho |
| unsigned short int | – | %hu, %hx, %ho |
| int | 12, -97, 0xFFE0, 0177 | %i, %x, %o |
| unsigned int | 12u, 100U, 0XFFu | %u, %x, %o |
| long int | 12L, -2001, 0xfffffL | %li, %lx, %lo |
| unsigned long int | 12UL, 100ul, 0xffeeUL | %lu, %lx, %lo |
| long long int | 0xe5e5e5e5LL, 500ll | %lli, %llx, %llo |
| unsigned long long int | 12ull, 0xffeeULL | %llu, %llx, %llo |
| float | 12.34f, 3.1e-5f, 0x1.5p10, 0x1P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.34L, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

表 4.1 基本数据类型

### 注意

在表中，整数常量前的前导零表示该常量采用八进制（基数 8）表示法，而前导 0x（或 0X）表示它采用十六进制（基数 16）表示法。写作 0x.1p3 的数表示十六进制浮点常量。不必担心这些格式；它们在此表中仅作完整性总结。此外，后缀 f、l (L)、u (U) 和 ll (LL) 也可用于显式将常量表示为 float、long、unsigned 和 long long。

## 算术表达式

在 Objective-C 中，与几乎所有编程语言一样，加号 (+) 用于相加两个值，减号 (–) 用于相减两个值，星号 (*) 用于相乘两个值，斜杠 (/) 用于相除两个值。这些运算符称为二元算术运算符，因为它们作用于两个值或项。

## 运算符优先级

你已经看到如何在 Objective-C 中执行诸如加法之类的简单操作。以下程序进一步说明了减法、乘法和除法的操作。程序中执行的最后两个操作引入了这样一个概念：一个运算符可以比另一个运算符具有更高的优先级。事实上，Objective-C 中的每个运算符都有关联的优先级。

此优先级用于确定具有多个运算符的表达式如何求值：优先级较高的运算符首先求值。包含相同优先级运算符的表达式要么从左到右，要么从右到左求值，具体取决于运算符。这称为运算符的*结合性*属性。

## 程序 4.2

单击此处查看代码图像

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 100;
        int b = 2;
        int c = 25;
        int d = 4;
        int result;

        result = a - b;    // subtraction
        NSLog (@"a - b = %i", result);

        result = b * c;    // multiplication
        NSLog (@"b * c = %i", result);

        result = a / c;    // division
        NSLog (@"a / c = %i", result);

        result = a + b * c;    // precedence
        NSLog (@"a + b * c = %i", result);

        NSLog (@"a * b + c * d = %i", a * b + c * d);
    }
    return 0;
}
```

## 程序 4.2 输出

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b + c * d = 300
```

