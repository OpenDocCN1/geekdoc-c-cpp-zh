

## 图 5.14 使用 do-while 语句验证输入

```
/*
 * Returns the first integer between n_min and n_max entered as data.
 *
 * Pre : n_min <= n_max
 * Post: Result is in the range n_min through n_max.
 *
int
get_int (int n_min, int n_max)
{
    int     in_val,           /* input - number entered by user */
        status;               /* status value returned by scanf   */
    char    skip_ch;          /* character to skip                */
    int     error;            /* error flag for bad input         */
    /* Get data from user until in_val is in the range.   */
    do
    {   /* No errors detected yet.    */
        error = 0;
        /* Get a number from the user.    */
        printf("Enter an integer in the range from %d ", n_min);
        printf("to %d inclusive> ", n_max);
        status = scanf("%d", &in_val);

        /* Validate the number.   */
        if (status == 1)  { /* in_val didn't get a number   */
            error = 1;
            scanf("%c", &skip_ch);
            printf("\nInvalid character >>%c<<. ", skip_ch);
            printf("Skipping rest of line.\n");
        } else if (in_val < n_min || in_val > n_max) {
            error = 1;
            printf("Number %d is not in range.\n", in_val);
        }

        /* Skip rest of data line.    */
        do
        {   scanf("%c", &skip_ch);
        } while (skip_ch != '\n');
    } while (error);

    return (in_val);
}
```

```
Enter an integer in the range from 10 to 20 inclusive> @20
Invalid character >>@>>. Skipping rest of line.
Enter an integer in the range from 10 to 20 inclusive> 20
Number 2 is not in range.
Enter an integer in the range from 10 to 20 inclusive> 20
```

在检查有效输入时，do-while 通常是首选结构。一旦图 5.14 的输入循环从 scanf 接收到表示错误的状态码，循环体就会显式扫描并回显错误字符，跳过输入行的其余部分，并设置错误标志，以便循环再次执行，从而允许输入新的（希望是有效的）输入。图 5.14 中使用的 do-while 还可防止在用户键入无效字符时出现无限输入循环。

## 第 5.8 节练习

### 自查

- 1. 以下哪个代码段是实现哨兵控制循环的更好方法？为什么？

    ```
    scanf("%d", &num);
    while (num != SENT) {
       /* process num */
       scanf("%d", &num);
    }
    ```

    ```
    do {
       scanf("%d", &num);
       if (num != SENT) {
          /* process num */
       }
    } while (num != SENT);
    ```

- 2. 使用不含循环体中决策的 do-while 语句重写以下代码：

    ```
    sum = 0;
    for (odd = 1; odd < n; odd = odd + 2)
       sum = sum + odd;
    printf("Sum of the positive odd numbers less than %d is %d\n",
       n, sum);
    ```

    在什么情况下，重写后的代码会打印出错误的和？

- 1. 设计一个交互式输入循环，扫描整数对，直到遇到第一个整数能整除第二个整数的对为止。

## 5.9 迭代逼近

数值分析是数学和计算机科学的一个分支，旨在为解决计算问题开发算法。数值分析的问题包括求解方程组、对矩阵进行运算、求方程的根以及进行数学积分。下一个案例研究说明了一种迭代逼近方程根的方法。

## 图 5.15 方程 f(x) = 0 的六个根

![](img/944e01ebbdc28f505e9d5f582696b394_297_0.png)

root（函数的零点）使函数结果为零的函数自变量值

许多现实问题可以通过求解方程的根来解决。如果 f(k) 等于零，则值 k 是方程 f(x) = 0 的一个根。如果我们绘制函数 f(x) 的图像，如图 5.15 所示，则方程的根是 x 轴与函数图像相交的点。方程 f(x) = 0 的根也称为函数 f(x) 的零点。

二分法是逼近方程 f(x) = 0 根的一种方法。该方法反复生成近似根，直到发现真根，或找到与真根相差小于 epsilon 的近似根，其中 epsilon 是一个非常小的常数（例如 0.0001）。如果我们能将真根和近似根隔离在长度小于 epsilon 的同一区间内，就可以找到该近似根。在下一个案例研究中，我们将开发一个函数来实现这种迭代逼近方法。

### 函数参数

虽然我们可以开发一个二分函数来查找某个指定函数的根，但如果我们可以通过在调用中仅指定函数名来调用它来查找任何函数的根，那么我们的二分例程将更加有用。为此，我们必须能够将函数包含在另一个函数的参数列表中。声明函数参数只需在参数列表中包含该函数的原型即可。例如，如果你想编写一个名为 evaluate 的函数，在三个不同点求值另一个函数并显示结果，请按图 5.16 所示编写 evaluate。然后，你可以使用接受类型 double 参数并返回类型 double 结果的库函数调用 evaluate，也可以使用符合这些条件的自定义函数调用它。表 5.6 显示了两次 evaluate 调用及其生成的输出。

| 调用 Evaluate | 生成的输出 |
| :--- | :--- |
| `evaluate(sqrt, 0.25, 25.0, 100.0);` | `f(0.25000) = 0.500000`<br>`f(25.00000) = 5.000000`<br>`f(100.00000) = 10.000000` |
| `evaluate(sin, 0.0, 3.14159, 0.5 * 3.14159);` | `f(0.00000) = 0.000000`<br>`f(3.14159) = 0.000000`<br>`f(1.57079) = 1.000000` |

```
/*
 * Evaluate a function at three points, displaying results.
 */
void evaluate(double f(double f_arg), double pt1, double pt2, double pt3)
{
    printf("f(%5.5f) = %5.5f\n", pt1, f(pt1));
    printf("f(%5.5f) = %5.5f\n", pt2, f(pt2));
    printf("f(%5.5f) = %5.5f\n", pt3, f(pt3));
}
```

## 案例研究 查找根的二分法

### 问题

开发一个函数 `bisect`，用于逼近在包含奇数个根的区间上函数 `f` 的根。

### 分析

调用函数 `bisect` 的程序应首先列出函数值，以找到适合查找根的区间。如果在某个区间内出现符号变化，则该区间必须包含奇数个根。图 5.17 显示了两个这样的区间。如果没有符号变化，该区间可能不包含任何根。
假设 `[x_l, x_r]`（从 `x_left` 到 `x_right`）是一个发生符号变化且恰好包含一个根的区间。此外，

## 图 5.17 符号变化意味着奇数个根

![](img/944e01ebbdc28f505e9d5f582696b394_299_0.png)

假设函数 f(x) 在该区间上是连续的。如果我们通过使用公式计算其中点 x_mid 来二分该区间

```
x_{mid} = \frac{x_{left} + x_{right}}{2.0}
```

会有三种可能的结果：根位于区间的下半部分 [x_left, x_mid]；根位于区间的上半部分 [x_mid, x_right]；或者 f(x_mid) 为零。图 5.18 以图形方式展示了这三种可能性。

第四种可能性是区间长度小于 epsilon。在这种情况下，区间内的任何点都是可接受的根近似值。

### 数据需求

```
Problem Inputs
double x_left     /* left endpoint of interval     */
double x_right    /* right endpoint of interval    */
double epsilon    /* error tolerance               */
double f(double farg) /* function whose root is sought */

Problem Outputs
double root       /* approximate root of f         */
```

### 设计

用于查找根的初始区间由输入参数 x_left 和 x_right 定义。在搜索该区间之前，我们必须验证它包含奇数个根。如果是，我们需要反复二分该区间，搜索包含奇数个根的那一半，直到找到真根，或直到要搜索的区间长度小于 epsilon。

