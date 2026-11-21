

## catch 块参数

catch 块参数是 catch 块标题中的一个标识符，用作可能被抛出的异常（一个值）的占位符。当在前面的 try 块中抛出（合适的）值时，该值将代入 catch 块参数。你可以为 catch 块参数使用任何合法（非保留字）标识符。

## 示例

```
catch(int e)
{
    cout << e << " donuts, and No Milk!\n"
         << "Go buy some milk.\n";
}
```

e 是 catch 块参数。

输入非正数时，try 块停止并执行 catch 块。目前，我们假设每个 try 块后面都跟着一个合适的 catch 块。我们稍后将讨论当没有合适的 catch 块时会发生什么。

接下来，我们总结当 try 块中未抛出异常时会发生什么。如果在 try 块中未抛出异常（未抛出值），则在 try 块完成后，程序执行继续执行 catch 块后面的代码。换句话说，如果未抛出异常，则 catch 块将被忽略。在程序执行的大多数时间里，throw 语句不会被执行，因此在大多数情况下，try 块中的代码将运行完成，catch 块中的代码将被完全忽略。

## try-throw-catch

这是抛出和捕获异常的基本机制。throw 语句抛出异常（一个值）。catch 块捕获异常（该值）。当抛出异常时，try 块结束，然后执行 catch 块中的代码。catch 块完成后，将执行 catch 块（们）后面的代码（前提是 catch 块没有结束程序或执行其他特殊操作）。

如果在 try 块中未抛出异常，则在 try 块完成后，程序执行继续执行 catch 块（们）后面的代码。（换句话说，如果未抛出异常，则 catch 块（们）将被忽略。）

## 语法

```
try
{
    Some_Statements
    < Either some code with a throw statement or a
    function invocation that might throw an
    exception>
    Some_More_Statements
}
catch(Type_Name e)
{
    < Code to be performed if a value of the
    catch-block parameter type is thrown in the
    try block>
}
```

## 示例

参见显示 16.2。

## 自测练习

- 1. 以下代码会产生什么输出？

  ```
  int wait_time = 46;
  try
  {
      cout << "Try block entered.\n";
      if (wait_time > 30)
          throw wait_time;
      cout << "Leaving try block.\n";
  }
  catch(int thrown_value)
  {
      cout << "Exception thrown with\n"
           << "wait_time equal to " << thrown_value << endl;
  }
  cout << "After catch block. " << endl;
  ```

- 2. 如果对自测练习 1 中的代码做出以下更改，输出会是什么？将行

  int wait_time = 46;

  为

  int wait_time = 12;

- 3. 在自测练习 1 给出的代码中，throw 语句是什么？

- 4. 执行 throw 语句时会发生什么？这是一个一般性问题。请说明一般情况下会发生什么，而不仅仅是自测问题 1 或其他示例代码中发生的情况。

- 5. 在自测练习 1 给出的代码中，try 块是什么？

- 6. 在自测练习 1 给出的代码中，catch 块是什么？

- 7. 在自测练习 1 给出的代码中，catch 块参数是什么？

## 定义你自己的异常类

throw 语句可以抛出任何类型的值。常见的做法是定义一个类，其对象可以携带你希望抛给 catch 块的精确类型的信息。定义专用异常类的更重要原因是，你可以为每种可能的异常情况提供不同的类型来进行标识。

异常类只是一个类。使其成为异常类的是它的使用方式。不过，在选择异常类的名称和其他细节时仍需谨慎。显示 16.3 包含一个带有程序员定义的异常类的程序示例。这只是一个玩具程序，用于说明异常处理的一些 C++ 细节。对于这样一个简单任务，它使用了过多的机制，但它是一个清晰的 C++ 细节示例。

注意下面重现的 throw 语句：

```
throw NoMilk(donuts);
```

部分 NoMilk(donuts) 是类 NoMilk 的构造函数调用。构造函数接受一个 int 参数（在此例中为 donuts）并创建类 NoMilk 的一个对象。然后“抛出”该对象。

## 多个抛出和捕获

try 块可能抛出任意数量的异常值，且它们可以是不同类型。在 try 块的任何一次执行中，只会抛出一个异常（因为抛出的异常会结束 try 块的执行），但在 try 块的不同执行次数中，可以抛出不同类型的异常值。每个 catch 块只能捕获一种类型的值，但你可以通过在 try 块后放置多个 catch 块来捕获不同类型的异常值。例如，显示 16.4 中的程序在其 try 块后有两个 catch 块。

请注意，DivideByZero 的 catch 块中没有参数。如果不需要参数，可以只列出类型而不带参数。

## 显示 16.3 定义你自己的异常类

```
#include <iostream>
using namespace std;
class NoMilk
{
public:
    NoMilk();
    NoMilk(int how_many);
    int get_donuts();
private:
    int count;
};
int main()
{
    int donuts, milk;
    double dpg;
    try
    {
        cout << "Enter number of donuts:\n";
        cin >> donuts;
        cout << "Enter number of glasses of milk:\n";
        cin >> milk;
        if (milk < 0)
            throw NoMilk(donuts);
        dpg = donuts/static_cast<double>(milk);
        cout << "donuts = " << donuts << "\n"
             << "milk = " << milk << "\n"
             << "You have " << dpg
             << "donuts for each glass of milk.\n";
    }
    catch(NoMilk e)
    {
        cout << e.get_donuts() << " donuts, and No Milk!\n"
             << "Go buy some milk.\n";
    }
    cout << "End of program.";
    return 0;
}
NoMilk::NoMilk()
{}
NoMilk::NoMilk(int how_many) : count(how_many)
{}
int NoMilk::get_donuts()
{
    return count;
}
```

这只是一个学习 C++ 语法的玩具示例。不要将其视为异常处理良好典型用法的示例。

示例对话与显示 16.2 中的相同。

## 显示 16.4 捕获多个异常

虽然此处未这样做，但异常类可以有自己的接口和实现文件，并可以放在命名空间中。这是另一个玩具示例。

```
1 #include <iostream>
2 #include <string>
3 using namespace std;
4
5 class NegativeNumber
6 {
7 public:
8 NegativeNumber();
9 NegativeNumber(string take_me_to_your_catch_block);
10 string get_message();
11 private:
12 string message;
13 };
14
15 class DivideByZero
16 {
17 };
18
19 int main()
20 {
21 int jem_hadar, klingons;
22 double portion;
23
24 try
25 {
26 cout << "Enter number of Jem'Hadar warriors:\n";
27 cin >> jem_hadar;
28 if (jem_hadar < 0)
29 throw NegativeNumber("JemHadar");
30
31 cout << "How many Klingon warriors do you have?\n";
32 cin >> klingons;
33 if (klingons < 0)
34 throw NegativeNumber("Klingons");
35
36 if (klingons != 0)
37 portion = jem_hadar/static_cast<double>(klingons);
38 else
39 throw DivideByZero();
40 cout << "Each Klingon must fight "
41 << portion << " Jem'Hadar.\n";
42 }
43 catch(NegativeNumber e)
44 {
45 cout << "Cannot have a negative number of "
<< e.get_message() << endl;
}
46 catch (DivideByZero)
47 {
48 cout << "Send for help.\n";
49 }
50
51 cout << "End of program.\n";
52 return 0;
53 }
54
55
56 NegativeNumber::NegativeNumber()
57 {}
58
59 NegativeNumber::NegativeNumber(string take_me_to_your_catch_block)
60 : message(take_me_to_your_catch_block)
61 {}
62
63 string NegativeNumber::get_message()
64 {
65 return message;
66 }
```

## 示例对话 1

```
Enter number of JemHadar warriors:
1000
How many Klingon warriors do you have?
500
Each Klingon must fight 2.0 JemHadar.
End of program
```

## 示例对话 2

```
Enter number of JemHadar warriors:
-10
Cannot have a negative number of JemHadar
End of program.
```

## 示例对话 3

```
Enter number of JemHadar warriors:
1000
How many Klingon warriors do you have?
0
Send for help.
End of program.
```

