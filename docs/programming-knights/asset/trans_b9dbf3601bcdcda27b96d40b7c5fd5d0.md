

请注意，交换这两条语句的顺序不会影响该程序的最终结果。我们本可以在原程序中交换这两条语句，并仍然得到正确的结果。这突出了这样一个概念：某些语句集的顺序至关重要，而另一些语句集的顺序则并非如此。特别是，这两条语句互不依赖，而第三条语句（`feet_in_mile = yards_in_mile*feet_in_yard;`）依赖于另外两条。

此场景中最后一行产生的输出为：

Mile = 315 Feet.

通常，正如本例所示，初始化变量（在已知其初始值时）是一种良好的做法。原因在于，在初始化变量之前，其中可能存储任何随机值。通过初始化变量，你可以确切地知道该变量在程序中任何一点的求值结果。

在本程序的原始版本中，我们先声明变量，然后再初始化它们。如`feet_in_mile`示例所示，这两个步骤可以合并为一步。因此，原程序中的以下行：

```
int feet_in_mile, yards_in_mile;
int feet_in_yard;
yards_in_mile = 1760;
feet_in_yard = 3;
```

可以替换为

```
int feet_in_mile, yards_in_mile=1760;
int feet_in_yard=3;
```

如果进行此替换，程序员出现本例中所示错误的可能性会更小。

## 6.5 常量的使用

### 如何定义常量

“变量”一词暗示了可变性。然而，大多数人都会同意，一码中的英尺数在短期内不会改变。事实上，这个量确实是一个常量，即不会改变的量。为了使代码更易读，并防止常量值在程序运行过程中发生变化，C语言通过预处理器指令 #define 提供了定义常量的功能。以下是如何使用该指令来定义一码中的英尺数和一英里中的码数：

```
#define YARDS_IN_MILE 1760
#define FEET_IN_YARD 3
```

### #define 的工作原理

从字面上看，#define 的作用是在将程序发送给编译器之前，将常量名称的每个出现替换为其后面的常量值，即查找并替换。你永远无法直观地看到替换了这些值的程序，但这确实是编译器接收到的内容。顺便提一下，初学者在定义常量时常见的错误是在不应该加分号的地方加了分号：

```
#define YARDS_IN_MILE 1760;
#define FEET_IN_YARD 3;
```

在许多情况下，这个额外的字符可能会阻止程序编译。请想象一下表达式

```
YARDS_IN_MILE*FEET_IN_YARD
```

使用上面错误的定义，这将被翻译为

```
1760;*3;
```

这在语法上是不正确的。

你还会注意到，常量标识符名称全部大写。虽然这不是强制性的，但这是大多数程序员遵循的标准惯例。如果你遵循此惯例，那么在浏览长程序时，很容易看出哪些标识符指的是变量，哪些指的是常量。

### 为何使用常量

以下是在程序中使用常量而非直接使用字面量（如 3）或将值存储在变量中的原因列表：

- 1) 理解 FEET_IN_YARD 的含义比理解 3 更容易，因为 3 可能指代许多不同的概念。
- 2) 你可以保证常量的值在整个程序运行过程中不会改变，而变量可能会改变，如果程序员不够小心的话。
- 3) 如果出于某种原因，常量在程序执行之间发生了变化，你可以在程序顶部的单个位置更改其值。这种情况的一个例子是编写一个棋盘大小为 8x8 的跳棋程序，然后想看看如果棋盘大小为 10x10，游戏会是什么样子。

在 C99 中，关键字 const 也可用于声明常量。语法略有不同，因为它包含常量的类型、用于赋值的等号和分号。以下是一个示例：

`const double PI = 3.14159;`

## 6.6 从用户读取输入：scanf

### 如何使用 scanf

我们已经讨论了如何将格式化信息打印到屏幕上，但除非我们能从用户处读取信息，否则这并不十分有用。一旦我们能够获取用户输入，我们编写的程序就可以根据用户的特定信息做出反应，而不是始终做完全相同的事情。

当你从键盘读取信息时，必须将其读入变量。具体来说，你必须将其读入变量的地址。（这就是变量在内存中存储的位置。）

为此，你必须指定正在读取的信息类型，以及要将信息读入的变量名。例如，以下行将读取一个整数到变量 number 中（假设它已声明为 int）：

```
scanf( "%d", &number);
```

number 前面的 & 表示“地址”。这只是说将用户输入的任何内容存储到 number 所在的内存地址中。省略 & 很可能会导致程序崩溃!!!

你也可以一次读取多个信息。以下行将出生月份和日期读取到整数变量 month 和 day 中，假设它们已声明。

```
scanf( "%d%d", &month, &day);
```

当用户输入这些信息时，他们必须用空格分隔输入内容。让我们使用能够从用户读取信息的附加功能来编辑我们的第二个程序：

### 编辑后的第二个程序

```
// Arup Guha
// My Second C Program, edited
// 9/2/03
// Computes the number of feet user ran.
```

```c
#include <stdio.h>

#define YARDS_IN_MILE	1760
#define FEET_IN_YARD	3

int main(void) {
    // Initialize necessary variables.
    int feet_in_mile, num_miles;
    feet_in_mile = YARDS_IN_MILE*FEET_IN_YARD;

    // Prompt for and read in the user input.
    printf("How many miles did you run?\n");
    scanf("%d", &num_miles);

    // Calculate and print out the miles ran.
    printf("You ran %d feet.\n",
           feet_in_mile*num_miles);

    return 0;
}
```

该程序运行和之前一样，计算变量 feet_in_mile。此第二行代码后的图像如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_157_0.png)

因此，num_miles 当前未初始化。

现在，用户将看到一条提示消息，要求输入他们跑了多少英里。

scanf 语句将等待，直到用户输入一些信息并按下回车。完成此操作后，用户输入的值将存储在变量 num_miles 中。

注意：如果用户没有输入正确类型的信息，scanf 的行为可能不符合预期。一个好的练习是尝试运行一个期望整数输入的程序，但实际上输入一个浮点数或字符串，看看会发生什么。

假设用户输入了 3，现在我们的图像如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_157_1.png)

在最后的 printf 语句中，将打印出一个整数。请注意，尽管我们没有变量来存储用户跑的总英尺数，但我们仍然可以将该信息显示到屏幕上，因为我们被允许打印任何表达式的值。

此次程序运行的最终输出将是：

You ran 15840 feet.

## 6.7 输出格式问题

### 输出中错误百分号代码的影响

现在，请考虑下面的程序，它在单个 printf 语句中打印多个表达式的值。（注意：time 是 double，rate 是 int，且 rate*time 是 double。）

```
// Arup Guha
// 2/15/2010
// Calculates the total distance the user ran.
#include <stdio.h>

int main(void) {
    // Declare necessary variables.
    int rate;
    double time;

    // Prompt for and read in the user input.
    printf("How fast(mph) did you run?\n");
    scanf("%d", &rate);
    printf("How many hours did you run?\n");
    scanf("%lf", &time);

    // Print out the distance ran.
    printf("You ran %lf hours at %d mph for %lf miles.\n",
           time, rate, rate*time);

    return 0;
}
```

如果使用了错误的代码，输出是不可预测的!!! 另外，如果代码的顺序不正确，输出也是不可预测的。

