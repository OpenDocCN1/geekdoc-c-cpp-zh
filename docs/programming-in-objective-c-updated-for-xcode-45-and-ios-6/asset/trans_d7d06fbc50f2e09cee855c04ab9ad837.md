
## 第 4 章 数据类型和表达式

长双精度常量写作紧跟一个 l 或 L 的浮点常量，如下所示：

```
1.234e+7L
```

要显示 long double，请使用 l 修饰符。因此 %lf 会以浮点表示法显示 long double 值，%le 会以科学计数法显示相同的值，而 %lg 会指示 NSLog 在 %lf 和 %le 之间选择。

限定符 short 放在 int 声明前面，会告诉 Objective-C 编译器，正在声明的特定变量用于存储相当小的整数值。使用 short 变量的动机主要是节省内存空间，当程序需要大量内存且可用内存有限时，这可能是一个问题。

在某些机器上，short int 占用的存储空间是普通 int 变量的一半。无论如何，可以保证分配给 short int 的空间不会少于 16 位。

在 Objective-C 中没有显式写入 short int 类型常量的方法。要显示 short int 变量，请在任何普通整数转换字符前放置字母 h：%hi、%ho 或 %hx。或者，可以使用任何整数转换字符来显示 short int，因为它们在作为参数传递给 NSLog 例程时可以转换为整数。

可以放在 int 变量前面的最后一个限定符用于整数变量仅存储正数的情况。以下声明告诉编译器，变量 counter 仅用于包含正值：

```
unsigned int counter;
```

将整数变量的使用限制为仅存储正整数，扩展了整数变量的精度。

无符号 int 常量通过在常量后放置 u 或 U 形成，如下所示：

```
0x00ffU
```

写整数常量时可以组合 u（或 U）和 l（或 L），因此这告诉编译器将常量 20000 视为 unsigned long：

```
20000UL
```

如果整数常量后面没有跟 u、U、l 或 L 中的任何字母，且太大而无法放入普通大小的 int 中，编译器会将其视为 unsigned int。如果它太小而无法放入 unsigned int，编译器将其视为 long int。如果仍然无法放入 long int，编译器会将其设为 unsigned long int。

在声明 long int、short int 或 unsigned int 类型的变量时，可以省略关键字 int。因此，无符号变量 counter 可以等价地声明如下：

```
unsigned counter;
```

也可以将 char 变量声明为无符号。

signed 限定符可用于明确告诉编译器某个特定变量是带符号量。它主要用于 char 声明前面，进一步讨论超出了本书范围。

### 类型 id

id 数据类型用于存储任何类型的对象。从某种意义上说，它是一种泛型对象类型。例如，这一行声明 number 为 id 类型的变量：

```
id number;
```

方法可以声明为返回 id 类型的值，如下所示：

```
- (id) newObject: (id) type;
```

这声明了一个名为 newObject 的实例方法，它接受一个名为 type 的单个整数参数并返回 id 类型的值。请注意，id 是返回值和参数类型声明的默认类型。因此，以下声明了一个返回 id 类型值的类方法：

```
+ allocWithZone:
```

id 数据类型是本书中经常使用的重要数据类型。这里为了完整性顺便提及。id 类型是 Objective-C 中非常重要的特性（称为多态性和动态绑定）的基础，第 9 章“多态性、动态类型和动态绑定”将广泛讨论这些内容。

表 4.1 总结了基本数据类型和限定符。

| 类型 | 常量示例 | NSLog 字符 |
| :--- | :--- | :--- |
| char | 'a', '\n' | %c |
| short int | — | %hi, %hx, %ho |
| unsigned short int | — | %hu, %hx, %ho |
| int | 12, -97, 0xFFE0, 0177 | %i, %x, %o |
| unsigned int | 12U, 100U, 0xFFu | %u, %x, %o |
| long int | 12L, 2001, 0xFFfL | %li, %lx, %lo |
| unsigned long int | 12LU, 100Ux, 0xFFuL | %lu, %lx, %lo |
| long long int | 0xE5e5e5e5LL, 500ll | %lli, %llx, %llo |
| unsigned long long int | 12Ull, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34, 3.1e-5, 0x1.5p10, 0x1.5P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.341, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

### 算术表达式

在 Objective-C 中，如同几乎所有编程语言一样，加号（+）用于相加两个值，减号（-）用于相减两个值，星号（*）用于相乘两个值，斜杠（/）用于相除两个值。这些运算符被称为二元算术运算符，因为它们作用于两个值或项。

### 运算符优先级

你已经看到如何在 Objective-C 中执行诸如加法之类的简单操作。下面的程序进一步说明了减法、乘法和除法的操作。程序中执行的最后两个操作引入了这样一个概念：一个运算符可以比另一个运算符具有更高的优先级或先后顺序。事实上，Objective-C 中的每个运算符都有关联的优先级。

这种优先级用于确定具有多个运算符的表达式如何求值：优先级较高的运算符首先求值。包含相同优先级运算符的表达式，根据运算符不同，要么从左到右求值，要么从右到左求值。这称为运算符的结合性。附录 B 提供了运算符优先级及其结合规则的完整列表。

### 程序 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;       //subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;       //multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;       //division
    NSLog (@"a / c = %i", result);

    result = a + b * c;    //precedence
    NSLog (@"a + b * c = %i", result);
    NSLog (@"a * b + c * d = %i", a * b + c * d);
    [pool drain];
    return 0;
}
```

### 程序 4.2 输出

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b + c * d = 300
```

在声明整数变量 a、b、c、d 和 result 后，程序将用 a 减 b 的结果赋给 result，然后通过适当的 NSLog 调用显示其值。

下一条语句的作用是将 b 的值乘以 c 的值，并将乘积存储在 result 中：

```
result = b * c;
```

然后使用你现在应该很熟悉的 NSLog 调用显示乘法结果。

下一个程序语句引入了除法运算符，即斜杠。NSLog 语句显示将 100 除以 25 得到的结果 4，紧随 a 除以 c 之后。

尝试将一个数除以零会导致在尝试除法时发生异常终止或异常。即使程序没有异常终止，这种除法得到的结果也是无意义的。在第 6 章“做出决策”中，你将看到如何在执行除法操作之前检查除以零的情况。如果确定除数为零，可以采取适当措施并避免除法操作。

这个表达式不会产生 2550（102 x 25）的结果；相反，相应的 NSLog 语句显示的结果是 150。

```
a + b * c
```

这是因为 Objective-C 像大多数其他编程语言一样，有关于表达式中多个操作或项的求值顺序的规则。表达式的求值通常从左到右进行。但是，乘法和除法运算优先于加法和减法运算。因此，系统对表达式求值
