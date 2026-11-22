

### 图 3.5（续）

```c
rim_area = PI * edge_radius * edge_radius -
PI * hole_radius * hole_radius;

/* Compute the weight of a flat washer. */
unit_weight = rim_area * thickness * density;
/* Compute the weight of the batch of washers. */
weight = unit_weight * quantity;

/* Display the weight of the batch of washers. */
printf("\nThe expected weight of the batch is %.2f", weight);
printf(" grams.\n");

return (0);
}
```

内径（厘米）> 1.2
外径（厘米）> 2.4
厚度（厘米）> 0.1
材料密度（克/立方厘米）> 7.87
批量数量> 1000

批次的预计重量为 2670.23 克。

### 测试

要测试此程序，请使用内径和外径（例如 2 厘米和 4 厘米）运行它，这些值可使环面积的计算变得简单（3 * PI 平方厘米）。您可以通过输入 1 作为数量来验证程序是否计算了正确的单位重量，然后通过为较大数量运行它来验证批量重量是否正确。

## 第 3.1 节练习

### 自查

- 1. 描述问题的输入和输出，并编写一个程序的算法，该程序根据工作小时数和时薪计算员工的总薪资。

- 2. 根据自查练习 1 的解答编写程序的初步版本。显示程序的声明部分以及与算法及其改进相对应的程序注释。

- 3. 在计算总薪资时，为了将自查练习 1 中的工资单算法扩展为包括按正常时薪 1.5 倍支付的加班小时数，您应该做哪些更改？假设加班小时数是单独输入的。

### 编程

- 1. 为以下程序大纲添加改进，并编写最终的 C 程序。

```c
/* Compute the sum and average of two numbers. */

#include <stdio.h> /* printf, scanf definitions */

int
main(void)
{
    double one, two, /* input - numbers to process */
           sum,      /* output - sum of one and two */
           average;  /* output - average of one and two */

    /* Get two numbers. */
    /* Compute sum of numbers. */
    /* Compute average of numbers. */
    /* Display sum and average. */

    return (0);
}
```

- 2. 为自查练习 1 编写一个完整的 C 程序。

- 3. 为自查练习 3 中开发的修订后的工资单算法编写一个完整的 C 程序。

- 4. 假设平垫圈是通过从均匀厚度的矩形材料上冲压制造的。扩展垫圈程序以计算 (a) 制造指定数量平垫圈所需的材料平方厘米数，以及 (b) 剩余材料的重量。

## 3.2 库函数

### 预定义函数与代码复用

软件工程的主要目标是编写无错误的代码。代码复用，即尽可能重用已经编写和测试过的程序片段，是实现这一目标的一种方法。更简单地说，“何必重复造轮子？”

C 通过提供许多可用于执行数学计算的预定义函数来促进复用。C 的标准数学库定义了一个名为 sqrt 的函数，用于执行平方根计算。赋值语句中的函数调用

![](img/e2e5ec857f54673e4aa2136a3f11f564_138_0.png)

激活函数 sqrt 的代码，将参数 x 传递给该函数。您通过编写函数调用来激活函数。函数执行后，函数结果将替换函数调用。如果 x 为 16.0，则上述赋值语句的求值过程如下：

- 1. x 为 16.0，因此函数 sqrt 计算 \sqrt{16.0}，即 4.0。
- 2. 函数结果 4.0 被赋值给 y。

可以将函数视为一个“黑箱”，它接收一个或多个输入值，并自动返回一个输出值。图 3.6 以函数 sqrt 的调用为例说明了这一点。x 的值（16.0）是函数输入，函数结果（即输出）是 \sqrt{16.0}（结果为 4.0）。

如果 w 为 9.0，则赋值语句

```c
z = 5.7 + sqrt(w);
```

的求值过程如下：

- 1. w 为 9.0，因此函数 sqrt 计算 9.0 的平方根，即 3.0。
- 2. 将值 5.7 和 3.0 相加。
- 3. 和 8.7 存储在 z 中。

### 示例 3.1

图 3.7 中的程序显示两个输入数据（first 和 second）的平方根以及它们之和的平方根。为此，它必须三次调用 C 函数 sqrt：

### 图 3.6

函数 sqrt 作为“黑箱”

![](img/e2e5ec857f54673e4aa2136a3f11f564_138_1.png)

```c
first_sqrt = sqrt(first);
second_sqrt = sqrt(second);
sum_sqrt = sqrt(first + second);
```

对于前两次调用，函数参数是变量（first 和 second）。第三次调用表明函数参数也可以是表达式（first + second）。对于所有三次调用，函数 sqrt 返回的结果都被赋值给一个变量。由于标准 sqrt 函数的定义位于标准数学库中，程序以一个额外的 #include 指令开头。

如果您仔细查看图 3.7 中的程序，会发现每条语句都包含对库函数（printf、scanf、sqrt）的调用——我们已将 C 的预定义函数用作构建块来构建新程序。

### 使用颜色突出显示新结构

在图 3.7 中，说明新结构的程序行以颜色显示，以便您轻松找到它们。我们将继续在包含程序的图中为此目的使用颜色。

### 图 3.7 平方根程序

```c
/*
 * Performs three square root computations
 */

#include <stdio.h> /* definitions of printf, scanf */
#include <math.h> /* definition of sqrt */

int
main(void)
{
    double first, second, /* input - two data values */
        first_sqrt, /* output - square root of first */
        second_sqrt, /* output - square root of second */
        sum_sqrt; /* output - square root of sum */

    /* Get first number and display its square root. */
    printf("Enter the first number> ");
    scanf("%lf", &first);
    first_sqrt = sqrt(first);
    printf("The square root of the first number is %.2f\n", first_sqrt);
```

### 图 3.7（续）

```c
/* Get second number and display its square root. */
printf("Enter the second number> ");
scanf("%lf", &second);
second_sqrt = sqrt(second);
printf("The square root of the second number is %.2f\n", second_sqrt);
/* Display the square root of the sum of the two numbers. */
sum_sqrt = sqrt(first + second);
printf("The square root of the sum of the two numbers is %.2f\n",
       sum_sqrt);
return (0);
}
```

```
Enter the first number> 9.0
The square root of the first number is 3.00
Enter the second number> 16.0
The square root of the second number is 4.00
The square root of the sum of the two numbers is 5.00
```

### C 库函数

表 3.1 列出了一些最常用函数的名称和描述，以及为访问每个函数而需 #include 的标准头文件名称。标准库函数的完整列表见附录 B。

如果表 3.1 中的某个函数使用的数值参数不是列出的参数类型，则在使用参数值之前，将其转换为所需的类型。从 int 类型转换为 double 类型不会造成问题，但从 double 类型转换为 int 类型会导致小数部分丢失，这与混合类型赋值中的情况相同。例如，如果我们用 double 类型的值 -3.47 调用 abs 函数，则返回的结果是 int 类型的值 3。出于此原因，库为 double 类型参数提供了一个单独的绝对值函数（fabs）。

表 3.1 中的大多数函数执行常见的数学计算。log 和 log10 的参数必须为正数；sqrt 的参数不能为负数。sin、cos 和 tan 的参数必须以弧度表示，而不是以度表示。

