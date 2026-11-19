

终止程序。通常，被调用函数在出错时不知道该怎么办。这通常是库函数的情况。库函数可以检测错误，但只有调用者知道发生错误时需要做什么。异常处理的基本思想是将错误检测（由被调用函数完成）与错误处理（由调用函数完成）分开。

## 16.4 使用异常处理有什么优势？

## 16.4 异常类

可以使用 C++ 标准异常类来创建异常对象并抛出异常。

前面示例中的 catch 块参数是 int 类型。类类型通常更有用，因为对象可以包含你想要抛给 catch 块的更多信息。C++ 提供了一些可用于创建异常对象的标准类。这些类如图 16.1 所示。

![](img/a3e51f581794c1a71fc8822a36605679_627_0.png)

### 图 16.1 可以使用标准库类来创建异常对象。

```
exception
what()
runtime_error
standard exception
logic_error
bad_alloc
bad_cast
bad_typeid
bad_exception
```

这个层次结构中的根类是 exception（定义在头文件 <exception> 中）。它包含虚函数 what()，用于返回异常对象的错误消息。

runtime_error 类（定义在头文件 <stdexcept> 中）是描述运行时错误的多个标准异常类的基类。类 overflow_error 描述算术溢出——即，值太大无法存储。类 underflow_error 描述算术下溢——即，值太小无法存储。

logic_error 类（定义在头文件 <stdexcept> 中）是描述逻辑错误的多个标准异常类的基类。类 invalid_argument 表示已向函数传递无效参数。类 length_error 表示对象的长度已超过最大允许长度。类 out_of_range 表示值已超出其允许范围。

类 bad_alloc、bad_cast、bad_typeid 和 bad_exception 描述由 C++ 运算符抛出的异常。例如，如果无法分配内存，new 运算符会抛出 bad_alloc 异常。dynamic_cast 运算符在向引用类型进行失败的强制转换时会抛出 bad_cast 异常。当 typeid 的操作数为 NULL 指针时，typeid 运算符会抛出 bad_typeid 异常。bad_exception 类用于函数的异常规范中，将在第 16.9 节讨论。

这些类被 C++ 标准库中的一些函数用于抛出异常。你也可以在自己的程序中使用这些类来抛出异常。清单 16.5 通过抛出 runtime_error 重写了清单 16.4 QuotientWithFunction.cpp。

### 清单 16.5 QuotientThrowRuntimeError.cpp

```
#include <iostream>
#include <stdexcept>
using namespace std;

int quotient(int number1, int number2)
{
  if (number2 == 0)
    throw runtime_error("Divisor cannot be zero");

  return number1 / number2;
}

int main()
{
  // Read two integers
  cout << "Enter two integers: ";
  int number1, number2;
  cin >> number1 >> number2;

  try
  {
    int result = quotient(number1, number2);
    cout << number1 << " / " << number2 << " is "
      << result << endl;
  }
  catch (runtime_error& ex)
  {
    cout << ex.what() << endl;
  }

  cout << "Execution continues ..." << endl;

  return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_628_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_628_1.png)

清单 16.4 中的 quotient 函数抛出一个 int 值，但本程序中的函数抛出一个 runtime_error 对象（第 8 行）。你可以通过传递描述异常的字符串来创建 runtime_error 对象。

catch 块捕获 runtime_error 异常并调用 what 函数以返回异常的字符串描述（第 28 行）。

清单 16.6 展示了处理 bad_alloc 异常的示例。

### 清单 16.6 BadAllocExceptionDemo.cpp

```
#include <iostream>

using namespace std;

int main()
{
    try            // try block
    {
        for (int i = 1; i <= 100; i++)
        {
            new int[700000000];   // create a large array
            cout << i << " arrays have been created" << endl;
        }
    }
    catch (bad_alloc& ex)   // catch block
    {
        cout << "Exception: " << ex.what() << endl;  // invoke ex.what()
    }
    return 0;
}
```

```
1 arrays have been created
2 arrays have been created
3 arrays have been created
4 arrays have been created
5 arrays have been created
6 arrays have been created
Exception: bad_alloc exception thrown
```

输出显示，程序在创建六个数组后，在第七个 new 运算符处失败。当失败时，会抛出 bad_alloc 异常并在 catch 块中捕获，该块显示 ex.what() 返回的消息。

清单 16.7 展示了处理 bad_cast 异常的示例。

### 清单 16.7 BadCastExceptionDemo.cpp

```
#include <typeinfo>       // include typeinfo
#include "DerivedCircleFromAbstractGeometricObject.h"  // see Listing 15.15
#include "DerivedRectangleFromAbstractGeometricObject.h"  // see Listing 15.17
#include <iostream>
using namespace std;

int main()
{
    try            // try block
    {
        Rectangle r(3, 4);
        Circle& c = dynamic_cast<Circle&>(r);   // cast
    }
    catch (bad_cast& ex)   // catch block
    {
        cout << "Exception: " << ex.what() << endl;
    }

    return 0;
}
```

VC++ 的输出
Exception: Bad Dynamic_cast!

动态转换在第 15.10 节“强制转换：static_cast 与 dynamic_cast”中介绍。在第 12 行，一个 `Rectangle` 对象的引用被强制转换为 `Circle` 引用类型，这是非法的，并抛出 `bad_cast` 异常。该异常在第 14 行的 `catch` 块中捕获。

清单 16.8 展示了抛出和处理 `invalid_argument` 异常的示例。

### 清单 16.8 InvalidArgumentExceptionDemo.cpp

```
#include <iostream>
#include <stdexcept>

using namespace std;

double getArea(double radius)
{
    if (radius < 0)
        throw invalid_argument("Radius cannot be negative");

    return radius * radius * 3.14159;
}

int main()
{
    // Prompt the user to enter radius
    cout << "Enter radius: ";
    double radius;
    cin >> radius;

    try
    {
        double result = getArea(radius);
        cout << "The area is " << result << endl;
    }
    catch (exception& ex)
    {
        cout << ex.what() << endl;
    }

    cout << "Execution continues ..." << endl;

    return 0;
}
```

Enter radius: 5 [Enter]
The area is 78.5397
Execution continues ...

Enter radius: -5 [Enter]
Radius cannot be negative
Execution continues ...

在示例输出中，程序提示用户输入半径，分别输入 5 和 -5。调用 getArea(-5)（第 22 行）会导致抛出 invalid_argument 异常（第 8 行）。该异常在第 25 行的 catch 块中捕获。请注意，catch 块的参数类型 exception 是 invalid_argument 的基类。因此，它可以捕获 invalid_argument 异常。

## 16.5 描述 C++ 异常类及其派生类。举例说明 bad_alloc 和 bad_cast 的使用。

## 16.6 分别使用输入 10、60 和 120，显示以下代码的输出。

```
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter a temperature: ";
    double temperature;
    cin >> temperature;

    try
    {
        cout << "Start of try block ..." << endl;

        if (temperature > 95)
            throw runtime_error("Exceptional temperature");

        cout << "End of try block ..." << endl;
    }
    catch (runtime_error& ex)
    {
        cout << ex.what() << endl;
        cout << "It is too hot" << endl;
    }

    cout << "Continue ..." << endl;

    return 0;
}
```

## 16.5 自定义异常类

你可以定义自定义异常类，以建模无法使用 C++ 标准异常类充分表示的异常。

C++ 提供了图 16.1 中列出的异常类。尽可能使用它们，而不是创建自己的异常类。但是，如果你遇到无法用标准异常类充分描述的问题，可以创建自己的异常类。这个类就像任何 C++ 类一样，但通常最好将其从 exception 或 exception 的派生类派生出来，以便利用异常类中的通用功能（例如 what() 函数）。

