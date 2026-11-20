

```
Program:
/* Conversion of temperature from Fahrenheit to Centigrade */
#include <stdio.h>
int main()
{
    float f, cent;
    printf("\nEnter the temperature (F): ");
    scanf("%f", &f);
    cent = 5.0 / 9.0 * (f - 32);
    printf("Temperature in centigrade = %f\n", cent);
    return 0;
}
```

- (b) 矩形的长和宽以及圆的半径通过键盘输入。编写一个程序来计算矩形的面积和周长，以及圆的面积和周长。

```
Program:
/* Calculation of perimeter & area of rectangle and circle */
#include <stdio.h>
int main()
{
    int l, b, r, area1, perimeter;
    float area2, circum;
    printf("\nEnter Length & Breadth of Rectangle: ");
    scanf("%d %d", &l, &b);
    area1 = l * b; /* Area of a rectangle */
    perimeter = 2 * l + 2 * b; /* Perimeter of a rectangle */
    printf("Area of Rectangle = %d\n", area1);
    printf("Perimeter of Rectangle = %d\n", perimeter);
    printf("\n\nEnter Radius of circle: ");
    scanf("%d", &r);
    area2 = 3.14 * r * r; /* Area of Circle */
    circum = 2 * 3.14 * r; /* Circumference of a circle */
    printf("Area of Circle = %f\n", area2);
    printf("Circumference of Circle = %f\n", circum);
    return 0;
}
```

- (c) A0 纸的尺寸为 1189 mm × 841 mm。每个后续尺寸 A(n) 定义为将 A(n-1) 沿其较短边平行方向对半切割。编写一个程序来计算并打印纸张尺寸 A0、A1、A2、... A8。

程序：

```
Program:
/* Calculation of Paper Sizes A0 to A8 */
#include <stdio.h>
int main()
{
    int a0ht, a0wd;
    int a1ht, a1wd, a2ht, a2wd, a3ht, a3wd, a4ht, a4wd;
    int a5ht, a5wd, a6ht, a6wd, a7ht, a7wd, a8ht, a8wd;
    a0ht = 1189; a0wd = 841;
    printf("Size of A0 paper Ht = %d Width = %d\n", a0ht, a0wd);
    a1ht = a0wd; a1wd = a0ht / 2;
    printf("Size of A1 paper Ht = %d Width = %d\n", a1ht, a1wd);
    a2ht = a1wd; a2wd = a1ht / 2;
    printf("Size of A2 paper Ht = %d Width = %d\n", a2ht, a2wd);
    a3ht = a2wd; a3wd = a2ht / 2;
    printf("Size of A3 paper Ht = %d Width = %d\n", a3ht, a3wd);
    a4ht = a3wd; a4wd = a3ht / 2;
    printf("Size of A4 paper Ht = %d Width = %d\n", a4ht, a4wd);
    a5ht = a4wd; a5wd = a4ht / 2;
    printf("Size of A5 paper Ht = %d Width = %d\n", a5ht, a5wd);
    a6ht = a5wd; a6wd = a5ht / 2;
    printf("Size of A6 paper Ht = %d Width = %d\n", a6ht, a6wd);
    a7ht = a6wd; a7wd = a6ht / 2;
    printf("Size of A7 paper Ht = %d Width = %d\n", a7ht, a7wd);
    a8ht = a7wd; a8wd = a7ht / 2;
    printf("Size of A8 paper Ht = %d Width = %d\n", a8ht, a8wd);
    return 0;
}
```

## 第二章

### C 语句

- [A] 指出以下 C 语句中的错误（如果有）：

- (a) x = (y + 3);
  无错误。

- (b) cir = 2 * 3.141593 * r;
  无错误。

- (c) char = '3';
  错误。关键字不能用作变量名。

- (d) 4 / 3 * 3.14 * r * r * r = vol_of_sphere;
  错误。等号（=）左侧只能是变量。

- (e) volume = a^3;
  错误。a^3 不是有效语句。相反，我们可以使用 a * a * a。

- (f) area = 1 / 2 * base * height;
  无错误。

- (g) si = p * r * n / 100;
  无错误。

- (h) area of circle = 3.14 * r * r;
  错误。area of circle 是无效的变量名。

- (i) peri_of_tri = a + b + c;
  无错误。

- (j) slope = (y2 - y1) / (x2 - x1);
  错误。‘=’ 是无效运算符。

- (k) 3 = b = 4 = a;
  错误：‘=’ 运算符左侧必须存在变量名。

- (l) count = count + 1;
  无错误。

- (m) char ch = '25 Apr 12';
  错误。char 变量不能存储多个字符。

### [B] 计算以下表达式并展示其运算顺序。

- (a) ans = 5 * b * b * x - 3 * a * y * y - 8 * b * b * x + 10 * a * y;
  (a = 3, b = 2, x = 5, y = 4 假设 ans 为 int 类型)
  答案：
  ans = 5 * 2 * 2 * 5 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 10 * 2 * 5 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 20 * 5 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 3 * 3 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 9 * 4 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 36 * 4 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 8 * 2 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 16 * 2 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 32 * 5 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 160 + 10 * 3 * 4      运算：*
  ans = 100 - 144 - 160 + 30 * 3 * 4      运算：*
  ans = 100 - 144 - 160 + 90 * 4      运算：*
  ans = 100 - 144 - 160 + 360      运算：+
  ans = -44 - 160 + 120      运算：-
  ans = -204 + 120      运算：-
  ans = -84      运算：+

- (b) res = 4 * a * y / c - a * y / c;
  (a = 4, y = 1, c = 3, 假设 res 为 int 类型)
  答案：
  res = 4 * 4 * 1 / 3 - 4 * 1 / 3      运算：*
  res = 16 * 1 / 3 - 4 * 1 / 3      运算：*
  res = 16 / 3 - 4 * 1 / 3          运算：/
  res = 5 - 4 * 1 / 3               运算：*
  res = 5 - 4 / 3                   运算：/
  res = 5 - 1                       运算：-
  res = 4

- (c) s = c + a * y * y / b;
  (a = 2.2, b = 0.0, c = 4.1, y = 3.0, 假设 s 为 float 类型)
  答案：
  s = 4.1 + 2.2 * 3.0 * 3.0 / 0.0   运算：*
  s = 4.1 + 6.6 * 3.0 / 0.0         运算：*
  s = 4.1 + 19.8 / 0.0              运算：/
  这里不能除以 0

- (d) R = x * x + 2 * x + x / 2 * x * x + x + 1;
  (x = 3.5, 假设 R 为 float 类型)
  答案：
  R = 3.5 * 3.5 + 2 * 3.5 + 1 / 2 * 3.5 * 3.5 + 3.5 + 1   运算：*
  R = 12.25 + 7.0 + 1 / 2 * 3.5 * 3.5 + 3.5 + 1       运算：*
  R = 12.25 + 7.0 + 1 / 7.0 * 3.5 * 3.5 + 3.5 + 1         运算：/
  R = 12.25 + 7.0 + 1 / 24.5 * 3.5 + 1                    运算：/
  R = 12.25 + 7.0 + 0.04081 + 3.5 + 1                     运算：+
  R = 19.25 + 0.04081 + 3.5 + 1                           运算：+
  R = 19.29081 + 3.5 + 1                                  运算：+
  R = 22.79081 + 1                                        运算：+
  R = 23.79081

### [C] 指示以下表达式的求值顺序。

- (a) g = 10 / 5 / 2 / 1;
  求值顺序如下：
  g = 10 / 5 / 2 / 1 ;          运算：/
  g = 2 / 2 / 1 ;               运算：/
  g = 1 / 1 ;                   运算：/
  g = 1 ;                       运算：=

- (b) b = 3 / 2 + 5 * 4 / 3 ;
  求值顺序如下：
  b = 3 / 2 + 5 * 4 / 3          运算：/
  b = 1 + 5 * 4 / 3              运算：*
  b = 1 + 20 / 3                 运算：/
  b = 1 + 6                      运算：+
  b = 7                          运算：=

- (c) a = b = c = 3 + 4 ;
  求值顺序如下：
  a = b = c = 3 + 4      运算：+
  a = b = c = 7          运算：=
  a = b = 7              运算：=
  a = 7                  运算：=

- (d) x = 2 - 3 + 5 * 2 / 8 % 3 ;
  求值顺序如下：
  x = 2 - 3 + 5 * 2 / 8 % 3   运算：*
  x = 2 - 3 + 10 / 8 % 3      运算：/
  x = 2 - 3 + 1 % 3           运算：%
  x = 2 - 3 + 1               运算：-
  x = -1 + 1                  运算：+
  x = 0                       运算：=

- (e) z = 5 % 3 / 8 * 3 + 4 ;
  求值顺序如下：
  z = 5 % 3 / 8 * 3 + 4   运算：%
  z = 2 / 8 * 3 + 4       运算：/
  z = 0 * 3 + 4           运算：*
  z = 0 + 4               运算：+
  z = 4                   运算：=

- (f) y = z = -3 % -8 / 2 + 7 ;
  求值顺序如下：
  y = z = -3 % -8 / 2 + 7   运算：%
  y = z = -3 % -8 / 2 + 7   运算：-
  y = z = -3 % -8 / 2 + 7   运算：%
  y = z = -3 / 2 + 7          运算：/
  y = z = -1 + 7              运算：+
  y = z = 6                   运算：-
  y = 6                       运算：=

### [D] 以下程序的输出将是什么？

- (a)
```
#include <stdio.h>
int main()
{
    int i = 2, j = 3, k, l;
    float a, b;
    k = i / j * j;
    l = j / i * j;
    a = i / j * j;
    b = j / i * i;
    printf("%d %d %f %f\n", k, l, a, b);
    return 0;
}
Output:
0 2 0.000000 2.000000
```

- (b)
```
#include <stdio.h>
int main()
{
    int a, b, c, d;
    a = 2 % 5;
    b = -2 % 5;
    c = 2 % -5;
    d = -2 % -5;
    printf("a = %d b = %d c = %d d = %d\n", a, b, c, d);
    return 0;
}
Output:
a = 2 b = -2 c = 2 d = -2
```

- (c)
```
#include <stdio.h>
int main()
{
    float a = 5, b = 2 ;

