

此情形在“编程技巧：异常类可以是平凡的一节中有更详细的讨论。

## PITFALL 先捕获更具体的异常

当捕获多个异常时，catch 块的顺序可能很重要。当在 try 块中抛出异常值时，以下 catch 块会按顺序尝试，第一个与抛出的异常类型匹配的 catch 块会被执行。

例如，以下是一种特殊的 catch 块，它会捕获任何类型的抛出值：

```
catch(...)
{
    <Place whatever you want in here>
}
```

三个点并不表示省略的内容。你实际上需要在程序中输入这三个点。这使得它成为一个很好的默认 catch 块，应放在所有其他 catch 块之后。例如，我们可以将其添加到显示 16.4 中的 catch 块，如下所示：

```
catch(NegativeNumber e)
{
    cout << "Cannot have a negative number of "
         << e.get_message() << endl;
}
catch(DivideByZero)
{
    cout << "Send for help.\n";
}
catch(...)
{
    cout << "Unexplained exception.\n";
}
```

然而，只有将此默认 catch 块放在 catch 块列表的末尾才有意义。例如，假设我们改用：

```
catch(NegativeNumber e)
{
    cout << "Cannot have a negative number of "
         << e.get_message() << endl;
}
catch(...)
{
    cout << "Unexplained exception.\n";
}
catch(DivideByZero)
{
cout << "Send for help.\n";
}
```

使用这种第二种顺序时，类型为 NegativeNumber 的异常（抛出值）会被 NegativeNumber catch 块捕获，这正如它应该的那样。然而，如果抛出了类型为 DivideByZero 的值，它将被以 catch(...) 开头的块捕获。因此，DivideByZero catch 块永远无法到达。幸运的是，大多数编译器会在你犯这种错误时提示你。

## PROGRAMMING TIP 异常类可以是平凡的

这里我们重现了来自显示 16.4 的异常类 DivideByZero 的定义：

```
class DivideByZero
{};
```

这个异常类没有成员变量和成员函数（默认构造函数除外）。它除了名字之外什么都没有，但这已经足够有用了。抛出 DivideByZero 类的对象可以激活相应的 catch 块，就像在显示 16.4 中所做的那样。

当使用平凡的异常类时，一旦异常（抛出值）到达 catch 块，你通常无法对其做任何事情。异常只是被用来让你进入 catch 块。因此，你可以省略 catch 块的参数。（只要你不需要它，随时都可以省略 catch 块的参数，无论异常类型是否平凡。）

## 在函数中抛出异常

有时推迟处理异常是有意义的。例如，你可能有一个函数，其中的代码在尝试除以零时抛出异常，但你可能不想在该函数中捕获异常。也许一些使用该函数的程序在抛出异常时应该简单地结束，而其他使用该函数的程序应该做其他事情。因此，如果你在函数内部捕获了异常，你就不知道该如何处理它。在这些情况下，不在函数定义中捕获异常，而是让任何使用该函数的程序（或其他代码）将函数调用放在 try 块中，并在随后的 catch 块中捕获异常，这样做是有意义的。

查看显示 16.5 中的程序。它有一个 try 块，但 try 块中没有可见的 throw 语句。执行抛出操作的语句是

```
if (bottom == 0)
throw DivideByZero();
```

## 显示 16.5 在函数内部抛出异常（第 1 部分，共 2 部分）

```
1 #include <iostream>
2 #include <cstdlib>
3 using namespace std;
4
5 class DivideByZero
6 {
7 };
8 double safe_divide(int top, int bottom) throw (DivideByZero);
9
10 int main()
11 {
12  int numerator;
13  int denominator;
14  double quotient;
15  cout << "Enter numerator:\n";
16  cin >> numerator;
17  cout << "Enter denominator:\n";
18  cin >> denominator;
19
20  try
21  {
22  quotient = safe_divide(numerator, denominator);
23  }
24  catch(DivideByZero)
25  {
26  cout << "Error: Division by zero!\n"
27  << "Program aborting.\n";
28  exit(0);
29  }
30
31  cout << numerator << " / " << denominator
32  << " = " << quotient << endl;
33
34  cout << "End of program.\n";
35  return 0;
36 }
37
38
39 double safe_divide(int top, int bottom) throw (DivideByZero)
40 {
41  if (bottom == 0)
42  throw DivideByZero();
43  return top/static_cast<double>(bottom);
44 }
```

## 显示 16.5 在函数内部抛出异常（第 2 部分，共 2 部分）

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

此语句在 `try` 块中不可见。然而，从程序执行的角度来看，它是在 `try` 块中，因为它位于函数 `safe_divide` 的定义中，并且 `try` 块中有对 `safe_divide` 的调用。

## 异常规范

如果函数不捕获异常，它至少应该警告程序员，对该函数的任何调用都可能抛出异常。如果函数定义中存在可能被抛出但不被捕获的异常，则应在 **异常规范** 中列出这些异常类型，如下面来自显示 16.5 的函数声明所示：

```
double safe_divide(int top, int bottom) throw (DivideByZero);
```

如显示 16.5 所示，异常规范应同时出现在函数声明和函数定义中。如果函数有多个函数声明，则所有函数声明必须具有相同的异常规范。函数的异常规范有时也称为 **throw 列表**。

如果函数定义中可能抛出多个异常，则异常类型之间用逗号分隔，如下所示：

```
void some_function( ) throw (DivideByZero, OtherException);
```

异常规范中列出的所有异常类型都按正常方式处理。当我们说异常按正常方式处理时，我们的意思是它按本小节之前描述的方式处理。特别是，你可以将函数调用放在 `try` 块中，后跟一个 `catch` 块来捕获该类型的异常，如果函数抛出异常（且未在函数内部捕获），则 `try` 块后面的 `catch` 块将捕获该异常。如果根本没有异常规范（没有 `throw` 列表，甚至没有空的），则相当于在异常规范中列出了所有可能的异常类型；也就是说，任何抛出的异常都按正常方式处理。

当函数中抛出异常但未在异常规范中列出（且未在函数内部捕获）时会发生什么？在这种情况下，程序结束。特别是，请注意，如果函数中抛出异常但未在异常规范中列出（且未在函数内部捕获），则它不会被任何 `catch` 块捕获，而是你的程序将结束。请记住，如果根本没有规范列表，甚至没有空的列表，则相当于在规范列表中列出了所有异常，因此抛出异常不会以本段描述的方式结束程序。

请记住，异常规范是针对那些“超出”函数的异常。如果它们没有超出函数，则不应列在异常规范中。如果它们超出了函数，则无论它们源自何处，都应列在异常规范中。如果在函数定义内部的 `try` 块中抛出异常，并在函数定义内部的 `catch` 块中捕获，则其类型不需要列在异常规范中。如果函数定义包括对另一个函数的调用，而该其他函数可能抛出未被捕获的异常，则该异常类型应放在异常规范中。

要表示函数不应抛出任何在函数内部未被捕获的异常，你可以使用空异常规范，如下所示：

```
void some_function( ) throw ( );
```

总结如下：

```
void some_function( ) throw (DivideByZero, OtherException);
//Exceptions of type DivideByZero or OtherException are
//treated normally. All other exceptions end the program
//if not caught in the function body.

void some_function( ) throw ( );
//Empty exception list; all exceptions end the
//program if thrown but not caught in the function body.

void some_function( );
//All exceptions of all types treated normally.
```

