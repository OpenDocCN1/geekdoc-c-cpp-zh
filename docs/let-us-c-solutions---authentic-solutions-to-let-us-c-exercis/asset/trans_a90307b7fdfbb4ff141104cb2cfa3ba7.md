

编写一个程序，使用这些数据并显示学生的相关信息。

### 程序：

```c
/* Determine the year, branch and room number */
#include <stdio.h>
#define _BV(x) (1 << x)
int main()
{
    int i, num, roomnum;
    unsigned short int data[] = { 273, 548, 786, 1096 };
    for (i = 0; i < 4; ++i)
    {
        num = data[i];
        if ((num & _BV(0)) == _BV(0))
            printf("Year: First year\n");
        if ((num & _BV(1)) == _BV(1))
            printf("Year: Second year\n");
        if ((num & _BV(2)) == _BV(2))
            printf("Year: Third year\n");
        if ((num & _BV(3)) == _BV(3))
            printf("Year: Fourth year\n");
        if ((num & _BV(4)) == _BV(4))
            printf("Branch: Mechanical\n");
        if ((num & _BV(5)) == _BV(5))
            printf("Branch: Chemical\n");
        if ((num & _BV(6)) == _BV(6))
            printf("Branch: Electronics\n");
        if ((num & _BV(7)) == _BV(7))
            printf("Branch: CS\n");
        roomnum = num >> 8;
        printf("Room number: %d\n", roomnum);
    }
    return 0;
}
```

### (d) 以下程序的输出将是什么？

```c
#include <stdio.h>
int main()
{
    int i = 32, j = 65, k, l, m, n, o, p;
    k = i | 35;
    l = ~k;
    m = i & j;
    n = j ^ 32;
    o = j << 2;
    p = i >> 5;
    printf("k = %d l = %d m = %d\n", k, l, m);
    printf("n = %d o = %d p = %d\n", n, o, p);
    return 0;
}
```

输出：
k = 35 l = -36 m = 0
n = 97 o = 260 p = 1

## [B] 回答以下问题：

### (a) 以下每个二进制数的十六进制等效值是什么？

```
01011010           11000011
10101010011110101  1111000001011010
```

- 5A
- C3
- AA75
- F05A

### (b) 使用按位复合赋值运算符重写以下表达式：

```
a = a | 3
a = a & 0x48
b = b ^ 0x22
c = c << 2
```

```
a |= 3;
a &= 0x48;
b ^= 0x22;
c <<= 2;
```

### (c) 考虑一个无符号整数，其中最右边的位编号为 0。编写一个函数 checkbits(x, p, n)，如果从位置 p 开始的所有 n 位都置位，则返回 true。例如，checkbits(x, 4, 3) 如果数字 x 中的位 4、3 和 2 都是 1，则返回 true。

### 程序：

```c
#include <stdio.h>
#include <math.h>
#define _BV(x) (1 << x)
void showbits(unsigned int);
int checkbits(unsigned int, int, int);
int main()
{
    unsigned int x = 0xF0FF;
    int n, p;
    int flag;
    printf("Value of x = ");
    showbits(x);
    printf("\n");
    printf("Enter position and number of bits:\n");
    scanf("%d %d", &p, &n);
    flag = checkbits(x, p, n);
    if (flag == 1)
        printf("%d bits from pos %d are turned on\n", n, p);
    else
        printf("%d bits from pos %d are not turned on\n", n, p);
    return 0;
}
void showbits(unsigned int n)
{
    int i;
    unsigned int j, k, andmask;
    for (i = 15; i >= 0; i--)
    {
        j = i;
        k = n & _BV(j);
        k = 0 ? printf("0") : printf("1");
    }
}
int checkbits(unsigned int x, int p, int n)
{
    int i;
    for (i = 0; i < n; i++)
    {
        if (x & _BV(p) != _BV(p))
            return 0;
        p--;
    }
    return 1;
}
```

### (d) 编写一个程序，将一个 8 位数读入变量中，并检查其第 3、6 和 7 位是否置位。

### 程序：

```c
/* Program to check if 3rd, 6th and 7th bit of a number is on */
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char);
int main()
{
    unsigned char a;
    unsigned int num;
    printf("\nEnter a number: ");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    showbits(num);
    printf("\n");
    if ((a & _BV(3)) == _BV(3))
        printf("Its third bit is on\n");
    else
        printf("Its third bit is off\n");
    if ((a & _BV(6)) == _BV(6))
        printf("Its sixth bit is on\n");
    else
        printf("Its sixth bit is off\n");
    if ((a & _BV(7)) == _BV(7))
        printf("Its seventh bit is on\n");
    else
        printf("Its seventh bit is off\n");
    return 0;
}
void showbits(unsigned char n)
{
    int i;
    unsigned char k, andmask;
    for (i = 7; i >= 0; i--)
    {
        andmask = 1 << i;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

### (e) 编写一个程序，接收一个无符号 16 位整数，然后使用按位运算符交换其两个字节的内容。

程序：

```c
/* Program to exchange the contents of numbers two bytes */
#include <stdio.h>
void showbits(unsigned int);
int main()
{
    unsigned short int num, leftbyte, rightbyte, newnum;
    printf("Enter a number : ");
    scanf("%hu", &num);
    showbits(num);
    printf("\n");
    leftbyte = (num & 0xFF00) >> 8;
    rightbyte = num & 0x00FF;
    newnum = (rightbyte << 8) | leftbyte;
    printf("New number after exchanging bytes : ");
    showbits(newnum);
    printf("\n");
    return 0;
}
void showbits(unsigned int n)
{
    int i;
    unsigned int j, k, andmask;
    for (i = 15; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

### (f) 编写一个程序，将一个 8 位数读入变量中，然后交换其高 4 位和低 4 位。

### 程序：

```c
/* Program to exchange the contents of numbers two bytes */
#include <stdio.h>
void showbits(unsigned int);
int main()
{
    unsigned short int num;
    unsigned char a, leftnibble, rightnibble, newnum;
    printf("Enter a number : ");
    scanf("%hu", &num);
    a = num & 0x00FF;
    showbits(num);
    printf("\n");
    leftnibble = (a & 0xF0) >> 4;
    rightnibble = a & 0x0F;
    newnum = (rightnibble << 4) | leftnibble;
    printf("New number after exchanging nibbles: ");
    showbits(newnum);
    printf("\n");
    return 0;
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k = 0 ? printf("0") : printf("1");
    }
}
```

### (g) 编写一个程序，将一个 8 位数读入变量中，然后将其奇数位设置为 1。

### 程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char n);
int main()
{
    unsigned char a, b, c;
    unsigned int num;
    printf("Enter a number\n");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    b = _BV(1) | _BV(3) | _BV(5) | _BV(7);
    a = a | b; showbits(a);
    printf("\n");
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k = 0 ? printf("0") : printf("1");
    }
}
```

### (h) 编写一个程序，将一个 8 位数读入变量中，然后检查其第 3 位和第 5 位是否置位。如果发现这些位已置位，则将其清零。

程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char n);
int main()
{
    unsigned char a, mask;
    short unsigned int num;
    printf("Enter a number\n");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    printf("a = ");
    showbits(a);
    printf("\n");
    mask = _BV(3);
    if ((a & mask) == mask)
    {
        printf("3rd bit is on... will put it off\n");
        a = a & ~mask;
        printf("a = ");
        showbits(a);
        printf("\n");
    }
    else
        printf("3rd bit is on\n");
    mask = _BV(5);
    if ((a & mask) == mask)
    {
        printf("5th bit is on... will put it off\n");
        a = a & ~mask;
        printf("a = ");
        showbits(a);
        printf("\n");
    }
    else
        printf("5th bit is off\n");
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

### (i) 编写一个程序，将一个 8 位数读入变量中，然后检查其第 3 位和第 5 位是否清零。如果发现这些位已清零，则将其置位。

### 程序：

```c
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits(unsigned char n);
int main()
{
    unsigned char a, mask;
    short unsigned int num;
    printf("Enter a number\n");
    scanf("%hu", &num);
    num = num & 0x00FF;
    a = num;
    printf("a = ");
    showbits(a);
    printf("\n");
    mask = _BV(3);
    if ((a & mask) == mask)
        printf("3rd bit is on\n");
    else
```

