

### 表 4.1 格式说明符

| 数据类型 | 格式说明符 |
|---|---|
| int | %d 或 %i |
| 无符号 int | %u |
| long | %ld |
| 无符号 long | %lu |
| 八进制数 | %o |
| 十六进制数 | %x |
| float | %f |
| double | %f |
| long double | %lf |
| 科学计数法 | %e |
| 字符 | %c |
| 字符串 | %s |

格式说明符为 print 语句提供有价值的输入。程序员有责任指定正确的格式说明符；否则，可能会导致错误。格式说明符应与变量类型对应。因此，printf 函数在程序中被调用，括号内给出了一组参数。括号内有两部分。第一部分在引号内，第二部分在引号外，但在括号内。如果第二部分缺失，如在某些程序示例中，计算机将按原样打印。如果第二部分存在，计算机在打印前会先在第一部分的引号内查找格式说明符。然后，对于每个格式说明符，它会获取第二部分中对应的常量、变量或表达式的值，并在指定位置打印。表达式如 a*b、a-b 也可以与 print 语句一起给出。因此，输出由引号内的内容以及与格式说明符对应的值组成，而输出顺序则按照语句。如果错误地在引号内输入了空格或字符，它将按原样出现。printf 语句可以用于以所需方式格式化输出。

通过指定变量的精确宽度、是左对齐还是右对齐，以及对于浮点数，小数点后的位数等，可以清晰地进行打印。

示例 E4x3 突出了格式化输出的用法。程序中给出的注释应仔细阅读。如果格式语句包含减号运算符，则输出将左对齐；否则右对齐。这种情况发生在要打印的位数少于总宽度规格时。

```c
/*Example E4x3*/
/**formatted printing**/
#include <stdio.h>
int main ()
{
float x=1453.255;
int y=1453;
printf("%f\n",x); /*prints as it is*/
printf("%e\n",x);/*prints in exponential notation*/
printf("%10.3f\n",x);/*right justified,
total width of 10 digits with 3 decimal places*/
printf("%-10.3e\n",x);/*prints in exponential notation as
above*/
printf("%-10.3f\n",x);/*left justified,total width
of 10 digits with 3 decimal places*/
printf("%-10.3e\n",x);/*prints in exponential notation as
above*/
printf("%10.1f\n",x);/*right justified, total width
of 10 digits with 1 decimal place*/
printf("%10.1e\n",x);/*exponential notation as above*/
printf("%3.3f\n",x);/*right justified, total width of 3 digits
with 3 decimal place; it cannot truncate the whole number
& hence full number is printed*/
printf("%-3.3e\n",x);/*prints in exponential notation with 3
decimal places*/
printf("%4d\n",x);/*since integer type is specified, 0 will be
printed*/
printf("%10d\n",y);/*right justified with a total width
of 10*/
printf("%-10d\n",y);/*left justified with a total width of
10*/
}
```

程序 E4x3 的结果如下。
1453.255005
1.453255e+03
1453.255
1.453e+03
1453.255
1.453e+03
1453.3
1.5e+03
1453.255
1.453e+03
0
1453
1453

总结如下，

- %6d 表示整数需以 6 位宽度打印并右对齐。
- %-6d 表示字段宽度为 6 且左对齐。
- %6.2f 表示以浮点数表示法打印，小数点后两位，并右对齐。
- %-6.2f 表示以浮点数表示法打印，左对齐，小数点后两位，总字段宽度为 6。

请注意，当为小数部分指定的位数少于所需最小位数时，计算机会将数字四舍五入到指定宽度。但是，如果对整数尝试同样的操作，计算机将忽略格式并打印完整数字，不进行截断。

如果指定了错误的格式说明符，例如对 float 使用 %d，则结果将为零。不会有编译错误。必须强调这一点，因为此类规格可能导致错误的结论。

## 将数据转换为八进制和十六进制基数

让我们再看一个类型转换的示例。如我们所见，八进制数以前缀 '0' 表示，十六进制数以前缀 '0x' 表示。

现在让我们相加以下数字。

A=045 和 b=035
由于我们熟悉十进制加法，让我们将它们转换为十进制数：
045₈ = 37₁₀，35₈ = 29₁₀
因此，a + b = 66₁₀
66₁₀ = 102₈
该值将为 42₁₆，即十六进制表示法。

加法程序如下：

```c
/*Example E4x4*/
/*Program to add 2 octal numbers a and b*/
#include<stdio.h>
int main()
{
    int a=045; /*octal because of 0 prefix*/
    int b=035;
    printf("sum expressed as octal number=%o\n",a+b);
    printf("sum expressed as decimal number=%d\n",a+b);
    printf("sum expressed as hexadecimal number=%x\n",a+b);
}
```

加法结果会通过选择正确的格式说明符自动转换为各种数制。输出将如下所示：

```
sum expressed as octal number=102
sum expressed as decimal number=66
sum expressed as hexadecimal number=42
```

请注意，我们在此背离了迄今为止关于变量声明所采用的惯例。在这个程序中，我们将初始化与声明合并，这是正确的做法。实际上，我们直接定义了变量，而不是先声明再赋值。

## 使用 sprintf 将数据存储在缓冲区中

迄今为止，我们一直在控制台显示器上打印结果。相反，结果可以存储在内存位置或 CPU 的寄存器中。为此，程序中必须声明一个字符串变量。字符串只不过是 char 类型的字符数组。然后可以使用 sprintf 函数将结果存储在字符串变量中。字符串的内容可以立即或稍后打印。下面的示例演示了 sprintf 的用法。

```c
/*Example E4x5*/
/*program to demonstrate sprintf*/
#include <stdio.h>
int main()
{
    char buff[50];
    int a; /*multiplicant*/
    int b; /*multiplier*/
    int c; /*product*/
    a=5; /*is a assigned value 5*/
    b=4; /*b is assigned value 4*/
    c=a*b;
    sprintf(buff, "product of a&b = %d\n ", c);
    printf("%s", buff);
}
```

查看程序。字符串可以声明为给定大小的字符数组。由于 50 个字符足以容纳程序中的结果，因此通过顶部的声明创建了一个名为 buff、大小为 50 的字符数组。下一个修改在打印语句中。在这个程序中，sprintf 被用来代替 printf。打印参数前面是字符串变量的名称，即 buff。没有其他更改。这将使结果能够存储在字符串变量中。变量的内容可以稍后使用 printf 打印，如下一条语句所示。因此，结果可以使用 sprintf 存储在另一个字符串变量中，并稍后打印。程序的输出如下：

a 和 b 的乘积 = 20

## 使用 scanf()

迄今为止，我们一直将数据作为程序的一部分提供。现在我们将在运行时直接从键盘获取变量。这类似于 BASIC 中的 'input' 语句。C 没有类似 "input" 的保留字；因此，我们可以使用 scanf() 函数，其声明在 <stdio.h> 中。让我们编写一个程序来计算两个数字的平均值，将数字和平均值声明为浮点数。现在输入示例 E4x6。

```c
/*Example E4x6*/
/*program to find the average of two given numbers*/
#include <stdio.h>
int main()
{
    float num1, num2;
    printf("Enter two numbers whose average is to be found\n");
    scanf("%f%f", &num1, &num2);
    printf("average of %f and %f = %f\n", num1, num2,
           (num1+num2)/2.0);
}
```

我们已将 num1 和 num2 声明为浮点数。在下一条语句中，我们给出一条消息，提示输入要计算平均值的两个数字。scanf() 函数在程序执行期间扫描从键盘输入的数字。

现在查看 scanf 函数内的参数。%f 在引号内给出了两次。这意味着我们将扫描两个浮点数。

数字将分别存储在对应 num1 和 num2 的地址中。&num1 仅表示 num1 是一个变量，而 &num1 是内存中该变量的地址。我们必须在变量前加上 & 来表示整数、字符和浮点变量的地址。字符串不需要这样做。

您对下一条语句很熟悉。

它将按以下步骤打印平均值。

- 步骤 1：打印 "average of"
- 步骤 2：获取首先出现的浮点变量 num1 的值
- 步骤 3：打印 num1 的值
- 步骤 4：打印 "and"
- 步骤 5：获取 num2 的值
- 步骤 6：打印 num2 的值，后跟 = 号
- 步骤 7：计算 (num1+num2)/2.0 的值，即平均值，并打印该值。

所有变量都将以浮点数表示法打印。与系统的交互（程序执行时）将如下所示：

```
Enter the two numbers whose average is to be found
10.0
20.0
average of 10.000000 and 20.000000= 15.000000
```

## 在运行时提供数据

当 scanf() 函数要求输入值时，键入它们并按 Enter 或 Return 键。

