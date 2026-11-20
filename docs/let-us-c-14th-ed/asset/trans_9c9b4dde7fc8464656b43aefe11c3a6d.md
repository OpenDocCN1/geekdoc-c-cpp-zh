

但还有其他的。图 18.4 列出了这些转义序列的完整列表。

| 转义序列 | 用途 | 转义序列 | 用途 |
|---|---|---|---|
| \n | 换行 | \t | 制表符 |
| \b | 退格 | \r | 回车 |
| \f | 换页 | \a | 警报 |
| \' | 单引号 | \" | 双引号 |
| \\ | 反斜杠 | | |

图 18.4

这些转义序列中的前几个或多或少不言自明。\b 将光标向左移动一个位置。\r 将光标移至当前所在行的行首。\a 通过发出计算机内扬声器的声音来提醒用户。换页符会将连接到打印机的计算机连续纸张推进到下一页的顶部。通常用作分隔符的字符……单引号、双引号和反斜杠可以通过在其前面加上反斜杠来打印。因此，语句，

```
printf( "He said, \"Let's do it!\n\" );
```

将打印……

```
He said, "Let's do it!"
```

迄今为止，我们一直在描述 printf() 的规格说明，仿佛我们被迫只能对整数使用 %d，对字符使用 %c，对字符串使用 %s，等等。这完全不是事实。事实上，printf() 使用我们提到的规格说明，并尝试执行指定的转换，并尽力产生正确的结果。有时结果是荒谬的，例如当我们要求它使用 %d 打印字符串时。有时结果是有用的，例如当我们要求 printf() 使用 %d 打印字符的 ASCII 值时。有时结果是灾难性的，整个程序会崩溃。

下面的程序展示了其中的一些转换，有些合理，有些奇怪：

```
#include <stdio.h>
int main()
{
    char ch = 'z' ;
    int i = 125 ;
    float a = 12.55 ;
    char s [] = "hello there !" ;

    printf( "%c %d %f\n", ch, ch, ch ) ;
    printf( "%s %d %f\n", s, s, s ) ;
    printf( "%c %d %f\n", 'j', i ) ;
    printf( "%f %d\n", a, a ) ;
    return 0 ;
}
```

以下是输出……

```
z 122 -9362831782501783000000000000000000000000000000000000.000000
hello there ! 3280 -
9362831782501783000000000000000000000000000000000000.000000
} 125 -9362831782501783000000000000000000000000000000000000.000000
12.550000 0
```

我留给你自己分析结果。你会发现其中一些转换相当合理。

现在让我们将注意力转向 **scanf()**。**scanf()** 函数允许我们以某种格式从键盘输入数据。

**scanf()** 语句的一般形式如下：

```
scanf ( "format string", list of addresses of variables ) ;
```

例如：

```
scanf ( "%d %f %c", &c, &a, &ch ) ;
```

请注意，我们正在将变量的地址（通过使用 '&' 取地址运算符获得地址）发送到 **scanf()** 函数。这是必要的，因为从键盘接收到的值必须存入对应这些地址的变量中。通过键盘提供的值必须由空格、制表符或换行符分隔。不要在格式字符串中包含这些转义序列。

我们在 printf() 函数中学到的所有格式说明也都适用于 scanf() 函数。

## sprintf() 和 sscanf() 函数

sprintf() 函数的工作方式与 printf() 函数类似，只有一个小小的区别。与 printf() 将输出发送到屏幕不同，此函数将输出写入字符数组。

下面的程序说明了这一点：

```
# include <stdio.h>
int main( )
{
    int i = 10 ;
    char ch = 'A' ;
    float a = 3.14 ;
    char str[ 20 ] ;

    printf( "%d %c %f\n", i, ch, a ) ;
    sprintf( str, "%d %c %f", i, ch, a ) ;
    printf( "%s\n", str ) ;
    return 0 ;
}
```

在这个程序中，printf() 在屏幕上打印 i、ch 和 a 的值，而 sprintf() 将这些值存储在字符数组 str 中。由于字符串 str 存在于内存中，使用 sprintf() 写入 str 的内容不会显示在屏幕上。一旦 str 构建完成，其内容就可以显示在屏幕上。在我们的程序中，这是通过第二个 printf() 语句实现的。

sprintf() 的对应函数是 sscanf() 函数。它允许我们从字符串中读取字符，并按指定格式将其转换并存储在 C 变量中。sscanf() 函数对于在内存中将字符转换为值非常有用。你可能会发现，从文件读取字符串，然后使用 sscanf() 从字符串中提取值很方便。sscanf() 的用法与 scanf() 相同，只是第一个参数是要读取的字符串。

## 非格式化控制台 I/O 函数

此类别下有几个标准库函数——那些可以处理单个字符的函数和那些可以处理字符串的函数。首先，让我们看看那些一次处理一个字符的函数。

迄今为止，对于输入，我们一直使用 scanf() 函数。然而，在某些情况下，scanf() 函数有一个明显的弱点……你需要按下 Enter 键，函数才能处理你输入的内容。然而，我们通常希望有一个函数，在输入字符的瞬间就读取它，而无需等待按下 Enter 键。getch() 和 getche() 是两个用于此目的的函数。这些函数返回最近输入的字符。getche() 中的 'e' 表示它会将你输入的字符回显（显示）到屏幕上。与此相反，getch() 只是返回你输入的字符，而不在屏幕上回显。getchar() 的工作方式类似，并会将你输入的字符显示在屏幕上，但不幸的是，它要求在输入字符后再按 Enter 键。getchar() 和 fgetchar() 的区别在于，前者是宏，而后者是函数。

getch() 和 getche() 的原型位于头文件 conio.h 中。宏 getchar() 和 fgetchar() 的原型位于 stdio.h 中。下面是一个示例程序，说明了这些函数和宏的用法。

```
# include <stdio.h>
# include <conio.h>
int main( )
{
    char ch ;
    printf( "Press any key to continue" ) ;
    getch( ) ; /* will not echo the character */
    printf( "\nType any character" ) ;
    ch = getche( ) ; /* will echo the character typed */
    printf( "\nType any character" ) ;
    getchar( ) ; /* will echo character, must be followed by enter key */
    printf( "\nContinue Y/N" ) ;
    fgetchar( ) ; /* will echo character, must be followed by enter key */
    return 0 ;
}
```

以下是该程序的示例运行……

```
Press any key to continue
Type any character B
Type any character W
Continue Y/N Y
```

putch() 和 putchar() 构成了硬币的另一面。它们在屏幕上打印一个字符。就 putch()、putchar() 和 fputchar() 的工作原理而言，它们完全相同。下面的程序说明了这一点：

```
# include <stdio.h>
# include <conio.h>
int main( )
{
    char ch = 'A' ;
    putch ( ch ) ;
    putchar ( ch ) ;
    fputchar ( ch ) ;
    putch ( 'Z' ) ;
    putchar ( 'Z' ) ;
    fputchar ( 'Z' ) ;
    return 0 ;
}
```

以下是输出……

```
AAAZZZ
```

putch()、putchar() 和 fputchar() 的局限性在于它们一次只能输出一个字符。

## gets() 和 puts()

gets() 从键盘接收一个字符串。为什么需要它？因为 scanf() 函数在接收字符串时存在一些限制，如下例所示：

```
# include <stdio.h>
int main()
{
    char name[ 50 ] ;

    printf( "Enter name " ) ;
    scanf( "%s", name ) ;
    printf( "%s\n", name ) ;
    return 0 ;
}
```

以下是输出……

```
Enter name Jonty Rhodes
Jonty
```

惊讶吗？“Rhodes”去哪了？它从未被存储在数组 name[] 中，因为在输入“Jonty”后输入空格的那一刻，scanf() 就假设正在输入的名字已经结束。结果是，使用 scanf() 无法（至少不是在不给程序员带来很多麻烦的情况下）将多词字符串输入到单个变量（本例中的 name）中。解决这个问题的办法是使用 gets() 函数。如前所述，它从键盘获取一个字符串。当按下 Enter 键时终止。因此，空格和制表符作为输入字符串的一部分是完全可以接受的。更准确地说，gets() 函数从键盘获取一个以换行符 (\n) 结尾的字符串，并将 \n 替换为 \0。

puts() 函数与 gets() 函数的工作方式正好相反。它将字符串输出到屏幕。

下面是一个说明这些函数用法的程序。

```
# include <stdio.h>
int main()
{
    char footballer[ 40 ] ;

    puts( "Enter name" ) ;
    gets( footballer ) ; /* sends base address of array */
    puts( "Happy footballing!" ) ;
    puts( footballer ) ;
    return 0 ;
}
```

