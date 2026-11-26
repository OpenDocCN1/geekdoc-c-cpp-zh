

squareSum 接收两个有理数 a 和 b，并计算它们的平方和 a^2 + b^2。函数原型为

```
double squareSum(double, double);
```

函数定义为

```
double squareSum(double a, double b) {
    return (a * a + b * b);
}
```

清单 7.3 给出了使用该函数的一些示例，展示了如何按值传递其参数。

```
1 #include <stdio.h>
2
3 double squareSum(double, double);
4
5 main() {
6     double x, y, q;
7     int k;
8     x = 3.14;
9     y = 2.;
10    q = squareSum(x, y);
11    printf("first sum of squares = %f\n", q);
12    q = squareSum(6, 2 * 2);
13    printf("second sum of squares = %f\n", q);
14    k = 2;
15    q = squareSum(x, k);
16    printf("third sum of squares = %f\n", q);
17}
18
19 double squareSum(double a, double b) {
20   return (a * a + b * b);
21 }
```

### 清单 7.3 按值传递参数的示例。

执行清单 7.3 中程序的结果是

```
first sum of squares = 13.859600
second sum of squares = 41.000000
third sum of squares = 13.859600
```

在清单 7.3 的第 10 行，函数 squareSum 以 double 类型的参数 x 和 y 被调用。相应地，函数接收到的输入是 x 和 y 在该时刻的值，即 3.14 和 2，已采用 double 表示。它计算它们的平方和，并将其返回给调用程序，赋给变量 Q。在第 12 行，同一函数以常数整数列表（即 6 和乘积 2 * 2）被调用。在函数计算它们的平方和之前，这两个整数会被转换为 double。最后，在第 15 行，参数列表由 double 类型变量 x 和等于 2 的 int 类型变量 k 组成。函数的输入是 x 的值 3.14 以及将整数值 2 转换为 double 后得到的值 2.0。结果与第 10 行相同。

清单 7.3 还展示了按值传递机制的另一个重要方面。即，函数定义中使用的变量名与调用该函数时包含的变量名之间不存在任何关系。squareSum 的定义包含变量 a 和 b，而各种函数调用中出现其他变量或常数。重要的是函数被调用时参数的值。函数定义中分配给参数的名称称为形式参数，有时也称为实际参数。这些名称仅在函数作用域内可见，因此它们可以是主函数或其他函数中已使用的名称的重复，而不会产生进一步后果。当函数被调用时，其参数列表中的每个形式参数都会关联一个实际参数。这个实际参数（也可以是常数）仅在调用函数的作用域内可见。每个实际参数的值都会传递给被调用函数，并赋给相应的形式参数。

一个可能显而易见但重要的细节是，参数列表的顺序至关重要。函数通过将输入值关联到仅在函数内部可见的变量来处理这些值。关联是由参数在圆括号 () 中出现的顺序建立的。函数 squareSum 计算 a^2 + b^2（这显然等于 b^2 + a^2），将第一个接收到的值关联到变量 a，将第二个值关联到变量 b。如果我们考虑一个计算平方差 a^2 - b^2 的函数，如清单 7.4 所示，参数顺序的重要性就更加明显了。

清单 7.4 中的程序在主函数和 squareDiff 函数中都使用名称 a 和 b，以明确强调函数参数中顺序的重要性。该程序的目的是计算差值 5^2 - 4^2，这显然等于 9。函数 squareDiff 计算第一个参数的平方与第二个参数的平方之差。`squareDiff` 函数的这些参数通常称为 `a` 和 `b`。

```
#include <stdio.h>

double squareDiff(double, double);

main() {
    double a, b, q;
    a = 4.;
    b = 5.;
    q = squareDiff(b, a);
    printf("Difference of squares = %f\n", q);
    q = squareDiff(a, b);
    printf("Difference of swapped squares = %f\n", q);
}

double squareDiff(double a, double b) {
    return (a * a - b * b);
}
```

### 清单 7.4 函数中的参数顺序。

在清单 7.4 的第 9 行，程序以第一个参数 `b`（等于 5）和第二个参数 `a`（等于 4）调用函数 `squareDiff`。第 9 行使用的名称对函数 `squareDiff` 无关紧要，该函数接收的输入值为 5 和 4。函数根据参数名称序列将这些值赋给其变量 `a` 和 `b`，并返回 9。在清单 7.4 的第 11 行，我们交换了变量 `a` 和 `b` 的顺序。第 11 行的参数顺序看起来可能与第 15 行一致。然而，第一个参数现在等于 4，第二个参数等于 5，函数返回的值是 -9 而不是 9。

按值传递机制有两个重要后果：

- (1) 不可能更改调用函数中变量的值，即使它们是被调用函数的输入参数；
- (2) 不能直接将数组传递给函数（除非你想在形式参数中显式指定数组的元素，这在实践中通常是不可能的）。

第一个点需要更深入的考虑。让我们考虑一个经典示例，即交换两个变量的内容。清单 7.5 包含一个似乎交换两个变量 `x` 和 `y` 值的程序。

### 程序的输出是

交换前，x = 3.140000，y = 2.720000
交换后，x = 3.140000，y = 2.720000

```
#include <stdio.h>

void wrongSwap(double, double);

main()
{
    double x, y;

    x = 3.14;
    y = 2.72;
    printf(" before the swap, x = %f, y = %f\n", x, y);
    wrongSwap( x, y);
    printf(" after the swap, x = %f, y = %f\n", x, y);
}

void wrongSwap(double a, double b) {
    double temp;

    temp = a;
    a = b;
    b = temp;
}
```

### 清单 7.5 交换变量的错误程序。

由于变量 x 和 y 在调用 wrongSwap 函数前后的值相同，它们并未实际交换。原因很简单：交换发生在 wrongSwap 函数作用域内的变量 a 和 b 之间，这对主函数中可见的变量 x 和 y 没有任何影响。请注意，wrongSwap 已被声明为 void，因为它不会向调用函数返回任何值。我们能否将 wrongSwap 的类型更改为返回交换后的值？不幸的是，使用我们迄今学习过的变量类型，这是不可能的。确实，return 语句返回表达式或变量的单个值，而在此示例中，两个变量的值都发生了变化。不过，可以使用单个 return 语句向调用函数返回多个值，即使用一种称为 struct 的结构化变量类型。struct 使得可以一次操作多个数据。这在第 9.3 节中讨论，因此我们目前不分析这种可能性。上述两个问题（更改输入变量和传递数组）都可以通过将指针用作函数参数来解决。这种机制的工作原理在第 7.3 节中解释。

## 7.3 指针和数组参数

假设我们有一个指针作为函数的参数。一如既往，该指针的值会传递给被调用函数。让我们再次考虑交换两个变量的情况，定义另一个函数 swap，它接收要交换的变量的地址，而不是值。

```
void swap(double *a, double *b) {
double temp;
temp = *a;
*a = *b;
*b = temp;
}
```

### 清单 7.6 交换变量的正确函数。

首先，我们需要重新定义函数原型。确实，形式参数列表应包含两个指向 double 的指针，将原型更改为

```
void swap(double *a, double *b);
```

也可以写成

```
void swap(double *, double *);
```

因为在原型中指示形式参数的名称不是强制性的，只需指示它们的数量和类型。系统 double * 表示该参数是指向 double 的指针（由星号 * 指示）。我们现在重写清单 7.5 中的程序，在 main 中调用 swap 函数，并将变量 x 和 y 的指针作为参数传递给它，

```
swap(&x, &y);
```

我们还编写 swap 函数的代码，使其交换它接收到的两个地址的内容，如清单 7.6 所示。

执行清单 7.6 中程序的结果

> 交换前，x = 3.140000，y = 2.720000
> 交换后，x = 2.720000，y = 3.140000

如所愿。在清单 7.5 的第 10 行，我们以两个实际参数 x 和 &y 调用 swap 函数，即需要交换的两个变量的指针。例如，假设 &x 等于十六进制的 0xbffff7a0。swap 函数接收指针的两个值

