

```
printf("%f\t%f\t%f\t%d\t%f\n", p, r, n, sum);
```

## Output

```
Enter principal amount, interest rate, and period
5000 0.12 5
ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ
5000.000000 0.120000 5 8811.000000
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
```

### 图 9.7 带参数但无返回值的函数

在函数内部声明的变量称为局部变量，因此它们的值仅局限于该函数，不能被其他函数访问。我们将在本章后面进一步讨论这一点。

函数 value 计算给定周期的最终金额，并在将控制权移交回函数右花括号之前打印结果。请注意，函数 value 不返回任何内容。

函数 printline 被调用两次。第一次调用传递字符 'Z'，第二次调用传递字符 'C' 给函数。这些值被赋给形式参数 ch 以打印行（参见输出）。

## 可变数量的参数

> 某些函数具有可变数量的参数和数据类型，这些在编译时无法确定。**printf** 和 **scanf** 函数是典型示例。ANSI 标准提出了一种称为 *省略号* 的新符号来处理此类函数。*省略号* 由三个句点 (...) 组成，用法如下所示：
>
> **double area(float d,...)**
>
> 函数声明和定义都应使用省略号，以指示参数的数量和类型均为任意。

## 9.12 带返回值的参数

图 9.7 中的函数 value 通过参数从调用函数接收数据，但不发回任何值。相反，它在终端显示计算结果。然而，我们并不总是希望在终端显示函数的结果。我们在调用函数中使用它进行进一步处理。此外，为了确保程序之间具有高度的可移植性，函数通常应不涉及任何操作地编写。例如，不同的程序可能需要不同的输出格式来显示结果。通过将函数的结果交给其调用函数，可以克服这些缺点，在那里返回值可以根据程序的需要使用。

一个自包含且独立的函数应该像“黑盒”一样行为，接收预定义形式的输入并输出所需的值。此类函数将具有双向数据通信，如图 9.8 所示。

![](img/acff8e5ea467309778ced9af87769659_146_0.png)

### 图 9.8 函数之间的双向数据通信

我们将修改图 9.7 中的程序，以说明调用函数和被调用函数之间双向数据通信的使用。

> 示例 9.3 在图 9.7 中展示的程序中，修改函数 value，使其将计算出的最终金额返回给 **main**，由 **main** 在终端显示所需的输出。此外，通过让 **printline** 接受行长度作为参数，扩展函数 **printline** 的通用性。

带有所提更改的修改后程序如图 9.9 所示。一个主要更改是将 **printline** 语句从 **value** 移动到 **main**。

```
Program
void printline (char ch, int len);
void (float, float, int);
main( )
{
float principal, inrate, amount;
int period;
printf("Enter principal amount, interest");
printf("rate, and period\n");
scanf("%f %f %d", &principal, &inrate, &period);
printf("**** **** ******");
amount = value (principal, inrate, period);
printf("%f\t%f\t%f\t%d\t%f\n",principal,
inrate,period,amount);
printf("**** ******");
}
```

```
void printline(char ch, int len)
{
int i;
for (i=1;i<=len;i++) printf("%c",ch);
printf("\n");
}
```

```
value(float p, float r, int n) /* default return type */
{
int year;
float sum;
sum = p; year = 1;
while(year <= n)
{
sum = sum * (1+r);
year = year +1;
}
return(sum); /* returns int part of sum */
}
```

Output

```
Enter principal amount, interest rate, and period
5000 0.12 5
****************************************
5000.000000 0.120000 5 8811.000000
****************************************
```

![](img/acff8e5ea467309778ced9af87769659_147_0.png)

计算值通过语句传递给 main：
return(sum);

由于 value 函数的返回类型默认为 int，因此 sum 的“整数”值返回给 main，并通过函数调用 amount = value (principal, inrate, period) 赋给变量 amount。

执行上述函数调用时，按顺序发生以下事件：

- 1. 函数调用将控制权连同实际参数值的副本传递给函数，其中形式参数 p、r 和 n 分别被赋予 principal、inrate 和 period 的实际值。

- 2. 被调用函数 value 按正常方式逐行执行，直到遇到 return 语句。此时，sum 的整数值传回 main 中的函数，并发生以下直接赋值：
- value(principal, inrate, period) = sum;

- 3. 调用语句正常执行，返回值因此被赋给 amount，一个 float 变量。

- 4. 由于 amount 是 float 变量，sum 的返回整数部分被转换为浮点值。参见输出。

另一个重要更改是向 printline 函数添加第二个参数，以接收来自调用函数的行长度值。因此，函数调用

```
printline("*", 52);
```

将控制权转移到函数 printline，并将以下值赋给形式参数 ch 和 len：

```
ch = "*" ;
len = 52;
```

## 返回浮点值

我们之前提到，当未明确指定其他类型时，C 函数默认返回 int 类型的值。例如，示例 9.3 中的函数 value 使用 float 进行所有计算，但 return 语句

```
return(sum);
```

仅返回 sum 的整数部分。这是由于函数头中缺少类型说明符。在这种情况下，我们可以接受 sum 的整数值，因为被截断的小数部分与整数部分相比微不足道。然而，有时我们可能需要接收 float 或 double 类型的数据。例如，计算一组值的平均值或标准差的函数应以 float 或 double 返回函数值。

在所有此类情况下，我们必须在函数定义和原型声明中明确指定返回类型。

如果被调用函数返回的数据类型与调用函数期望的数据类型不匹配，将产生不可预测的结果。因此，我们必须非常小心，确保两种类型兼容。

## 示例 9.4

编写一个函数 power，计算整数 x 和 y 的 x 的 y 次幂，并返回 double 类型的值。

图 9.10 显示了一个返回 double 的 power 函数。原型声明 double power(int, int); 出现在 main 中，在调用 power 之前。

```
Program
main( )
{
int x,y; /*input data */
double power(int, int);/* prototype declaration*/
printf("Enter x,y:");
scanf("%d %d", &x,&y);
printf("%d to power %d is %f\n", x, y, power(x,y));
}
double power (int x, int y)
{
 double p;
 p = 1.0 ; /* x to power zero */
 if(y >0)
 {
 while(y--) /* computes positive powers */
 p *= x;
 else
 while (y++) /* computes negative powers */
 p /= x;
 return(p); /* returns double type */
}
```

Output
Enter x,y:16 2
16 to power 2 is 256.000000
Enter x,y:16 -2
16 to power -2 is 0.003906

### 图 9.10 幂函数：返回浮点值的示例

另一种在 main 中调用 power 之前保证声明 power 类型的方法是，在定义 main 之前定义 power 函数。然后从定义中得知 power 的类型，因此不再需要在 main 中声明其类型。

## 9.13 无参数但返回值

有时，我们可能需要设计不接受任何参数但向调用函数返回值的函数。一个典型示例是在头文件 <stdio.h> 中声明的 getchar() 函数。我们之前在多个地方使用过此函数。getchar 函数没有参数，但返回一个表示字符的整数类型数据。

我们可以设计类似的函数并在程序中使用。示例：
```
int get_number(void);
main( )
{
int m = get_number( );
printf("%d\n", m);
}
int get_number(void)
{
 int number;
 scanf("%d", &number);
 return(number);
}
```

## 9.14 返回多个值的函数

到目前为止，我们已说明使用 return 语句仅返回一个值的函数。这是因为 return 语句只能返回一个值。然而，假设我们想从函数中获取更多信息。我们可以在 C 中使用参数不仅接收信息，还向调用函数发回信息。用于“发出”信息的参数称为输出参数。通过参数发回信息的机制是使用所谓的地址运算符 (&) 和间接运算符 (*) 实现的。让我们考虑一个示例来说明这一点。

```
void mathoperation (int x, int y, int *s, int *d);
main( )
{
 int x = 20, y = 10, s, d;
 mathoperation(x, y, &s, &d);
 printf("s=%d\n d=%d\n", s, d);
}
void mathoperation(int a, int b, int *sum, int *diff)
{
 *sum = a+b;
 *diff = a-b;
}
```

实际参数 x 和 y 是输入参数。s 和 d 是输出参数。在函数调用中，虽然我们将 x 和 y 的实际值传递给函数，但我们传递的是存储 s 和 d 值的内存位置的地址。（这就是为什么运算符 & 被称为地址运算符。当函数被调用时，发生以下赋值：

- x 的值赋给 a
- y 的值赋给 b
- s 的地址赋给 sum
- d 的地址赋给 diff

