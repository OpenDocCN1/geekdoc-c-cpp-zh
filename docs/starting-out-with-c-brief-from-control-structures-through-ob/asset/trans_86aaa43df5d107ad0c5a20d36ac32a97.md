

## 6.11 静态局部变量

如果在程序中多次调用一个函数，存储在函数局部变量中的值在函数调用之间不会保留。这是因为局部变量在函数终止时被销毁，然后在函数再次启动时重新创建。程序 6-21 演示了这一点。

```
// This program shows that local variables do not retain
// their values between function calls.
#include <iostream>
using namespace std;
// Function prototype
void showLocal();
int main()
{
   showLocal();
   showLocal();
   return 0;
}
/**************************************************************
 * Definition of function showLocal.                            *
 * The initial value of localNum, which is 5, is displayed.     *
 * The value of localNum is then changed to 99 before the       *
 * function returns.                                            *
 ****************************************************************/
void showLocal()
{
   int localNum = 5; // Local variable
   cout << "localNum is " << localNum << endl;
   localNum = 99;
}
```

## 程序输出

```
localNum is 5
localNum is 5
```

尽管在第 28 行中，showLocal 函数的最后一条语句将 99 存储在 localNum 中，但当函数返回时，该变量会被销毁。下次调用该函数时，localNum 会被重新创建并再次初始化为 5。

有时，程序“记住”函数调用之间局部变量中存储的值是可取的。这可以通过将变量设为静态来实现。

静态局部变量在函数返回时不会被销毁。它们在程序的整个生命周期内存在，尽管它们的作用域仅限于定义它们的函数。

程序 6-22 演示了静态局部变量的一些特征：

## 程序 6-22

```
1 // This program uses a static local variable.
2 #include <iostream>
3 using namespace std;
4 
5 void showStatic(); // Function prototype
6 
7 int main()
8 {
9 // Call the showStatic function five times.
10 for (int count = 0; count < 5; count++)
11 showStatic();
12 return 0;
13 }
14 
15 /*********************************************************************
16 * Definition of function showStatic. *
17 // statNum is a static local variable. Its value is displayed *
18 // and then incremented just before the function returns. *
19 /*********************************************************************/
20 void showStatic()
21 {
22 static int statNum;
23 
24 cout << "statNum is " << statNum << endl;
25 statNum++;
26 }
```

## 程序输出

```
statNum is 0
statNum is 1
statNum is 2
statNum is 3
statNum is 4
```

在程序 6-22 的第 26 行中，statNum 在 showStatic 函数中递增，并且在每次函数调用之间保留其值。请注意，尽管 statNum 没有显式初始化，但它从零开始。像全局变量一样，所有静态局部变量默认都初始化为零。（当然，如果需要，你可以提供自己的初始化值。）

如果你确实为静态局部变量提供了初始化值，则初始化只发生一次。这是因为初始化通常发生在变量创建时，而静态局部变量在程序运行期间只被创建一次。程序 6-23 是程序 6-22 的一个小修改，说明了这一点。

## 程序 6-23

```
// This program shows that a static local variable is only
// initialized once.
#include <iostream>
using namespace std;

void showStatic(); // Function prototype

int main()
{
   // Call the showStatic function five times.
   for (int count = 0; count < 5; count++)
      showStatic();

   return 0;
}

//**************************************************************
// Definition of function showStatic.                            *
// statNum is a static local variable. Its value is displayed    *
// and then incremented just before the function returns.        *
//**************************************************************
void showStatic()
{
   static int statNum = 5;

   cout << "statNum is " << statNum << endl;
   statNum++;
}
```

## 程序输出

```
statNum is 5
statNum is 6
statNum is 7
statNum is 8
statNum is 9
```

尽管第 24 行中定义 statNum 的语句将其初始化为 5，但初始化并不会在每次调用函数时发生。如果这样，该变量将无法在函数调用之间保留其值。

## 检查点

- 6.16 静态局部变量和全局变量有什么区别？
- 6.17 以下程序的输出是什么？

```
#include <iostream>
using namespace std;

void myFunc(); // Function prototype

int main()
{
int var = 100;
cout << var << endl;
myFunc();
cout << var << endl;
return 0;
}
// Definition of function myFunc
void myFunc()
{
    int var = 50;
    cout << var << endl;
}
```

- 6.18 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
void showVar(); // Function prototype
int main()
{
    for (int count = 0; count < 10; count++)
        showVar();
    return 0;
}
// Definition of function showVar
void showVar()
{
    static int var = 10;
    cout << var << endl;
    var++;
}
```

## 6.12 默认参数

> 概念：如果在函数调用中未提供实参，默认参数会自动传递给形参。

可以为函数参数分配*默认参数*。当函数调用中省略实际参数时，默认参数会传递给参数。默认参数通常列在函数原型中。以下是一个示例：

```
void showArea(double = 20.0, double = 10.0);
```

默认参数是带有 = 运算符的字面值或常量，出现在函数原型列出的数据类型之后。由于函数原型中的参数名称是可选的，上述原型也可以声明为

```
void showArea(double length = 20.0, double width = 10.0);
```

在两个示例原型中，函数 showArea 有两个 double 参数。第一个参数被分配默认参数 20.0，第二个参数被分配默认参数 10.0。以下是该函数的定义：

```
void showArea(double length, double width)
{
   double area = length * width;
   cout << "The area is " << area << endl;
}
```

length 的默认参数是 20.0，width 的默认参数是 10.0。由于两个参数都有默认参数，因此在函数调用中可以省略它们，如下所示：

```
showArea();
```

在此函数调用中，两个默认参数都将传递给参数。参数 length 将取值 20.0，width 将取值 10.0。该函数的输出将是

面积是 200

仅在函数调用中省略实际参数时才使用默认参数。在以下调用中，指定了第一个参数，但省略了第二个：

```
showArea(12.0);
```

值 12.0 将传递给 length，而默认值 10.0 将传递给 width。该函数的输出将是

面积是 120

当然，所有默认参数都可以被覆盖。在以下函数调用中，为两个参数都提供了实参：

```
showArea(12.0, 5.5);
```

上述函数调用的输出将是

面积是 66

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_369_0.png)

> 注意：如果函数没有原型，默认参数可以在函数头中指定。showArea 函数可以定义如下：
> 
> void showArea(double length = 20.0, double width = 10.0)
> {
>    double area = length * width;
>    cout << "The area is " << area << endl;
> }

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_369_1.png)

> 警告！函数的默认参数应在函数名最早出现的位置进行赋值。这通常是函数原型。

程序 6-24 使用一个在屏幕上显示星号的函数。将实参传递给函数，指定要显示的星号列数。提供了默认参数以显示一行 10 个星号。

