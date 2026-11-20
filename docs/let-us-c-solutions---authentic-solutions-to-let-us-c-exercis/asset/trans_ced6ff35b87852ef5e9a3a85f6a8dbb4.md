

## 组织起来！学习 C！！

```c
#include <stdio.h>
int main()
{
    char s[] = "Borrowers of books spoil the symmetry of shelves";
    int i = 0;
    while (s[i] != 0)
    {
        printf("%c %c%c\n", s[i], *(s + i));
        printf("%c %c%c\n", i[s], *(i + s));
        i++;
    }
    return 0;
}
```

输出：
```
B B
B B
o o
o o
r r
r r
......
......
s s
s s
```

```c
#include <stdio.h>
int main()
{
    char str1[] = { 'H', 'e', 'l', 'l', 'o', '\0', 0 };
    char str2[] = "Hello";
    printf("%s\n%s", str1);
    printf("%s\n", str2);
    return 0;
}
```

输出：
Hello
Hello

### (e)
```c
#include <stdio.h>
int main()
{
    printf(5 + "Good Morning ");
    printf("%c\n", "abcdefgh"[4]);
    return 0;
}
```

输出：
Morning e

### (f)
```c
#include <stdio.h>
int main()
{
    printf("%d %d %d\n", sizeof('3'), sizeof("3"), sizeof(3));
    return 0;
}
```

输出：
4 2 4

## [B] 填空：

- (a) "A" 是字符串，而 'A' 是字符。
- (b) 字符串由空字符终止，空字符写作 \0。
- (c) 数组 char name[10] 最多可包含 9 个字符。
- (d) 数组元素始终存储在连续的内存位置。

## [C] 尝试以下问题：

### (a) 如果将字符串 "Alice in wonder land" 输入到以下 scanf() 语句中，数组 str1、str2、str3 和 str4 的内容将是什么？

```c
char str1[20], str2[20], str3[20], str4[20];
scanf("%s%s%s%s", str1, str2, str3, str4);
```

答案：
str1 - Alice
str2 - in
str3 - wonder
str4 - land

### (b) 要唯一标识一本书，使用 10 位 ISBN 号码。ISBN 中最右边的数字是校验位。该数字由其他 9 位数字确定，条件是 d1 + 2d2 + 3d3 + ... + 10d10 必须是 11 的倍数（其中 di 表示从右数第 i 位数字）。校验位 d1 可以是 0 到 10 之间的任何值：ISBN 约定是使用值 X 表示 10。编写一个程序，接收一个 10 位整数，计算校验和，并报告 ISBN 号码是否正确。

程序：

```c
/* Check correctness of ISBN number */
#include <stdio.h>
#include <string.h>
int main()
{
    char str[11];
    int i, j, sum;
    printf("Enter 10 digit ISBN number: ");
    scanf("%s", str);
    j = 2;
    sum = 0;
    for (i = 8; i >= 0; i--)
    {
        sum = sum + (str[i] - '0') * j;
        j++;
    }
    for (i = 0; i < 9; i++)
    {
        if ((sum + i) % 11 == 0)
            break;
    }
    if (i == str[9] - '0')
        printf(" ISBN Number is verified & found to be correct\n");
    else
        printf(" Checksum error in ISBN Number\n");
    return 0;
}
```

### (c) 信用卡号码通常是一个 16 位数字。有效的信用卡号码将满足下面借助虚拟信用卡号码 -4567 1234 5678 9129 解释的规则。从最右边 -1 位数字开始，将每隔一个数字乘以 2。

4 5 6 7   1 2 3 4   5 6 7 8   9 1 2 9

8 12   2   6   10   14   18   4

然后从大于 10 的数字中减去 9。因此，我们得到：

8 3 2 6 1 5 9 4

将它们全部相加得到 38。

将所有其他数字相加得到 42。

38 和 42 的和是 80。由于 80 可以被 10 整除，信用卡号码有效。

编写一个程序，接收一个信用卡号码，并使用上述规则检查信用卡号码是否有效。

程序：

```c
/* Verify correctness of Credit Card Number */
#include <stdio.h>
#include <string.h>
int main()
{
    int len, i, sum, digit, multiple;
    char str[20];
    printf(" Enter the Credit Card number: ");
    scanf("%s", str);
    len = strlen(str);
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
    printf("%d\n", sum);

    if (sum % 10 == 0)
        printf("Valid credit card number\n");
    else
        printf("Invalid credit card number\n");
    return 0;
}
```

## 第十六章

### 处理多个字符串

### [A] 回答以下问题：

### (a) 以下指向字符串的指针数组在内存中将占用多少字节？在二维字符数组中存储相同字符串需要多少字节？

```c
char *mess[] = {
    "Hammer and tongs",
    "Tooth and nail",
    "Spit and polish",
    "You and C"
};
```

答案：

使用指针数组存储字符串需要 58 字节
使用二维数组存储字符串需要 68 字节

### (b) 编写一个程序，从句子中删除所有元音。假设句子长度不超过 80 个字符。

程序：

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
            *p++ = *s++;
    }
    *p = '\0';
    printf("\n\nSentence after removing all vowels is:\n");
    puts(str1);
    return 0;
}
```

### (c) 编写一个程序，读取一行并从中删除所有单词 "the" 的出现。

程序：

```c
/* Delete all occurrences of "the" from a sentence */
#include <stdio.h>
int main()
{
    char str[80], str2[80];
    char *s, *q, *p;
    int i;
    printf("\nEnter a sentence not more than 80 chars long:\n");
    gets(str);
    s = str; /* Base address of the string */
    p = str2; /* Base address of new string */
    while (*s)
    {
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
                *p++ = *q++;
                s--;
            }
        }
        else
        {
            *p++ = *s;
            s++;
        }
    }
    *p = '\0';
    printf("\nSentence after deleting all occurrences of 'the' is:\n");
    puts(str2);
    return 0;
}
```

### (d) 编写一个程序，存储一组个人姓名，并将除姓氏外的名、中间名和其他名称缩写为首字母。

程序：

```c
/* Convert a full name into initials & last name */
#include <stdio.h>
#include <string.h>
int main()
{
    char str1[30], str2[30], target[30];
    char lastname[20];
    char *p, *token;
    int count, i, j;
    printf("\nEnter name, middle name and surname:\n");
    gets(str1);
    strcpy(str2, str1);
    count = 0;
    token = strtok(str1, " ");
    while (token != NULL)
    {
        count++;
        token = strtok(NULL, " ");
    }

    j = 0;
    i = 0;
    p = strtok(str2, " ");
    while (p != NULL)
    {
        if (i == count - 1)
        {
            strcpy(lastname, p);
            target[j] = '\0';
        }
        else
        {
            target[j] = *p;
            j++;
            target[j] = '.';
            j++;
        }
        i++;
        p = strtok(NULL, " ");
    }
    strcat(target, lastname);
    printf("%s\n", target);
    return 0;
}
```

### (e) 编写一个程序，统计文本行中任何两个连续元音出现的次数。例如，在句子
“Please read this application and give me gratuity”

中，此类出现为 ea、ea、ui。

程序：

```c
/* Check for 2 vowels in succession */
#include <stdio.h>
int main()
{
    char str[80];
    int count = 0;
    char *s = str;

    printf("\nEnter the string:\n");
    gets(str);
    while (*s)
    {
        if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u')
        {
            s++;
            if (*s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' ||
                *s == 'u')
                count++;
        }
        s++;
    }
    printf("No. of occurrences: %d\n", count);
    return 0;
}
```

### (f) 编写一个程序，接收一个整数（长度小于或等于九位数），并以单词形式打印出该数字。例如，如果输入的数字是 12342，则输出应为 Twelve Thousand Three Hundred Forty Two。

程序：

```c
/* Convert number to words */
#include <stdio.h>
void convert(long, char[]);
char *one[] = {
    "", "One", "Two", "Three", "Four", "Five",
```

