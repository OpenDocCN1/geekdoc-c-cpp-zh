

## 图 8.16（续）

```
int i;
for (i = 0; i < strlen(str); ++i)
    if (islower(str[i]))
        str[i] = toupper(str[i]);
return (str);
}

/*
* Compares two strings of up to STRSIZ characters ignoring the case of
* the letters. Returns the value 1 if str1 should follow str2 in an
* alphabetized list; otherwise returns 0
*/
int
string_greater(const char *str1, /* input -
const char *str2) /* strings to compare
*/
{
    char s1[STRSIZ], s2[STRSIZ];
    /* Copies str1 and str2 so string_toupper can modify copies */
    strcpy(s1, str1);
    strcpy(s2, str2);
    return (strcmp(string_toupper(s1), string_toupper(s2)) > 0);
}
```

## 8.6 节练习

### 自查

- 1. 以下语句有什么问题？你应如何重写它以实现其明显的目的？

  if (islower(strcmp(tmp, str, 1)))
      printf("%s begins with a capital letter\n", str);

### 编程

- 1. 编写一个函数 `scanstring`，其工作方式基本类似于带有 `%s` 占位符的 `scanf`——即，它跳过前导空白，然后复制字符串直到下一个空白字符——不同之处在于它使用 `getchar` 并接受一个额外参数，说明第一个参数中可用的空间大小。与 `scanf` 不同，函数 `scanstring` 应防止其字符串参数溢出。

- 2. 编写一个批处理程序，一次读取并回显输入数据的一个字符，直到遇到 EOF，然后打印类似下面的摘要：

  处理的 14 行文本包含 20 个大写字母、607 个小写字母和 32 个标点符号。

## 8.7 字符串与数字的相互转换

计算机程序中最常见的操作之一，是将类似 “3.14159” 的字符串转换为其表示的 double 类型数值，以及将类似 –36 的数字从计算机内存中的内部表示转换为三字符字符串 “–36”，即我们通常看到的这个数字的形式。库函数 scanf 和 printf 正在不断执行此类转换。表 8.4 和 8.5 回顾了我们在前面章节中用于指导转换过程的一些格式字符串占位符。被扫描的字符以彩色显示。表 8.5 还介绍了一些新的占位符。表 8.5 中的最后一个示例展示了最大字段宽度的用法。%3.3s 占位符表示使用最小字段宽度 3（3.3）和最大字段宽度 3（3.3）输出字符串。结果，只打印字符串的前三个字符。

| 声明 | 语句 | 数据（# 表示空格） | 存储的值 |
| :--- | :--- | :--- | :--- |
| char t | scanf("%c", &t); | \g<br>\n<br>A | \n<br>\n<br>A<br>A |
| int n | scanf("%d", &n); | 32<br>-8.6<br>+19 | 32<br>-8<br>19 |
| double x | scanf("%lf", &x); | 43.32<br>-8<br>1.76e-38 | 4.32<br>-8.0<br>.00176 |
| char str[10] | scanf("%s", str); | hello\\n<br>overlengthy | hello\\0<br>overlengthy\\0<br>(超过 str 的长度) |

| 值 | 占位符 | 输出（ll 表示空格） |
|---|---|---|
| 'a' | %c | a |
| | %3c | ll a |
| | %-3c | a ll |
| -10 | %d | -10 |
| | %2d | -10 |
| | %4d | ll-10 |
| | %-5d | -10 ll |
| 49.76 | %.3f | 49.760 |
| | %.1f | 49.8 |
| | %10.2f | ll49.76 |
| | %10.3e | ll4.976e+01 |
| "fantastic" | %s | fantastic |
| | %6s | fantastic |
| | %12s | lllfantastic |
| | %-12s | fantasticlll |
| | %3.3s | fan |

函数 `printf` 和 `scanf` 是如此强大的字符串操作工具，以至于我们有时希望直接控制它们所作用的字符串。stdio 库通过名为 `sprintf` 和 `sscanf` 的类似函数为我们提供了这种能力。`sprintf` 函数将字符串作为其第一个参数，需要为该字符串提供空间。考虑对 `sprintf` 的以下调用；假设 `s` 已声明为 `char s[100]`，且 `int` 类型变量 `mon`、`day` 和 `year` 的值如下所示。

```
mon   day   year
 8    23   1914

sprintf(s, "%d/%d/%d", mon, day, year);
```

函数 `sprintf` 就像 `printf` 一样，将值替换为占位符，但它不打印结果，而是将结果存储在由其初始参数访问的字符数组中。就像带有 `%s` 占位符的函数 `scanf` 和函数 `gets` 一样，函数 `sprintf` 存在溢出其目标字符串的风险。

![](img/e2e5ec857f54673e4aa2136a3f11f564_513_0.png)

函数 `sscanf` 的工作方式与 `scanf` 完全相同，只是它不从标准输入设备为其输出参数获取数据值，而是从作为其第一个参数的字符串中获取数据。例如，下面的图示展示了

```
sscanf( " 85 96.2 hello", "%d%lf%s", &num, &val, word);
```

如何从第一个字符串中存储值。

| num | val | word |
| --- | --- | --- |
| 85 | 96.2 | hello\0 |

## 示例 8.10

由于 `sscanf` 可用，我们可以选择将整行数据作为输入，在尝试将行中的值转换并存储到内存之前，先验证其是否符合预期格式。例如，如果预期一行数据包含两个非负整数，然后是最多 15 个字符的字符串，可以编写一个验证函数，该函数将整行数据作为输入参数，并逐个字符检查该行。验证例程会查找可选的空白字符，后跟一组数字、更多空白、另一组数字、更多空白，然后是最多 15 个非空白字符。如果验证函数发现错误，它可以打印一条消息并返回检测到错误的字符位置。否则，它可以返回一个负值。图 8.17 显示了一个程序段，该段假设存在这样的验证函数，以及图 8.15 中定义的 `scanline` 函数。

在下一个示例中，我们将 `sprintf/sscanf` 的功能与直接访问数组元素的能力相结合，以生成用于将一种日期表示形式转换为另一种形式的便捷函数。

## 示例 8.11

将日期从包含月份名称的表示形式转换为三个数字的列表（12 January 1941 -> 1 12 1941）以及逆转换在日常生活中非常常见。图 8.18 中的程序展示了两种转换的函数以及一个用于测试它们的驱动程序。指向字符串的指针数组对于存储此类转换所需的常量非常有用。请注意

## 图 8.17 在存储数据值之前验证输入行的程序段

```
char data_line[STRSIZ], str[STRSIZ];
int n1, n2, error_mark, i;
scanline(data_line, STRSIZ);
error_mark = validate(data_line);
if (error_mark < 0) {
/* Stores in memory values from correct data line */
sscanf(data_line, "%d%d%s", &n1, &n2, str);
} else {
/* Displays line and marks spot where error detected */
printf("\n%s\n", data_line);
for (i = 0; i < error_mark; ++i)
putchar(' ');
putchar('/');
}
```

我们可以通过使用不同的数组初始化，仅将日期字符串的表示形式更改为使用缩写（12 JAN 1941）或不同的语言（12 janvier 1941）。从包含月份名称的字符串转换为一组三个数字，涉及对月份名称列表进行搜索，使用的函数是我们在第 7 章中开发的数值线性搜索函数的字符串改编版。

## 图 8.18 转换日期表示形式的函数

```
/*
* Functions to change the representation of a date from a string containing
* day, month name and year to three integers (month day year) and vice versa
*/
#include <stdio.h>
#include <string.h>
#define STRSIZ 40
char *nums_to_string_date(char *date_string, int month, int day,
int year, const char *month_names[]);
```

## 图 8.18（续）

```
int search(const char *arr[], const char *target, int n);
void string_date_to_nums(const char *date_string, int *monthp,
     int *dayp, int *yearp, const char *month_names[]);

/* Tests date conversion functions */
int
main(void)
{
     char *month_names[12] = {"January", "February", "March", "April", "May",
          "June", "July", "August", "September", "October",
          "November", "December"};
     int m, y, mon, day, year;
     char date_string[STRSIZ];
     for (y = 1993; y < 2010; y += 10)
          for (m = 1; m <= 12; ++m) {
               printf("%s", nums_to_string_date(date_string,
                    m, 15, y, month_names));
               string_date_to_nums(date_string, &mon, &day, &year, month_names);
               printf(" = %d/%d/%d\n", mon, day, year);
          }

     return (0);
}

/*
 * Takes integers representing a month, day and year and produces a
 * string representation of the same date.
 */
char *
nums_to_string_date(char *date_string,
     int month,
     int day,
     int year,
     const char *month_names[])
{
     sprintf(date_string, "%d %s %d", day, month_names[month - 1], year);
     return (date_string);
}
```

