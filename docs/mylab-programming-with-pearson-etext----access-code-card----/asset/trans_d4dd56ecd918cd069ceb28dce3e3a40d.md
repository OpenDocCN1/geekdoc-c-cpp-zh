

```cpp
// throw, catch and rethrow exception
void throwException()
{
   // throw exception and catch it immediately
   try
   {
      cout << " Function throwException throws an exception\n";
      throw exception(); // generate exception
   } // end try
   catch ( exception & ) // handle exception
   {
      cout << " Exception handled in function throwException"
         << "\n Function throwException rethrows exception";
      throw; // rethrow exception for further processing
   } // end catch

   cout << "This also should not print\n";
} // end function throwException

int main()
{
   // throw exception
   try
   {
      cout << "\nmain invokes function throwException\n";
      throwException();
      cout << "This should not print\n";
   } // end try
   catch ( exception & ) // handle exception
   {
      cout << "\n\nException handled in main\n";
   } // end catch

   cout << "Program control continues after catch in main\n";
} // end main
```

```
main invokes function throwException
Function throwException throws an exception
Exception handled in function throwException
Function throwException rethrows exception

Exception handled in main
Program control continues after catch in main
```

图 17.3 | 重新抛出异常。（第 2 部分，共 2 部分）。

## 17.4 栈展开

当在特定作用域中抛出异常但未捕获时，函数调用栈会被“展开”，并尝试在下一个外层 try...catch 块中捕获异常。展开函数调用栈意味着未捕获异常的函数终止，该函数中已完成初始化的所有局部变量被销毁，控制权返回到最初调用该函数的语句。如果 try 块包围该语句，则尝试捕获异常。如果 try 块不包围该语句，则再次发生栈展开。如果没有任何 catch 处理程序捕获此异常，程序将终止。图 17.4 的程序演示了栈展开。

```cpp
1 // Fig. 17.4: fig17_04.cpp
2 // Demonstrating stack unwinding.
3 #include <iostream>
4 #include <stdexcept>
5 using namespace std;
6
7 // function3 throws runtime error
8 void function3()
9 {
10 cout << "In function 3" << endl;
11
12 // no try block, stack unwinding occurs, return control to function2
13 throw runtime_error( "runtime_error in function3" ); // no print
14 // } // end function3
15
16 // function2 invokes function3
17 void function2()
18 {
19 cout << "function3 is called inside function2" << endl;
20 function3(); // stack unwinding occurs, return control to function1
21 // } // end function2
22
23 // function1 invokes function2
24 void function1()
25 {
26 cout << "function2 is called inside function1" << endl;
27 function2(); // stack unwinding occurs, return control to main
28 // } // end function1
29
30 // demonstrate stack unwinding
31 int main()
32 {
33 // invoke function1
34 try
35 {
36 cout << "function1 is called inside main" << endl;
37 function1(); // call function1 which throws runtime_error
38 } // end try
39 catch ( runtime_error & error ) // handle runtime error
40 {
41 cout << "Exception occurred: " << error.what() << endl;
42 cout << "Exception handled in main" << endl;
43 } // end catch
44 // } // end main
```

```
function1 is called inside main
function2 is called inside function1
function3 is called inside function2
In function 3
Exception occurred: runtime_error in function3
Exception handled in main
```

图 17.4 | 栈展开。（第 2 部分，共 2 部分）。

在 main 中，try 块（第 34–38 行）调用 function1（第 24–28 行）。接着，function1 调用 function2（第 17–21 行），而 function2 又调用 function3（第 8–14 行）。function3 的第 13 行抛出一个 runtime_error 对象。然而，由于没有 try 块包围第 13 行的 throw 语句，发生栈展开——function3 在第 13 行终止，然后将控制权返回到 function2 中调用 function3 的语句（即第 20 行）。由于没有 try 块包围第 20 行，再次发生栈展开——function2 在第 20 行终止，并将控制权返回到 function1 中调用 function2 的语句（即第 27 行）。由于没有 try 块包围第 27 行，再次发生栈展开——function1 在第 27 行终止，并将控制权返回到 main 中调用 function1 的语句（即第 37 行）。第 34–38 行的 try 块包围该语句，因此此 try 块之后的第一个匹配的 catch 处理程序（第 39–43 行）捕获并处理异常。第 41 行使用函数 what 显示异常消息。

## 17.5 何时使用异常处理

异常处理旨在处理同步错误，这些错误在语句执行时发生，例如数组下标越界、算术溢出（即超出可表示值范围的值）、除以零、无效函数参数以及内存分配失败（由于内存不足）。异常处理并非用于处理与异步事件相关的错误（例如磁盘 I/O 完成、网络消息到达、鼠标单击和按键），这些事件与程序的控制流并行且独立发生。

> **软件工程观察 17.4**
> 异常处理提供了一种统一的技术来处理问题。这有助于大型项目的程序员理解彼此的错误处理代码。

> **软件工程观察 17.5**
> 异常处理使预定义软件组件能够将问题传达给特定于应用程序的组件，然后这些组件可以以特定于应用程序的方式处理问题。

异常处理对于处理程序与软件元素（如成员函数、构造函数、析构函数和类）交互时出现的问题也很有用。此类软件元素通常在出现问题时使用异常来通知程序。这使您能够为每个应用程序实现自定义错误处理。

> **软件工程观察 17.6**
> 具有常见错误条件的函数应返回 nullptr、0 或其他适当值（例如 bool），而不是抛出异常。调用此类函数的程序可以检查返回值以确定函数调用是否成功。

复杂应用程序通常由预定义软件组件和使用预定义组件的特定于应用程序的组件组成。当预定义组件遇到问题时，该组件需要一种机制将问题传达给特定于应用程序的组件——预定义组件无法预先知道每个应用程序如何处理发生的问题。

## C++11：声明不抛出异常的函数

从 C++11 开始，如果函数不抛出任何异常且不调用任何抛出异常的函数，则应明确声明该函数不抛出异常。这向客户端代码程序员表明，无需将对该函数的调用放在 try 块中。只需在原型和定义中将关键字 noexcept 添加到函数参数列表的右侧。对于 const 成员函数，请在 const 之后放置 noexcept。如果声明为 noexcept 的函数调用另一个抛出异常或执行 throw 语句的函数，程序将终止。我们将在第 24 章详细介绍 noexcept。

## 17.6 构造函数、析构函数和异常处理

首先，让我们讨论一个我们提到过但尚未圆满解决的问题：当在构造函数中检测到错误时会发生什么？例如，当对象的构造函数收到无效数据时，应该如何响应？因为构造函数无法返回值来指示错误，我们必须选择一种替代方法来指示对象未被正确构造。一种方案是返回构造不当的对象，并希望使用它的人会进行适当测试以确定其处于不一致状态。另一种方案是在构造函数之外设置某个变量。首选的替代方案是要求构造函数抛出包含错误信息的异常，从而为程序处理失败提供机会。

在构造函数抛出异常之前，会为作为正在构造的对象一部分且其构造函数已运行完成的任何成员对象调用析构函数。在异常被捕获之前，会为在 try 块中构造的每个自动对象调用析构函数。栈展开保证在异常处理程序开始执行时已完成。如果因栈展开而调用的析构函数抛出异常，程序将终止。这已与各种安全攻击相关联。

> **错误预防提示 17.4**
> 析构函数应捕获异常以防止程序终止。

> **错误预防提示 17.5**
> 不要从具有静态存储期的对象的构造函数中抛出异常。此类异常无法被捕获。

