
到 2，依此类推。

字符数组的初始化方式类似；因此语句

```
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```

定义字符数组 letters，并将五个元素分别初始化为字符 'a'、'b'、'c'、'd' 和 'e'。

没有必要完全初始化整个数组。如果指定的初始值较少，则只初始化相同数量的元素。数组中剩余的值将被设置为零。因此声明

```
float sample_data[500] = { 100.0, 300.0, 500.5 };
```

将 sample_data 的前三个值初始化为 100.0、300.0 和 500.5，并将剩余的 497 个元素设置为零。

通过将元素编号放在一对方括号中，可以按任意顺序初始化特定的数组元素。例如，

```
float sample_data[500] = { [2] = 500.5, [1] = 300.0, [0] = 100.0 };
```

将 sample_data 数组初始化为与前一示例中相同的值。而语句

```
int x = 1233;
int a[10] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

定义一个 10 元素数组，并将最后一个元素初始化为 x + 1 的值（即 1234），将前三个元素分别初始化为 1、2 和 3。

不幸的是，C 语言没有提供初始化数组元素的快捷机制。也就是说，无法指定重复计数，因此如果希望将 sample_data 的所有 500 个值最初都设置为 1，则必须显式地列出所有 500 个值。在这种情况下，最好在程序中使用适当的 for 循环来初始化数组。

程序 6.5 说明了两种数组初始化技术。

## 程序 6.5 初始化数组

```
#include <stdio.h>

int main (void)
{
    int array_values[10] = { 0, 1, 4, 9, 16 };
    int i;

    for ( i = 5; i < 10; ++i )
        array_values[i] = i * i;

    for ( i = 0; i < 10; ++i )
        printf ("array_values[%i] = %i\n", i, array_values[i]);

    return 0;
}
```

### 程序 6.5 输出

```
array_values[0] = 0
array_values[1] = 1
array_values[2] = 4
array_values[3] = 9
array_values[4] = 16
array_values[5] = 25
array_values[6] = 36
array_values[7] = 49
array_values[8] = 64
array_values[9] = 81
```

在数组 array_values 的声明中，数组的前五个元素被初始化为其元素编号的平方（例如，元素编号 3 设置为 3^2 或 9）。第一个 for 循环展示了如何在循环中执行相同类型的初始化。该循环将元素 5 到 9 中的每个元素设置为其元素编号的平方。第二个 for 循环只是遍历所有 10 个元素以在终端上显示它们的值。

## 字符数组

程序 6.6 的目的是简单地说明如何使用字符数组。然而，有一点值得讨论。你能发现吗？

### 程序 6.6 字符数组简介

```
#include <stdio.h>

int main (void)
{
    char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };
    int i;
    for ( i = 0; i < 6; ++i )
        printf( "%c", word[i] );
    printf( "\n" );
    return 0;
}
```

### 程序 6.6 输出

```
Hello!
```

前面程序中最显著的一点是字符数组 word 的声明。没有提到数组中的元素数量。C 语言允许在不指定元素数量的情况下定义数组。如果这样做，数组的大小将根据初始化元素的数量自动确定。因为程序 6.6 为数组 word 列出了六个初始值，C 语言隐式地将数组维度设置为六个元素。

只要在定义数组时初始化数组中的每个元素，这种方法就很好。如果不是这种情况，则必须显式地指定数组维度。

在初始化列表中使用索引编号的情况下，如

```
float sample_data[] = { [0] = 1.0, [49] = 100.0, [99] = 200.0 };
```

指定的最大索引编号设置数组的大小。在这种情况下，sample_data 被设置为包含 100 个元素，基于指定的最大索引值 99。

## 使用数组进行基数转换

下一个程序进一步说明了整数和字符数组的使用。任务是开发一个程序，将正整数从其基数 10 表示转换为最多基数 16 的另一个基数的等效表示。作为程序的输入，你指定要转换的数字以及要转换到的基数。然后程序将输入的数字转换为适当的基数并显示结果。

开发此类程序的第一步是设计一个将数字从基数 10 转换为另一个基数的算法。生成转换数字各位的算法可以非正式地陈述如下：转换数字的一位是通过对数字取模基数得到的。然后将数字除以基数，丢弃任何小数余数，并重复该过程，直到数字变为零。

概述的过程从最右边的位开始生成转换数字的各位。请看下面的示例以了解其工作原理。假设你想将数字 10 转换为基数 2。表 6.1 显示了得出结果所遵循的步骤。

| 数字 | 数字模 2 | 数字 / 2 |
|------|----------|----------|
| 10   | 0        | 5        |
| 5    | 1        | 2        |
| 2    | 0        | 1        |
| 1    | 1        | 0        |

### 表 6.1 将整数从基数 10 转换为基数 2

因此，将 10 转换为基数 2 的结果是 1010，从下到上读取“数字模 2”列的各位数字。

要编写执行上述转换过程的程序，必须考虑几个方面。首先，算法以逆序生成转换数字的各位这一点并不理想。你当然不能指望用户从右到左或从页面底部向上读取结果。因此，你必须纠正这个问题。与其简单地在生成每个数字时显示它，不如让程序将每个数字存储在数组中。然后，在完成数字转换后，你可以按正确顺序显示数组的内容。

其次，你必须意识到你指定程序处理将数字转换为最多基数 16。这意味着转换数字中介于 10 和 15 之间的任何数字都必须使用相应的字母 A 到 F 显示。这就是我们的字符数组派上用场的地方。

检查程序 6.7 以了解如何处理这两个问题。该程序还引入了类型限定符 const，用于程序中值不变的变量。

## 程序 6.7 将正整数转换为另一个基数

```
// Program to convert a positive integer to another base

#include <stdio.h>

int main (void)
{
    const char baseDigits[16] = {
        '0', '1', '2', '3', '4', '5', '6', '7',
        '8', '9', 'A', 'B', 'C', 'D', 'E', 'F' };
    int    convertedNumber[64];
    long int numberToConvert;
    int    nextDigit, base, index = 0;

    // get the number and the base
    printf ("Number to be converted? ");
    scanf ("%ld", &numberToConvert);
    printf ("Base? ");
    scanf ("%i", &base);

    // convert to the indicated base
    do {
        convertedNumber[index] = numberToConvert % base;
        ++index;
        numberToConvert = numberToConvert / base;
    }
    while ( numberToConvert != 0 );

    // display the results in reverse order
    printf ("Converted number = ");
    for (--index; index >= 0; --index ) {
        nextDigit = convertedNumber[index];
        printf ("%c", baseDigits[nextDigit]);
    }

    printf ("\n");
    return 0;
}
```

### 程序 6.7 输出

```
Number to be converted? 10
Base? 2
Converted number = 1010
```
