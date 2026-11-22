

| 函数用途 | 输出参数类型 | 输入参数类型 | 定义位置 |
| :--- | :--- | :--- | :--- |
| `strcpy` 将一个字符串的 n 个字符复制到另一个字符串中。 | `char *` (字符串结果) | `const char *` (源字符串) `int` | `string` |
| `strcat` 将一个字符串连接到另一个字符串的末尾。 | `char *` (输入/输出参数 — 第一个字符串和字符串结果) | `const char *` (第二个源字符串) | `string` |
| `strlen` 查找其参数的长度，计算空字符之前的字母数。 | `none` | `const char *` (源字符串) | `string` |
| `strncat` 通过从第二个参数添加最多 n 个字符到第一个参数的末尾来连接两个参数。 | `char *` (输入/输出参数 — 第一个源字符串和字符串结果) | `const char *` (第二个源字符串) `int` (从第二个字符串复制的最大字符数) | `string` |
| `scanf` 将一行输入作为字符串读取，将尽可能多的内容存储到其输出参数中，并丢弃其余部分。 | `char *` (字符串结果) | `int` (结果字符串中可用的空间) | `user` |
| `strcmp` 比较参数，如果第一个小于第二个则返回负整数，如果相等则返回零，否则返回正整数。 | `none` | `const char *` (两个输入字符串) | `string` |

- 2. a、b、e 的结果不同。
- 3. 参数: s2; 指针: s1
- 4. 对 `scanf` 的调用可能读取了一个太长而无法放入 `s2` 的字符串，多余的字符可能会覆盖分配给 `s1` 的内存。
- 5. `char str[6]`。最长的值（"March"）有五个字符，还需要一个字符用于空字符。
- 6. "\m"
- 7. 连接
- 8. `strcpy(s1, &s2[3]);`
- 9. 
  ```
  gets(line);
  for (i = 0; i < strlen(line); ++i)
  if (isupper(line[i]))
  putchar(line[i]);
  ```

- 10. C 程序
- 11. C 语言程序设计
- 12. 程序

## 复习题

确定问题 1–4 中语句的效果时，请参考这些声明。

```c
char s5[5], s10[10], s20[20];
char aday[7] = "Sunday";
char another[9] = "Saturday";
```

- 1. strncpy(s5, another, 4); s5[4] = '\0';
- 2. strcpy(s10, aday[3]);
- 3. strlen(another);
- 4. strcpy(s20, aday); strcat(s20, another);

- 5. 编写一个函数，用空格将可变长度字符串填充到其最大尺寸。例如，如果 s10 是一个当前保存字符串 "screen" 的十字符数组，blank_pad 将添加三个空格（其中一个会覆盖空字符），并用空字符结束字符串。确保您的函数在不需要空格填充时也能正常工作。

- 6. 编写一个函数，返回其字符串参数的副本，其中指定字母的首次出现转换为大写。

- 7. 编写函数 isvowel 和 isconsonant，如果它们的类型参数是元音（或辅音）的字符代码，则返回 true。提示：在 isvowel 中使用 switch 语句。

- 8. 下列哪一项仅在字符数组 a 的字符串值在字符数组 b 的字符串值之前时才会调用 istricky？
  - a. if (a > b)
     istricky();
  - b. if (strcmp(a, b) < 0)
     istricky();
  - c. if (a > b)
     istricky();
  - d. if (strcmp(a, b) > 0)
     istricky();

- 9. 此程序片段显示什么？

```c
char x[80] = "Divide";
char y[80] = "Question";
printf("%s%s\n", x, y);
strcpy(x, y);
```

a. Divide Question
b. DivideQuestion
c. Divide Divide
d. Question Question

- 10. 此程序片段显示什么？

```c
char x[80] = "Divide";
char y[80] = "Question";
printf("%s%s\n", x, y);
strcpy(x, y);
printf("%s %s\n", x, y);
int n = strlen(x);
if (strcmp(x, y) == 0)
    printf("STRLEN = %d\n", n);
```

## 编程项目

- 1. 编写一个程序，从数据文件中加载在美国登陆的飓风列表，包括其发生年份和风暴降级前影响的州。将每个飓风的数据放在文件的单独一行上。允许用户选择按发生年份或名称对飓风进行排序。按所选顺序显示数据，第一列为年份，第二列为飓风名称，第三列为受影响的州。确保设计排序函数，使年份列表和受影响州列表与飓风名称保持平行。允许最多 30 个飓风，但使用常量宏表示此数字，以便将来轻松扩展数据库。按年份排序的示例输出：

按发生年份排列的美国飓风

| 年份 | 名称 | 州 |
| :--- | :--- | :--- |
| 1960 | Donna | FL, NC |
| 1969 | Camille | MS |
| 1972 | Agnes | FL ... |

## 国家飓风中心 1960-2012 年飓风数据

| 年份 | 名称 | 地点 | 年份 | 名称 | 地点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1960 | Donna | FL, NC | 2004 | Ivan | AL |
| 1969 | Camille | MS | 2004 | Jeanne | FL |
| 1972 | Agnes | FL | 2005 | Dennis | FL, AL |
| 1983 | Alicia | TX | 2005 | Katrina | FL, LA, MS |
| 1989 | Hugo | SC, NC | 2005 | Rita | TX, LA |
| 1992 | Andrew | FL, LA | 2005 | Wilma | FL |
| 1995 | Opal | FL, AL | 2008 | Ike | TX |
| 1999 | Floyd | NC | 2009 | Ida | MS |
| 2003 | Isabel | NC, VA | 2011 | Irene | NC, NJ, MA, VT |
| 2004 | Charley | FL, SC, NC | 2012 | Isaac | LA |
| 2004 | Frances | FL | | | |

- 2. 电阻器是一种电路器件，其两端之间设计有特定的电阻值。电阻值以欧姆（Ω）或千欧姆（kΩ）表示。电阻器通常用彩色带标记，这些彩色带对其电阻值进行编码，如图 8.23 所示。前两个带是数字，第三个带是十的幂乘数。下表显示了每个带颜色的含义。例如，如果第一个带是绿色，第二个带是黑色，第三个带是橙色，则电阻器的值为 50 × 10³ Ω 或 50 kΩ。表中的信息可以作为字符串数组存储在 C 程序中。

```c
char COLOR_CODES[10][7] = {"black", "brown", "red",
"orange", "yellow", "green", "blue", "violet", "gray",
"white"};
```

注意，“red”是 COLOR_CODES[2]，其数字值为 2，乘数值为 10²。一般来说，COLOR_CODES[n] 的数字值为 n，乘数值为 10ⁿ。

![](img/944e01ebbdc28f505e9d5f582696b394_536_0.png)

## 电阻器颜色代码*

| 颜色 | 作为数字的值 | 作为乘数的值 |
|---|---|---|
| 黑色 | 0 | 1 |
| 棕色 | 1 | 10 |
| 红色 | 2 | 10² |
| 橙色 | 3 | 10³ |
| 黄色 | 4 | 10⁴ |
| 绿色 | 5 | 10⁵ |
| 蓝色 | 6 | 10⁶ |
| 紫色 | 7 | 10⁷ |
| 灰色 | 8 | 10⁸ |
| 白色 | 9 | 10⁹ |

*改编自 Hugh D. Young 和 Roger A. Freedman 编辑的《Sears and Zemansky's University Physics》第 10 版（Boston: Addison-Wesley, 2000），第 507 页。

编写一个程序，提示输入第 1、第 2 和第 3 条带的颜色，然后以千欧姆显示电阻值。包含一个名为 search 的辅助函数，它接受三个参数——字符串列表、列表大小和目标字符串，并返回与目标匹配的列表元素的下标，如果目标不在列表中则返回 –1。以下是简短的示例运行：

```
Enter the colors of the resistor's three bands, beginning with
the band nearest the end. Type the colors in lowercase letters
only, NO CAPS.
Band 1 => green
Band 2 => black
Band 3 => yellow
Resistance value: 500 kilo-ohms
Do you want to decode another resistor?
=> y
Enter the colors of the resistor's three bands, beginning with
the band nearest the end. Type the colors in lowercase letters
only, NO CAPS.
Band 1 => violet
Band 2 => violet
Band 3 => gray
Invalid color: vilet
Do you want to decode another resistor?
=> n
```

- 3. 编写一个函数 fact_calc，它接受一个字符串输出参数和一个整数输入参数 n，并返回一个显示 n! 计算过程的字符串。例如，如果提供的 n 值为 6，则返回的字符串将是 "6! = 6 x 5 x 4 x 3 x 2 x 1 = 720"。编写一个程序，反复提示用户输入 0 到 9 之间的整数，调用 fact_calc 并将结果字符串输出到一个由适当大小的星号框包围的结果中。如果用户输入无效值，程序应显示错误消息并重新提示输入有效值。输入哨兵值 -1 应导致输入循环退出。示例运行：

```
Enter an integer between 0 and 9 or -1 to quit => 6
*********************************
* 6! = 6 x 5 x 4 x 3 x 2 x 1 = 720 *
*********************************
Enter an integer between 0 and 9 or -1 to quit => 12
Invalid entry
Enter an integer between 0 and 9 or -1 to quit => 0
*********
* 0! = 1 *
*********
Enter an integer between 0 and 9 or -1 to quit => -1
```

- 4. 编写一个 C 程序，反转输入数据，如下所示：

| 输入 | 输出 |
|---|---|
| 32023 | 32023 |
| teacher | rehcaet |

- 5. 编写一个程序，根据以下规则对动词进行变形并构成其过去式：
  - a. 如果动词以 "e" 结尾，添加 "d"。
  - b. 如果动词以 "ss" 或 "gh" 结尾，添加 "ed"。
  - c. 在所有其他情况下，告知用户该动词可能有不规则过去式。
  打印每个动词及其过去式。尝试以下数据：

smile discuss confess declare laugh run cough teach buy

- 6. 编写一个程序，将姓名（姓在前）和年龄列表存储在平行数组中，并将姓名按字母顺序排序，同时使年龄与正确的姓名保持对应。示例输出：

