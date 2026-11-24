
点击此处查看代码图像

```
enum primaryColor myColor, gregsColor;
```

定义两个变量 myColor 和 gregsColor 为 primaryColor 类型。可以赋给这些变量的唯一允许值是名称 red、yellow 和 blue。因此，诸如下面这样的语句

```
myColor = red;
```

和

```
if ( gregsColor == yellow )
...
```

是有效的。作为枚举数据类型定义的另一个示例，以下定义了类型 enum month，可以赋给该类型变量的允许值是一年中的月份：

点击此处查看代码图像

```
enum month { January, February, March, April, May, June,
July, August, September, October, November,
December };
```

C 编译器实际上将枚举标识符视为整数常量。从列表中的第一个名称开始，编译器按顺序为这些名称分配整数值，起始值为 0。如果你的程序包含以下两行：

```
enum month thisMonth;
...
thisMonth = February;
```

值 1 被赋给 thisMonth（而不是名称 February），因为它是枚举列表中列出的第二个标识符。

如果你希望将特定整数值与枚举标识符关联，可以在定义数据类型时将整数赋给标识符。随后出现在列表中的枚举标识符将被分配从指定整数值加 1 开始的顺序整数值。例如，在定义中

点击此处查看代码图像

```
enum direction { up, down, left = 10, right };
```

定义了一个枚举数据类型 direction，其值为 up、down、left 和 right。编译器将值 0 赋给 up，因为它在列表中排第一；将值 1 赋给 down，因为它排在下一位；将值 10 赋给 left，因为它被显式赋予了这个值；并将值 11 赋给 right，因为它在列表中紧随 left 之后。

## 程序 13.1 使用枚举数据类型

程序 13.1 展示了一个使用枚举数据类型的简单程序。枚举数据类型 month 将 January 设置为 1，以便月份编号 1 到 12 对应枚举值 January、February 等等。程序读取一个月份编号，然后进入 switch 语句以查看输入了哪个月份。请记住，编译器将枚举值视为整数常量，因此它们是有效的 case 值。变量 days 被赋予指定月份的天数，并在退出 switch 后显示其值。包含一个特殊测试以查看月份是否为 February。

点击此处查看代码图像

```
// Program to print the number of days in a month

#include <stdio.h>

int main (void)
{
    enum month { January = 1, February, March, April, May,
                 June,
                 July, August, September, October,
                 November, December };
    enum month  aMonth;
    int         days;

    printf ("Enter month number: ");
    scanf ("%i", &aMonth);

    switch (aMonth) {
    case January:
    case March:
    case May:
    case July:
    case August:
    case October:
    case December:
        days = 31;
        break;

    case April:
    case June:
    case September:
    case November:
        days = 30;
        break;

    case February:
        days = 28;
        break;
    default:
        printf ("bad month number\n");
        days = 0;
        break;
    }
    if ( days != 0 )
        printf ("Number of days is %i\n", days);

    if ( aMonth == February )
        printf ("...or 29 if it's a leap year\n");

    return 0;
}
```

### 程序 13.1 输出

点击此处查看代码图像

```
Enter month number: 5
Number of days is 31
```

### 程序 13.1 输出（重新运行）

点击此处查看代码图像

```
Enter month number: 2
Number of days is 28
...or 29 if it's a leap year
```

枚举标识符可以共享相同的值。例如，在

点击此处查看代码图像

```
enum switch { no=0, off=0, yes=1, on=1 };
```

将值 no 或 off 赋给 enum switch 变量都会给它赋值 0；将值 yes 或 on 赋给它则赋值 1。

可以使用类型转换运算符将整数值显式赋给枚举数据类型变量。例如，如果 monthValue 是一个值为 6 的整数变量，那么表达式

点击此处查看代码图像

```
thisMonth = (enum month) (monthValue - 1);
```

是允许的，并将值 5 赋给 thisMonth。

编写使用枚举数据类型的程序时，尽量不要依赖枚举值被视为整数这一事实。相反，应尽量将它们视为不同的数据类型。枚举数据类型为你提供了一种将符号名称与整数关联的方法。如果你随后需要更改该数字的值，只需在定义枚举的地方进行更改即可。如果你基于枚举数据类型的实际值做出假设，就会失去使用枚举的这一好处。

定义枚举数据类型时允许的变体与结构声明中允许的类似：可以省略数据类型的名称，并且可以在定义类型时声明变量为特定的枚举数据类型。作为同时展示这两个选项的示例，语句

点击此处查看代码图像

```
enum { east, west, south, north } direction;
```

定义了一个（未命名的）枚举数据类型，其值为 east、west、south 或 north，并声明变量 direction 为该类型。

就作用域而言，枚举类型定义的行为类似于结构和变量定义：在块内定义枚举数据类型会将该定义的作用域限制在该块内。另一方面，在程序开头（任何函数之外）定义枚举数据类型会使该定义对整个文件全局。

定义枚举数据类型时，必须确保枚举标识符与同一作用域内定义的其他变量名和枚举标识符是唯一的。

## typedef 语句

C 提供了一种功能，使你可以为数据类型分配一个替代名称。这是通过名为 typedef 的语句来完成的。语句

```
typedef int Counter;
```

定义名称 Counter 等同于 C 数据类型 int。随后可以将变量声明为 Counter 类型，如下面的语句所示：

```
Counter j, n;
```

C 编译器实际上将前面代码中显示的变量 j 和 n 的声明视为普通整数变量。在此情况下使用 typedef 的主要优势在于它为变量定义增加了可读性。从 j 和 n 的定义中可以清楚这些变量在程序中的预期用途。以传统方式将它们声明为 int 类型根本不会使这些变量的预期用途变得清晰。当然，选择更有意义的变量名称也会有所帮助！

在许多情况下，`typedef` 语句可以由相应的 `#define` 语句等效替换。例如，你本可以使用以下语句

```
#define Counter int
```

以达到与前面语句相同的结果。然而，因为 `typedef` 由 C 编译器本身处理，而不是由预处理器处理，所以在为派生数据类型命名方面，`typedef` 语句比 `#define` 提供了更多灵活性。例如，以下 `typedef` 语句：

```
typedef char Linebuf [81];
```

定义一个名为 `Linebuf` 的类型，它是一个包含 81 个字符的数组。随后将变量声明为 `Linebuf` 类型，如下所示

```
Linebuf text, inputLine;
```

其效果是定义变量 `text` 和 `inputLine` 为包含 81 个字符的数组。这等效于以下声明：

点击此处查看代码图像

```
char text[81], inputLine[81];
```

请注意，在这种情况下，`Linebuf` `_不能_` 通过 `#define` 预处理器语句等效定义。

以下 `typedef` 定义一个类型名 `StringPtr`，作为 `char` 指针：

```
typedef char *StringPtr;
```

随后声明为 `StringPtr` 类型的变量，如下所示

```
StringPtr buffer;
```

会被 C 编译器视为字符指针。

使用 `typedef` 定义新类型名时，请遵循以下步骤：

- 编写语句，仿佛正在声明所需类型的变量。
- 在通常出现声明变量名称的位置，替换为新类型名。
- 在最前面，放置关键字 `typedef`。

作为此过程的示例，要定义一个名为 `Date` 的类型，作为包含三个名为 `month`、`day` 和 `year` 的整数成员的结构，你需要写出
