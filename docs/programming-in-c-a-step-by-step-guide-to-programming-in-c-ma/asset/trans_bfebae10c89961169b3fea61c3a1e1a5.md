

我们如何调用函数？从第一天起我们就一直在非正式地这样做，但现在我们有机会详细地调用一个我们自己编写的函数。函数调用中的参数被称为 *实际参数或实参*，与函数定义第一行出现的形式参数相对。

下面是一个用于调用 multbyfour 的微型骨架程序：

```
#include <stdio.h>
extern int multbyfour(int);
int main()
{
    int i, j;
    i = 5;
    j = multbyfour(i);
    printf("%d\n", j);
    return 0;
}
```

这与我们的其他测试程序非常相似，除了新的一行 extern int multbyfour(int);

这是一个 *外部函数原型声明*。它是一个外部声明，因为它声明了在其他地方定义的内容。（我们已经见过函数 **multbyfour** 的定义实例，但编译器可能尚未见过它。）函数原型声明包含调用者需要知道的关于函数的三个信息：函数名、返回类型和参数类型。由于我们不关心 **multbyfour** 函数将用什么名称来引用其第一个参数，因此无需提及它。（另一方面，如果函数有多个参数，在原型中为它们命名可能更容易记住哪个是哪个，因此名称可以可选地用于函数原型声明。）最后，为了提醒我们这是一个外部声明而不是定义实例，原型前面加上关键字 extern。

函数原型声明的存在让编译器知道我们打算调用这个函数 multbyfour。原型中的信息让编译器能够生成调用函数的正确代码，并且还能让编译器检查我们的代码（例如，确保我们向每个调用的函数传递正确数量的参数）。

在 main 函数体中，函数调用的操作应该很明显：该行 j = multbyfour(i);

调用 multbyfour，将 i 的值作为参数传递给它。当 multbyfour 返回时，返回值被赋给变量 j。（请注意，main 的局部变量 i 的值将变成 multbyfour 的参数 x 的值；这绝对不是问题，而是正常的情况。）

这个例子是用“长形式”写出来的，以使每个步骤都等价。变量 i 其实不是必需的，因为我们完全可以直接调用 j = multbyfour(5);

变量 j 也不是必需的，因为我们完全可以直接调用 printf("%d\n", multbyfour(5));

在这里，对 multbyfour 的调用是一个子表达式，作为 printf 的第二个参数。multbyfour 返回的值会立即传递给 printf。（这里，如同通常情况一样，我们看到了 C 语言中表达式的灵活性和通用性。传递给函数的参数可以是任意复杂的子表达式，而函数调用本身也是一个表达式，可以作为子表达式嵌入到任意复杂的周围表达式中。）

我们应该再多说一点关于参数从调用者传递到函数的机制。从形式上讲，C 是按值调用，这意味着函数接收其参数值的副本。我们可以用一个例子来说明。假设，在我们的 multbyfour 实现中，我们去掉了不必要的 retval 变量，像这样：

```
int multbyfour(int x)
{
    x = x * 4;
    return x;
}
```

我们可能会想，如果我们这样写，当我们调用 j = multbyfour(i); 时，变量 i 的值会发生什么？

当我们的 multbyfour 实现更改 x 的值时，这是否会更改调用者中的 i 的值？答案是否定的。x 接收 i 值的副本，因此当我们更改 x 时，我们不会更改 i。

然而，这条规则有一个例外。当你传递给函数的参数不是单个变量，而是数组时，函数不会接收数组的副本，因此它可以修改调用者中的数组。原因是复制整个数组可能代价太高，此外，函数写入调用者的数组可能很有用，作为一种返回比函数单个返回值所能容纳的更多数据的方式。我们稍后将讨论将数组作为参数传递给函数的更多内容。

程序中可能从不同位置对同一个函数进行多次不同的调用。实际参数可能从一个函数调用到另一个有所不同。但是，在每个函数调用中，实际参数必须与函数定义中的形式参数对应；即，实际参数必须在数量和类型上与相应的形式参数匹配。

## 程序 5.1：查找三个整数中最大值的程序

```
#include<stdio.h>
main()
{
int x, y, z, w;
/* read the integers */
int max(int, int);
printf("\nx= ");
scanf("%d", &x);
printf("\ny= ");
scanf("%d", &y);
printf("\nz= ");
scanf("%d", &z);
/* Calculate and display the maximum value */
w= max(x,y);
printf("\n\nmaximum=%d\n", max(z,w));
}
int max(int a, int b)
{
int c;
c=(a>=b)?a:b;
return c;
}
```

请执行此程序并观察结果。

函数调用可以在程序中跨越多个层级；函数 A 可以调用函数 B，函数 B 可以调用函数 C，以此类推。

## 程序 5.2：检查给定整数是否为完全平方数的程序

```
#include<stdio.h>
main()
{
int psquare(int);
int num;
printf(" Enter the number:");
scanf("%d", &num);

if(psquare(num)) /* main() calls the function psquare() */ {
printf("%d is a perfect square\n");
else
printf("%d is not a perfect square\n");
}
}

int psquare(int x)
{
int positive(int);
float sqr;
if(positive(x)) /* psquare() in turn calls the function positive() */ {
sqr=sqrt(x);
if(sqr-(int)sqr==0)
return 1;
else
return 0;
}
}

int positive(int m)
{
if(m>0)
return 1;
else return 0;
}
```

执行上述程序并观察结果。

在上述程序中，**main** 函数调用函数 psquare()，而 psquare() 又调用函数 positive()，以检查要检查是否为完全平方数的数字是否为正数，然后再进行检查。

**return** 语句可以完全缺失于函数定义中，尽管这通常被视为不良的编程实践。如果函数到达块末尾而未遇到 return 语句，控制权将简单地返回到程序的调用部分，而不返回任何信息。建议使用空 return 语句（不带伴随表达式）。

## 自我评估问题

- 1. 函数 main() 在 C 程序中是可选的。（正确/错误）
- 2. 如果函数在其他地方定义（不在调用它的同一程序中），函数原型必须前面加上关键字 ________。
- 3. 出现在函数定义中的参数称为 _______ 参数，而函数调用时出现的参数是 _______ 参数。
- 4. 返回数据类型、函数名和括号内的形式参数列表由 ________ 分隔。

## 5.3 函数原型

在现代 C 编程中，为你调用的所有函数使用原型声明被视为良好实践。

正如我们提到的，这些原型有助于确保编译器能够为调用函数生成正确代码，同时也让编译器能够捕捉你可能犯的某些错误。

一般来说，函数原型可以写成 `data-type name(type1, type2, ..., type n)`。

示例：
int sample(int, int) 或 int sample(int a, int b);
float fun(int, float) 或 float fun( int a, float b);
void demo(void); 这里 **void** 表示函数既不向调用者返回任何值，也没有任何参数。

如果你在调用者函数定义之后编写函数定义，那么在调用者中需要原型；但如果你在调用者函数定义之前编写函数定义，则原型是可选的。但无论在哪里定义函数，包含函数原型都是良好的编程实践。

如果原型是个好主意，并且我们打算养成习惯，为我们自己编写并调用的函数（例如 multbyfour）编写函数原型声明，那么对于库函数（例如 **printf**）呢？它们的原型在哪里？答案就在我们一直在程序顶部包含的那行样板代码中

```
#include <stdio.h>
```

stdio.h 在概念上是一个充满外部声明和其他信息的文件，涉及“标准 I/O”库函数，包括 **printf**。#include 指令会将 **stdio.h** 中所有被编译器考虑的声明排列起来，就好像我们亲自输入了它们一样。在这些声明中某处，有一个针对 **printf** 的外部函数原型声明，它满足该规则

