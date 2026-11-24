

![](img/bbbd8c71a6bd5bba7787e429c04163d6_245_0.png)

## 我爱 C 语言编程

With this new construct, a counting loop, our first two while loop examples become simplified. Here are code segments that execute the first two while loop examples:

```
int count;
for (count=0; count<10; count=count++)
    printf("I love C Programming!\n");
```

```
int count;
for (count=0; count<10; count=count++)
    printf("%d. I love C Programming!\n", count+1);
```

请注意，如果我们按照循环规则，完全像处理 while 循环那样逐步执行，我们将执行完全相同的指令序列并得到完全相同的输出。请回顾，count++ 是 count = count+1 的简写形式，如第 6.11 节所述。

## 简写赋值

一般来说，正如我们所见，更新变量值的典型做法是向其加上某个值。此外，我们还可以从变量中减去某个值、将变量乘以某个值、将变量除以某个值，或对变量取模。

这些操作都采用以下通用语法：

```
<var> = <var> <op> <expression>;
```

C 语言为任何这种形式的语句提供的等效简写表示如下：

```
<var><op>= <expression>
```

因此，语句

```
count = count + 2*x + 1;
```

可以重写为

```
count += 2*x + 1;
```

运算符 += 的优先级低于任何常规算术运算符，因此无需在表达式 2*x + 1 周围加括号。虽然不需要，但加上这些括号也是完全可以的。一般来说，如果你记不住优先级规则，就按需要的运算顺序在表达式周围加上括号即可。

## 求和示例再探

使用 for 循环，求和示例也变得更加简单：

```
#include <stdio.h>

#define MAX_TERM 100

int main() {
    int sum = 0, count;

    for (count = 1; count <= MAX_TERM; count++)
        sum += count;

    printf("The total is %d.\n", sum);
    return 0;
}
```

请注意，我们的简化使循环体只包含一条语句，因此不再需要语句块。此外，从视觉上看 for 循环，很容易看出我们正在从 1 计数到 MAX_TERM，并将每个项加到 sum 中。本质上，for 循环中的三个部分提供了关于循环结构所需的所有信息：从哪里开始、到哪里结束，以及每次循环迭代后变化多少。

例如，我们可以修改上面的示例，将 1、3、5、...、99 相加，如下所示：

```
for (count = 1; count <= MAX_TERM; count+=2)
    sum += count;
```

注意：我们还应将 MAX_TERM 改为 99。

希望这些示例能清楚地说明，for 循环增强了几乎任何“计数”循环的可读性，因为所有与循环运行次数相关的信息都位于同一位置。

还应注意的是，良好的编程风格是：除了在增量语句中，绝不在其他地方更改计数变量的值。虽然计数变量可以且应该在循环体中使用，但不应在那里更改它，因为这会使确定循环运行次数变得困难得多。

## 小费表示例

许多人在餐厅计算小费时感到烦恼。为了帮助这些人，我们可以编写一个程序来创建自定义小费表。该表将列出美元金额，可能从 10 到 100，以及每个金额对应的小费。对于这个特定示例，我们将使用 15% 作为小费百分比，但这将是一个可以轻松更改的常量。

请注意，这个程序与我们依次打印每个数字的程序类似。唯一的区别是我们需要连同每个数字一起打印小费。也就是说，我们必须将计数变量（将代表餐费的美元数）乘以小费百分比。

以下是程序：

```
#include <stdio.h>

#define TIP_RATE 0.15
#define MIN_PRICE 10
#define MAX_PRICE 100

int main(void) {
    int price;
    double tip_amt;

    printf("Price\tTip\n");
    for (price = MIN_PRICE; price <= MAX_PRICE; price++) {
        tip_amt = price*TIP_RATE;
        printf("$%d\t$%.2f\n", price, tip_amt);
    }

    return 0;
}
```

这里的关键思想是，我们在循环体中同时使用循环计数变量和关于它的表达式。

以下是该程序的一些自然扩展：

- 1) 从用户处读取小费率、最低价格和最高价格，而不是将它们定义为常量。
- 2) 按不同的美元增量打印图表（例如每 $2 或 $5 美元）。

## 在数字列表中查找最大值（或最小值）

编程中非常常见的任务是确定一组数字中的最大值或最小值。考虑以下示例，我们要求用户输入一组考试成绩，然后打印出最高分。关键思想是保留一个存储当前已见最大值的变量（最初将是输入的第一个值！）。然后，在读取新数字时，检查它们是否大于当前最大值。如果是，则更新最大值以反映这一新信息。

以下是程序：

```
#include <stdio.h>

int main() {
    int numtests, score, max, i;

    printf("How many scores do you need to enter?\n");
    scanf("%d", numtests);

    printf("Please enter each score.\n");
    scanf("%d", &max);

    for (i=1; i<numtests; i++) {
        scanf("%d", &score);

        if (score > max)
            max = score;
    }

    printf("The highest test score was %d.\n", max);
    return 0;
}
```

在这个解决方案中，有几点需要注意：

- 1) 我们直接将第一个分数读入变量 max，因为在一开始，这就是已见的最大值。
- 2) 我们的计数变量名为 i。这是 C 程序员中非常常见的约定。如果需要，j 和 k 也用作第二和第三个计数变量。
- 3) 我们将 i 初始化为 1，以表示我们已经读入了一个值。通常，这个循环会从 0 开始，作为一个基于 0 的循环。我们可以从布尔表达式中看出这一点，因为它要求 i 严格小于 numtests。

让我们逐步跟踪这个程序，以便发现它是如何工作的。对于这个示例，假设用户输入了以下 5 个考试成绩：78、93、74、94 和 89。

在循环开始之前，我们的情况如下：

| numtests | 5 | max | 78 |
|---|---|---|---|
| score | ? | i | ? |

进入循环时，我们将 i 设置为 1，检查布尔条件（为真），并进入循环。我们用 scanf 读取 93，现在我们的情况是：

| numtests | 5 | max | 78 |
|---|---|---|---|
| score | 93 | i | 1 |

接下来，我们执行 if 语句，发现 score 大于 max，这意味着我们必须将 max 的值更改为 93。基本上，如果我们读入的新数字高于迄今所见的数字，我们必须更新迄今所见的最佳值：

| numtests | 5 | max | 93 |
|---|---|---|---|
| score | 93 | i | 1 |

现在，我们回到循环顶部并执行增量语句，将 i 更改为 2。这仍然小于 numtests，因此我们将 74 读入 score：

| numtests | 5 | max | 93 |
|---|---|---|---|
| score | 74 | i | 2 |

当我们将 score 与 max 比较时，它不更大，因此我们不进入 if 语句。然后我们回到顶部并将 i 递增到 3。然后我们读取下一个分数 94：

| numtests | 5 | max | 93 |
|---|---|---|---|
| score | 94 | i | 3 |

由于 score 现在大于 max，我们将把 max 更改为 94。然后我们将更新 i 到 4：

| numtests | 5 | max | 94 |
|---|---|---|---|
| score | 94 | i | 4 |

我们进入最后一次循环迭代，因为 i 仍然小于 numtests。我们将 89 读入 score：

| numtests | 5 | max | 94 |
|---|---|---|---|
| score | 89 | i | 4 |

由于 score 不大于 max，我们结束循环迭代，然后将 i 更改为 5：

| numtests | 5 | max | 94 |
|---|---|---|---|
| score | 89 | i | 5 |

现在，当我们检查布尔条件时，它为假，我们退出循环。max 中存储的值 94 确实代表输入的最高考试分数。

以下是值得考虑的该程序的一些自然扩展：

- 1) 在列表中查找最小的考试分数。
- 2) 打印最大考试分数以及它在列表中出现的次数。

## 逗号运算符

逗号允许我们分隔两条语句，有时用于 for 循环。特别是，如果我们需要在整个循环中初始化和/或递增两个变量，可以用逗号分隔我们的两条语句：

```
i = 1, j = 1;
```

考虑一个程序，我们想要打印 2 的幂的图表，它大致如下开始：

```
n   2 to the n
0   1
1   2
2   4
3   8
```

