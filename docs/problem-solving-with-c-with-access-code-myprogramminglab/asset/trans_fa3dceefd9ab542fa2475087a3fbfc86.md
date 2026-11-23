

## catch-Block 参数

捕获块参数是 catch 块标题中的一个标识符，用作可能抛出的异常（一个值）的占位符。当在前面的 try 块中抛出（合适的）值时，该值会代入到捕获块参数中。你可以为捕获块参数使用任何合法的（非保留字）标识符。

## EXAMPLE

```
catch(int e)
{
    cout << e << " donuts, and No Milk!\n"
         << "Go buy some milk.\n";
}
```

e 是捕获块参数。

输入一个非正数时，try 块停止并执行 catch 块。目前，我们假设每个 try 块后面都跟有一个合适的 catch 块。我们稍后将讨论当没有合适的 catch 块时会发生什么。

接下来，我们总结当 try 块中未抛出异常时会发生什么。如果在 try 块中未抛出异常（无值），则在 try 块完成后，程序执行继续执行 catch 块后面的代码。换句话说，如果未抛出异常，则 catch 块会被忽略。程序执行时大多数情况下 throw 语句不会被执行，因此在大多数情况下，try 块中的代码会运行完成，而 catch 块中的代码会被完全忽略。

## try-throw-catch

这是抛出和捕获异常的基本机制。throw 语句抛出异常（一个值）。catch 块捕获异常（该值）。当抛出异常时，try 块结束，然后执行 catch 块中的代码。catch 块完成后，将执行 catch 块(s) 后面的代码（前提是 catch 块未结束程序或执行其他特殊操作）。

如果在 try 块中未抛出异常，则在 try 块完成后，程序执行继续执行 catch 块(s) 后面的代码。（换句话说，如果未抛出异常，则 catch 块(s) 会被忽略。）

## SYNTAX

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

## EXAMPLE

参见显示 16.2。

## SELF-TEST EXERCISES

- 1. 以下代码会产生什么输出？

  ```cpp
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
  cout << "After catch block." << endl;
  ```

- 2. 如果对自测练习 1 中的代码做出以下更改，输出会是什么？将行

  ```
  int wait_time = 46;
  ```

  改为

  ```
  int wait_time = 12;
  ```

- 3. 在自测练习 1 给出的代码中，throw 语句是什么？

- 4. 执行 throw 语句时会发生什么？这是一个一般性问题。请说明一般情况下会发生什么，而不仅仅是自测问题 1 或其他示例代码中发生的情况。

- 5. 在自测练习 1 给出的代码中，try 块是什么？

- 6. 在自测练习 1 给出的代码中，catch 块是什么？

- 7. 在自测练习 1 给出的代码中，捕获块参数是什么？

## 定义你自己的异常类

throw 语句可以抛出任何类型的值。常见的做法是定义一个类，其对象可以携带你希望抛给 catch 块的精确类型的信息。定义专用异常类的更重要原因是，你可以为每种可能的异常情况提供不同的类型来标识。

异常类只是一个类。使其成为异常类的是它的使用方式。尽管如此，在选择异常类的名称和其他细节时仍应谨慎。显示 16.3 包含一个带有程序员定义的异常类的程序示例。这只是一个玩具程序，用于说明异常处理的一些 C++ 细节。对于如此简单的任务，它使用了过多的机制，但除此之外，它是一个清晰的示例，展示了一些 C++ 细节。

请注意以下重现的 throw 语句：

```
throw Nomilk(donuts);
```

Nomilk(donuts) 部分是 Nomilk 类的构造函数调用。该构造函数接受一个 int 参数（在此例中为 donuts）并创建 Nomilk 类的一个对象。然后“抛出”该对象。

## 多个抛出和捕获

try 块可能抛出任意数量的异常值，且它们可以是不同类型。在 try 块的任何一次执行中，只会抛出一个异常（因为抛出的异常会结束 try 块的执行），但在 try 块的不同执行次数中，可以抛出不同类型的异常值。每个 catch 块只能捕获一种类型的值，但你可以通过在 try 块后放置多个 catch 块来捕获不同类型的异常值。例如，显示 16.4 中的程序在其 try 块后有两个 catch 块。

请注意，DivideByZero 的 catch 块中没有参数。如果不需要参数，可以直接列出类型而不带参数。

## 显示 16.3 定义你自己的异常类

```
1 #include <iostream>
2 using namespace std;
3
4 class Nomilk
5 {
6 public:
7     Nomilk();
8     Nomilk(int how_many);
9     int get_donuts();
10 private:
11     int count;
12 };
13
14 int main()
15 {
16     int donuts, milk;
17     double dpg;
18
19     try
20     {
21         cout << "Enter number of donuts:\n";
22         cin >> donuts;
23         cout << "Enter number of glasses of milk:\n";
24         cin >> milk;
25
26         if (milk == 0)
27             throw Nomilk(donuts);
28
29         dpg = donuts / static_cast<double>(milk);
30         cout << donuts << " donuts.\n";
31         cout << " glasses of milk.\n";
32         cout << "You have " << dpg
33         << " donuts for each glass of milk.\n";
34     }
35     catch(Nomilk e)
36     {
37         cout << e.get_donuts() << " donuts, and No Milk!\n"
38         << "Go buy some milk.\n";
39     }
40
41     cout << "End of program.";
42     return 0;
43 }
44
45 Nomilk::Nomilk()
46 {
47 }
48
49 Nomilk::Nomilk(int how_many) : count(how_many)
50 {
51 }
52
53 int Nomilk::get_donuts()
54 {
55     return count;
56 }
```

这只是一个用于学习 C++ 语法的玩具示例。不要将其作为异常处理良好典型用法的示例。

示例对话与显示 16.2 中的相同。

## 显示 16.4 捕获多个异常（第 1 部分，共 2 部分）

```
1 #include <iostream>		Although not done here, exception classes can
2 #include <string>		have their own interface and implementation
3 using namespace std;		Files and can be put in a namespace.
4					This is another toy example.
5 class NegativeNumber
6 {
7 public:
8 NegativeNumber();
9 NegativeNumber(string take_me_to_your_catch_block);
10 string getMessage();
11 private:
12 string message;
13 };
14
15 class DivideByZero
16 {};
17
18 int main()
19 {
20 int jem_hadar, klingons;
21 double portion;
22
23 try
24 {
25 cout << "Enter number of Jem'Hadar warriors:\n";
26 cin >> jem_hadar;
27 if (jem_hadar < 0)
28 throw NegativeNumber("JemHadar");
29
30 cout << "How many Klingon warriors do you have?\n";
31 cin >> klingons;
32 if (klingons < 0)
33 throw NegativeNumber("Klingons");
34 if (klingons != 0)
35 portion = jem_hadar/static_cast<double>(klingons);
36 else
37 throw DivideByZero();
38 cout << "Each Klingon must fight "
39     << portion << " Jem'Hadar.\n";
40 }
41 catch(NegativeNumber e)
42 {
43 cout << "Cannot have a negative number of "
44     << e.get_message() << endl;
45 }
```

