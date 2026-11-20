

## 示例 14-9

```
// Handling bad_alloc exception thrown by the operator new.

#include <iostream>

using namespace std;

int main()
{
    int *list[100];                    //Line 1
    try                                //Line 2
    {
        for (int i = 0; i < 100; i++)  //Line 3
        {
            list[i] = new int[50000000]; //Line 4
            cout << "Line 4: Created list[" << i
                 << "] of 50000000 components."
                 << endl;             //Line 5
        }
    }
    catch (bad_alloc be)               //Line 6
    {
        cout << "Line 7: In the bad_alloc catch "
             << "block: " << be.what() << ". "
             << endl;                 //Line 7
    }

    return 0;                          //Line 8
}
```

## 示例运行：

```
Line 4: Created list[0] of 50000000 components.
Line 4: Created list[1] of 50000000 components.
Line 4: Created list[2] of 50000000 components.
Line 4: Created list[3] of 50000000 components.
Line 4: Created list[4] of 50000000 components.
Line 4: Created list[5] of 50000000 components.
Line 4: Created list[6] of 50000000 components.
Line 4: Created list[7] of 50000000 components.
Line 7: In the bad_alloc catch block: bad allocation.
```

前面的程序工作原理如下。第 1 行的语句将 list 声明为包含 100 个指针的数组。第 3 行中 for 循环体的设计目的是执行 100 次。在 for 循环的每次迭代中，第 4 行的语句使用运算符 new 分配一个包含 50000000 个 int 类型分量的数组。如示例运行所示，运算符 new 能够创建八个数组，每个数组包含 50000000 个分量。在第九次迭代中，运算符 new 无法创建该数组并抛出 bad_alloc 异常。该异常由第 6 行中的 catch 块捕获并处理。请注意，表达式 be.what() 返回字符串 bad allocation。（此外，be.what() 返回的字符串取决于 IDE。某些 IDE 可能会返回字符串 bad_alloc。）第 7 行的语句执行后，控制权退出 try/catch 块，第 8 行的语句终止程序。

## 创建您自己的异常类

每当您创建自己的类或编写程序时，异常都可能发生。如您所见，C++ 提供了许多异常类来处理这些情况。但是，它并未提供您可能需要的所有异常类。因此，C++ 使程序员能够创建自己的异常类，以处理 C++ 异常类未涵盖的异常以及他们自己的异常。本节描述如何创建您自己的异常类。

C++ 用于处理您定义的异常的机制与用于处理内置异常的机制相同。但是，您必须使用 throw 语句抛出自己的异常。

在 C++ 中，任何类都可以被视为异常类。因此，异常类仅仅是一个类。它不需要继承自类 exception。使一个类成为异常类的因素在于您如何使用它。

您定义的异常类可以非常简单，即它不包含任何成员。例如，以下代码可以被视为异常类：

```
class dummyExceptionClass
{
};
```

示例 14-10 中的程序使用用户定义的类（无成员）来抛出异常。

## 示例 14-10

```
// Using a user-defined exception class.

#include <iostream>

using namespace std;

class divByZero
{
};

int main()
{
    int dividend, divisor, quotient;    //Line 1
   try
   {
      cout << "Line 3: Enter the dividend: ";
      cin >> dividend;
      cout << endl;

      cout << "Line 6: Enter the divisor: ";
      cin >> divisor;
      cout << endl;

      if (divisor == 0)
         throw divByZero();

      quotient = dividend / divisor;
      cout << "Line 12: Quotient = " << quotient
         << endl;
   }
   catch (divByZero)
   {
      cout << "Line 14: Division by zero!"
         << endl;
   }

   return 0;
}
```

示例运行 1：在此示例运行中，用户输入被遮阴。

Line 3: 请输入被除数：34

Line 6: 请输入除数：5

Line 12: 商 = 6

示例运行 2：在此示例运行中，用户输入被遮阴。

Line 3: 请输入被除数：56

Line 6: 请输入除数：0

Line 14: 除以零！

前面的程序工作原理如下。如果用户为除数输入 0，第 10 行的语句会抛出类 divByZero 的一个匿名对象。类 divByZero 没有成员，因此我们无法对抛出的对象做任何实际操作。因此，在第 13 行的 catch 块中，我们仅指定数据类型名称而不指定参数名。第 14 行的语句输出适当的错误消息。

让我们再次考虑第 10 行中的语句 throw divByZero();。请注意，在此语句中，divByZero 是类名，表达式 divByZero() 创建该类的一个匿名对象，而 throw 语句抛出该对象。

示例 14-10 中设计和使用的异常类 `divByZero` 没有成员。接下来，我们将说明如何创建带有成员的异常类。

如果您希望在异常类中包含成员，通常应包含构造函数和函数 `what`。请考虑类 `divisionByZero` 的以下定义。

```
// User-defined exception class.

#include <iostream>
#include <string>

using namespace std;

class divisionByZero       //Line 1
{                          //Line 2
public:                    //Line 3
   divisionByZero()        //Line 4
   {                       //Line 5
      message = "Division by zero";   //Line 6
   }                       //Line 7

   divisionByZero(string str)  //Line 8
   {                       //Line 9
      message = str;       //Line 10
   }                       //Line 11

   string what()           //Line 12
   {                       //Line 13
      return message;      //Line 14
   }                       //Line 15

private:                   //Line 16
   string message;         //Line 17
};                         //Line 18
```

类 `divisionByZero` 的定义包含两个构造函数：默认构造函数和带参数的构造函数。默认构造函数将字符串 "Division by zero" 存储在对象中。带参数的构造函数允许用户创建自己的错误消息。函数 `what` 用于返回对象中存储的字符串。

> 在类 `divisionByZero` 的定义中，构造函数也可以写成：
> 
> divisionByZero() : message("Division by zero") {}
> divisionByZero(string str) : message(str) {}

示例 14-11 中的程序使用前面的类来抛出异常。

## 示例 14-11

```
// Using user-defined exception class divisionByZero with
// default error message.

#include <iostream>
#include "divisionByZero.h"

using namespace std;

int main()
{
   int dividend, divisor, quotient;   //Line 1
   try   //Line 2
   {
      cout << "Line 3: Enter the dividend: ";   //Line 3
      cin >> dividend;   //Line 4
      cout << endl;   //Line 5

      cout << "Line 6: Enter the divisor: ";   //Line 6
      cin >> divisor;   //Line 7
      cout << endl;   //Line 8

      if (divisor == 0)   //Line 9
         throw divisionByZero();   //Line 10

      quotient = dividend / divisor;   //Line 11
      cout << "Line 12: Quotient = " << quotient   //Line 12
           << endl;   //Line 12
   }
   catch (divisionByZero divByZeroObj)   //Line 13
   {
      cout << "Line 14: In the divisionByZero "   //Line 14
           << "catch block: "
           << divByZeroObj.what() << endl;
   }

   return 0;   //Line 15
}
```

示例运行 1：在此示例运行中，用户输入被遮阴。

Line 3: 请输入被除数：34

Line 6: 请输入除数：5

Line 12: 商 = 6

## 示例运行 2：在此示例运行中，用户输入被遮阴。

Line 3: 请输入被除数：56

Line 6: 请输入除数：0

Line 14: 在 divisionByZero catch 块中：除以零

在此程序中，如果用户为除数输入 0，第 10 行的语句会抛出类 divisionByZero 的一个对象（异常）。此抛出的异常由第 13 行中的 catch 块捕获并处理。catch 块中的参数 divByZeroObj 捕获抛出对象的值，然后使用函数 what 返回对象中存储的字符串。第 14 行的语句输出适当的错误消息。

示例 14-12 中的程序与示例 14-11 中的程序类似。在此，抛出的对象仍然是一个匿名对象，但错误消息由用户指定（参见第 10 行中的语句）。

## 示例 14-12

```
// Using user-defined exception class divisionByZero with a
// specific error message.

#include <iostream>
#include "divisionByZero.h"

using namespace std;

int main()
{
   int dividend, divisor, quotient;   //Line 1
   try   //Line 2
   {
      cout << "Line 3: Enter the dividend: ";   //Line 3
      cin >> dividend;   //Line 4
      cout << endl;   //Line 5

      cout << "Line 6: Enter the divisor: ";   //Line 6
      cin >> divisor;   //Line 7
      cout << endl;   //Line 8

      if (divisor == 0)
         throw divisionByZero("Found division by zero");   //Line 9

      quotient = dividend / divisor;   //Line 10
      cout << "Line 12: Quotient = " << quotient   //Line 11
           << endl;   //Line 12
   }

```

