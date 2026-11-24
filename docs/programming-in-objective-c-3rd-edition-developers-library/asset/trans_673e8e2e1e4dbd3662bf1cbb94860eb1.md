

```
Fraction *a, *b, *c;

NSLog (@"Fractions allocated: %i", [Fraction count]);

a = [[Fraction alloc] init];
b = [[Fraction alloc] init];
c = [[Fraction alloc] init];

NSLog (@"Fractions allocated: %i", [Fraction count]);
[a release];
[b release];
[c release];

[pool drain];
return 0;
}
```

## 程序 10.2 输出

Fractions allocated: 0
Fractions allocated: 3

当程序开始执行时，gCounter 的值会自动设置为 0（请记住，如果你想对类整体执行任何特殊初始化，例如将其他静态变量设置为某个非零值，可以重写继承的类 initialize 方法）。使用 alloc 方法分配（然后初始化）三个 Fractions 后，count 方法会获取计数器变量，其值正确设置为 3。如果你想重置计数器或将其设置为特定值，也可以向类添加一个 setter 方法。不过，此应用程序不需要这样做。

## 枚举数据类型

Objective-C 语言允许你指定可分配给变量的一组值。枚举数据类型定义由关键字 enum 开始。紧随其后的是枚举数据类型的名称，然后是一组标识符（用一组花括号括起来），这些标识符定义了可分配给该类型的允许值。例如，以下语句定义了一个名为 flag 的数据类型：

```
enum flag { false, true };
```

理论上，该数据类型在程序中只能赋值为 true 和 false，不能有其他值。不幸的是，如果违反此规则，Objective-C 编译器不会生成警告消息。

要声明一个类型为 enum flag 的变量，再次使用关键字 enum，后跟枚举类型名称，然后是变量列表。因此，以下语句定义了两个变量 endOfData 和 matchFound，其类型为 flag：

```
enum flag endOfData, matchFound;
```

这些变量（理论上）只能赋值为名称 true 和 false。因此，诸如

```
endOfData = true;
```

和

```
if ( matchFound == false ) ...
```

的语句是有效的。

如果要将特定整数值与枚举标识符关联，可以在定义数据类型时将整数赋值给标识符。列表中随后出现的枚举标识符将被分配从指定整数值加一开始的连续整数值。

在以下定义中，定义了一个名为 direction 的枚举数据类型，其值为 up、down、left 和 right：

```
enum direction { up, down, left = 10, right };
```

编译器将值 0 分配给 up，因为它在列表中排第一；将值 1 分配给 down，因为它排在下一位；将值 10 分配给 left，因为它被显式赋予该值；并将值 11 分配给 right，因为它是列表中前一个枚举的递增值。

枚举标识符可以共享相同的值。例如，在

```
enum boolean { no = 0, false = 0, yes = 1, true = 1 };
```

将 no 或 false 值赋给 enum boolean 变量会将其值设为 0；将 yes 或 true 赋给它会将值设为 1。

作为枚举数据类型定义的另一个示例，以下定义了类型 enum month，可分配给该类型变量的允许值为一年中的月份名称：

```
enum month { january = 1, february, march, april, may, june, july, august, september, october, november, december };
```

Objective-C 编译器实际上将枚举标识符视为整数常量。如果你的程序包含以下两行，则值 2 会被赋给 thisMonth（而不是名称 february）：

```
enum month thisMonth;
```

...

```
thisMonth = february;
```

程序 10.3 展示了一个使用枚举数据类型的简单程序。该程序读取一个月份编号，然后进入 switch 语句以查看输入的是哪个月。请记住，编译器将枚举值视为整数常量，因此它们是有效的 case 值。变量 days 被赋予指定月份的天数，并在退出 switch 后显示其值。包含一个特殊测试，以查看月份是否为二月。

## 程序 10.3

```
#import <Foundation/Foundation.h>
// Print the number of days in a month
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    enum month { january = 1, february, march, april, may, june,
    july, august, september, october, november,
    december };
    enum month aMonth;
    int days;
    NSLog (@"Enter month number: ");
    scanf ("%i", &aMonth);
    switch (aMonth) {
    case january:
    case march:
    case may:
    case july:
    case august:
    case october:
    case december:
        days = 31;
        break;
    case april:
    case june:
    case september:
    case november:
        days = 30;
        break;
    case february:
        days = 28;
        break;
    default:
        NSLog (@"bad month number");
        days = 0;
        break;
    }
    if ( days != 0 )
        NSLog (@"Number of days is %i", days);
    if ( aMonth == february )
        NSLog (@"..or 29 if it's a leap year");
    [pool drain];
    return 0;
}
```

```
Program 10.3 Output
Enter month number:
5
Number of days is 31
```

```
Program 10.3 Output (Rerun)
Enter month number:
2
Number of days is 28
...or 29 if it's a leap year
```

你可以显式地将整数值赋给枚举数据类型变量；应该使用类型转换运算符来完成此操作。因此，例如，如果 monthValue 是一个值为 6 的整数变量，则以下表达式是允许的：lastMonth = (enum month) (monthValue - 1)；

如果不使用类型转换运算符，编译器（不幸的是）不会对此提出异议。

在使用带有枚举数据类型的程序时，尽量不要依赖枚举数据值被视为整数这一事实。相反，应将其视为不同的数据类型。枚举数据类型为你提供了一种将符号名称与整数关联的方法。如果你随后需要更改该数字的值，只需在定义枚举的位置进行更改即可。如果你根据枚举数据类型的实际值做出假设，就会丧失使用枚举的这一好处。

在定义枚举数据类型时，允许一些变体：可以省略数据类型的名称，并且可以在定义类型时声明变量为特定的枚举数据类型。作为同时展示这两个选项的示例，语句

```
enum { east, west, south, north } direction;
```

定义了一个（未命名的）枚举数据类型，其值为 east、west、south 或 north，并声明了一个变量（direction）为该类型。

在块内定义枚举数据类型会将该定义的作用域限制在该块内。另一方面，在程序开头（任何块之外）定义枚举数据类型会使该定义对整个文件全局。

定义枚举数据类型时，必须确保枚举标识符在同一作用域内定义的其他变量名和枚举标识符中是唯一的。

## typedef 语句

Objective-C 提供了一种功能，使程序员可以为数据类型分配替代名称。这是通过名为 typedef 的语句完成的。以下语句将名称 Counter 定义为等效于 Objective-C 数据类型 int：

```
typedef int Counter;
```

随后可以声明类型为 Counter 的变量，如以下语句所示：

```
Counter j, n;
```

Objective-C 编译器将先前所示的变量 j 和 n 的声明视为普通整数变量。在此情况下使用 typedef 的主要优势在于它为变量定义增加了可读性。声明 j 和 n 明确了这些变量在程序中的预期用途。以传统方式将它们声明为 int 类型并不会使这些变量的预期用途变得清晰。

以下 typedef 定义了一个名为 NumberObject 的类型，作为 Number 对象：

```
typedef Number *NumberObject;
```

随后声明的类型为 NumberObject 的变量，如 NumberObject myValue1, myValue2, myResult；

```
NumberObject myValue1, myValue2, myResult;
```

会被视为在程序中以常规方式声明：Number *myValue1, *myValue2, *myResult；

```
Number *myValue1, *myValue2, *myResult;
```

使用 typedef 定义新类型名称时，请遵循以下步骤：

- 1. 编写语句，仿佛正在声明所需类型的变量。
- 2. 在通常出现声明变量名称的位置，替换为新类型名称。
- 3. 在最前面放置关键字 typedef。

作为此过程的示例，要定义一个名为 Direction 的类型，作为由 east、west、north 和 south 方向组成的枚举数据类型，请写出枚举类型定义，并将名称 Direction 替换为通常出现变量名称的位置。在最前面放置关键字 typedef：

```
typedef enum { east, west, south, north } Direction;
```

有了这个 typedef，随后可以声明类型为 Direction 的变量，如以下所示：

```
Direction step1, step2;
```

## 数据类型转换

第 4 章“数据类型和表达式”简要说明了在评估表达式时系统有时会隐式进行转换。你研究了涉及 float 和 int 数据类型的一个案例。你看到，涉及 float 和 int 的操作被作为浮点操作执行，整数数据项会自动转换为浮点数。

