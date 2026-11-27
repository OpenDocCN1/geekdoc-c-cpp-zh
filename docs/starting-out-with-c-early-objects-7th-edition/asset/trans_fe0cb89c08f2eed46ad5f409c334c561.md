

变量在函数调用之间不会持续存在。这是因为局部变量在函数终止时被销毁，并在函数再次启动时重新创建。程序清单6-20展示了这一点。

## 程序清单 6-20

```cpp
// This program shows that local variables do not retain
// their values between function calls.
#include <iostream>
using namespace std;

void showLocal(); // Function prototype

int main()
{
   showLocal();
   showLocal();
   showLocal();
   return 0;
}

//*********************************************************
// Definition of function showLocal *************************
// This function declares a local variable and then changes *
// the value of that local variable before returning. *
//*********************************************************
void showLocal()
{
   int localNum = 5; // Local variable

   // Use localNum while it is accessible
   cout << "localNum is " << localNum << endl;
   localNum = 99;
   cout << "localNum is " << localNum << endl;
}
```

## 程序输出

```
localNum is 5
localNum is 5
```

尽管在第25行中，showLocal函数的最后一条语句将99存储在localNum中，但该变量在函数终止时被销毁。下次调用该函数时，localNum会被重新创建并再次初始化为5。

然而，有时程序“记住”函数调用之间局部变量中存储的值是可取的。这可以通过将变量设为静态来实现。静态局部变量在函数返回时不会被销毁。它们在程序的整个生命周期内存在，尽管它们的作用域仅限于定义它们的函数。程序清单6-21使用静态局部变量来计算函数被调用的次数。

## 程序清单 6-21

```cpp
// This program uses a static local variable.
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
// Definition of function showStatic *
// Uses a static local variable to show how many times it *
// has been called. *
//**************************************************************
void showStatic()
{
   static int numCalls = 0; // Static local variable
   cout << "This function has been called "
        << ++numCalls << " times. \n";
}
```

## 程序输出

```
This function has been called 1 times.
This function has been called 2 times.
This function has been called 3 times.
This function has been called 4 times.
This function has been called 5 times.
```

在程序清单6-21中，`numCalls`在第23行定义并初始化为0。每次调用`showStatic`函数时，它在第26行递增一次，并且因为它是静态变量，所以在调用之间保留其值。你可能会认为每次调用函数时，`numCalls`都会被重新初始化为0。但情况并非如此，因为变量仅在首次创建时初始化，而静态变量仅在程序运行开始时创建一次。如果我们没有初始化`numCalls`，它会自动初始化为0，因为数值型静态局部变量（如同全局变量一样），如果程序员未对其初始化，则会被初始化为0。

## 检查点

- 6.16 静态局部变量和全局变量有什么区别？
- 6.17 以下程序的输出是什么？

```cpp
using namespace std;
// Function prototype
int main(void)
{
    int num_var = 10;
    somefunc();
    somefunc();
    somefunc();
    return 0;
}
// definition of function somefunc
void somefunc(void)
{
    static int var = 30;
    var = var * 30;
    cout << var << endl;
}
```

- 6.18 以下程序的输出是什么？

```cpp
void showall(); // Function prototype
int main()
{
    int i;
    for (int count = 0; count < 10; count++)
        showall();
}
// Definition of function showall
void showall()
{
    static int num = 10;
    cout << num << endl;
    num--;
}
```

## 6.12 默认参数

概念：如果函数调用中未提供实参，则默认参数会自动传递给形参。

可以为函数参数指定默认参数。当函数调用中省略实际参数时，默认参数会传递给该参数。默认参数通常列在函数原型中。以下是一个示例：

```cpp
void showarea(int length = 20, double width = 10.0);
```

因为函数原型中不需要参数名，示例原型也可以这样声明：

```cpp
void showarea(int = 20, double = 10.0);
```

无论哪种情况，默认参数（必须是字面值或常量）前面都有=运算符。

请注意，在两个示例原型中，函数showarea都有两个默认参数。第一个被赋予默认参数20，第二个被赋予默认参数10.0。

以下是该函数的定义：

```cpp
void showarea(int length, double width)
{
    double area = length * width;
    cout << "The area is " << area << endl;
}
```

`length`的默认参数是20.0，`width`的默认参数是10.0。因为两个参数都有默认参数，所以在函数调用中可以省略它们，如下所示：

```cpp
showarea()
```

在此函数调用中，两个默认参数都将传递给参数。参数`length`将接收值20.0，`width`将接收值10.0。函数的输出将是

```
The area is 200
```

默认参数仅在函数调用中省略实际参数时使用。在以下调用中，指定了第一个参数，但省略了第二个：

```cpp
showarea(12.0)
```

值12.0将传递给`length`，而默认值10.0将传递给`width`。函数的输出将是

```
The area is 120
```

当然，所有默认参数都可以被覆盖。在以下函数调用中，为两个参数都提供了实参：

```cpp
showarea(12.5, 5.5)
```

此函数调用的输出将是

```
The area is 68
```

注意：函数的默认参数应在函数名首次出现时指定。这通常是函数原型。但是，如果函数没有原型，默认参数可以在函数头中指定。showbox函数可以定义如下：

```cpp
void showbox(int length = 20, int width = 10.0)
{
    double area = length * width;
    cout << "The area is " << area << endl;
}
```

程序清单6-22说明了默认函数参数的用法。它有一个在屏幕上显示星号的函数。该函数接收指定要显示多少行星号以及每行打印多少个星号的参数。提供了默认参数以显示1行10个星号。

## 程序清单 6-22

```cpp
// This program demonstrates the use of default function arguments.
#include <iostream>
using namespace std;

// Function prototype with default arguments
void displayStars(int asterisks = 10, int rows = 1);

int main()
{
 displayStars(); // use defaults (10 & 1)
 cout << endl;
 displayStars(5); // use default value 1
 cout << endl;
 displayStars(7, 3); // use defaults. No defaults used.
 return 0;
}

**************************************************
* displayStars
* This function displays...
* If arguments are not used...
* arguments 10 for asterisks and 1 for rows.
**************************************************
void displayStars(int asterisks, int rows)
{
 // Nested loop. The outer loop controls the rows and
 // the inner loop controls the number of stars per row.
 for (int row = 1; row <= rows; row++)
 {
 for (int star = 1; star <= asterisks; star++)
 cout << '*';
 cout << endl;
 }
}
```

虽然C++的默认参数非常方便，但其用法并不完全灵活。当函数调用中省略一个参数时，其后的所有参数也必须省略。例如，在程序清单6-22的displayStars函数中，可以省略rows的参数，但不能省略asterisks的参数。例如，the

