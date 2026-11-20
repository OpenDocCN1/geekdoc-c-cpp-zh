

{
int chkdt;
struct date d1, d2;
/* input the dates to be compared */
printf("\nEnter the dates to be compared:");
chkdt = check_date (&d1);
if (chkdt == 0)
exit (0);
fflush (stdin);
chkdt = check_date (&d2);
if (chkdt == 0)
exit (0);
/*Compare the two structures*/
if ((d1.day == d2.day) && (d1.month == d2.month) && (d1.year == d2.year))
printf ("\nDates are Equal");
else
printf ("\nDates are Unequal");
return 0;
}
/* Function to check the date entered */
int check_date (struct date *dt)
{
printf ("\nEnter date (dd):");
scanf ("%d", &dt -> day);
printf ("\nEnter month (mm):");
scanf ("%d", &dt -> month);
printf ("\nEnter year (yyyy):");
scanf ("%d", &dt -> year);
if ((dt -> day > 31 || dt -> day < 0) ||
(dt -> month > 12 || dt -> month < 0) ||
(dt -> year > 9999 || dt -> year < 1000))
{
printf ("\nImproper date entered");
return (0);
}
else
return (1);
}

## 第十八章

### 控制台输入/输出

### [A] 以下程序的输出将是什么：

- (a) #include <stdio.h>

#include <ctype.h>

```c
int main()
{
char ch;
ch = getchar();
if (islower (ch))
putchar (toupper (ch));
else
putchar (tolower (ch));
return 0;
}
```

输入   输出：
a       A
Z       z

- (b) #include <stdio.h>

```c
int main()
{
int i = 2;
float f = 2.5367;
char str[] = "Life is like that";
printf("%4d\t%3.3f%s\n", i, f, str);
return 0;
}
```

输出：
2 2.537 Life is like that

- (c) #include <stdio.h>

```c
int main()
{
printf ("More often than \b\b not \rthe person who \b wins is the one who thinks he can!\n");
return 0;
}
```

输出：
the person who wins is the one who thinks he can!

- (d) #include <conio.h>

char p[] = "The sixth sick sheikh's sixth ship is sick";

```c
int main()
{
int i = 0;
while (p[i] != '\0')
{
putchar (p[i]);
i++;
}
return 0;
}
```

输出：

The sixth sick sheikh's sixth ship is sick

### [B] 指出以下程序中的错误（如果有）：

- (a) #include <stdio.h>

```c
int main()
{
int i;
char a[] = "Hello";
while (a != '\0')
{
printf ("%c", *a);
a++;
}
return 0;
}
```

错误。需要左值。后缀递增运算符不能用于数组名。

- (b) #include <stdio.h>

```c
int main()
{
    double dval;
    scanf( "%f", &dval);
    printf( "Double Value = %lf\n", dval);
    return 0;
}
```

无错误。但是 scanf() 中用于 double 的格式说明符应为 lf 而非 f 。

- (c) #include <stdio.h>

```c
int main()
{
    int ival;
    scanf( "%d\n", &n);
    printf( "Integer Value = %d\n", ival);
    return 0;
}
```

错误。未定义的符号 n 。

- (d) #include <stdio.h>

```c
int main()
{
    int dd, mm, yy;
    printf( "Enter day, month and year\n");
    scanf( "%d%*c%d%*c%d", &dd, &mm, &yy);
    printf( "The date is: %d - %d - %d\n", dd, mm, yy);
    return 0;
}
```

无错误。星号（*）充当抑制字符。在 scanf() 中给出 * 会跳过将下一个扫描值赋给指定地址。

- (e) #include <stdio.h>

```c
int main()
{
char text;

scanf ("%4d\t%2.2f\n%s", text);

printf ("%s\n", text);

return 0;
}
```

错误。text 必须是 char *。

- (f) #include <stdio.h>

```c
int main()
{

char buffer[50];

int no = 97;

double val = 2.34174;

char name[10] = "Shweta";

sprintf (buffer, "%%d %lf %s", no, val, name);

printf ("%s\n", buffer);

sscanf (buffer, "%4d %2.2lf %s", &no, &val, name);

printf ("%s\n", buffer);

printf ("%d %lf %s\n", no, val, name);

return 0;

}
```

无错误。

### [C] 回答以下问题：

- (a) 要将字符串 "We have got the guts, you get the glory!!" 接收到数组 char str[100] 中，应使用以下哪个函数？

- 1. scanf ("%s", str);
- 2. gets (str);
- 3. getche (str);
- 4. fgetchar (str);

答案：

- 1. gets()

- (b) 如果要通过键盘输入一个整数，应使用哪个函数？

- 1. scanf()
- 2. gets()
- 3. getche()
- 4. getchar()

答案：

- 1. scanf()

- (c) printf() 函数的格式字符串可以包含以下哪些内容：

- 1. 字符、格式说明和转义序列
- 2. 字符、整数和浮点数
- 3. 字符串、整数和转义序列
- 4. 反引号、百分号和反斜杠字符

答案：

- 1. 字符、转换说明和转义序列

- (d) printf() 函数中字段宽度说明符的目的是：

- 1. 控制程序清单的页边距
- 2. 指定数字的最大值
- 3. 控制打印数字所用字体的大小
- 4. 指定打印数字将使用多少列

答案：

- 1. 指定打印数字将使用多少列

- (e) 如果要正确对齐显示以下输出，应使用哪些格式说明符？

| 书名 | 作者 | 价格 |
|---|---|---|
| Discovery of India | Jawaharlal Nehru | 425.50 |
| My Experiments with Truth | Mahatma Gandhi | 375.50 |
| Sunny Days | Sunil Gavaskar | 95.50 |
| One More Over | Erapalli Prasanna | 85.00 |

程序：

```c
#include <stdio.h>

int main()
{
printf("%-30s%-20s%-10.2f\n","Discovery of India","Jawaharlal Nehru",425.50);
printf("%-30s%-20s%-10.2f\n","My Experiments with Truth","Mahatma Gandhi",375.50);
printf("%-30s%-20s%-10.2f\n","Sunny Days","Sunil Gavaskar",95.50);
printf("%-30s%-20s%-10.2f\n","One More Over","Erapalli Prasanna",85.00);
return 0;
}
```

## 第十九章

### 文件输入/输出

### [A] 回答以下问题：

- (a) FILE 结构在哪个文件中定义？

答案：

stdio.h

- (b) 如果文件包含行 "I am a boy\r\n"，则使用 fgets() 将此行读入数组 str[] 时，str[] 将包含什么？

答案：

I am a boy\r\n\0

- (c) 判断正误：

- 1. 高级文件 I/O 函数的缺点是程序员必须管理文件缓冲区。

答案：错误

- 1. 如果以读取方式打开文件，则文件必须存在。

答案：正确

- 1. 如果以写入方式打开的文件已存在，其内容将被覆盖。

答案：正确

- 1. 以追加模式打开文件时，文件必须存在。

答案：错误

- (d) 以读取方式打开文件时，执行以下哪些活动：

- 1. 磁盘上将搜索文件是否存在。
- 2. 文件将被载入内存。
- 3. 设置一个指针，指向文件中的第一个字符。
- 4. 以上全部。

答案：

- 1. 以上全部

- (e) 是否有必要以文本模式创建的文件在后续操作中始终以文本模式打开？

答案：

是

### [B] 尝试回答以下问题：

- (a) 假设一个文件包含学生记录，每条记录包含学生的姓名和年龄。编写一个程序来读取这些记录并按姓名排序后显示。

程序：

```c
#include <stdio.h>
#include <string.h>
int main()
{
FILE *fp;
struct stud
{
char name[40];
int age;
};
struct stud s, stud[10], temp;
int n, j, k, ii;
fp = fopen ("STUDENT.DAT", "rb");
n = 0;
while (fread (&s, sizeof (s), 1, fp) == 1)
{
stud[n] = s;
n++;
}
for (j = 0; j < n - 1; j++)
{
for (k = j + 1; k < n; k++)
{
if (strcmp (stud[j].name, stud[k].name) > 0)
{
temp = stud[j];
stud[j] = stud[k];
stud[k] = temp;
}
}
}
}
fclose (fp);
for (j = 0; j < n; j++)
printf ("Name: %s age: %d\n", stud[j].name, stud[j].age);
return 0;
}
```

- (b) 编写一个程序，将一个文件的内容复制到另一个文件。在此过程中，将所有小写字符替换为其对应的大写字符。

程序：

```c
/* Program to copy one text file to another and replace all lower case characters to upper case */

#include <stdio.h>

#include <stdlib.h>

#include <ctype.h> /* for prototypes of islower(),
toupper() */

int main()
{

FILE *fs, *ft;

char ch;

char source[67], target[67];

puts ("Enter source file name:");

gets (source);

puts ("Enter target file name.");

gets (target);

fs = fopen (source, "r");
```

