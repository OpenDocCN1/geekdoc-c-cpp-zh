
你可能需要注意以下几点：

- 1. 函数参数被声明为指针。
- 2. 解引用的指针在函数体中使用。
- 3. 调用函数时，地址作为实际参数传递。

在 C 中，使用指针访问数组元素非常常见。我们在示例 11.4 中已使用指针遍历数组元素。我们也可以在设计第 9 章讨论的用户定义函数时使用此技术。让我们考虑示例 9.10 中讨论的对整数数组进行排序的问题。

整数排序可以使用指针（而不是数组索引）编写，如下所示：

```c
void sort (int *n, int *x)
{
    int i, j, temp;
    for (i=0; i <= m-1; i++)
        for (j=i+1; j <= m-1; j++)
            if (*(x+j) > *(x+i))
            {
                temp = *(x+j-1);
                *(x+j-1) = *(x+i);
                *(x+i) = temp;
            }
}
```

请注意，我们使用了指针 x（而不是数组 x[]）来接收传递的数组地址，因此可以使用指针 x 访问数组元素（如第 11.10 节所述）。此函数可用于对整数数组进行排序，如下所示：

```c
int score[4] = { 45, 90, 71, 83 };
sort(4, score); /* Function call */
```

调用函数必须使用以下原型声明：

```c
void sort (int, int *);
```

这告诉编译器，接收数组的形式参数是指针，而不是数组变量。

指针参数常用于字符串函数。考虑将一个字符串复制到另一个字符串的 copy 函数。

```c
copy(char *s1, char *s2)
{
    while (*s1++ = *s2++)
        ;
}
```

这将 s2 的内容复制到字符串 s1 中。参数 s1 和 s2 是指向字符串的指针，其初始值从调用函数传递。例如，调用语句

```c
copy(name1, name2);
```

将把 name1 的第一个元素地址赋给 s1，把 name2 的第一个元素地址赋给 s2。

请注意，*s2++ 的值是 s2 递增前所指向的字符。由于后缀 ++，s2 仅在获取当前值后才递增。同样，s1 仅在赋值完成后才递增。

每个字符在被复制后都会与 `'\0'` 进行比较，因此一旦复制了 `'\0'`，复制就会终止。

## 11.14 返回指针的函数

迄今为止，我们已经看到，函数可以通过其名称返回单个值，或通过指针参数返回多个值。由于指针是 C 中的一种数据类型，我们也可以强制函数向调用函数返回一个指针。考虑以下代码：

```c
int *larger (int *, int *);
/* prototype */
main ( )
{
    int a = 10;
    int b = 20;
    int *p;
    p = larger(&a, &b); /* Function call */
    printf ("%d", *p);
}
int *larger (int *x, int *y)
{
    if (x>y)
        return (x); /* address of a */
    else
        return (y); /* address of b */
}
```

函数 larger 接收变量 a 和 b 的地址，使用指针 x 和 y 决定哪个更大，然后返回其位置的地址。返回的值随后被赋给调用函数中的指针变量 p。在此例中，返回 b 的地址并赋给 p，因此输出将是 b 的值，即 20。

请注意，返回的地址必须是调用函数中变量的地址。向调用函数返回指向局部变量的指针是错误的。

## 11.15 函数指针

函数与变量一样，在内存中具有类型和地址位置。因此，可以声明指向函数的指针，然后可将其用作另一个函数的参数。指向函数的指针声明如下：

```c
type (*fptr) ();
```

这告诉编译器，fptr 是指向返回类型值的函数的指针。*fptr 周围的括号是必要的。请记住，像这样的语句

```c
type *gptr ();
```

会将 gptr 声明为返回指向类型的指针的函数。

我们可以通过将函数名称赋给指针，使函数指针指向特定函数。例如，以下语句

```c
double mul(int, int);
double (*p1)();
p1 = mul;
```

将 p1 声明为指向函数的指针，将 mul 声明为函数，然后使 p1 指向函数 mul。要调用函数 mul，我们现在可以使用带参数列表的指针 p1。即，

```c
(*p1)(x,y) /* Function call */
```

等价于

```c
mul(x,y)
```

请注意 *p1 周围的括号。

### 示例 11.7：编写一个使用函数指针作为函数参数的程序。

图 11.12 显示了一个在给定值范围内打印函数值的程序。打印由函数 table 完成，它对 main 传递给它的函数进行求值。

使用 table 时，我们将参数 f 声明为指向函数的指针，如下所示：

```c
double (*f)();
```

函数返回的值为 double 类型。在以下语句中调用 table 时

```c
table (y, 0.0, 2.0, 0.5);
```

我们将指向函数 y 的指针作为第一个参数传递给 table。请注意，y 后面没有跟参数列表。

在 table 执行期间，语句

```c
value = (*f)(a);
```

调用 f 所指向的函数 y，并将参数 a 传递给它。因此，函数 y 在 0.0 到 2.0 的范围内以 0.5 的间隔进行求值。

同样，调用

```c
table (cos, 0.0, PI, 0.5);
```

将指向 cos 的指针作为其第一个参数传递，因此，函数 table 在 0.0 到 PI 的范围内以 0.5 的间隔对 cos 的值进行求值。

```c
#include <math.h>
#define PI 3.1415926
double y(double);
double cos(double);
double table(double (*f)(), double, double, double);
main()
{
   printf("Table of y(x) = 2*x*x-x+1\n\n");

   table(y, 0.0, 2.0, 0.5);
   printf("\nTable of cos(x)\n\n");
   table(cos, 0.0, PI, 0.5);
}
double table(double(*f)(),double min, double max, double step)
{
   double a, value;
   for(a = min; a <= max; a += step)
      value = (*f)(a);
      printf("%5.2f %10.4f\n", a, value);
}
double y(double x)
{
   return(2*x*x-x+1);
}
```

输出

```
Table of y(x) = 2*x*x-x+1
0.00   1.0000
0.50   1.0000
1.00   2.0000
1.50   4.0000
2.00   7.0000
Table of cos(x)
0.00   1.0000
0.50   0.8776
1.00   0.5403
1.50   0.0707
2.00   -0.4161
2.50   -0.8011
3.00   -0.9990
```

图 11.12 使用函数指针

## 兼容性和强制类型转换

声明为指针的变量不仅仅是指针类型变量。它也是指向特定基本数据类型（如字符）的指针。因此，指针始终有一个关联的类型。我们不能将一种类型的指针赋给另一种类型的指针，尽管它们的值都是内存地址。这称为指针不兼容。所有指针变量都存储内存地址，这些地址是兼容的，但不兼容的是它们所指向的底层数据类型。我们不能对不同类型的指针使用赋值运算符。但是，我们可以使用强制转换运算符在不兼容的指针类型之间进行显式赋值，就像对基本类型所做的那样。示例：

int x;
char *p;
p = (char *) & x;

在这种情况下，必须确保所有使用指针 p 的操作都正确应用强制转换。

我们有一个例外。例外是 void 指针（void *）。void 指针是一个 `generic pointer`，可以表示任何指针类型。所有指针类型都可以赋给 void 指针，void 指针也可以赋给任何指针而无需强制转换。void 指针创建如下：

void *vp;

请记住，由于 void 指针没有对象类型，因此不能对其进行解引用。

## 11.16 指针和结构

我们知道，数组名代表其第零个元素的地址。结构变量数组的名称也是如此。假设 `product` 是 `struct` 类型的数组变量。名称 `product` 表示其第零个元素的地址。考虑以下声明：

```c
struct inventory
{
 char name[30];
 int number;
 float price;
} product[2], *ptr;
```

此语句将 `product` 声明为包含两个元素的数组，每个元素的类型为 `struct inventory`，并将 `ptr` 声明为指向 `struct inventory` 类型数据对象的指针。赋值

```c
ptr = product;
```

将把 `product` 的第零个元素地址赋给 `ptr`。也就是说，指针 `ptr` 现在将指向 `product[0]`。其成员可以使用以下表示法访问。

```c
ptr->number
ptr->name
ptr->price
```

符号 `->` 称为箭头运算符（也称为成员选择运算符），由减号和大于号组成。请注意，`ptr->` 只是编写 `product[0]` 的另一种方式。

当指针 `ptr` 递增一时，它将指向下一条记录，即 `product[1]`。以下 `for` 语句将打印 `product` 数组所有元素的成员值。

```c
for(ptr = product; ptr < product+2; ptr++)
 printf("%s %d %f\n", ptr->name, ptr->number, ptr->price);
```

我们也可以使用表示法 `(*ptr).number`

来访问成员 `number`。（`*ptr` 周围的括号是必要的，因为成员运算符 `.` 的优先级高于运算符 `*`。

### 示例 11.18 编写一个程序以说明结构指针的用法。

图 11.19 显示了一个使用结构指针操作结构数组元素的程序。该程序突出了上述讨论的所有特性。请注意，指针 `ptr`（类型为 `struct invent`）也用作 `for` 循环中的循环控制索引。

```c
struct invent
{
 char name[20];
 int number;
 float price;
};
main()
{
 struct invent product[3], *ptr;
 printf("INPUT\n");
 for(ptr = product; ptr < product+3; ptr++)
 scanf("%s %d %f", ptr->name, &ptr->number, &ptr->price);
 printf("OUTPUT\n");
 ptr = product;
 while(ptr < product + 3)
 {
 printf("%-20s %5d %10.2f\n",
 ptr->name,
 ptr->number,
 ptr->price);
 ptr++;
 }
}
```

输出

```
INPUT
Washing_machine 5 7500
```
