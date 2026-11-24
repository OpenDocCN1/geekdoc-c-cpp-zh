

| 行 (i) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 10 | 5 | -3 | 17 | 82 |
| 1 | 9 | 0 | 0 | 8 | -7 |
| 2 | 32 | 20 | 1 | 0 | 14 |
| 3 | 0 | 0 | 8 | 7 | 6 |

而在数学中使用的记号是 M<sub>i,j</sub>，在 Objective-C 中等效的记号如下：

```
M[i][j]
```

请记住，第一个索引号指的是行号，而第二个索引号引用列。因此，语句

```
sum = M[0][2] + M[2][4];
```

将行 0、列 2 中包含的值（即 -3）与行 2、列 4 中包含的值（即 14）相加，并将结果 11 赋给变量 sum。

二维数组的声明方式与一维数组相同；因此，

```
int M[4][5];
```

声明数组 M 为一个由 4 行和 5 列组成的二维数组，总共 20 个元素。数组中的每个位置都定义为包含一个整数值。

二维数组的初始化方式与其一维数组对应物类似。在列出用于初始化的元素时，值按行列出。花括号对用于将一行的初始化器列表与下一行分隔开。因此，要定义并初始化数组 M 为前表中列出的元素，可以使用如下语句：

```
int M[4][5] = {
    { 10, 5, -3, 17, 82 },
    { 9, 0, 0, 8, -7 },
    { 32, 20, 1, 0, 14 },
    { 0, 0, 8, 7, 6 }
};
```

请特别注意前一条语句的语法。请注意，除了最后一行外，每个结束一行的花括号后都需要逗号。内部花括号对的使用实际上是可选的。如果未提供这些，初始化将按行进行。因此，前一条语句也可以写成如下形式：

```
int M[4][5] = { 10, 5, -3, 17, 82, 9, 0, 0, 8, -7, 32,
                    20, 1, 0, 14, 0, 0, 8, 7, 6 };
```

与一维数组一样，不需要初始化整个数组。如下语句仅将矩阵每一行的前三个元素初始化为指定值：

```
int M[4][5] = {
    { 10, 5, -3 },
    { 9, 0, 0 },
    { 32, 20, 1 },
    { 0, 0, 8 }
};
```

其余值设置为 0。请注意，在这种情况下，需要内部花括号对来强制执行正确的初始化。如果没有它们，则会改为初始化前两行和第三行的前两个元素。（请自行验证情况是否如此。）

## 函数

NSLog 例程是迄今为止你在每个程序中都使用过的一个函数示例。事实上，每个程序也都使用过一个名为 main 的函数。让我们回到你编写的第一个程序（程序 2.1），它在终端上显示了短语“编程很有趣。”。

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun.");
    [pool drain];

    return 0;
}
```

这个名为 printMessage 的函数产生相同的输出：

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

printMessage 与程序 2.1 中的函数 main 唯一的区别在于第一行：函数定义的第一行告诉编译器关于函数的四件事：

- 谁可以调用它
- 它返回的值的类型
- 它的名称
- 它接受的参数的数量和类型

printMessage 函数定义的第一行告诉编译器 printMessage 是函数的名称，并且它不返回任何类型（第一次使用关键字 void）。与方法不同，你不将函数的返回类型放在一组括号内。事实上，如果你这样做，会得到编译器错误。

在告诉编译器 printMessage 不返回值之后，第二次使用关键字 void 表示它不接受参数。

请记住，main 是 Objective-C 系统中一个特别认可的名称，它始终指示程序开始执行的位置。必须始终有一个 main。因此，你可以向前面的代码添加一个 main 函数，从而得到一个完整的程序，如程序 13.3 所示。

### 程序 13.3

```
#import <Foundation/Foundation.h>

void printMessage (void)
{
    NSLog (@"Programming is fun.");
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    printMessage ();
    [pool drain];

    return 0;
}
```

### 程序 13.3.4 输出

编程很有趣。

程序 13.3 包含两个函数：printMessage 和 main。如前所述，调用函数的概念并不新鲜。因为 printMessage 不接受参数，所以你只需列出其名称，后跟一对打开和关闭的括号来调用它。

### 参数和局部变量

在第 5 章“程序循环”中，你开发了用于计算三角数的程序。在这里，你定义一个函数来生成三角数，并恰当地将其命名为 calculateTriangularNumber。作为函数的参数，你指定要计算哪个三角数。然后函数计算所需的数字并显示结果。程序 13.4 显示了完成该任务的函数和一个用于尝试的 main 例程。

## 264 第 13 章 底层 C 语言特性

### 程序 13.4

```
#import <Foundation/Foundation.h>

// Function to calculate the nth triangular number

void calculateTriangularNumber (int n)
{
    int i, triangularNumber = 0;

    for ( i = 1; i <= n; ++i )
        triangularNumber += i;

    NSLog (@"Triangular number %i is %i", n, triangularNumber);
}

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (30);
    calculateTriangularNumber (50);

    [pool drain];

    return 0;
}
```

### 程序 13.4 输出

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 30 is 1275
Triangular number 50 is 1275
```

calculateTriangularNumber 函数的第一行如下：

```
void calculateTriangularNumber (int n)
```

它告诉编译器 calculateTriangularNumber 是一个不返回值的函数（关键字 void），并且它接受一个名为 n 的参数，该参数是 int 类型。请再次注意，你不能将参数类型放在括号内，就像你编写方法时习惯做的那样。

左花括号表示函数定义的开始。因为你想计算第 n 个三角数，所以必须设置一个变量来存储计算过程中的三角数值。你还需要一个变量作为循环索引。变量 triangularNumber 和 i 为此目的而定义，并声明为 int 类型。你以与以前程序中在 main 例程内定义和初始化变量相同的方式定义和初始化这些变量。

函数中的局部变量的行为与方法中的相同：如果在函数内给变量赋予初始值，那么每次调用函数时，该初始值都会分配给变量。

在函数内定义的变量（如同在方法中）被称为自动局部变量，因为它们在每次调用函数时会自动“创建”，并且它们的值局限于函数内部。

静态局部变量使用关键字 static 声明，在函数调用之间保留其值，并且默认初始值为 0。

局部变量的值只能由定义该变量的函数访问。其值不能直接从函数外部访问。

回到我们的程序示例，在定义局部变量后，函数计算三角数并在终端上显示结果。然后右花括号定义函数的结束。

在 main 例程中，值 10 作为参数传递给第一次对 calculateTriangularNumber 的调用。然后执行直接转移到函数，其中值 10 成为函数内形式参数 n 的值。然后函数计算第 10 个三角数的值并显示结果。

下次调用 calculateTriangularNumber 时，传递参数 20。如前所述，在类似的过程中，此值成为函数内 n 的值。然后函数计算第 20 个三角数的值并显示答案。

### 返回函数结果

与方法一样，函数可以返回一个值。使用 return 语句返回的值的类型必须与为函数声明的返回类型一致。以如下形式开始的函数声明

```
float kmh_to_mph (float km_speed)
```

开始定义一个名为 kmh_to_mph 的函数，它接受一个名为 km_speed 的 float 参数并返回一个浮点值。同样，

```
int gcd (int u, int v)
```

定义了一个名为 gcd 的函数，带有整数参数 u 和 v 并返回一个整数值。

让我们以函数形式重写程序 5.7 中使用的最大公约数算法。传递给函数的两个参数是你想要计算其最大公约数（gcd）的两个数字（参见程序 13.5）。

### 程序 13.5

```
#import <Foundation/Foundation.h>

// This function finds the greatest common divisor of two
// nonnegative integer values and returns the result
```

