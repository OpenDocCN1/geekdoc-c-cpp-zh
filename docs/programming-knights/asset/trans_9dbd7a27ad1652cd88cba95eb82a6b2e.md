
## 重复

## 8.1 while 循环

### 动机

使用当前工具集，多次重复一条简单语句非常乏味。目前我们打印十次 'I love C Programming!' 的唯一方法如下：

```
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
printf("I love C Programming!");
```

使计算机强大的部分在于其快速重复许多指令的能力。但是，显然，像上面这样手动多次复制指令集会让任何人都讨厌 C 语言。幸运的是，C 语言为我们提供了多种重复工具，我们只需指定想要重复的语句以及确定重复次数的方式。

### 定义

while 循环是 C 语言中三种循环中最简单的一种。循环语法如下：

```
while (<Boolean expression>)
stmt;
```

其执行方式如下：

- 1) 求值布尔表达式
- 2) 如果为真，执行该语句，然后返回步骤 1。
- 3) 否则，继续执行 while 语句之后的内容。

重复的关键在于，如果布尔表达式为真，在完成语句后，我们会再次检查布尔表达式，而不是继续执行。（在 if 语句中，我们会继续执行。）

在上一章中，我们介绍了语句块。在 while 循环体中包含单条语句的情况非常罕见。因此，我们编写的几乎所有 while 循环实际上都如下所示：

```
while (<Boolean expression>) {
    stmt1;
    stmt2;
    ...
    stmt_n;
}
```

如前一章所述，在本应使用花括号时省略它们会导致代码运行方式与预期不同。不幸的是，即使省略了花括号，代码通常仍能编译。有些 C 程序员在编写的每个 while 循环（和其他循环）中始终使用语句块，即使循环体只包含一条语句。

使用上面所示的框架，我们执行以下操作：

- 1) 求值布尔表达式。
- 2) 如果为真，按顺序执行 stmt1 到 stmtN，然后返回步骤 1。
- 3) 否则，继续执行 while 语句之后的内容。

### 流程图表示

下面是表示以下代码段的流程图：

```
while (<Boolean expression>) {
    stmt1;
    stmt2;
}
stmt3;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_229_0.png)

### 十次输出 "I love C Programming"

现在，借助 while 循环，我们可以更简洁地编写打印十次 "I love C Programming" 的代码。

我们首先意识到，必须利用循环结构使其能够“计数”。也就是说，在循环的每次运行中，我们必须有某种方式来“记住”已经打印了多少次消息。为此，我们将使用一个作为计数变量的整数。在任何时刻，它都只表示我们打印了多少次消息。

让我们看看完成此任务的程序：

```
#include <stdio.h>

#define NUM_TIMES 10

int main() {
    int count = 0;

    while (count < NUM_TIMES) {
        printf("I love C Programming!\n");
        count = count + 1;
    }

    return 0;
}
```

现在，让我们跟踪一下我们的程序。在开始时，内存图如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_230_0.png)

此时，count 小于 NUM_TIMES，因此布尔表达式求值为真，我们继续进入循环并打印

```
I love C Programming!
```

紧接着，我们需要更改 count 以表示我们已经打印了一次消息。此时 count 为 0，因此 count + 1 求值为 1。于是，我们将 count 改为 1：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_230_1.png)

接下来，由于我们到达了循环体的末尾，我们回到循环顶部并检查布尔表达式。这次，count 为 1，仍然小于 NUM_TIMES。因此，我们第二次进入循环，第二次打印短语，然后更改 count。这次 count 为 1，因此 count + 1 求值为 2，于是我们将变量 count 改为 2。希望到现在你会注意到，任何形式的语句

```
<var> = <var> + 1;
```

都只是给变量加一。从此，我们回到检查布尔表达式，并以同样的方式继续。最终，我们会得到如下输出：

```
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
I love C Programming!
```

此时变量 count 等于 9。此时，我们检查布尔表达式，发现 count（即 9）小于 NUM_TIMES。然后我们第十次打印消息。接着，我们将 count 从 9 改为 10：

```
count [ 10 ]
```

此时，当我们检查布尔表达式时，它为假，因为 count（即 10）不小于 NUM_TIMES。因此，我们退出循环并继续执行 return 0 语句，该语句终止程序。

总的来说，详细检查这个程序后，应该很清楚我们可以使用相同的通用结构来执行任意一组语句指定次数：

```
int count = 0;
while (count < NUM_TIMES) {
    // Insert code to be repeated here.
    count = count + 1;
}
```

其中 NUM_TIMES 设置为代码块要重复的次数。

### 带有变体的 "I love C Programming"

想象一下，我们不想每次都输出相同的字符串，而是希望将列表作为编号列表打印出来。也就是说，输出的前几行将如下所示：

- 1. I love C Programming!
- 2. I love C Programming!

我们的程序只需做非常微小的调整。事实上，我们可以对 printf 语句做如下微小更改：

```
printf("%d. I love C Programming!\n", count++);
```

关键思想是，现在，由于这一行中有一个基于变量的表达式，在不同的循环迭代中，会打印出略有不同的内容。特别是，第一次循环时，count 为 0。表达式 count+1 求值为 1，这正是被打印的内容。

请注意，在 printf 中仅写出表达式 count+1 并不会实际更改 count 的值。相反，count 保持为 0，但我们打印的不是 count，而是比当前 count 值大一的值。语句

```
count = count + 1;
```

在下一行中仍然需要才能实际更改 count。

请注意，这不是解决问题的唯一方法。考虑以下程序，它与上述想法略有不同，但仍能输出正确的编号列表：

```
#include <stdio.h>

#define NUM_TIMES 10

int main() {
    int count = 1;

    while (count <= NUM_TIMES) {
        printf("%d. I love C Programming!\n", count);
        count = count + 1;
    }

    return 0;
}
```

或者，以下第三种变体也可以：

```
#include <stdio.h>

#define NUM_TIMES 10

int main() {
    int count = 0;

    while (count < NUM_TIMES) {
        count = count + 1;
        printf("%d. I love C Programming!\n", count);
    }

    return 0;
}
```

重要的是要意识到，问题可以用不同的方式解决，即使是像这样简单的问题。在我们的原始解决方案中，我们使用了基于 0 的计数系统，将计数变量从 0 开始。因为我们的计数变量从 0 开始，但输出从 1 开始，所以我们必须调整输出到屏幕上的值（count + 1）。在第二个示例中，我们选择使用基于 1 的计数系统，以便可以直接输出 count。最后，在第三个示例中，我们发现通过更改循环中语句的顺序，我们可以使用基于 0 的计数系统，并且直接输出 count 的值。
