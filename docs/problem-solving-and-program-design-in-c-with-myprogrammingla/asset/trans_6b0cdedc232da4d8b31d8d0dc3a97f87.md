

本章首先讨论指针，并重点介绍它们在 C 语言中的一些用途。我们将看到如何使用指针存储内存单元地址，并通过间接引用访问或修改该单元的内容。我们还将学习如何使用文件指针，使程序能够访问输入文件和输出文件。

在第 3 章中，你学习了如何编写程序的独立模块——函数。函数对应于问题解决中的各个步骤。你还学习了如何向函数提供输入以及如何返回单个输出。在本章中，你将学习如何编写可以返回多个输出的函数。你还将学习如何编写使用多个函数来构建模块化程序系统的程序。

## 6.1 指针和间接运算符

指针或指针变量 存储数据项地址的内存单元。

声明
float *p;
将 p 标识为类型为“指向 float 的指针”的 **指针变量**。这意味着我们可以将类型 float 变量的内存地址存储在 p 中。

### 指针类型声明

| | |
|---|---|
| **语法** | type *variable; |
| **示例** | float *p; |
| **解释** | 指针变量 p 的值是一个内存地址。该变量中存储地址的数据项必须是指定类型。 |

### 示例 6.1

声明语句

```c
int m = 25;
int *itemp;        /* a pointer to an integer */
```

为 int 变量 (m) 和指针变量 (itemp) 分配存储空间。以下语句将 m 的内存地址存储在指针 itemp 中。它应用了

### 图 6.1 通过指针引用变量

![](img/944e01ebbdc28f505e9d5f582696b394_339_0.png)

一元取地址运算符 & 作用于变量 m 以获取其地址，然后将其存储在 itemp 中。

```
itemp = &m; /* Store address of m in pointer itemp */
```

这是我们在 scanf 语句的输入列表中应用于变量的同一个 & 运算符。

图 6.1 是上述赋值后的情况图，假设变量 m 与内存单元 1024 相关联。因为程序使用哪个内存单元并无区别，我们通过从指针 (itemp) 到其指向的变量 (m) 绘制箭头来表示指针中的地址。

> 间接引用 通过存储其地址的指针变量访问内存单元的内容

### 间接引用

图 6.1 中箭头下方的标签显示，我们可以使用 *itemp 来引用指针 itemp 所选中的单元。当一元间接运算符 * 应用于指针变量时，它的作用是跟随其操作数所引用的指针。这提供了对指针变量所选中单元的间接引用。表 6.1 显示了图 6.1 中一些指针引用的值。

### 示例 6.2

对于前面所示的声明，语句

```c
*itemp = 35;
```

将 35 存储在 itemp 指向的变量 m 中。语句

```c
printf("%d", *itemp);
```

显示 m 的新值 (35)。语句

```c
*itemp = 2 * (*itemp);
```

将当前存储在 m（即 itemp 指向的变量）中的值加倍。注意，括号是为了清晰起见而插入的，但并非必需。

| 引用 | 被引用的单元 | 单元类型（值） |
|---|---|---|
| itemp | 灰色阴影单元 | 指针 (1024) |
| *itemp | 彩色单元 | int (25) |

### 文件指针

作为输入/输出重定向的替代方案，C 允许程序显式命名一个文件，程序将从该文件读取输入或向其写入输出。要以这种方式使用文件，我们必须声明类型为 FILE * 的指针变量。语句

```c
FILE *inp; /* pointer to input file */
FILE *output; /* pointer to output file */
```

声明文件指针变量 inp 和 output 将分别保存允许访问程序输入文件和输出文件的信息。

操作系统在允许访问之前必须先为输入或输出准备文件。这种准备是语句中对函数 fopen 调用的目的。

```c
inp = fopen("distance.txt", "r");
output = fopen("distout.txt", "w");
```

第一个赋值语句打开（准备访问）文件 distance.txt 作为程序输入的源，并将必要的访问值存储在文件指针变量 inp 中。第一个 fopen 调用中的 "r" 表示我们希望从打开的文件读取（扫描）数据。因为第二个赋值语句包含 "w"，表示我们希望写入 distout.txt，所以 output 被初始化为输出文件指针。

接下来的两个语句演示了函数 fscanf 和 fprintf 的用法，它们分别是函数 scanf 和 printf 的文件等价物。

```c
fscanf(inp, "%lf", &item);
fprintf(output, "% .2f\n", item);
```

函数 fscanf 首先必须提供一个类似 inp 的输入文件指针。对 fscanf 的调用的其余部分与对 scanf 的调用相同：它包括一个格式字符串和一个输入列表。同样，函数 fprintf 与函数 printf 的区别仅在于它要求第一个参数是一个类似 output 的输出文件指针。与 scanf 类似，函数 fscanf 返回读取的项目数，或者如果检测到文件结束字符，则返回负值 (EOF)。

当程序不再需要其输入和输出文件时，它通过使用文件指针调用函数 fclose 来关闭它们。

```c
fclose(inp);
fclose(output);
```

图 6.2 显示了一个程序，该程序从文件 indata.txt 输入一组数字，并将每个数字四舍五入到两位小数后写入文件 outdata.txt 的单独行中。我们在程序之后展示了示例文件 indata.txt 和生成的文件 outdata.txt。

### 图 6.2 使用文件指针的程序

```c
/* Inputs each number from an input file and writes it
* rounded to 2 decimal places on a line of an output file.
*/
#include <stdio.h>

int
main(void)
{
	FILE *inp; /* pointer to input file */
	FILE *outp; /* pointer to output file */
	double item;
	int input_status; /* status value returned by fscanf */

	/* Prepare files for input and output */
	inp = fopen("indata.txt", "r");
	outp = fopen("outdata.txt", "w");

	/* Input each item, format it, and write it */
	input_status = fscanf(inp, "%lf", &item);
	while (input_status == 1) {
		fprintf(outp, "%.2f\n", item);
		input_status = fscanf(inp, "%lf", &item);
	}

	/* Close the files */
	fclose(inp);
	fclose(outp);

	return (0);
}
```

**文件 indata.txt**
```
344 55 6.3556 9.4
43.123 47.596
```

**文件 outdata.txt**
```
344.00
55.00
6.36
9.40
43.12
47.60
```

## 第 6.1 节练习

### 自检

- 1. 跟踪以下片段的执行。

```c
int m = 10, n = 5;
int *mp, *np;
mp = &m;
np = &n;
*mp = *mp + *np;
*np = *mp - *np;
printf("%d %d %d %d\n", m, *mp, n, *np);
```

- 2. 给定以下声明

```c
int m = 25, n = 77;
char c = '*';
int *itemp;
```

描述以下每个语句中的错误。

```c
m = &n;
itemp = m;
*itemp = c;
*itemp = &c;
```

### 编程

- 1. 向图 6.2 添加语句，统计输入的项目数量，并将计数（一个整数）作为输出文件的最后一行写入。为什么不能将计数作为输出文件的第一个项目写入？

## 6.2 带输出参数的函数

参数列表在主函数及其函数子程序之间提供通信链路。参数使函数更加通用，因为它们使函数每次被调用时都能操作不同的数据。到目前为止，我们知道如何向函数传递输入以及如何使用 return 语句从函数发回一个结果值。本节描述了程序员如何使用输出参数从函数返回多个结果。

当函数调用执行时，计算机在函数数据区为每个形式参数分配内存空间。每个实际参数的值存储在分配给其对应形式参数的内存单元中。或者，我们可以使用取地址运算符 (&) 来存储实际参数的地址，即指向实际参数的指针，而不是其值。接下来，我们讨论函数如何使用指针和间接运算符 (*) 将结果返回给调用它的函数。

