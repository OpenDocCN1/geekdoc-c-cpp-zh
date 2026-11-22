

## 表 2.13 作为 C 表达式的数学公式

| 数学公式 | C 表达式 |
| :--- | :--- |
| 1. b² - 4ac | b * b - 4 * a * c |
| 2. a + b - c | a + b - c |
| 3. (a+b)/(c+d) | (a + b) / (c + d) |
| 4. 1/(1+x²) | 1 / (1 + x * x) |
| 5. a × -(b + c) | a * -(b + c) |

在 C 语言中，然而，分子和分母位于同一行。因此，通常需要使用括号将分子与分母分开，并清楚地指示表达式中运算符的求值顺序。上述公式在 C 中将写成

```
m = (y - b) / (x - a);
```

表 2.13 显示了用 C 重写的几个数学公式。

这些示例说明的要点可以总结如下：

- 始终在需要时使用运算符 * 明确指定乘法（公式 1 和 4）。
- 在需要控制运算符求值顺序时使用括号（公式 3 和 4）。
- 如果第二个是一元运算符，可以连续写出两个算术运算符（公式 5）。

## 数值不准确

处理 double 类型数据的问题之一是，有时在表示实数时会出现错误。就像十进制数系统中某些分数无法精确表示（例如，分数 1/3 是 0.333333 ... ），同样，某些分数也无法作为二进制数精确表示在 double 格式的尾数中。表示错误（有时称为舍入误差）将取决于尾数中使用的位数：位数越多，错误越小。

在处理非常大和非常小的实数时可能会出现错误。当你将一个大数和一个小数相加时，较大的数可能会“抵消”较小的数，从而导致取消错误。如果 x 比 y 大得多，那么 x + y 可能与 x 具有相同的值（例如，在某些计算机上，1000.0 + 0.0000001234 等于 1000.0）。

表示错误 由于将实数编码为有限位数的二进制数而引起的错误

取消错误 对数量级相差悬殊的操作数应用算术运算而导致的错误，较小操作数的效果丢失

算术下溢
将非常小的计算结果表示为零的错误

算术上溢
试图表示过大的计算结果的错误

如果两个非常小的数相乘，结果可能太小而无法准确表示，因此将被表示为零。这种现象称为算术下溢。同样，如果两个非常大的数相乘，结果可能太大而无法表示。这种现象称为算术上溢，不同的 C 编译器以不同方式处理。（在处理非常大的整数值时也可能发生算术上溢。）

## 案例研究 超市硬币处理器

本案例研究演示了 int 类型数据（使用 / 和 %）和 char 类型数据的操作。

### 问题

你正在为放置在超市前台的机器起草软件，用于将零钱转换为个性化的信用单。在此草稿中，用户将手动输入收集中每种硬币的数量，但在最终版本中，这些数量将由与机器中的计数设备接口的代码提供。

### 分析

要解决此问题，你需要获取客户的首字母，用于个性化信用单，以及每种硬币（美元、25 美分硬币、10 美分硬币、5 美分硬币和 1 美分硬币）的数量。根据这些数量，你可以确定硬币的总价值（以美分计）。一旦有了该数字，你可以使用 100 作为除数进行整数除法以获取美元价值；此除法的余数将是剩余的零钱。在数据要求中，将以美分计的总价值（total_cents）列为程序变量，因为它作为计算过程的一部分是需要的，但不是必需的问题输出。

### 数据要求

### 问题输入

```
char first, middle, last    /* a customer's initials */
int dollars         /* number of dollars */
int quarters        /* number of quarters */
int dimes           /* number of dimes */
int nickels         /* number of nickels */
int pennies         /* number of pennies */
```

### 问题输出

```
int total_dollars    /* total dollar value */
int change           /* leftover change    */
```

### 其他程序变量

```
int total_cents      /* total value in cents */
```

### 设计

### 初始算法

- 1. 获取并显示客户的首字母。
- 2. 获取每种硬币的数量。
- 3. 计算以美分计的总价值。
- 4. 查找美元价值和零钱。
- 5. 显示美元价值和零钱。

步骤 3 和 4 可能需要细化。它们的细化如下：

### 步骤 3 细化

- 3.1 查找每种硬币相当于的便士价值并将这些值相加。

### 步骤 4 细化

- 4.1 total_dollars 是 total_cents 与 100 的整数商。
- 4.2 change 是 total_cents 与 100 的整数余数。

### 实现

程序如图 2.13 所示。语句

```
scanf("%c%c%c", &first, &middle, &last);
printf("\n%c%c%c, please enter your coin information.\n",
       first, middle, last);
```

将三个数据字符复制到 first、middle 和 last 中，并将这些字符作为指令的一部分显示给客户。

语句

```
total_cents = 100 * dollars + 25 * quarters + 10 * dimes +
              5 * nickels + pennies;
```

实现算法步骤 3.1。语句

```
total_dollars = total_cents / 100;
change = total_cents % 100;
```

实现步骤 4.1 和 4.2。最后对 printf 的调用显示结果。

### 图 2.13 超市硬币价值程序

```
/*
 * Determines the value of a collection of coins.
 */
#include <stdio.h>
main(void)
{
    char first, middle, last; /* input - 3 initials */
    int pennies, nickels; /* input - count of each coin type */
    int dimes, quarters; /* input - count of each coin type */
    int dollars; /* input - count of each coin type */
    int change; /* output - change amount */
    int total_dollars; /* output - dollar amount */
    int total_cents; /* total cents */
    /* Get and display the customer's initials. */
    printf("Type in your 3 initials and press return>");
    scanf("%c%c%c", &first, &middle, &last);
    printf("\n\nPlease enter your coin information.\n",
           first, middle, last);
    /* Get the count of each kind of coin. */
    printf("Number of $ coins > ");
    scanf("%d", &dollars);
    printf("Number of quarters>");
    scanf("%d", &quarters);
    printf("Number of dimes > ");
    scanf("%d", &dimes);
    printf("Number of nickels > ");
    scanf("%d", &nickels);
    printf("Number of pennies > ");
    scanf("%d", &pennies);
    /* Compute the total value in cents. */
    total_cents = 100 * dollars + 25 * quarters + 10 * dimes +
                  5 * nickels + pennies;
    /* Find the value in dollars and change. */
    total_dollars = total_cents / 100;
    change = total_cents % 100;
    /* * Display the credit slip with value in dollars and change. */
    printf("\n\n\t\t\t Coin Credit\nDollars: %d\nChange: %d cents\n",
           first, middle, last, total_dollars, change);

    return (0);
}
```

```
Type in your 3 initials and press return> JRH
JRH, please enter your coin information.
Number of $ coins > 2
Number of quarters > 14
Number of dimes > 12
Number of nickels > 25
Number of pennies > 131
JRH Coin Credit
Dollars: 9
Change: 26 cents
```

### 测试

要测试此程序，请尝试运行一组硬币组合，这些组合可产生精确的美元金额且没有剩余零钱。例如，1 美元、8 个 25 美分硬币、0 个 10 美分硬币、35 个 5 美分硬币和 25 个 1 美分硬币应产生 5 美元和 0 美分的值。然后将便士数量增加和减少 1（26 个和 24 个便士），以确保这些情况也得到正确处理。

## 第 2.5 节练习

### 自查

- 1. a. 用 7 和 22 作为操作数求值以下表达式。
   - 22 / 7   7 / 22   22 % 7   7 % 22
   - 对以下整数对重复此练习：
- b. 15, 16
- c. 3, 23
- d. -3, 16

