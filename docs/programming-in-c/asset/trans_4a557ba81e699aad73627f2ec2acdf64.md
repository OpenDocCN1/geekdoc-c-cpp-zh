

1193？不。由于`var`是整数，1192和1193（2字节）已被占用，因此`var`指向1194。下一条语句打印`* var`的值。我们已将101存储在位置1192。我们不知道1194中包含什么。因此下一次打印将打印垃圾值。请仔细注意发生了什么。我们希望在示例4的第一条语句中递增`* var`。然而，编译器假设我们希望递增指针，这凸显了括号的重要性。还要注意，每当我们使用后缀表示法时，后缀操作仅在语句执行后才生效。

一切都失去了吗？我们不能回到地址1192吗？可以，如下所示。请注意，以下语句是在上述所有语句之后继续执行的。

## Example 5

```
printf ("%d", var) ;
printf ("%d", -- var) ;
printf ("%d", * var) ;
```

本示例中的第一条语句打印`var`所指向内存位置的地址。如预期，指针位于位置1194。第二条语句按以下顺序执行两个操作：

- (a) 递减指针
- (b) 打印新地址。

递减操作先发生，因为它是前缀运算符。现在它打印1192，原始地址已恢复。现在第三条语句打印`* var`的值，即位置1192中存储的值，也就是101。

请注意，前缀运算符在打印或任何所需操作之前执行递增或递减，而后缀运算符则在打印后执行。请注意，我们正在讨论指针的基础知识，在继续之前应清楚理解它们。

现在，101存储在地址1192中并由`var`指向。让我们看看继续执行以下语句时会发生什么。

## Example 6

```
printf ("%d", ++ (* var));
printf ("%d", var);
```

这些语句完全正确。`* var`被递增，新值在第一条语句中打印。因此将打印102。地址已更改吗？没有。因此第二条语句将地址打印为1192。

我们可以递增和递减地址吗？可以，如下所示。

## Example 7

```
printf ("%d", var ++);
printf ("%d", var) ;
```

上面第一条语句将打印什么，1192还是1194？将是1192，因为递增var将在第一次打印后发生。显然，第二条语句将打印前一次printf后递增的地址，即1194。让我们不要迷失方向，而是回到旧地址，尝试将递增/递减运算符作为前缀应用于地址。

## Example 8

```
var--; (a)
printf("%d", var); (b)
printf("%d", ++ var); (c)
printf("%d", -- var); (d)
printf("%d", var); (e)
printf("%d", * var); (f)
```

在执行本示例中的第一条语句之前，我们有：

```
var = 1194
location 1192 contains 102
```

让我们现在逐条语句分析执行情况。

- (a) 将var递减到1192
- (b) 确认var确实是1192。
- (c) ++ var，递增var，然后打印为1194。
- (d) -- var递减var，然后打印为1192
- (e) 确认var是1192
- (f) var中的值是102。

现在概念变得更加清晰了。让我们再做一个练习，如示例9所示。假设上述所有语句都已执行，现在执行以下语句。

## Example 9

```
printf("%d", * (var ++)); (g)
printf("%d", * (-- var)); (h)
printf("%d", var); (i)
printf("%d", * var); (j)
```

- (g) 这里，由于后缀运算符，`* var`打印为102。然后var，即地址，递增到1194。
- (h) 这里由于前缀运算符，var递减到1192，然后打印1192处的值，即102。

接下来的2条语句证实了这一点。

现在你应该熟悉指针、前缀、后缀和括号的复杂之处了。为了更有信心，在继续之前请完成章末的练习。为了确认我们关于指针基本原理的讨论，下面给出了一个包含所有这些语句及其输出的程序。

```
/*Example E12x1*/
/* pointers*/
#include <stdio.h>
int main()
{
int * var;
int a =100;
var = &a;
printf("value of * var=%d\n", *var);
printf("value of ( *var)++=%d\n", (*var)++);
printf("value of * var=%d\n", *var);
printf("address var=%d\n", var);
printf("value of *var++=%d\n", *var++);
printf("value of * var=%d\n", *var);
printf("address var=%d\n", var);
printf("original address var again=%d\n", var);/*original address restored*/
printf("value of * var=%d\n", *var);
printf("value of ++(*var)=%d\n", ++(*var));
printf("address of *var=%d\n", var);
printf("address var++=%d\n", var++);
printf("address of *var=%d\n", var);
var--;
printf("address var after decrementing=%d\n", var);
printf("address ++var=%d\n", ++var);
printf("address --var=%d\n", --var);
printf("address var=%d\n", var);
printf("value of * var=%d\n", *var);
printf("value of *(var++)=%d\n", *(var++));
printf("value of (--var) = %d\n", (--var));
printf("address var=%d\n", var);
printf("value of * var=%d\n", *var);
}
```

程序随后执行的结果
value of * var=100
value of (*var)++=100
value of * var=101
address var=9106
value of * var=9108
address var=9108
original address var again=9106
value of * var=101
value of ++(*var)=102
address var=9106
address var++=9106
address var=9108
value of * var=101

address var after decrementing=9106
address ++var=9108
address --var=9106
address var=9106
value of * var=102
value of *(var++)=102
value of *(--var) = 102
address of var=9106
value of * var=102

## 函数“按引用调用”

我们一直在调用函数并向它们传递实际值。当我们调用函数时，根据声明中提供的列表传递实际参数。这些都是传递给函数的值，这种方法称为按值调用。在按值调用中，我们只能从函数返回一个值，因此这限制了函数的使用。可以通过使用按引用调用来克服这一限制，按引用调用可以间接返回任意数量的值。按引用调用可以通过使用指针来实现，如示例E12x2所示：

假设我们想将a和b传递给一个函数，用a除以b，并将商和余数都返回给主函数。通过按值调用无法做到这一点。按值调用只能返回一个单一值，要么是商，要么是余数，但不能两者都返回。这可以通过按引用调用来实现，如下例所示：

```
/*Example E12.2*/
/* to demonstrate function call by reference*/
#include <stdio.h>
int main()
{
 int a=100, b=13;
 void div(int *p, int *q);/*indicates call by reference*/
 div(&a, &b);/*addresses of a and b are passed*/
 printf("quotient= %d remainder= %d\n ", a, b);
}
/*function definition*/
void div(int *px, int *py) /*function declarator*/
{
 int temp1, temp2;
 temp1=*px;
 temp2=*py;
 *px=temp1/temp2;
 *py=temp1%temp2;
}
```

程序结果
quotient= 7 remainder= 9

程序如何工作？

在声明部分，我们将div声明为一个传递两个指针变量并返回void或无的函数。我们调用div(&a, &b)。我们传递的不是值，而是值的引用。我们实际上将a和b的地址传递给函数div。

函数div接收引用，即a和b的地址。

```
px = &a;
py = &b;
```

px指向a，py指向b。因此*px得到a的值，*py得到b的值。现在*px和*py的内容，即a和b被复制到temp1和temp2中。

我们用temp1除以temp2，并将结果放入变量*px中，该地址已知于main和函数div。在main函数中，该地址对应a，在函数中对应*px。因此，商的地址被间接返回给main函数。同样，*py包含余数。它将通过引用存储在b中。因此，商和余数的值存储在位置&a和&b中，我们已通过按引用调用间接返回2个值给main。虽然这个概念此时可能显得模糊，但随着我们看到更多示例，它会变得清晰。还有一些点需要仔细注意；

函数声明表明存在一个名为div的函数，它不返回任何内容。它传递两个指向整数的指针。指针声明为int*p和int*q。你会注意到它们没有在main函数中声明，因此p和q除了表示它们是指向整数的指针外没有其他意义。它们还表明在调用函数时要传递两个整数的地址。

## 指针和函数

使用指针的函数调用称为“按引用调用”。这里，传递的是变量的地址。请注意，按引用调用必须在函数声明中指明，例如：

```
fun (int *p, char *cp, float *fp, int *array);
```

这表明对于那些是指针的参数，函数将按引用调用。也可以使用混合声明，如下所示：

```
fun1(int a, char *cp);
```

这里，我们表明一个整数按值传递，一个字符变量按引用传递。在上面的示例中，虽然我们可以通过第二个声明传递字符数组（字符串）或字符，但只能通过第一个参数传递一个整数变量。

函数体上方的函数声明必须与声明匹配。因此，当调用fun1时，将传递一个整数，后跟一个字符地址。在函数fun1中，我们可能有如下声明符：

```
fun1(int d, char * ch)
```

这里，整数变量的值将自动赋给d，而ch将被赋予字符变量的地址。这意味着ch和字符变量的地址

