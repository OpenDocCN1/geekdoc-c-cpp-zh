

在这种情况下，vowels[0] 存储字符 'e'，vowels[1] 存储字符 'b'，以此类推。我们将在 8.1 节和 8.2 节中进一步讨论此问题。

## 第 7.1 节练习

### 自查

- 1. x3 和 x[3] 在含义上有什么区别？

- 2. 对于声明
  int list[8];

  为数据存储分配了多少个内存单元？可以存储什么类型的数据？如何引用数组的第一个元素？最后一个元素？

- 3. 声明一个数组用于存储 0 到 10 整数的平方根，并声明第二个数组用于存储相同整数的立方。

## 7.2 数组下标

我们使用下标来区分各个数组元素，并指定要操作哪个数组元素。可以使用任何 int 类型的表达式作为数组下标。但是，要创建有效的引用，该下标的值必须介于 0 和声明数组大小减 1 之间。

### 示例 7.3

理解数组下标值与数组元素值之间的区别至关重要。图 7.1 中的原始数组 x 如下。带下标的变量 x[i] 引用此数组的特定元素。如果 i 的值为 0，则下标值为 0，引用 x[0]。在这种情况下，x[0] 的值为 16.0。如果 i 的值为 2，则下标值为 2，x[i] 的值为 6.0。如果 i 的值为 8，则下标值为 8，我们无法预测 x[i] 的值，因为下标值超出了允许范围。

| x[0] | x[1] | x[2] | x[3] | x[4] | x[5] | x[6] | x[7] |
|---|---|---|---|---|---|---|---|
| 16.0 | 12.0 | 6.0 | 8.0 | 2.5 | 12.0 | 14.0 | -54.5 |

### 示例 7.4

表 7.2 列出了涉及上述数组 x 的一些示例语句。假设变量 i 为 int 类型，值为 5。请确保您理解每条语句。

### 表 7.2 操作数组 x 的代码片段

| Statement | Explanation |
| :--- | :--- |
| `i = 5;` | |
| `printf("%d % .1f\n", 4, x[4]);` | 显示 4 和 2.5（x[4] 的值） |
| `printf("%d % .1f\n", i, x[i]);` | 显示 5 和 12.0（x[5] 的值） |
| `printf("% .1f\n", x[i] + 1);` | 显示 13.0（x[5] 的值加 1） |
| `printf("% .1f\n", x[i] + i);` | 显示 17.0（x[5] 的值加 5） |
| `printf("% .1f\n", x[i + 1]);` | 显示 14.0（x[6] 的值） |
| `printf("% .1f\n", x[i + i]);` | 无效。尝试显示 x[10] |
| `printf("% .1f\n", x[2 * i]);` | 无效。尝试显示 x[10] |
| `printf("% .1f\n", x[2 * i - 3]);` | 显示 -54.5（x[7] 的值） |
| `printf("% .1f\n", x[(int)x[4]]);` | 显示 6.0（x[2] 的值） |
| `printf("% .1f\n", x[i++]);` | 显示 12.0（x[5] 的值）；然后将 6 赋给 i |
| `printf("% .1f \n", x[--i]);` | 将 5（6 - 1）赋给 i，然后显示 12.0（x[5] 的值） |
| `x[i - 1] = x[i];` | 将 12.0（x[5] 的值）赋给 x[4] |
| `x[i] = x[i + 1];` | 将 14.0（x[6] 的值）赋给 x[5] |
| `x[i] - 1 = x[i];` | 非法赋值语句 |

尝试显示不在数组中的元素 x[10] 的两次操作可能会导致运行时错误，但更有可能打印错误结果。考虑使用 (int)x[4] 作为下标表达式的 printf 调用。由于该表达式的值为 2，打印的是 x[2]（而不是 x[4]）的值。如果 (int)x[4] 的值不在 0 到 7 的范围内，则将其用作下标表达式将不会引用有效的数组元素。

### 数组下标

**语法：** `aname [subscript]`

**示例：** `b[i + 1]`

**解释：** 下标可以是任何 int 类型的表达式。每次在程序中遇到带下标的变量时，都会对下标求值，其值决定引用数组 aname 的哪个元素。

> 注意：程序员有责任验证 *下标* 是否在声明范围内。如果下标有误，将进行无效引用。虽然偶尔会打印运行时错误消息，但更多情况下，无效引用会导致程序员难以定位来源的副作用。副作用也可能导致程序结果错误。

## 第 7.2 节练习

### 自查

- 1. 执行表 7.2 中的有效语句后，显示数组 x 的内容。

- 2. 对于练习 1 中派生的新数组，描述当 i = 2 时执行表 7.2 中的有效语句会发生什么。

## 7.3 使用 for 循环进行顺序访问

我们经常希望按顺序处理数组的元素，从第 0 个元素开始。示例包括将数据扫描到数组中或打印其内容。在 C 语言中，可以使用 *索引 for* 循环轻松完成此处理，这是一种计数循环，其循环控制变量从 0 运行到数组大小减 1。使用循环计数器作为数组 *索引*（下标）可依次访问每个数组元素。

### 示例 7.5

以下数组 *square* 将用于存储 0 到 10 整数的平方（例如，square[0] 为 0，square[10] 为 100）。我们假设名称 SIZE 已定义为 11。

```
int square[SIZE], i;

The for loop

for (i = 0; i < SIZE; ++i)
    square[i] = i * i;
```

如所示，初始化此数组。

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] | [10] |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 |

## 使用数组进行统计计算

数组的一个常见用途是存储一组相关数据值。存储这些值后，我们可以执行一些简单的统计计算。在图 7.2 中，我们使用数组 x 为此目的。

### 图 7.2 打印差值表的程序

```
/*
 * Computes the mean and standard deviation of an array of data and displays
 * the difference between each value and the mean.
 */
/* */
#include <stdio.h>
#include <math.h>
#define MAX_ITEM 8    /* maximum number of items in list of data    */

int
main(void)
{
    double x[MAX_ITEM],    /* data list             */
        mean,              /* mean (average) of the data   */
        st_dev,            /* standard deviation of the data */
        sum,               /* sum of the data            */
        sum_sqr;           /* sum of the squares of the data */
    int
        i;
    /* Gets the data             */
    printf("Enter %d numbers separated by blanks or <return>\n> ",
        MAX_ITEM);
    for (i = 0; i < MAX_ITEM; ++i)
        scanf("%lf", &x[i]);
    /* Computes the sum and the sum of the squares of all data    */
    sum = 0;
    sum_sqr = 0;
    for (i = 0;  i < MAX_ITEM; ++i) {
        sum += x[i];
        sum_sqr += x[i] * x[i];
    }
/* Computes and prints the mean and standard deviation */
mean = sum / MAX_ITEM;
st_dev = sqrt(sum_sqr / MAX_ITEM - mean * mean);
printf("The mean is %.2f.\n", mean);
printf("The standard deviation is %.2f.\n", st_dev);
/* Displays the difference between each item and the mean */
printf("\nTable of differences between data values and mean\n");
printf("Index Item Difference\n");
for (i = 0; i < MAX_ITEM; ++i)
printf("%3d%4c%9.2f%5c%9.2f\n", i, ' ', x[i], ' ', x[i] - mean);
return(0);
}
```

输入 8 个数字，用空格或 <return> 分隔
> 16 12 6 8 2.5 12 14 -54.5
平均值为 2.00。
标准差为 21.75。

| 索引 | 项目 | 差值 |
|---|---|---|
| 0 | 16.00 | 14.00 |
| 1 | 12.00 | 10.00 |
| 2 | 6.00 | 4.00 |
| 3 | 8.00 | 6.00 |
| 4 | 2.50 | 0.50 |
| 5 | 12.00 | 10.00 |
| 6 | 14.00 | 12.00 |
| 7 | -54.50 | -56.50 |

图 7.2 中的程序使用三个 for 循环来处理数组 x。常量宏 MAX_ITEM 决定数组的大小。变量 i 在每个循环中用作循环控制变量和数组下标。

第一个 for 循环，
for (i = 0; i < MAX_ITEM; ++i)
scanf("%lf", &x[i]);
将一个输入值存储到数组 x 的每个元素中（第一个项放在 x[0]，下一个放在 x[1]，以此类推）。对于 i 从 0 到 7 的每个值，都会重复调用 scanf；每次重复都会获取一个新数据值并将其存储在 x[i] 中。下标 i 决定哪个数组元素接收下一个数据值。

