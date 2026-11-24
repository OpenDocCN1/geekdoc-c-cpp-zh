

```c
#include <stdio.h>
float start_point, end_point, total_area;
int numtraps;
main()
{
    void input(void);
    float find_area(float a, float b, int n); /* prototype */
    printf("AREA UNDER A CURVE");
    input();
    total_area = find_area(start_point, end_point, numtraps);
    printf("TOTAL AREA = %f", total_area);
}
void input(void)
{
    printf("\n Enter lower limit:");
    scanf("%f", &start_point);
    printf("Enter upper limit:");
    scanf("%f", &end_point);
    printf("Enter number of trapezoids:");
    scanf("%d", &numtraps);
}
float find_area(float a, float b, int n)
{
    float base, lower, h1, h2; /* LOCAL VARIABLES */
    float function_x(float x); /* prototype */
    float trap_area(float h1, float h2, float base); /* prototype */
    base = (b - a) / n;
    lower = a;
    for (lower = a; lower <= b; lower = lower + base)
    {
        h1 = function_x(lower);
        h2 = function_x(lower + base);
        total_area += trap_area(h1, h2, base);
    }
    return (total_area);
}
float trap_area(float height_1, float height_2, float base)
{
    float area; /* LOCAL VARIABLE */
    area = 0.5 * (height_1 + height_2) * base;
    return (area);
}
```

```c
float function_x(float x)
{
    /* f(x) = x * x + 1 */
    return (x * x + 1);
}
```

Output
```
AREA UNDER A CURVE
Enter lower limit: 0
Enter upper limit: 3
Enter number of trapezoids: 30
TOTAL AREA = 12.005000

AREA UNDER A CURVE
Enter lower limit: 0
Enter upper limit: 3
Enter number of trapezoids: 100
TOTAL AREA = 12.000438
```

## 复习问题

### 9.1 判断下列语句是否正确。
- (a) C 函数只能通过其函数名返回一个值。
- (b) C 中的函数应至少有一个参数。
- (c) 函数可以定义并放在 main 函数之前。
- (d) 函数可以在 main 函数内部定义。
- (e) 用户定义的函数必须至少被调用一次；否则编译器将生成警告消息。
- (f) 任何名称都可以用作函数名。
- (g) 只有 void 类型的函数可以将 void 作为其参数。
- (h) 当变量值传递给函数时，内存中会创建它们的副本。
- (i) 程序执行总是从 main 函数开始，无论其在程序中的位置如何。
- (j) 全局变量在程序的所有块和函数中都可见。
- (k) 函数可以调用自身。
- (l) 没有 return 语句的函数是非法的。
- (m) 全局变量不能声明为 auto 变量。
- (n) 函数原型必须始终放在调用函数之外。
- (o) 函数的返回类型默认为 int。
- (p) 原型中使用的变量名应与函数定义中使用的变量名匹配。
- (q) 在通过指针传递参数时，形式参数在其声明中必须以符号 * 作为前缀。
- (r) 在通过指针传递参数时，函数调用中的实际参数可以是变量，也可以是常量。
- (s) 在将数组传递给函数时，函数调用必须带有要传递的数组名，且不带括号。
- (t) 在将字符串传递给函数时，实际参数必须是带有括号内大小的字符串名。

### 9.2 在下列语句中填空。
- (a) 函数调用中使用的参数称为 _______
- (b) 在函数内部声明的变量称为 _______
- (c) 默认情况下，_______ 是 C 函数的返回类型。
- (d) 在通过指针传递时，形式参数变量在其声明中必须以 _______ 作为前缀。
- (e) 在原型声明中，指定 _______ 是可选的。
- (f) _______ 指变量实际可用的区域。
- (g) 调用自身的函数称为 _______ 函数。
- (h) 如果局部变量需要在函数调用之间保留其值，则必须将其声明为 _______。
- (i) _______ 有助于编译器检查实际参数与形式参数之间的匹配。
- (j) 在函数内部声明的变量默认假定 _______ 存储类。

### 9.3 main 是一个用户定义的函数。它与其他用户定义的函数有何不同？

### 9.4 描述向函数传递参数的两种类型。在什么情况下偏好使用每种？

### 9.5 什么是原型声明？为什么它是必要的？

### 9.6 区分以下内容：
- (a) 实际参数和形式参数
- (b) 全局变量和局部变量
- (c) 自动变量和静态变量
- (d) 外部变量和全局变量
- (e) & 运算符和 * 运算符

### 9.7 解释当程序中出现以下情况时可能发生什么。
- (a) 函数中的实际参数少于形式参数。
- (b) 一个实际参数的数据类型与相应形式参数的类型不匹配。
- (c) 原型中一个参数的数据类型与函数头行中相应形式参数的类型不匹配。
- (d) 函数调用中实际参数的顺序与函数中形式参数的顺序不同，且所有参数类型相同。
- (e) return 语句中使用的表达式类型与函数类型不匹配。

### 9.8 以下哪些函数原型声明无效？为什么？
- (a) int (fun) void;
- (b) double fun (void);
- (c) float fun (x, y, n);
- (d) void fun (void, void);
- (e) int fun (int a, b);
- (f) fun (int, float, char);
- (g) void fun (int a, int &b);

### 9.9 以下哪些函数头行无效？为什么？
- (a) float average (float x, float y, float z);
- (b) double power (double a, int n – 1)
- (c) int product (int m, 10)
- (d) double minimum (double x; double y;)
- (e) int mul (int x, y)
- (f) exchange (int *a, int *b)
- (g) void sum (int a, int b, int &c)

### 9.10 查找以下函数定义中的错误（如果有）：
- (a)
```c
{
int c;
...
return (c);
}
```
- (b)
```c
int abc (int a, int b)
{
...
}
```
- (c)
```c
int abc (int a, int b)
{
double c = a + b;
return (c);
}
```
- (d)
```c
void abc (void)
{
...
return;
}
```
- (e)
```c
int abc(void)
{
...
...
return;
}
```

### 9.11 查找以下函数调用中的错误：
- (a) void xyz ( );
- (b) xyx ( void );
- (c) xyx ( int x, int y);
- (d) xyz ( );
- (e) yyz ( ) ; xyz ( );

### 9.12 用于添加两个浮点数的函数如下：
```c
divide(float x, float y
return (x / y);
```

以下函数调用的值将是多少？
- (a) divide (10, 2)
- (b) divide (9, 2)
- (c) divide (4.5, 1.5)
- (d) divide (2.0, 30.0)

### 9.13 如果将头行更改为以下内容，对上述函数调用会有什么影响：
- (a) int divide (int x, int y)
- (b) double divide (float x, float y)

### 9.14 确定以下程序的输出：
```c
int prod( int m, int n);
main()
{
    int x = 10;
    int y = 20;
    int p, q;
    p = prod (x,y);
    q = prod (x, prod (x,z));
    printf("%d %d\n", p,q);
}
int prod( int a, int b)
{
    return (a * b);
}
```

### 9.15 以下程序的输出将是什么？
```c
void test (int *a);
main ( )
{
    int x = 50;
    test ( &x);
    printf("%d\n", x);
}
void test (int *a)
{
    *a = *a + 50;
}
```

### 9.16 函数 test 编码如下：
```c
int test (int number)
{
    int m, n = 0;
    while (number)
    {
        m = number % 10;
        if (m % 2)
            n = n + 1;
        number = number / 10;
    }
    return (n);
}
```

执行以下语句时 x 和 y 的值将是多少？
```c
int x = test (135);
int y = test (246);
```

### 9.17 列举适用于函数调用的规则。

### 9.18 总结通过指针向函数传递参数的规则。

### 9.19 传递数组给函数遵循哪些规则？

### 9.20 当我们将全局变量作为参数传递给函数时，可能会遇到哪些问题？

## 编程练习

### 9.1 编写一个名为 exchange 的函数，用于交换两个变量（例如 x 和 y）的值。在调用函数中说明该函数的用法。假设 x 和 y 定义为全局变量。

### 9.2 编写一个函数 space(x)，可用于在两个输出数字之间提供 x 个位置的空格。演示其应用。

### 9.3 使用递归函数调用来求值
f(x) = x - x^3/3! + x^5/5! - x^7/7! + ....

### 9.4 n 阶多项式可以按以下方式求值：
P = (......((a_n x + a_{n-1})x + a_{n-2})x +....+a_0)
编写一个函数来求值多项式，使用数组变量。使用主程序对其进行测试。

### 9.5 斐波那契数递归定义如下：
F_0 = 1
F_1 = 1
F_i = F_{i-1} + F_{i-2}, n > 2
编写一个函数，生成并打印前 n 个斐波那契数。对 n = 5、10 和 15 进行测试。

### 9.6 编写一个函数，将浮点数四舍五入到指定的小数位。例如，数字 17.457 四舍五入到两位小数时将得到 17.46。

### 9.7 编写一个函数 prime，如果其参数是质数则返回 1，否则返回 0。

### 9.8 编写一个函数，扫描作为参数传递的字符串，并将所有小写字符转换为其大写等效字符。

### 9.9 开发一个自顶向下的模块化程序来实现计算器。程序应提示用户输入两个数字，并根据用户的意愿显示以下内容之一：
- (a) 数字之和
- (b) 数字之差
- (c) 数字之积
- (d) 数字之商
为执行读取、计算和显示等各项任务提供单独的函数。计算模块应调用第二级模块来执行各个数学运算。主函数应仅包含函数调用。

