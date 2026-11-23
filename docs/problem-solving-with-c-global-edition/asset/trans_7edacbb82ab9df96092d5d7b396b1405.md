

## DISPLAY 16.5 在函数内抛出异常（第 1 部分，共 2 部分）

```
1 #include <iostream>
2 #include <cstdlib>
3 using namespace std;
4
5 class DivideByZero
6 {
7 };
8
9 double safe_divide(int top, int bottom) throw (DivideByZero);
10
11 int main()
12 {
13    int numerator;
14    int denominator;
15    double quotient;
16    cout << "Enter numerator:\n";
17    cin >> numerator;
18    cout << "Enter denominator:\n";
19    cin >> denominator;
20
21    try
22    {
23       quotient = safe_divide(numerator, denominator);
24    }
25    catch(DivideByZero)
26    {
27       cout << "Error: Division by zero!\n"
28            << "Program aborting.\n";
29       exit(0);
30    }
31
32    cout << numerator << " / " << denominator
33         << " = " << quotient << endl;
34
35    cout << "End of program.\n";
36    return 0;
37 }
38
39 double safe_divide(int top, int bottom) throw (DivideByZero)
40 {
41    if (bottom == 0)
42       throw DivideByZero();
43    return top/static_cast<double>(bottom);
44 }
```

## DISPLAY 16.5 在函数内抛出异常（第 2 部分，共 2 部分）

### 示例对话 1

```
Enter numerator:
5
Enter denominator:
10
5/10 = 0.5
End of Program.
```

### 示例对话 2

```
Enter numerator:
5
Enter denominator:
0
Error: Division by zero!
Program aborting.
```

该语句在 `try` 块中不可见。然而，从程序执行的角度来看，它位于 `try` 块中，因为它位于函数 `safe_divide` 的定义中，并且 `try` 块中有一个对 `safe_divide` 的调用。

### 异常规范

如果函数不捕获异常，它至少应警告程序员，对该函数的任何调用都可能抛出异常。如果函数定义中存在可能抛出但不捕获的异常，则应在异常规范中列出这些异常类型，如 Display 16.5 中的以下函数声明所示：

```
double safe_divide(int top, int bottom) throw (DivideByZero);
```

如 Display 16.5 所示，异常规范应同时出现在函数声明和函数定义中。如果函数有多个函数声明，则所有函数声明必须具有相同的异常规范。函数的异常规范有时也称为抛出列表。

如果函数定义中可能抛出多个异常，则异常类型之间用逗号分隔，如下所示：

```
void some_function( ) throw (DivideByZero, OtherException);
```

异常规范中列出的所有异常类型都按正常方式处理。当我们说异常按正常方式处理时，是指它按本小节之前描述的方式处理。特别是，你可以将函数调用放在 try 块中，后跟一个捕获该类型调用的 catch 块，如果函数抛出异常（且未在函数内捕获），则 try 块后面的 catch 块将捕获该异常。如果根本没有异常规范（没有抛出列表）（甚至没有空的），则相当于在异常规范中列出了所有可能的异常类型；也就是说，抛出的任何异常都按正常方式处理。

当函数中抛出异常但未在异常规范中列出（且未在函数内捕获）时会发生什么？在这种情况下，程序将结束。特别是，请注意，如果函数中抛出异常但未在异常规范中列出（且未在函数内捕获），则它不会被任何 catch 块捕获，而是你的程序将结束。请记住，如果根本没有规范列表，甚至没有空列表，则相当于在规范列表中列出了所有异常，因此抛出异常不会以本段描述的方式结束程序。

请记住，异常规范用于那些“超出”函数范围的异常。如果它们没有超出函数范围，则不应列在异常规范中。如果它们超出了函数范围，则无论它们来自何处，都应列在异常规范中。如果在函数定义内的 try 块中抛出异常，并在函数定义内的 catch 块中捕获，则其类型无需列在异常规范中。如果函数定义包含对另一个函数的调用，而该其他函数可能抛出未捕获的异常，则应将该异常类型放在异常规范中。

要表示函数不应抛出函数内未捕获的任何异常，请使用空异常规范，如下所示：

```
void some_function( ) throw( );
```

总结如下：

```
void some_function( ) throw (DivideByZero, OtherException);
//Exceptions of type DivideByZero or OtherException are
//treated normally. All other exceptions end the program
//if not caught in the function body.

void some_function( ) throw( );
//Empty exception list; all exceptions end the
//program if not caught in the function body.

void some_function( );
//All exceptions of all types treated normally.
```

请记住，派生类的对象也是其基类的对象。因此，如果 D 是类 B 的派生类，且 B 在异常规范中，那么抛出的类 D 对象将按正常方式处理，因为它是类 B 的对象且在异常规范中。但是，不会进行自动类型转换。如果 double 在异常规范中，那并不意味着抛出 int 值也可以。你需要在异常规范中同时包含 int 和 double。

最后的警告：并非所有编译器都按预期处理异常规范。有些编译器基本上将异常规范视为注释，因此对于这些编译器，异常规范对你的代码没有影响。这是将函数可能抛出的所有异常都放在异常规范中的另一个原因。这样，所有编译器都会以相同的方式处理你的异常。当然，你也可以通过完全不使用异常规范来获得相同的编译器一致性，但那样你的程序文档就不够完善，而且你也无法获得使用异常规范的编译器提供的额外错误检查。使用处理异常规范的编译器时，你的程序将在抛出未预料的异常时立即终止。（请注意，这是一种运行时行为，但你获得哪种运行时行为取决于你的编译器。）

### 陷阱：派生类中的异常规范

当你在派生类中重新定义或覆盖函数定义时，它应具有与基类中相同的异常规范，或者其异常规范中的异常应是基类异常规范中异常的子集。换句话说，当你重新定义或覆盖函数定义时，不能向异常规范中添加任何异常（但如果愿意，可以删除一些异常）。这是合理的，因为派生类对象可以在任何可以使用基类对象的地方使用，因此重新定义或覆盖的函数必须适合为基类对象编写的任何代码。

## 自我测试练习

- 8. 以下程序输出什么？

```
#include <iostream>
using namespace std;
void sample_function(double test) throw (int);

int main()
{
    try
    {
        cout << "Trying.\n";
        sample_function(98.6);
        cout << "Trying after call.\n";
    }
    catch(int)
    {
        cout << "Catching.\n";
    }
    cout << "End of program.\n";
    return 0;
}
void sample_function(double test) throw (int)
{
    cout << "Starting sample_function.\n";
    if (test < 100)
        throw 42;
}
```

1 如果你尚未学习派生类，可以安全地忽略关于它们的说明。

- 9. 如果对自我测试练习 8 中的程序做出以下更改，输出什么？将 try 块中的 sample_function(98.6); 更改为 sample_function(212);

## 16.2 异常处理的编程技巧

> 仅在特殊情况下使用。
> WARREN PEACE，《中尉的工具》

迄今为止，我们向你展示了大量解释 C++ 中异常处理工作原理的代码，但尚未展示任何一个良好且现实地使用异常处理的程序示例。然而，既然你已经了解异常处理的机制，本节可以继续解释异常处理技巧。

### 何时抛出异常

我们给出了一些非常简单的代码来阐明异常处理的基本概念。然而，我们的示例过于简单，不切实际。一个更复杂但更好的指导原则是将抛出异常

