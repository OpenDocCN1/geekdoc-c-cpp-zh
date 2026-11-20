

```c
scanf("%s", str);
j = 2;
sum = 0;
for (i = 8; i >= 0; i--)
{
    sum = sum + (str[i] - '0') * j;
    j++;
}
for (i = 0; i <= 9; i++)
{
    if ((sum + i) % 11 == 0)
        break;
}
if (i == str[9] - '0')
    printf("ISBN Number is verified & found to be correct\n");
else
    printf("Checksum error in ISBN Number\n");
return 0;
}
```

(c) 信用卡号通常是一个16位数字。有效的信用卡号将满足下面解释的规则，以下面这个虚拟信用卡号为例—4567 1234 5678 9129。从最右边一位的前一位数字开始，每隔一位数字乘以2。

4 5 6 7 1 2 3 4 5 6 7 8 9 1 2 9

8 12 2 6 10 14 18 4

然后从任何大于10的数中减去9。这样我们得到：8 3 2 6 1 5 9 4

将它们全部相加得到38。

将所有其他数字相加得到42。

38和42的和是80。因为80能被10整除，所以信用卡号是有效的。

编写一个程序，接收一个信用卡号，并使用上述规则检查该信用卡号是否有效。

Program:

> /* 验证信用卡号的正确性 */

```c
#include <stdio.h>

#include <string.h>

int main()
{
int len, i, sum, digit, multiple;
char str[20];
printf ("Enter the Credit Card number:");
scanf ("%s", str);
len = strlen (str);
sum = 0;
for (i = 15; i >= 0; i--)
{
digit = str[i] - '0';
if (i % 2 == 0)
{
multiple = digit * 2;
digit = multiple < 10 ? multiple : multiple - 9;
}
sum += digit;
}

printf ("%d\n", sum);
if (sum % 10 == 0)
printf ("Valid credit card number\n");
else
printf ("Invalid credit card number\n");
return 0;
}
```

## 第十六章

### 处理多个字符串

### [A] 回答以下问题：

- (a) 以下字符串指针数组在内存中将占用多少字节？如果将相同的字符串存储在二维字符数组中，将需要多少字节？

```c
char *mess[] = {
"Hammer and tongs",
"Tooth and nail",
"Spit and polish",
"You and C"
};
```

答案：

- 使用指针数组存储字符串占用58字节

- 使用二维数组存储字符串占用68字节

- (b) 编写一个程序，从句子中删除所有元音。假设句子长度不超过80个字符。

Program:

```c
/* Delete all vowels from a sentence */
#include <stdio.h>
int main()
{
char str[80], str1[80];
char *s, *p;
printf("\nEnter a sentence of max 80 characters:\n");
gets(str);
s = str;
p = str1;
while (*s)
{
if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u')
s++;
else
if (*s == 'A' || *s == 'E' || *s == 'I' || *s == 'O' || *s == 'U')
s++;
else
*p++ = s++;
}
*p = '\0';
printf("\n\nSentence after removing all vowels is:\n");
puts(str1);
return 0;
}
```

- (c) 编写一个程序，读取一行并从中删除所有单词 'the' 的出现。

Program:

```c
/* Delete all occurrences of "the" from a sentence */
#include <stdio.h>
int main()
{
char str[80], str2[80];
char *s, *q, *p;
int i;
printf ("\nEnter a sentence not more than 80 chars long:\n");
gets (str);
s = str; /* Base address of the string */
p = str2; /* Base address of new string */
while (*s)
{
q = s;
if (*s == 't' || *s == 'T')
{
s++;
if (*s == 'h')
{
s++;
if (*s == 'e')
;
else
{
for (i = 0; i <= 2; i++)
*p++ = *q++;
}
}
else
{
*p++ = *q++; s--;
}
}
else
*p++ = *s;
s++;
}
*p = '\0';
printf("\nSentence after deleting all occurrences of 'the' is:\n");
puts(str2);
return 0;
}
```

- (d) 编写一个程序，接收一组个人姓名，并将除姓氏外的名、中间名和其他名称缩写为首字母。

Program:

```c
/* Convert a full name into initials & last name */
#include <stdio.h>
#include <string.h>
int main()
{
char str1[30], str2[30], target[30];
char lastname[20]; char *p, *token;
int count, i, j;

printf ("\nEnter name, middle name and surname:\n");
gets (str1);
strcpy (str2, str1);
count = 0;
token = strtok (str1, " ");
while (token != NULL)
{
count++;
token = strtok (NULL, " ");
}
j = 0;
i = 0;
p = strtok (str2, " ");
while (p != NULL)
{
if (i == count - 1)
{
strcpy (lastname, p);
target[j] = '\0';
}
else
{
target[j] = *p;
j++;
target[j] = ' ';
j++;
}
i++;
p = strtok (NULL, " ");
}
strcat (target, lastname);
printf ("%s\n", target);
return 0;
}
```

- (e) 编写一个程序，统计文本行中任何两个连续元音出现的次数。例如，在句子

> "请阅读此申请并给我报酬"

这样的出现有 ea、ea、ui。

Program:

```c
/* Check for 2 vowels in succession */

#include <stdio.h>
int main()
{
char str[80];
int count = 0;
char *s = str;
printf ("\nEnter the string:\n");
gets (str);
while (*s)
{

if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u')
{

s++;
if ( *s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u') count ++;
}
s++;
}
printf( "No. of occurrences: %d\n", count);
return 0;
}
```

- (f) 编写一个程序，接收一个整数（长度不超过九位数），并以单词形式打印出该数字。例如，如果输入的数字是12342，则输出应为 Twelve Thousand Three Hundred Forty Two。

Program:
/* 将数字转换为单词 */

```c
#include<stdio.h>
void convert (long, char []);
char *one[] = {
 "", "One", "Two", "Three", "Four", "Five",
 "Six", "Seven", "Eight", "Nine", "Ten",
 "Eleven", "Twelve", "Thirteen", "Fourteen",
 "Fifteen", "Sixteen", "Seventeen", "Eighteen",
 "Nineteen"
};
char *ten[] = {
 "", "", "Twenty", "Thirty", "Forty", "Fifty",
 "Sixty", "Seventy", "Eighty", "Ninety"
};
int main()
{
long num;
printf("\nEnter any Number (max 9 digits):");
scanf("%ld",&num);
if (num <= 0)
printf("No negative numbers please...\n");
else
{
convert ((num / 1000000),"Crore");
convert (((num / 10000) % 100),"Lakh");
convert (((num / 1000) % 100),"Thousand");
convert (((num / 100) % 10),"Hundred");
convert ((num % 100),"");
}
}

void convert (long n, char *s)
{
if (n > 19)
printf ("%s %s",ten[n / 10],one[n % 10]);
else
printf ("%s",one[n]);
if (n)
printf ("%s", s);
}
```

## 第十七章

### 结构体

### [A] 回答以下问题：

(a) 给定语句，
maruti.engine.bolts = 25;
以下哪项是正确的？

- (1) 结构体 bolts 嵌套在结构体 engine 中
- (2) 结构体 engine 嵌套在结构体 maruti 中
- (3) 结构体 maruti 嵌套在结构体 engine 中
- (4) 结构体 maruti 嵌套在结构体 bolts 中

答案：
(1) 结构体 bolts 嵌套在结构体 engine 中

(b) struct time
{
int hours; int minutes; int seconds;
} t;
struct time *pt;
pt = &t;

参照上述声明，以下哪项正确引用 seconds：

- (1) pt.seconds
- (2) (*pt).seconds
- (3) time.seconds
- (4) pt -> seconds

答案：
(2) (*pt).seconds, (4) pt -> seconds

### [B] 尝试以下问题：

(a) 创建一个名为 student 的结构体，可包含以下数据：
学号、姓名、系所、课程、入学年份

假设学院中不超过450名学生。

- (1) 编写一个函数，打印在特定年份入学的所有学生的姓名。
- (2) 编写一个函数，打印函数接收到学号的学生数据。

Program:

```c
/* create structure to hold student data */
#include <stdio.h>
struct stud
{
int r_n; /* Roll Number */
char name[20]; /* Name */
char dep[15]; /* Department */
char course[10]; /* Course */
int yoj; /* Year Of Joining */
};
struct stud s[450]; /* array of structure */
void setstudentdata();
void display();
void nameaccyear (int);
void dataaccrollno (int);
int main()
{
int i, r;
int y;
printf ("\nEnter the data for each Student:\n");
/* Initialize the values for the students structure */
setstudentdata();

/* Display all the elements of the student structure */
display();

/* Search data on year of Joining */
printf ("\nEnter the Year of Joining of the Student");
scanf ("%d", &y);
nameaccyear (y);

/* Search data based on roll number */
printf ("\nEnter the Roll Number of the Student");
scanf ("%d", &r);
dataaccrollno (r); /* roll number passed to function */
return 0;
}

void setstudentdata() /* Enter student data */
{
int i;
for (i = 0; i < 450; i++)
{
fflush (stdin); /* Flush the input buffer */
printf ("\nEnter the Roll Number of the student\n");
scanf ("%d", &s[i].r_n);
fflush (stdin);
printf ("Enter the name of the student\n");
scanf ("%s", s[i].name);
fflush (stdin);
printf ("Enter the name of the Department\n");
scanf ("%s", s[i].dep);
```

