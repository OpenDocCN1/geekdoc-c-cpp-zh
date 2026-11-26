

## 注意

> 为了保护你的代码免受异常影响，你要“处理”异常，从而使你的代码成为“异常安全”。

## 通过 try 和 catch 实现异常安全

try 和 catch 是 C++ 中实现异常安全时最重要的关键字。要使语句具有异常安全性，你将它们包含在 try 块中，并使用 catch 块来处理 try 块中出现的异常：

```
void SomeFunc()
{
    try
    {
        int* numPtr = new int;
        *numPtr = 999;
        delete numPtr;
    }
    catch(...) // ... catches all exceptions
    {
        cout << "Exception in SomeFunc()" << endl;
    }
}
```

### 使用 catch(...) 处理所有异常

在第 8 课“指针与引用详解”中，我提到过，new 的默认形式在成功时返回指向内存位置的有效指针，但在失败时会抛出异常。清单 28.1 演示了如何使用 new 使内存分配具有异常安全性，并处理计算机无法分配你请求的内存的情况。

#### 输入

##### 清单 28.1 使用 try 和 catch 确保内存分配的异常安全性

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "Enter number of integers you wish to reserve: ";
6:     try
7:     {
8:  int input = 0;
9:  cin >> input;
10:
11:  // Request memory space and then return it
12:  int* numArray = new int[input];
13:  delete[] numArray;
14: }
15:
16: catch (...) {
18:  cout << "Exception occurred. Got to end, sorry!" << endl;
19: }
20: return 0;
21: }
```

#### 输出

Enter number of integers you wish to reserve: -1
Exception occurred. Got to end, sorry!

#### 分析

在此示例中，我使用 -1 作为要保留的整数个数。这个输入很荒谬，但用户总是会做荒谬的事情。如果没有异常处理程序，程序会遇到非常糟糕的结局。但多亏了异常处理程序，你看到输出显示了一条得体的消息：Got to end, sorry！

清单 28.1 演示了 try 和 catch 块的用法。catch(...) 接受参数，就像函数一样，而 ... 表示此 catch 块接受各种异常。但是，在这种情况下，你可能希望专门隔离 std::bad_alloc 类型的异常，因为这些异常是在 new 失败时抛出的。捕获特定类型将帮助你特别处理那种问题；例如，你可以向用户显示一条消息，说明究竟出了什么问题。

### 捕获特定类型的异常

清单 28.1 中的异常是从 C++ 标准库抛出的。此类异常是已知类型，捕获特定类型的异常对你有好处，因为这意味着你可以确定异常的原因，进行更好的清理，或者至少向用户显示精确的消息，就像清单 28.2 所做的那样。

#### 输入

##### 清单 28.2 捕获 std::bad_alloc 类型的异常

```
0: #include <iostream>
1: #include <exception> // to catch exception bad_alloc
2: using namespace std;
3:
4: int main()
5: {
6:     cout << "Enter number of integers you wish to reserve: ";
7:     try
8:     {
9:         int input = 0;
10:         cin >> input;
11:
12:         // Request memory space and then return it
13:         int* numArray = new int[input];
14:         delete[] numArray;
15:     }
16:     catch (std::bad_alloc& exp)
17:     {
18:         cout << "Exception encountered: " << exp.what() << endl;
19:         cout << "Got to end, sorry!" << endl;
20:     }
21:     catch(...)
22:     {
23:         cout << "Exception encountered. Got to end, sorry!" << endl;
24:     }
25:     return 0;
26: }
```

#### 输出

Enter number of integers you wish to reserve: -1
Exception encountered: bad array new length
Got to end, sorry!

#### 分析

将清单 28.2 的输出与清单 28.1 的输出进行比较。清单 28.2 中的代码可以为应用程序突然结束提供更精确的原因：bad array new length。此清单有一个额外的 catch 块（是的，两个 catch 块）。其中一个捕获 catch(bad_alloc) 类型的异常，显示在第 16 至 20 行，该异常由 new 抛出。

## 提示

通常，你可以根据预期的异常和有帮助的代码块，按需插入任意数量的 catch() 块，一个接一个。

在清单 28.2 中，`catch(...)` 捕获其他 `catch` 语句未显式捕获的所有异常类型。

## 使用 throw 抛出特定类型的异常

在清单 28.2 中，当你捕获 `std::bad_alloc` 时，你实际上捕获了由 `new` 抛出的 `std::bad_alloc` 类对象。你可以抛出自己选择的异常。你只需要关键字 `throw`：

```
void DoSomething()
{
    if(something_unwanted)
        throw object;
}
```

让我们在清单 28.3 中学习 `throw` 在自定义异常中的用法，该异常用于除以两个数。

### 输入

#### 清单 28.3 尝试除以零时抛出自定义异常

```
0: #include<iostream>
1: using namespace std;
2:
3: double Divide(double dividend, double divisor)
4: {
5:     if(divisor == 0)
6:         throw "Dividing by 0 is a crime";
7:     return (dividend / divisor);
8: }
9:
10: int main()
11: {
12:     cout << "Enter dividend: ";
13:     double dividend = 0;
14:     cin >> dividend;
15:     cout << "Enter divisor: ";
16:     double divisor = 0;
17:     cin >> divisor;
18:
19:     try
20:     {
22: cout << "Result is: " << Divide(dividend, divisor);
23: }
24: catch(const char* exp)
25: {
26: cout << "Exception: " << exp << endl;
27: cout << "Sorry, can't continue!" << endl;
28: }
29:
30: return 0;
31: }
```

#### 输出

```
Enter dividend: 2021
Enter divisor: 0
Exception: Dividing by 0 is a crime
Sorry, can't continue!
```

#### 分析

此示例不仅演示了你可以捕获 `const char*` 类型的异常（如第 24 行所示），还演示了你捕获了在被调用函数 `Divide()` 中第 6 行抛出的异常。请注意，你并未将 `main()` 的全部内容包含在 `try {}` 中；你只包含了预期会抛出异常的部分。这通常是一种良好的做法，因为异常处理会降低代码的执行性能。

### 异常处理的工作原理

在清单 28.3 中，你在函数 `Divide()` 中抛出了 `char*` 类型的异常，该异常在调用函数 `main()` 的 `catch(char*)` 处理程序中被捕获。

在抛出异常的位置，使用 `throw` 时，编译器会插入动态查找，以查找能够处理该异常的兼容 `catch(Type)`。异常处理逻辑首先检查抛出异常的行是否位于 `try` 块内。如果是，它会寻找能够处理该类型异常的 `catch(Type)`。如果 `throw` 语句不在 `try` 块内，或者没有针对该异常类型的兼容 `catch()`，异常处理逻辑会在调用函数中查找。因此，异常处理逻辑会沿调用栈向上查找，一个接一个地调用函数，寻找合适的 `catch(Type)` 来处理异常。在栈展开过程的每个步骤中，该函数的局部变量都会被销毁，销毁顺序与构造顺序相反。这在清单 28.4 中得到演示。

#### 输入

##### 清单 28.4 异常发生时局部对象的销毁顺序

```
0: #include <iostream>
1: using namespace std;
2:
3: struct StructA
4: {
5:     StructA() { cout << "StructA constructor" << endl; }
6:     ~StructA() { cout << "StructA destructor" << endl; }
7: };
8:
9: struct StructB
10: {
11:     StructB() { cout << "StructB constructor" << endl; }
12:     ~StructB() { cout << "StructB destructor" << endl; }
13: };
14:
15: void FuncB() // throws
16: {
17:     cout << "In Func B" << endl;
18:     StructA objA;
19:     StructB objB;
20:     cout << "About to throw up!" << endl;
21:     throw "Throwing for the heck of it";
22: }
23:
24: void FuncA()
25: {
26:     try
27:     {
28:         cout << "In Func A" << endl;
29:         StructA objA;
30:         StructB objB;
31:         FuncB();
32:         cout << "FuncA: returning to caller" << endl;
33:     }
34:     catch(const char* exp)
35:     {
36:         cout << "FuncA: Caught exception: " << exp << endl;
37:         cout << "Handled it, will not throw to caller" << endl;
38:     } // throw; // uncomment this line to throw to main()
39: }
40:
41:
42: int main()
43: {
44:     cout << "main(): Started execution" << endl;
45:     try
46:     {
```

