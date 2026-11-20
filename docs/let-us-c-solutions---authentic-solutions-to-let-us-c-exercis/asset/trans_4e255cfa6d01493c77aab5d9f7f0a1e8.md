

```c
else if (bmi < 25)
    printf("BMI Category: Ideal\n");
else if (bmi < 30)
    printf("BMI Category: Overweight\n");
else if (bmi < 40)
    printf("BMI Category: Obese\n");
else
    printf("BMI Category: Morbidly Obese\n");
return 0;
}
```

## [E] 回答以下问题：

- (a) 使用条件运算符确定：

  - (1) 通过键盘输入的字符是否为小写字母。

### 程序：

```c
/* Determine character case using conditional operators */
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter character");
    scanf("%c", &ch);
    ch >= 97 && ch <= 122 ? printf("Character is lower case\n") : printf("Character is not lower case\n");
    return 0;
}
```

- (2) 通过键盘输入的字符是否为特殊符号。

### 程序：

```c
/* Determine whether a character is a special symbol */
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter character: ");
    scanf("%c", &ch);
    ((ch >= 0 && ch <= 47) || (ch >= 58 && ch <= 64) ||
    (ch >= 91 && ch <= 96) || (ch >= 123)) ?
    printf("Character entered is a special symbol\n") :
    printf("Character entered is not a special symbol\n");
    return 0;
}
```

- (b) 编写一个程序，使用条件运算符确定通过键盘输入的年份是否为闰年。

### 程序：

```c
/* Determine whether a year is leap or not */
#include <stdio.h>
int main()
{
    int year;
    printf("Enter Year: ");
    scanf("%d", &year);
    year % 100 == 0 ? year % 400 == 0 ? printf(" Leap Year\n")
    : printf("Not a Leap Year\n") : (year % 4 == 0 ?
    printf("Leap Year\n") : printf("Not A Leap Year\n"));
    return 0;
}
```

- (c) 编写一个程序，找出通过键盘输入的三个数中的最大数。使用条件运算符。

### 程序：

```c
/* Determine greatest of 3 numbers using conditional operators */
#include <stdio.h>
int main()
{
    int n1, n2, n3, great;
    printf("\nEnter three numbers: ");
    scanf("%d %d %d", &n1, &n2, &n3);
    great = n1 > n2 ? (n1 > n3 ? n1 : n3) : (n2 > n3 ? n2 : n3);
    printf("Greatest number is: %d\n", great);
    return 0;
}
```

- (d) 编写一个程序，接收以度为单位的角度值，并检查该角度正弦和余弦的平方和是否等于 1。

### 程序：

```c
/* Determine whether sum of squares of sine and cosine of an angle
is equal to 1 */
#include <stdio.h>
#include <math.h>
int main()
{
    int n1, n2, n3;
    float angle, sum;
    printf("\nEnter angle in degrees: ");
    scanf("%f", &angle);
    angle = angle * 3.14 / 180;
    sum = pow(sin(angle), 2) + pow(cos(angle), 2);
    if (sum == 1)
        printf("sum of squares of sin & cos is equal to 1\n");
    else
        printf("sum of squares of sin & cos is not equal to 1\n");
    return 0;
}
```

- (e) 使用条件运算符重写以下程序。

```c
#include <stdio.h>
int main()
{
    float sal;
    printf("Enter the salary");
    scanf("%f", &sal);
    if (sal > 25000 && sal <= 40000)
        printf("Manager\n");
    else
        if (sal >= 15000 && sal < 25000)
            printf("Accountant\n");
        else
            printf("Clerk\n");
    return 0;
}
```

### 程序：

```c
#include <stdio.h>
int main()
{
    float sal;
    printf("Enter the salary");
    scanf("%f", &sal);
    (sal >= 25000 && sal <= 40000 ? printf("Manager\n") :
    (sal >= 15000 && sal <= 25000 ? printf("Accountant\n") :
    printf("Clerk\n")));
    return 0;
}
```

## 循环控制指令

### [A] 以下程序的输出将是什么？

```c
#include <stdio.h>
int main()
{
    int i = 1;
    while (i <= 10) ;
    {
        printf("%d\n", i);
        i++;
    }
    return 0;
}
```

输出：

无输出。由于 while 末尾有分号，导致无限 while 循环。

```c
#include <stdio.h>
int main()
{
    int x = 4, y, z;
    y = -x;
    z = x--;
    printf("%d %d %d\n", x, y, z);
    return 0;
}
```

输出：

2 3 3

- (c)

```c
#include <stdio.h>
int main()
{
    int x = 4, y = 3, z;
    z = x-- - y;
    printf("%d %d %d\n", x, y, z);
    return 0;
}
```

输出：

3 3 1

- (d)

```c
#include <stdio.h>
int main()
{
    while ('a' < 'b')
        printf(" malayalam is a palindrome\n");
    return 0;
}
```

输出：

'malayalam is a palindrome' 将被无限打印。

- (e)

```c
#include <stdio.h>
int main()
{
    int i;
    while (i = 10)
    {
        printf("%d\n", i);
        i = i + 1;
    }
    return 0;
}
```

输出：

10 将被无限打印。

- (f)

```c
#include <stdio.h>
int main()
{
    float x = 1.1;
    while (x == 1.1)
    {
        printf("%f\n", x);
        x = x - 0.1;
    }
    return 0;
}
```

输出：

无输出。由于 **浮点型** 变量与 **双精度型** 常量进行比较，条件不会被满足。

### [B] 尝试回答以下问题：

- (a) 使用 **while** 循环编写一个程序，打印所有 ASCII 值及其对应的字符。ASCII 值范围从 0 到 255。

### 程序：

```c
/* Print ASCII values and their corresponding characters */
#include <stdio.h>
int main()
{
    int i = 0;
    while (i <= 255)
    {
        printf("%d %c\n", i, i);
        i++;
    }
    return 0;
}
```

- (b) 编写一个程序，打印 1 到 500 之间的所有阿姆斯壮数。如果一个数的各位数字立方和等于该数本身，则该数称为阿姆斯壮数。例如，153 = (1 * 1 * 1) + (5 * 5 * 5) + (3 * 3 * 3)。

### 程序：

```c
/* Generate all Armstrong numbers between 1 & 500 */
#include <stdio.h>
int main()
{
    int i = 1, a, b, c;
    printf("Armstrong numbers between 1 & 500 are:\n");
    while (i <= 500)
    {
        a = i % 10; /* extract last digit */
        b = i % 100;
        b = (b - a) / 10; /* extract second digit */
        c = i / 100; /* extract first digit */
        if ((a * a * a) + (b * b * b) + (c * c * c) == i)
            printf("%d\n", i);
        i++;
    }
    return 0;
}
```

- (c) 编写一个计算机与用户之间进行的火柴棒游戏程序。你的程序应确保计算机始终获胜。游戏规则如下：

  - 共有 21 根火柴棒。
  - 计算机要求玩家拿 1、2、3 或 4 根火柴棒。
  - 玩家拿完后，计算机进行拿取。
  - 谁被迫拿走最后一根火柴棒，谁就输掉游戏。

### 程序：

```c
/* Match stick game */
#include <stdio.h>
int main()
{
    int m = 21, p, c;
    while (1)
    {
        printf("\n\nNo. of matches left = %d\n", m);
        printf("Pick up 1, 2, 3 or 4 matches : ");
        scanf("%d", &p);
        if (p > 4 || p < 1)
            continue;

        m = m - p;
        printf("No. of matches left = %d\n", m);
        c = 5 - p;
        printf("Out of which computer picked up %d\n", c);
        m = m - c;
        if (m == 1)
        {
            printf("Number of matches left %d\n\n", m);
            printf("You lost the game !!\n");
            break;
        }
    }
    return 0;
}
```

- (d) 编写一个程序，根据用户意愿输入数字。最后应显示输入的正数、负数和零的个数。

### 程序：

```c
/* Count number of positives, negatives and zeros */
#include <stdio.h>
int main()
{
    int pos, neg, zero, num;
    char ans = 'Y';
    pos = neg = zero = 0;
    while (ans == 'Y' || ans == 'y')
    {
        printf("\nEnter a number. ");
        scanf("%d", &num);
        if (num == 0)
            zero++;
        if (num > 0)
            pos++;
        if (num < 0)
            neg++;
        fflush(stdin); // clears standard input stream
        printf("\nDo you want to continue ? ");
        scanf("%c", &ans);
    }
    printf("You entered %d positive number(s)\n", pos);
    printf("You entered %d negative number(s)\n", neg);
    printf("You entered %d zero(s)\n", zero);
    return 0;
}
```

- (e) 编写一个程序，接收一个整数并求其八进制等价数。
提示：要获得整数的八进制等价数，需不断将其除以 8，直到被除数不再为零，然后将得到的余数按逆序写出。

### 程序：

```c
/* Find octal equivalent of a number */
#include <stdio.h>
#include <math.h>
int main()
{
    int n1, n2, rem, oct, p;
    printf("\nEnter any number. ");
    scanf("%d", &n1);
    n2 = n1;
    p = oct = 0;
    while (n1 > 0)
    {
        rem = n1 % 8;
        n1 = n1 / 8;
        oct = oct + rem * pow(10.0, p);
        p++;
    }
    printf("The octal equivalent of %d is %d\n", n2, oct);
    return 0;
}
```

- (f) 编写一个程序，求一组数字的范围。范围是列表中最小数与最大数之差。

