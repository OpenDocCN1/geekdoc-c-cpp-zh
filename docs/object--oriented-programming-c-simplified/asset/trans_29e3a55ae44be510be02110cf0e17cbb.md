
输出：
Caught exception of demo1 class
Caught exception of demo2 class

![](img/c847567204fa5bd1eb37c1263c328704_673_0.png)

图 14.7. 程序 14.8 的输出屏幕

说明：在程序中，我们声明了两个空类 demo1 和 demo2。当 i=1 时抛出 demo1 对象，当 i=2 时抛出 demo2 对象。为了捕获不同类的对象，编写了两个 catch 块。注意，两个 catch 块都必须写在 for 循环内部。

```cpp
/* PROG 14.9 EXCEPTION HANDLING WITH INHERITANCE */

#include <iostream.h>
class demo1
{
};
class demo2 : public demo1
{
};
void main( )
{
for(int i=1;i<=2;i++)
{
try
{
if(i==1)
throw demo1();
else if(i==2)
throw demo2();
}
catch(demo1 d1)
{
cout<<"Caught exception of demo1 class \n";
}
catch(demo2 d2)
{
    cout << "Caught exception of demo2 class \n";
}
}
}
```

输出：
Caught exception of demo1 class
Caught exception of demo1 class

![](img/c847567204fa5bd1eb37c1263c328704_674_0.png)

图 14.8. 程序 14.9 的输出屏幕

说明：该程序与前一个程序类似，但这里我们将 demo2 设为 demo1 的派生类。注意，demo1 的 catch 块写在前面。由于 demo1 是 demo2 的基类，抛出的 demo2 类对象将由第一个 catch 块处理。这就是输出的原因。

```cpp
/* PROG 14.10 EXCEPTION HANDLING IN CONSTRUCTOR VER 1 */
#include <iostream.h>
class demo
{
int num;
public :
demo( )
{
try
{
throw 25;
}
catch(int E)
{
cout << "Exception caught \n";
num = E;
}
}
void show()
{
cout << "num=" << num << endl;
}
};
void main()
{
demo d;
d.show();
}
```

输出：
Exception caught
num=25

![](img/c847567204fa5bd1eb37c1263c328704_675_0.png)

图 14.9. 程序 14.10 的输出屏幕

说明：虽然我们不能从构造函数返回任何值，但借助 try-catch 块可以实现。该程序简单演示了如何做到这一点。在构造函数中，我们抛出一个 int 常量 25，它被 catch 块捕获。抛出的值 25 被赋给数据成员 num。该值由 show 函数显示。

```cpp
/*PROG 14.11 EXCEPTION HANDLING IN CONSTRUCTOR VER 2 */
#include <iostream.h>
class demo
{
public :
demo()
{
try
{
throw "hello from constructor";
}
catch(char* E)
{
cout << "Exception caught" << endl;
cout << E << endl;
}
};
void main()
{
    demo d;
}
```

输出：
Exception caught
hello from constructor

![](img/c847567204fa5bd1eb37c1263c328704_676_0.png)

图 14.10. 程序 14.11 的输出屏幕

说明：这里，我们从构造函数中抛出了一个字符串对象。同一个对象被 catch 块捕获。

```cpp
/*PROG 14.12 EXCEPTION HANDLING IN CONSTRUCTOR VER 3 */
#include <iostream.h>
class demo
{
    int num;
public :
    demo(int x)
    {
        try
        {
            if(x == 0)
            throw("Zero not allowed");
            num = x;
            show ( );
        }
        catch(char* exp)
        {
            cout << "Exception caught" << endl;
            cout << exp << endl;
        }
    }

    void show( )
    {
        cout << "Num = " << num << endl;
    }

};

void main( )
{
    int n;
    cout << "Enter a number" << endl;
    cin >> n;
    demo d(n);
}
```

输出：
（第一次运行）
Enter a number
35
Num = 35
（第二次运行）
Enter a number
0
Exception caught
Zero not allowed

![](img/c847567204fa5bd1eb37c1263c328704_677_0.png)

图 14.11. 程序 14.12 的输出屏幕

说明：在给数据成员 num 赋值之前，会检查值是否等于 0。如果不等于，则将其赋给 num 并通过调用 show 函数显示。如果值为 0，则抛出异常 "Zero not allowed"。

```cpp
/*PROG 14.13 RE-THROWING AN EXCEPTION VER 1 */
#include <iostream.h>
void main( )
{
    try
    {
        try
        {
            throw 20;
        }
        catch(int)
        {
            cout << "Caught an exception inner catch\n";
            throw;
        }
    }
    catch(int x)
    {
        cout << "caught an int exception x=" << x << endl;
    }
}
```

输出：
Caught an exception inner catch
caught an int exception x=20

![](img/c847567204fa5bd1eb37c1263c328704_678_0.png)

图 14.12. 程序 14.13 的输出屏幕

说明：当抛出异常时，它被内层 catch 块捕获。接下来几行中的 throw 语句导致异常被重新抛出，异常被传递给外层 catch 块并执行。

```cpp
/*PROG 14.14 RE-THROWING AN EXCEPTION VER 2 */
#include <iostream.h>
#include <math.h>
void main( )
{
  void check(int x);
  int x;
  cout << "Enter a +ve number \n";
  cin >> x;
  try
  {
    check(x);
  }
  catch(char* s)
  {
    cout << "Exception thrown in main \n";
    cout << s << endl;
  }
  cout << "Terminating main \n";
}
void check(int x)
{
  char* str = "cannot take square root of -ve numbers \n";
  try
  {
    if(x<0)
      throw str;
    else
      cout << "square root is " << sqrt(x) << endl;
  }
  catch(char*)
  {
    cout << "Caught exception in function\n";
    cout << "Rethrowing \n";
    throw;
  }
}
```

输出：
（第一次运行）
Enter a +ve number
25
square root is 5
Terminating main
（第二次运行）
Enter a +ve number
-25
Caught exception in function
Rethrowing
Exception thrown in main
cannot take square root of -ve numbers
Terminating main

![](img/c847567204fa5bd1eb37c1263c328704_680_0.png)

图 14.13. 第一次运行的输出屏幕

![](img/c847567204fa5bd1eb37c1263c328704_680_1.png)

图 14.14. 第二次运行的输出屏幕

说明：在程序中，try 块内调用函数 check。在 check 函数内部，还有一个 try-catch 块。当向 check 函数的 try 块传递负数时，在 catch 块中抛出异常。这个抛出的异常由 check 外部的 catch 块处理。处理异常后，使用 throw 关键字重新抛出。这个重新抛出的异常由 main 中的 catch 块处理。

## 14.6 捕获所有异常

单个 catch 块可用于捕获所有不同类型的异常。在事先不知道 try 块可能抛出哪种特定类型异常的情况下，这是必要的。在这些情况下，我们可以编写如下所示的通用 catch 块：

```cpp
catch(...)
{
    Statements for handling exceptions;
}
```

请注意，catch 块的参数只有三个点。我们展示了这个通用 catch 块的使用示例。

```cpp
/*PROG 14.15 CATCHING ALL TYPES OF EXCEPTION WITH A SINGLE CATCH BLOCK
VER 1 */

#include <iostream.h>
void main( )
{
    int num = 10;
    for(num=10;num<=30;num+=10)
    {
        try
        {
            if(num == 20)
            throw("Good");
            else if(num < 20)
            throw num;
            else if(num > 20)
            throw 2.25f;
        }
        catch(...)
        {
            cout << "Caught an Exception \n";
        }
        cout << "Outside try catch block\n";
    }
}
```

输出：
Caught an Exception
Outside try catch block
Caught an Exception
Outside try catch block
Caught an Exception
Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_682_0.png)

图 14.15. 程序 14.15 的输出屏幕

说明：由于我们有 catch (...) 块，抛出的任何类型的异常都将被它捕获。for 循环的每次迭代中，都会抛出不同类型的异常，这些异常都被 catch (...) 块捕获。

```cpp
/*PROG 14.16 CATCHING ALL TYPES OF EXCEPTION WITH A SINGLE CATCH BLOCK
VER 2 */
#include <iostream.h>
class demo1
{
};
class demo2
{
};
class demo3
{
};
void main( )
{
    int num =10;
    for(num =10;num<=30;num+=10)
    {
        try
        {
            if(num == 20)
                throw new demo1();
            else if(num <20)
                throw new demo2();
            else if(num >20)
                throw new demo3();
        }
        catch(...)
        {
            cout << "Caught an Exception" << endl;
        }
        cout << "Outside try catch block" << endl;
    }
}
```

- 输出：
- Caught an Exception
- Outside try catch block
- Caught an Exception
- Outside try catch block
- Caught an Exception
- Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_683_0.png)

图 14.16. 程序 14.16 的输出屏幕

说明：catch (...) 块可以捕获用户定义类类型抛出的异常。在循环的 3 次迭代中，抛出了 demo1、demo2 和 demo3 类型的 3 个异常，这些异常都被 catch (...) 块捕获。

## 14.7 为函数指定异常

我们可以将要抛出的异常类型作为列表传递给 throw 来指定函数的异常。这样，我们可以限制函数只抛出列表中指定的异常，而不抛出其他任何类型的异常。编写指定要抛出异常的函数的一般语法如下：

```cpp
return type function-name(function parameters)
throw (data-types)
{
    function definition;
}
```
