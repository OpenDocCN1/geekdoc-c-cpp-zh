

然而，你可以有一个参数或局部变量与全局变量或常量同名。当你这样做时，参数或局部变量的名称*遮蔽*了全局变量或常量的名称。这意味着全局变量或常量的名称被参数或局部变量的名称隐藏了。因此，全局变量或常量在程序的这部分中不可见或不可用。程序 6-19 说明了这一点。它有一个名为 BIRDS 且设置为 500 的全局常量，以及在 california 函数中名为 BIRDS 且设置为 10000 的局部常量。

### 程序 6-19

```
// This program demonstrates how a local variable or constant
// can shadow the name of a global variable or constant.
#include <iostream>
using namespace std;

void california(); // Function prototype

const int BIRDS = 500; // Global constant

int main()
{
   cout << "In main there are " << BIRDS << " birds.\n";
   california();
   return 0;
}

/*************************************************************
 *                   california                              *
*************************************************************/
void california()
{
   const int BIRDS = 10000;

   cout << "In california there are " << BIRDS << " birds.\n";
}
```

### 程序输出

> 在 main 中有 500 只鸟。
> 在 california 中有 10000 只鸟。

当程序在 main 函数中执行时，全局常量 BIRDS（设置为 500）是可见的。第 12 行的 cout 语句显示“在 main 中有 500 只鸟。”（对于住在缅因州的朋友们，由于拼写差异，我表示抱歉。）然而，当程序在 california 函数中执行时，局部常量 BIRDS *遮蔽* 了全局常量 BIRDS。当 california 函数访问 BIRDS 时，它访问的是局部常量。这就是为什么第 24 行的 cout 语句显示“在 california 中有 10000 只鸟。”

## 6.11 静态局部变量

如果一个函数在程序中被调用多次，函数局部变量中存储的值在函数调用之间不会保留。这是因为局部变量在函数终止时被销毁，并在函数再次启动时重新创建。程序 6-20 展示了这一点。

```
// This program shows that local variables do not retain
// their values between function calls.
#include <iostream>
using namespace std;

void showLocal(); // Function prototype

int main()
{
    showLocal();
    showLocal();
    return 0;
}

/******************************************************************
 * showLocal *
 * This function sets, displays, and then changes the *
 * value of local variable localNum before returning. *
 ******************************************************************/
void showLocal()
{
    int localNum = 5; // Local variable

    cout << "localNum is " << localNum << endl;
    localNum = 99;
}
```

### 程序输出

localNum 是 5
localNum 是 5

尽管在第 25 行中，showLocal 函数的最后一条语句将 99 存储在 localNum 中，但当函数终止时，该变量会被销毁。下次调用该函数时，localNum 会被重新创建并再次初始化为 5。

然而，有时程序“记住”函数调用之间局部变量中存储的值是可取的。这可以通过将变量设为静态来实现。静态局部变量在函数返回时不会被销毁。它们在程序的整个生命周期内存在，尽管它们的作用域仅限于定义它们的函数。程序 6-21 使用静态局部变量来计算函数被调用的次数。

```
// This program uses a static local variable.
#include <iostream>
using namespace std;
void showStatic();   // Function prototype
int main()
{
   // Call the showStatic function five times
   for (int count = 0; count < 5; count++)
      showStatic();
   return 0;
}
/********************************************************************
 *                        showStatic                               *
 * This function keeps track of how many times it                  *
 * has been called by incrementing a static local                  *
 * variable, numCalls, each time it is called.                     *
 ********************************************************************/
void showStatic()
{
   static int numCalls = 0;   // Static local variable
   cout << "This function has been called "
        << ++numCalls << " times. " << endl;
}
```

### 程序输出

该函数已被调用 1 次。
该函数已被调用 2 次。
该函数已被调用 3 次。
该函数已被调用 4 次。
该函数已被调用 5 次。

在程序 6-21 中，numCalls 在第 23 行定义并初始化为 0。每次调用 showStatic 函数时，它在第 26 行递增一次，并且因为它是静态变量，所以在调用之间保留其值。你可能会认为每次调用函数时，numCalls 都会被重新初始化为 0。但情况并非如此，因为变量仅在首次创建时初始化，而静态变量在程序运行期间仅被创建一次。如果我们没有初始化 numCalls，它也会自动初始化为 0，因为数值型静态局部变量（如同全局变量一样），如果程序员未对其初始化，则会被初始化为 0。

## 检查点

- 6.16 静态局部变量和全局变量有什么区别？

- 6.17 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
void myFunc(); // Function prototype
int main()
{ int var = 100;
 cout << var << endl;
 myFunc();
 cout << var << endl;
 return 0;
}
// Definition of function myFunc
void myFunc()
{ int var = 50;
 cout << var << endl;
}
```

- 6.18 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
void showVar(); // Function prototype
int main()
{ for (int count = 0; count < 10; count++)
 showVar();
 return 0;
}
// Definition of function showVar
void showVar()
{ static int var = 10;
 cout << var << endl;
 var++;
}
```

## 6.12 默认参数

> 概念：如果在函数调用中未提供实参，默认参数会自动传递给形参。

可以为函数参数指定默认参数。当函数调用中省略实际参数时，默认参数会被传递给该参数。默认参数通常列在函数原型中。示例如下：

```
void showArea(double length = 20.0, double width = 10.0);
```

因为函数原型中不需要参数名，示例原型也可以这样声明：

```
void showArea(double = 20.0, double = 10.0);
```

无论哪种情况，默认参数（必须是字面值或常量）前面都有一个 = 运算符。

请注意，在两个示例原型中，函数 showArea 都有两个 double 参数。第一个参数被赋予默认参数 20.0，第二个参数被赋予默认参数 10.0。函数定义如下：

```
void showArea(double length, double width)
{
    double area = length * width;
    cout << "The area is " << area << endl;
}
```

length 的默认参数是 20.0，width 的默认参数是 10.0。由于两个参数都有默认参数，它们在函数调用中可以省略，如下所示：

```
showArea();
```

在此函数调用中，两个默认参数都将传递给参数。参数 length 将接收值 20.0，width 将接收值 10.0。函数的输出将是

面积是 200

默认参数仅在函数调用中省略实际参数时使用。在以下调用中，指定了第一个参数，但省略了第二个：

```
showArea(12.0);
```

值 12.0 将传递给 length，而默认值 10.0 将传递给 width。函数的输出将是

面积是 120

当然，所有默认参数都可以被覆盖。在以下函数调用中，为两个参数都提供了实参：

```
showArea(12.0, 5.5);
```

此函数调用的输出将是

面积是 66

> 注意：函数的默认参数应在函数名首次出现时赋值。这通常是函数原型。但是，如果函数没有原型，默认参数可以在函数头中指定。showArea 函数可以定义如下：

```
void showArea(double length = 20.0, double width = 10.0)
{
    double area = length * width;
    cout << "The area is " << area << endl;
}
```

