

表示为 X+j，指的是数组开头之后的第 j 个元素，第二个地址表示为 X+j+1。（此外，数组的地址可以通过多层函数调用传递，尽管本示例未说明这一点。）

```
#include <iostream>
using namespace std;

double AddArray (int, const double[]);
void SortArray (int, double[]);
void swap (double*, double *);
```

```
int main () {
 double AR [5] = {1.609, 0.301, 3.142, 2.718, 0.693};
 cout << "Sum of array elements is " << AddArray (5, AR) << endl;
 SortArray (5, AR);
 cout << "Array elements in ascending order are ";
 for (int i = 0; i < 5; ++i)
 cout << AR [i] << " ";
 cout << endl;
 return 0;
}
```

```
double AddArray (int nr, const double X[]) {
 double sum = 0;
 for (int i = 0; i < nr; sum += X[i++]);
 return sum;
}
```

```
void SortArray (int nr, double X[]) {
 for (int i = 0; i < nr - 1; ++i)
 for (int j = 0; j < nr - 1 - i; ++j)
 if (X[j] > X[j+1])
 swap (X+j, X+j+1);
}
```

```
void swap (double* x, double* y) {
 double temp;
 temp = *x;
 *x = *y;
 *y = temp;
}
```

执行该程序时，会产生以下显示输出。

```
Sum of array elements is 8.463
Array elements in ascending order are 0.301 0.693 1.609 2.718 3.142
```

## 9.3.4 函数重载

如上文第 9.1 节所述，返回类型、函数名和参数列表的组合称为函数的签名。C++ 中函数签名的概念比许多其他编程语言更加具体，在其他语言中，签名通常仅由函数名提供。在 C++ 中，函数签名的特定性允许多个函数具有相同的名称和返回类型以及相似的参数列表。此外，同名函数可能具有不同的返回类型和参数列表。作为两个返回类型不同的函数示例，请考虑以下两个函数，它们分别添加两个双精度参数。一个函数返回一个整数值，该值是和中的最大整数，另一个函数返回一个双精度值，该值是两个参数的和。当两个或多个函数具有相同的函数名但不同的签名时，这些函数被称为“重载”。编译器将选择参数列表与调用匹配的第一个函数。

```
int addTwoNumbers (int a, int b)
{ return (a + b); }
double addTwoNumbers (double a, double b)
{ return (a + b); }
```

如果在 C++ 程序中同时提供这两个函数，编译器必须选择调用其中哪一个。此选择通过检查函数的参数类型和数量来完成，如调用程序的以下代码片段所示。

```
int main ()
{
    int a; double b, c, d;
    a = addTwoNumbers ((int)b, (int)c); // select function with return
    // type int
    d = addTwoNumbers (b, c); // select function with return-type
    //double
    cout << "a = " << a << " and d = " << d << endl;
    return 0;
}
```

以下示例说明了两个同名函数，它们也具有相同的返回类型，但参数计数不同。下面的第一个函数接受一个 int 参数，为其加 1，并将和作为 int 值返回。第二个函数接受两个 int 参数，将它们相加，并将和作为 int 值返回。

```
int addANumber (int a)
{ return ++a; }
int addANumber (int a, int b)
{ return a+b; }
```

您会注意到，上面第一个函数中的 return 语句对其目标变量 a 执行前增量操作。如果在该位置出现后增量运算符，则加法结果不会返回给调用者，因为后增量指定在任何其他涉及的操作之后执行增量。因此，在该位置执行后增量的结果将在执行 return 语句时被丢弃。

调用程序中的以下代码片段说明了根据实际调用中的参数计数选择要调用的函数。

```
#include <iostream>
int main ( )
{
    int a, b, c;
    a = addANumber (b);        // select function with one parameter
    c = addANumber (a, b);     // select function with two parameters
    cout << a << " " << c << endl;
    return 0;
}
```

## 9.3.5 带可选参数的函数

如果函数有多个参数，则可以为其完整形式参数列表中第一个参数之后的任何参数提供默认值。在调用函数时，这些默认值允许指定少于完整参数集的实际参数。当然，必须为第一个形式参数指定实际参数，但如果特定调用可以利用为形式参数给定的默认值，则可以省略后续实际参数。提供默认参数值在许多情况下可以帮助我们合并函数定义。

以下示例是对上一节中 addANumber 函数示例的重新处理。在这些示例中，定义了两个具有相同签名的函数，区别在于第一个函数有一个形式参数，而第二个函数有两个。如果我们采用函数的第二个定义，并为第二个参数提供默认参数值 1，则可以将两个函数合并为一个，如下所示。

```
int addAnInteger (int a, int b = 1)
{ return a+b; }
```

同一代码片段可用于调用函数，它将提供与上一示例相同的结果，如下所示。

```
int main ()
{ int a, b, c;
a = addAnInteger(b); // select function with one parameter
c = addAnInteger (a, b); // select function with two parameters
return 0;
}
```

如果使用结构化编程组织，在顶部位置使用原型函数定义，则整个程序将编写如下。

```
int addAnInteger (int, int = 1);
main ()
{ int a, b, c;
a = addAnInteger(b); // select function with one parameter
c = addAnInteger (a, b); // select function with two parameters
}
int addAnInteger (int a, int b)
{ return a+b; }
```

在上面的编程示例中，您会注意到函数原型包含第二个参数的默认值，但未指定变量名。然而，完整的函数定义不包含默认值的规范。

关于参数默认值有一个细微之处，它对该功能施加了一种限制。即，实际参数列表中只有最右侧的参数可以使用默认值。这比某些其他语言更为严格，在这些语言中，使用默认值的实际参数由列表中紧随其后的逗号分隔运算符表示。C++ 不允许这种结构。这种困难最好通过一个示例来表示。

在以下示例中，函数 addIntegers 有三个参数。在原型声明中，第二个和第三个参数具有如所示的默认值。为函数的四次调用提供了实际参数列表。第一次调用使用默认参数值，提供所有三个实际参数。第二次和第三次调用为第一个和第二个参数提供实际参数，但使用第三个参数的默认值。第四次调用对第二个和第三个参数都使用默认值。请注意，在 C++ 语言中，我们不能只对第二个参数使用默认值，同时为第三个参数提供实际参数。

```
#include <iostream>
using namespace std;

int addIntegers (int, int = 2, int = 6);
int main ( ) {
   int a = 13, b = 17, c = 19;
   cout << addIntegers (a, b, c) << endl;
   cout << addIntegers (a, b) << endl;
   cout << addIntegers (a, c) << endl;
   cout << addIntegers (a) << endl;
   return 0;
}
int addIntegers (int x, int y, int z) {
   return x + y + z;
}
```

程序执行的输出如下：

- 49
- 36
- 38
- 21

