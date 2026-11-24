

## 2. 找出每个程序的输出，然后通过执行相同的程序来确认你的发现。

- (c) C 语言中没有“主程序”。
- (d) 被调用的函数可以调用另一个函数。
- (e) 如果未指定返回数据类型，则表示为 void。
- (f) 函数声明应以分号结尾。
- (g) 函数声明应以分号结尾。
- (h) 函数引用应以分号结尾。
- (i) 一个函数只能传递一个参数。
- (j) 整数函数可以返回任意数量的常量。
- (k) 函数不能返回字符串。
- (l) 函数原型不是强制性的
- (m) 函数体是函数声明符的一部分。
- (n) 一个函数可以调用任意数量的函数。
- (o) 任意数量的函数可以调用一个函数。
- (p) 函数声明指定“实际参数”。
- (q) C 语言中使用的库函数没有函数声明。
- (r) 函数必须包含 return 语句。
- (s) 从函数返回时，执行会转到被调用函数的顶部。
- (t) 函数返回到被调用函数中的指定“标签”。
- (u) 函数引用应使用函数声明中指定的参数名。
- (v) 实际参数和形式参数的名称应相同。
- (w) 实际参数和形式参数的类型必须匹配。
- (x) 可以传递与形式参数中指定的相同类型的常量。
- (y) 在函数体中，传递的参数的数据类型应再次指定。
- (z) 函数调用不能赋值给表达式。

```c
#include <stdio.h>
int main()
{
    float z=0.0;
    int y;
    int div(int x);
    for (y=0; y<=10; y++)
    {
        z=div(y+2);
        printf("result=%f\n", z);
    }
}
float div(int n)
{
    float b, c=2.0;
    b=n/c;
    return b;
}
```

```c
#include <stdio.h>
int main()
{
int a[5], b[5], y;
void print(int x[5], int y[5]);
for (y=0; y<4; y++)
{
scanf("%d%d", &a[y], &b[y]);
}
print(a,b);
}
void print(int a[5], int b[5])
{
int sum[5], j;
for (j=0; j<4; j++)
{
sum[j]=a[j]+b[j];
printf("%d\t", sum[j]);
}
}
```

```c
#include <stdio.h>
int main()
{
int a[5], y;
void print(int d);
for (y=0; y<4; y++)
{
scanf("%d", &a[y]);
printf("%d\t%d\n", a[y], &a[y]);
print(a[y]);
}
}
void print(int a)
{
int j;
printf("%d\t%d\n", a, &a);
}
```

```c
#include <stdio.h>
int main()
{
int a[7], b[7];
int i;
void print(int a[7], int b[7]);
for (i=0; i<6; i++)
{
printf("Enter a and b values\n");
scanf("%d%d", &a[i], &b[i]);
}
print (a,b);
}
void print(int a[7], int b[7])
{
    int sum[7], j;
    for (j=0; j<6; j++)
    {
        sum[j] = a[j]+b[j];
        printf("j=%d %d\n",j, sum[j]);
    }
    return;
}
```

```c
#include <stdio.h>
int main()
{
    int n;
    long int result;
    long int fun(int n);
    scanf("%d", &n);
    if (n<=0) printf ("invalid entry");
    else
    {
        result=fun(n);
        printf("result=%ld", result);
    }
}
long int fun(int n)
{
    int i;
    long int r=1;
    for (i=1; i<=n; i++)
        r*=i;
    return r;
}
```

```c
#include <stdio.h>
#include <math.h> /* to carry out complex mathematical
calculations */
float sine(float x, int n);
#define PI (22.0 / 7.0 )
int main()
{
    int x , n;
    float q;
    scanf("%d", &x);
    scanf("%d", &n);
    q = (x / 180.0) * PI;
    printf ("%f\n" , sine(q, n));
}
float sine(float x, int n)
{
    float term = x, sum = x ;
    int i , j = 3;
    for(i=0; i<n; i++, j+= 2)
    {
       term = ((-term) * x * x) / (j * (j-1)) ;
       sum += term ;
    }
    return (sum) ;
}
```

Hint: 求 sin x 的代数级数。

## 3. 为以下任务编写程序：

- (a) 将圆的半径传递给一个函数，计算面积和周长，并在被调用的函数中打印它们。

- (b) 将整数数组及一个索引传递给一个函数，以获取索引和索引 +1 处的元素。

## 4. 描述以下内容：

- (a) 函数

- (b) 模块化编程

- (c) 结构化编程

- (d) 函数原型

- (e) 值调用

- (f) 形式参数与实际参数

- (g) return 语句

- (h) 一个函数调用多个函数

- (i) 一个函数被多个函数调用及调用次数。

- (j) 如果 func 代表一个函数名
  - (i) x = func(p);
  - (ii) float func(int x);
  - (iii) if (func(p)) ++;
  - (iv) if (func('d')==100) printf("None");
  - (v) if (a==b) func(b);

## 第 10 章 字符串

### 章节目标

在本章中，我们将学习以下内容：

- 字符串——字符数组
- 与字符串一起使用 scanf() 和 printf()
- gets 和 puts
- 字符串复制
- 查找字符串长度
- 字符串处理库函数

我们在第 8 章中学习了数组。我们知道数组是包含相同数据类型（如整数或实数）的用户定义数据类型。我们还讨论了一维数组和多维数组。我们知道如何寻址每个元素。在 C 语言中，字符串是一种特殊的数组。当数据项、常量或变量由字符数组组成时，这样的数组称为字符串。我们将在本章中学习更多使用字符串的操作。

### 字符串——字符数组

众所周知，char 是基本数据类型。字符串是使用基本数据类型 char 的数组形成的。我们可以定义字符串变量以及字符串字面量。字符串字面量是用双引号括起来的单词。实际上，这两种字符串类型都是字符的集合，存储在内存中相邻的位置，即彼此相邻。唯一的区别是我们不能修改字符串字面量，而可以修改字符串变量。我们可以通过将单个字符包含在单引号中来定义它，如下所示。

```c
char ch = 's';
```

上述代码声明了一个类型为 char 的变量 ch，并用字符常量 s 初始化。

字符串是字符数组，这意味着它可能包含零个到多个字符。字符串用双引号括起来。

例如，

```c
char st[1] = "s" ;
```

变量 st 是一个字符串，因为它是字符数组类型。它用常量 s 初始化。当我们像上面这样初始化字符串变量时，系统会自动在字符串末尾追加一个 NULL 字符。

以下声明和初始化创建了一个包含单词 'Seven' 的字符串。为了在数组末尾保留空字符，包含字符串的字符数组的大小应比单词 'Seven' 中的字符数多一个。

```c
char str1[6] = { 'S', 'e', 'v', 'e', 'n', '\0' } ;
```

我们可以像下面这样轻松地写出相同的内容：

```c
char str1[ ] = "Seven";
```

以下是在 C 中定义的上述字符串的内存表示：

| S | e | v | e | n | \0 |
|---|---|---|---|---|---|

实际上，我们不会在字符串常量末尾放置空字符。C 编译器在初始化数组时会自动在字符串末尾放置 '\0'。请注意，NULL（即 '\0'）的 ASCII 值为零，而数字零的 ASCII 值为 48。

### 与字符串一起使用 scanf() 和 printf()

可以使用 scanf() 从屏幕接收字符串。使用 scanf 读取姓名的代码如下：

```c
char name [25];
scanf("%s", str);
```

字符串可以声明为字符数组，如上所示。在 scanf 函数中，当我们将字符数组作为字符串获取时，只需在不带下标的情况下指示数组名即可。在这种情况下，标识符或字符串名是 str。当我们获取字符串时，在这种情况下，在 scanf 参数列表中 str 前面不需要写 '&'。我们可以直接指示字符串变量名本身。让我们现在编写一个程序，使用 scanf() 读取字符串，并使用 printf() 写入。

程序如下：

```c
/*Example E10x1
Reading and writing with formatted I/O functions*/
#include<stdio.h>
int main ()
{
char str [10];
printf ("Enter your name\n");
scanf ("%s", str);
```

