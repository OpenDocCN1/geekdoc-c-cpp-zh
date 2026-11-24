

## 示例 5：整数输入/输出

```c
#include <stdio.h>
int main()
{
int testInteger;
printf("Enter an integer: ");
scanf("%d", &testInteger);
printf("Number = %d",testInteger);
return 0;
}
```

### 输出

```
Enter an integer: 4
Number = 4
```

在这里，我们在 scanf() 函数中使用了 %d 格式说明符来获取用户的 int 输入。当用户输入一个整数时，它被存储在 testInteger 变量中。

## 示例 6：浮点数和双精度输入/输出

```c
#include <stdio.h>
int main()
{
float num1;
double num2;
printf("Enter a number: ");
scanf("%f", &num1);
printf("Enter another number: ");
scanf("%lf", &num2);
printf("num1 = %f\n", num1);
printf("num2 = %lf", num2);
return 0;
}
```

### 输出

```
Enter a number: 12.523
Enter another number: 10.2
num1 = 12.523000
num2 = 10.200000
```

我们分别为 float 和 double 使用 %f 和 %lf 格式说明符。

## 示例 7：C 字符输入/输出

```c
#include <stdio.h>
int main()
{
    char chr;
    printf("Enter a character: ");
    scanf("%c",&chr);
    printf("You entered %c.", chr);
    return 0;
}
```

### 输出

```
Enter a character: g
You entered g.
```

在上述程序中，当用户输入一个字符时，字符本身并不会被存储。相反，会存储一个整数值（ASCII 值）。当我们使用 %c 文本格式显示该值时，会显示输入的字符。如果使用 %d 显示该字符，则会打印其 ASCII 值。

## 示例 8：ASCII 值

```c
#include <stdio.h>
int main()
{
    char chr;
    printf("Enter a character: ");
    scanf("%c",&chr);
    // When %c is used, a character is displayed
    printf("You entered %c.\n",chr);
    // When %d is used, ASCII value is displayed
    printf("ASCII value is %d", chr);
    return 0;
}
```

### 输出

```
Enter a character: g
You entered g.
ASCII value is 103.
```

## 示例 9：I/O 多个值

以下是如何从用户处获取多个输入并显示它们的方法。

```c
#include <stdio.h>
int main()
{
    int a;
    float b;
    printf("Enter integer and then a float: ");
    // Taking multiple inputs
    scanf("%d%f", &a, &b);
    printf("You entered %d and %f", a, b);
    return 0;
}
```

### 输出

```
Enter integer and then a float: -3
3.4
You entered -3 and 3.400000
```

## I/O 的格式说明符

从上面的示例可以看出，我们使用

- %d 用于 int
- %f 用于 float
- %lf 用于 double
- %c 用于 char

以下是常用 C 数据类型及其格式说明符的列表。

| 数据类型 | 格式说明符 |
|---|---|
| int | %d |
| char | %c |
| float | %f |
| double | %lf |
| short int | %hd |
| unsigned int | %u |
| long int | %li |
| long long int | %lli |
| unsigned long long int | %llu |
| unsigned long long int | %llu |
| signed char | %c |
| unsigned char | %c |
| long double | %Lf |

## 2.2 运算符和表达式

### 2.2.1 算术运算符

下表显示了 C 语言支持的所有算术运算符。假设变量 A 保存 10，变量 B 保存 20，则 –

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| + | 将两个操作数相加。 | A + B = 30 |
| - | 用第一个操作数减去第二个操作数。 | A - B = -10 |
| * | 将两个操作数相乘。 | A * B = 200 |
| / | 用分子除以分母。 | B / A = 2 |
| % | 取模运算符，整数除法后的余数。 | B % A = 0 |
| ++ | 自增运算符，将整数值加 1。 | A++ = 11 |
| -- | 自减运算符，将整数值减 1。 | A-- = 9 |

### 示例 10：算术运算符

```c
// Working of arithmetic operators
#include <stdio.h>
int main()
{
int a = 9,b = 4, c;
c = a+b;
printf("a+b = %d \n",c);
c = a-b;
printf("a-b = %d \n",c);
c = a*b;
printf("a*b = %d \n",c);
c = a/b;
printf("a/b = %d \n",c);
c = a%b;
printf("Remainder when a divided by b = %d \n",c);
return 0;
}
```

### 输出

```
a+b = 13
a-b = 5
a*b = 36
a/b = 2
Remainder when a divided by b = 1
```

### 示例 11：自增和自减运算符

```c
// Working of increment and decrement operators
#include <stdio.h>
int main()
{
    int a = 10, b = 100;
    float c = 10.5, d = 100.5;
    printf("++a = %d \n", ++a);
    printf("--b = %d \n", --b);
    printf("++c = %f \n", ++c);
    printf("--d = %f \n", --d);
    return 0;
}
```

### 输出

```
++a = 11
--b = 99
++c = 11.500000
--d = 99.500000
```

### 2.2.2 关系运算符

下表显示了 C 支持的所有关系运算符。假设变量 A 保存 10，变量 B 保存 20，则 –

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| == | 检查两个操作数的值是否相等。如果是，则条件为真。 | (A == B) 为假。 |
| != | 检查两个操作数的值是否相等。如果不相等，则条件为真。 | (A != B) 为真。 |
| > | 检查左操作数的值是否大于右操作数的值。如果是，则条件为真。 | (A > B) 为假。 |
| < | 检查左操作数的值是否小于右操作数的值。如果是，则条件为真。 | (A < B) 为真。 |
| >= | 检查左操作数的值是否大于或等于右操作数的值。如果是，则条件为真。 | (A >= B) 为假。 |
| <= | 检查左操作数的值是否小于或等于右操作数的值。如果是，则条件为真。 | (A <= B) 为真。 |

### 示例 12：关系运算符

```c
// Working of relational operators
#include <stdio.h>
int main()
{
int a = 5, b = 5, c = 10;
printf("%d == %d is %d \n", a, b, a == b);
printf("%d == %d is %d \n", a, c, a == c);
printf("%d > %d is %d \n", a, b, a > b);
printf("%d > %d is %d \n", a, c, a > c);
printf("%d < %d is %d \n", a, b, a < b);
printf("%d < %d is %d \n", a, c, a < c);
printf("%d != %d is %d \n", a, b, a != b);
printf("%d != %d is %d \n", a, c, a != c);
printf("%d >= %d is %d \n", a, b, a >= b);
printf("%d >= %d is %d \n", a, c, a >= c);
printf("%d <= %d is %d \n", a, b, a <= b);
printf("%d <= %d is %d \n", a, c, a <= c);
return 0;
}
```

### 输出

```
5 == 5 is 1
5 == 10 is 0
5 > 5 is 0
5 > 10 is 0
5 < 5 is 0
5 < 10 is 1
5 != 5 is 0
5 != 10 is 1
5 >= 5 is 1
5 >= 10 is 0
5 <= 5 is 1
5 <= 10 is 1
```

### 2.2.3 逻辑运算符

下表显示了 C 语言支持的所有逻辑运算符。假设变量 A 保存 1，变量 B 保存 0，则 –

| 运算符 | 描述 | 示例 |
|---|---|---|
| && | 称为逻辑 AND 运算符。如果两个操作数都非零，则条件为真。 | (A&&B) 为假。 |
| \|\| | 称为逻辑 OR 运算符。如果两个操作数中有任一非零，则条件为真。 | (A \|\| B) 为真。 |
| ! | 称为逻辑 NOT 运算符。它用于反转其操作数的逻辑状态。如果条件为真，则逻辑 NOT 运算符会使其变为假。 | !(A&&B) 为真。 |

### 示例 13：逻辑运算符

```c
// Working of logical operators
#include <stdio.h>
int main()
{
int a = 5, b = 5, c = 10, result;
result = (a == b) && (c > b);
printf("((a == b) && (c > b) is %d \n", result);
result = (a == b) && (c < b);
printf("((a == b) && (c < b) is %d \n", result);
result = (a == b) || (c < b);
printf("((a == b) || (c < b) is %d \n", result);
result = (a != b) || (c < b);
printf("((a != b) || (c < b) is %d \n", result);
result = !(a != b);
printf("!(a != b) is %d \n", result);
result = !(a == b);
printf("!(a == b) is %d \n", result);
return 0;
}
```

### 输出

```
(a == b) && (c > b) is 1
(a == b) && (c < b) is 0
(a == b) || (c < b) is 1
(a != b) || (c < b) is 0
!(a != b) is 1
!(a == b) is 0
```

### 2.2.4 位运算符

位运算符在位上工作并执行逐位操作。&、| 和 ^ 的真值表如下 –

![](img/0a230e3fcb691813838968ca88d5cd25_74_0.png)

| A | B | A & B | A | B | A ^ B |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | |
| 0 | 1 | 0 | 1 | 1 | |
| 1 | 1 | 1 | 1 | 0 | |
| 1 | 0 | 0 | 1 | 1 | |

假设 A = 60 和 B = 13 的二进制格式如下 –

```
A = 0011 1100
B = 0000 1101
----------------
A&B = 0000 1100
A|B = 0011 1101
A^B = 0011 0001
```

| 运算符 | 描述 | 示例 |
|---|---|---|
| & | 二进制 AND 运算符，如果某位在两个操作数中都存在，则将其复制到结果中。 | (A & B) = 12，即 0000 1100 |
| \| | 二进制 OR 运算符，如果某位在任一操作数中存在，则将其复制到结果中。 | (A \| B) = 61，即 0011 1101 |
| ^ | 二进制 XOR 运算符，如果某位在一个操作数中设置但不在两个中都设置，则将其复制到结果中。 | (A ^ B) = 49，即 0011 0001 |
| ~ | 二进制一的补运算符是一元运算符，具有“翻转”位的效果。 | (~A) = ~(60)，即 -01111101 |
| << | 二进制左移运算符。左操作数的值向左移动右操作数指定的位数。 | A << 2 = 240，即 1111 0000 |
| >> | 二进制右移运算符。左操作数的值向右移动右操作数指定的位数。 | A >> 2 = 15，即 0000 1111 |

### 2.2.5 赋值运算符

下表列出了 C 语言支持的赋值运算符

| 运算符 | 描述 | 示例 |
|---|---|---|
| = | 简单赋值运算符。将右侧操作数的值赋给左侧操作数。 | C=A+B 将把 A + B 的值赋给 C。

