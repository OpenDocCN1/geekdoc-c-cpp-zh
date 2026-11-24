

UNIX 上的 printf 支持另一个很好的特性，允许可变字段宽度或精度。例如

```
printf("%*.*s\n", w, d, string);
```

它在字段宽度为 w 的情况下打印字符串的前 d 个字符。此功能在打印字符序列时非常方便。示例 8.5 说明了这一点。

### 示例 8.5 使用 for 循环编写程序以打印以下输出：

![](img/acff8e5ea467309778ced9af87769659_125_0.png)

图 8.5 中程序的输出，针对变量说明 %12.*s、%*.*s 和 %-*s 显示在图 8.6 中，这进一步说明了可变字段宽度和精度说明。

```
Program
main()
{
int c, d;
char string[] = "CProgramming";
printf("\n\n");
printf("----------------\n");
for(c = 0; c < 11; c++)
{
d = c + 1;
printf("%-12.*s\n", d, string);
}
printf("\n----------------\n");
for(c = 11; c > 0; c--)
{
d = c + 1;
printf("%-12.*s\n", d, string);
}
printf("\n----------------\n");
}
```

### 输出

![](img/acff8e5ea467309778ced9af87769659_125_1.png)

图 8.5 通过打印字符序列说明可变字段说明

![](img/acff8e5ea467309778ced9af87769659_125_2.png)

| (a) %12.*s | (b) %.*s | (c) %*.1s |
|---|---|---|
| *CProgramm | CProgramm | C |
| CProgrammi | CProgrammi | C |
| CProgrammin | CProgrammin | C |
| CProgrammin | CProgrammin | C |
| CProgrammin | CProgrammin | C |
| CProgrammin | CProgrammi | C |
| CProgrammin | CProgrammi | C |
| CProgrammin | CProgram | C |
| CProgrammin | CProgr | C |
| CProgra | CProg | C |
| CProgr | CPro | C |
| CProg | CP | C |
| CPro | CP | C |
| CP | C | C |
| C | | C |

图 8.6. 变量说明的进一步说明

## 使用 putchar 和 puts 函数

与 getchar 类似，C 支持另一个字符处理函数 putchar 来输出字符变量的用法。它采用以下形式：

```
char ch = 'A';
putchar (ch);
```

函数 putchar 需要一个参数。该语句等效于：

```
printf("%c", ch);
```

我们在第 4 章中使用过 putchar 函数将字符写入屏幕。我们可以使用循环反复调用此函数来输出存储在数组中的字符串。示例：

```
char name[6] = "PARIS";
for (i=0; i<=5; i++)
    putchar(name[i]);
putchar('\n');
```

打印字符串值的另一种更方便的方法是使用在头文件 <stdio.h> 中声明的函数 puts。这是一个单参数函数，调用方式如下：

```
puts ( str );
```

其中 str 是包含字符串值的字符串变量。这将打印字符串变量 str 的值，然后将光标移到屏幕上下一行的开头。例如，程序片段

```
char line [80];
gets (line);
puts (line);
```

从键盘读取一行文本并在屏幕上显示它。请注意，与使用 scanf 和 printf 语句相比，语法非常简单。

## 8.5 字符上的算术运算

C 允许我们像处理数字一样处理字符。每当在表达式中使用字符常量或字符变量时，系统都会自动将其转换为整数值。整数值取决于系统的本地字符集。

要以整数表示法写出字符，可以将其作为整数编写。例如，如果机器使用 ASCII 表示法，则，

```
x = 'a';
printf("%d\n",x);
```

将在屏幕上显示数字 97。

也可以对字符常量和变量执行算术运算。例如，

```
x = 'z'-1;
```

是一个有效语句。在 ASCII 中，'z' 的值为 122，因此该语句将把值 121 赋给变量 x。

我们也可以在关系表达式中使用字符常量。例如，表达式

```
ch >= 'A' && ch <= 'Z'
```

将测试变量 ch 中包含的字符是否为大写字母。

我们可以使用以下关系将字符数字转换为其等效整数值：

```
x = character - '0';
```

其中 x 定义为整数变量，character 包含字符数字。例如，假设 character 包含数字 '7'，

```
x = ASCII value of '7' - ASCII value of '0'
= 55 - 48
= 7
```

C 库支持一个将数字字符串转换为其整数值的函数。该函数采用以下形式：

```
x = atoi(string);
```

x 是整数变量，string 是包含数字字符串的字符数组。考虑以下程序片段：

```
number = "1988";
year = atoi(number);
```

number 是一个字符串变量，被赋予字符串常量 "1988"。函数 atoi 将字符串 "1988"（包含在 number 中）转换为其数值等价物 1988 并将其赋给整数变量 year。字符串转换函数存储在头文件 <stdlib.h> 中。

### 示例 8.6

编写一个程序，以十进制和字符形式打印字母集 a 到 z 和 A 到 Z。

程序如图 8.7 所示。在 ASCII 字符集中，十进制数 65 到 90 表示大写字母，97 到 122 表示小写字母。for 循环中的 if 语句排除了 91 到 96 的值。

```
Program
{
main()
{
char c;
printf("\n\n");
for (c = 65 ; c <= 122 ; c = c + 1 )
{
if ( c > 90 && c < 97 )
continue;
printf("%4d - %c ", c, c);
}
printf("\n");
}
```

输出
65 - A | 66 - B | 67 - C | 68 - D | 69 - E | 70 - F
71 - G | 72 - H | 73 - I | 74 - J | 75 - K | 76 - L
77 - M | 78 - N | 79 - O | 80 - P | 81 - Q | 82 - R
83 - S | 84 - T | 85 - U | 86 - V | 87 - W | 88 - X
89 - Y | 90 - Z | 97 - a | 98 - b | 99 - c | 100 - d
101 - e | 102 - f | 103 - g | 104 - h | 105 - i | 106 - j
107 - k | 108 - l | 109 - m | 110 - n | 111 - o | 112 - p
113 - q | 114 - r | 115 - s | 116 - t | 117 - u | 118 - v
119 - w | 120 - x | 121 - y | 122 - z

图 8.7 以十进制和字符形式打印字母集

## 8.6 将字符串拼接在一起

正如我们不能直接将一个字符串赋给另一个字符串一样，我们也不能通过简单的算术加法将两个字符串连接起来。也就是说，诸如

```
string3 = string1 + string2;
string2 = string1 + "hello";
```

都是无效的。string1 和 string2 中的字符应一个接一个地复制到 string3 中。数组 string3 的大小应足够大以容纳所有字符。

将两个字符串组合在一起的过程称为连接。示例 8.7 说明了三个字符串的连接。

### 示例 8.7

一个组织的员工姓名存储在三个数组中，即 first_name、second_name 和 last_name。编写一个程序将三部分连接成一个名为 name 的字符串。

程序如图 8.8 所示。使用三个 for 循环复制三个字符串。在第一个循环中，first_name 中包含的字符被复制到变量 name 中，直到遇到空字符。空字符不被复制；相反，它被赋值语句

```
name[i] = ' ' ;
```

同样，second_name 被复制到 name 中，从上述语句创建的空格后面的列开始。这是通过赋值语句实现的

```
name[i+j+1] = second_name[j];
```

如果 first_name 包含 4 个字符，那么此时 i 的值将为 4，因此 second_name 的第一个字符将放在 name 的第五个单元格中。请注意，我们在第四个单元格中存储了一个空格。

同样，语句

```
name[i+j+k+2] = last_name[k];
```

用于将 last_name 中的字符复制到 name 的适当位置。

最后，我们放置一个空字符来终止连接后的字符串 name。在此示例中，重要的是要注意表达式 i+j+1 和 i+j+k+2 的使用。

```
Program
main()
{
int i, j, k ;
char first_name[10] = { "VISWANATH" } ;
char second_name[10] = { "PRATAP" } ;
char last_name[10] = { "SINGH" } ;
char name[30] ;
/* Copy first_name into name */
for ( i = 0 ; first_name[ i ] != '\0' ; i++ )
name[i] = first_name[i] ;
/* End first_name with a space */
name[i] = ' ' ;
/* Copy second_name into name */
for ( j = 0 ; second_name[ j ] != '\0' ; j++ )
name[i+j+1] = second_name[j] ;
/* End second_name with a space */
```

