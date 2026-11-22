
函数调用。如果函数返回的值要存储在变量中，调用函数的代码中会显示一条赋值语句。如果函数子程序有意义的名称，读者通常可以在不阅读函数子程序代码的情况下，对调用函数中发生的事情有一个很好的了解。

## 第 6.3 节练习

### 自检

- 1. 对函数 order 进行以下一系列调用会产生什么效果？（提示：跟踪 num1 = 8、num2 = 12、num3 = 10 时的调用。）

```
order(&num3, &num2);
order(&num2, &num1);
order(&num3, &num2);
```

- 2. 显示以下程序输出的 x、y 和 z 的值表。你会注意到函数 sum 没有遵循第 6.3 节最后一个程序风格部分中的建议。你可以在随后的编程练习中改进这个程序。

```
#include <stdio.h>

void sum(int a, int b, int *cp);

int
main(void)
{
   int x, y, z;

   x = 7; y = 2;

   printf(" x y z\n\n");

   sum(x, y, &z);
   printf("%4d%4d%4d\n", x, y, z);

   sum(y, x, &z);
   printf("%4d%4d%4d\n", x, y, z);

   sum(z, y, &x);
   printf("%4d%4d%4d\n", x, y, z);

   sum(z, z, &x);
   printf("%4d%4d%4d\n", x, y, z);

   sum(y, y, &y);
   printf("%4d%4d%4d\n", x, y, z);
   return (0);
}
void
sum(int a, int b, int *cp)
{
*cp = a + b;
}
```

### 编程

- 1. 将自检练习 2 中的 sum 函数重写为仅接受两个输入参数的函数。计算出的和应作为函数的 int 类型结果返回。另外，编写一个等效的 main 函数来调用你的 sum 函数。

## 6.4 名称的作用域

名称的作用域 程序中某个名称特定含义可见的区域

名称的作用域是指程序中某个名称特定含义可见或可被引用的区域。让我们来看看图 6.9 所示程序大纲中的名称。名称 MAX 和 LIMIT 被定义为常量宏，它们的作用域从定义处开始，一直到源文件结束。这意味着所有三个函数都可以访问 MAX 和 LIMIT。

### 图 6.9 研究名称作用域的程序大纲

```
1. #define MAX 950
2. #define LIMIT 200
3.
4. void one(int anarg, double second); /* prototype 1 */
5.
6. int fun_two(int one, char anarg); /* prototype 2 */
7.
8. int
9. main(void)
10. {
11. int localvar;
...
} /* end main */


void
one(int anarg, double second) /* header 1 */
{
    int onelocal; /* local 1 */
    ...
} /* end one */


int
fun_two(int one, char anarg) /* header 2 */
{
    int localvar; /* local 2 */
    ...
} /* end fun_two */
```

函数子程序名称 fun_two 的作用域从其原型开始，一直到源文件结束。这意味着函数 fun_two 可以被函数 one、main 和它自身调用。函数 one 的情况不同，因为 one 在函数 fun_two 中被用作形式参数名。因此，函数 one 可以被 main 函数和它自身调用，但不能被函数 fun_two 调用。

图 6.9 中的所有形式参数和局部变量，仅从其声明处到其声明所在函数的右花括号处可见。例如，从标有注释 /* header 1 */ 的行到标有 /* end one */ 的行，标识符 anarg 表示函数 one 数据区中的一个整数变量。从带有注释 /* header 2 */ 的行到标有 /* end fun_two */ 的行，这个名称指的是 fun_two 数据区中的一个字符变量。在文件的其余部分，名称 anarg 不可见。

表 6.5 显示了哪些标识符在三个函数中可见。

| 名称 | 在 one 中可见 | 在 fun_two 中可见 | 在 main 中可见 |
| :--- | :--- | :--- | :--- |
| MAX | 是 | 是 | 是 |
| LIMIT | 是 | 是 | 是 |
| main | 是 | 是 | 是 |
| localvar (在 main 中) | 否 | 否 | 是 |
| one (函数) | 是 | 否 | 是 |
| anarg (int) | 是 | 否 | 否 |
| second | 是 | 否 | 否 |
| onelocal | 是 | 否 | 否 |
| fun_two | 是 | 是 | 是 |
| one (形参) | 否 | 是 | 否 |
| anarg (char) | 否 | 是 | 否 |
| localvar (在 fun_two 中) | 否 | 是 | 否 |

## 6.5 作为实际参数的形式输出参数

到目前为止，我们在函数调用中的所有实际参数要么是局部变量，要么是调用函数的输入参数。然而，有时当一个函数调用另一个函数时，它需要将自己的输出参数作为参数传递。在我们留空的图 6.10 中，我们编写一个函数，用于扫描表示形式为

分子 / 分母

的数据行，其中分子是整数，分母是正整数。/ 符号是分隔符。该函数基于函数 get_int（参见图 5.14）。其外循环重复直到扫描到有效分数，其内循环跳过数据行末尾的任何字符。

函数 scan_fraction 有两个输出参数 nump 和 denom，通过它们返回扫描到的分数的分子和分母。函数 scan_fraction 需要将其输出参数传递给库函数 scanf，以获取所需的分子和分母值。在所有其他对 scanf 的调用中，我们对每个要填充的变量应用了取地址运算符 &。然而，因为 nump 和 denom 是指针并且已经存储地址，我们可以直接在对 scanf 的调用中使用它们：

```
status = scanf("%d %c%d", nump, &slash, denom);
```

### 图 6.10 函数 scan_fraction（不完整）

```
/*
 * Gets and returns a valid fraction as its result
 * A valid fraction is of this form: integer/positive integer
 * Pre : none
 */
void
scan_fraction(int *nump, int *denom)
{
    char slash; /* character between numerator and denominator */
   int status; /* status code returned by scanf indicating
                number of valid values obtained */
  int error; /* flag indicating presence of an error */
  char discarded; /* unprocessed character from input line */
  do { /* No errors detected yet */
     error = 0;
/* Get a fraction from the user */
printf("Enter a common fraction as two integers separated ");
       printf("by a slash > ");
status = scanf("%d %c%d", ______, ______, ______);
/* Validate the fraction */
/* (status < 3) {
    error = 1;
    printf("Invalid-please read directions carefully\n");
} else if (slash != '/') {
    error = 1;
    printf("Invalid-separate numerator and denominator");
    printf(" by a slash (/)\n");
} else if (*denom <= 0) {
    error = 1;
    printf("Invalid-denominator must be positive\n");
}
/* Discard extra input characters */
do {
    scanf("%c", &discarded);
} while (discarded != '\n');
} while (error);
}
```

### 图 6.11 scan_fraction 及其调用函数的数据区

![](img/e2e5ec857f54673e4aa2136a3f11f564_360_0.png)

语句

```
status = scanf("%d %c%d", nump, &slash, denom);
```

将扫描到的第一个数字存储在 nump 所指向的变量中，将斜杠字符（可能前面有空格）存储在局部变量 slash 中，并将扫描到的第二个数字存储在 denom 所指向的变量中。if 语句验证分数，如果数据输入不成功，则将标志 error 设置为 1（真）。

图 6.11 显示了 scan_fraction 和调用它的函数的数据区。对于所示情况，scanf 将扫描到的两个数字存储在变量 numerator 和 denominator 中。斜杠字符存储在局部变量 slash 中。

当你将变量 a 的输出参数传递给函数 b 时，你需要仔细考虑它将在函数 b 中如何使用。你可能会发现像我们在图 6.11 中所做的那样绘制数据区很有帮助。表 6.6 为 int、double 和 char 类型的函数参数提供了指导。

## 第 6.5 节练习

### 自检

- 1. 接下来是函数 onef 和 twolf 的盒模型。不要尝试定义完整的函数；只编写所述部分。

![](img/e2e5ec857f54673e4aa2136a3f11f564_360_1.png)
