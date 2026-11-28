

```
26 {
27 cin >> input;
28 if (input < lower)
29 throw TooLow();
30 else if (input > upper)
31 throw TooHigh();
32 return input;
33 }
34 };
35 #endif
```

程序 16-3 是一个简单的驱动程序，用于演示此类。

## 程序 16-3

```
1 // This program demonstrates the IntRange2 class.
2 #include <iostream>
3 #include "IntRange2.h"
4 using namespace std;
5
6 int main()
7 {
8 IntRange2 range(5, 10);
9 int userValue;
10
11 cout << "Enter a value in the range 5 - 10: ";
12 try
13 {
14 userValue = range.getInput();
15 cout << "You entered " << userValue << endl;
16 }
17 catch (IntRange2::TooLow)
18 {
19 cout << "That value is too low.\n";
20 }
21 catch (IntRange2::TooHigh)
22 {
23 cout << "That value is too high.\n";
24 }
25
26 cout << "End of the program.\n";
27 return 0;
28 }
```

### 程序输出（示例输入以粗体显示）

```
Enter a value in the range 5 - 10: 3[Enter]
That value is too low.
End of the program.
```

有时我们可能希望异常将信息传回给异常处理程序。例如，假设我们希望 IntRange 类不仅在输入无效值时发出信号，还要将该值传回。可以通过为异常类提供可存储信息的成员来实现这一点。

IntRange3 是我们对 IntRange 类的下一个修改版本，它再次使用单个异常类：OutOfRange。然而，此版本的 OutOfRange 具有一个成员变量和一个用于初始化它的构造函数：

```
// Exception class
class OutOfRange
{  public:
   int value;
   OutOfRange(int i)
   { value = i; }
};
```

当我们抛出此异常时，我们希望将用户输入的值传递给 OutOfRange 的构造函数。这是通过以下语句完成的：

```
throw OutOfRange(input);
```

此 throw 语句创建 OutOfRange 类的一个实例，并将 input 变量的副本传递给构造函数。构造函数随后将此数字存储在 OutOfRange 的成员变量 value 中。类实例将此成员变量传递到拦截异常的 catch 块中。

回到 catch 块中，提取该值：

```
catch (IntRange3::OutOfRange ex)
{
   cout << "That value " << ex.value
        << " is out of range.\n";
}
```

请注意，catch 块声明了一个名为 ex 的参数对象。这是必要的，因为异常具有一个我们想要检查的成员变量。完整的 IntRange3 类如下所示，程序 16-4 是演示它的驱动程序。

## IntRange3.h 的内容

```
1 #ifndef INTRANGE3_H
2 #define INTRANGE3_H
3
4 #include <iostream>
5 using namespace std;
6
7 class IntRange3
8 {
9   private:
10    int input; // For user input
11    int lower; // Lower limit of range
12    int upper; // Upper limit of range
13   public:
14    // Exception class
15    class OutOfRange
16    {
17      public:
18      int value;
19      OutOfRange(int i)
20      {
21          value = i;
22      };
23      // Member functions
24      IntRange3(int low, int high) // Constructor
25      {
26          lower = low;
27          upper = high;
28      }
29      int getInput()
30      {
31          cin >> input;
32          if (input < lower || input > upper)
33              throw OutOfRange(input);
34          return input;
35      }
36      };
37      #endif
```

## 程序 16-4

```
1 // This program demonstrates the IntRange3 class.
2 #include <iostream>
3 #include "IntRange3.h"
4 using namespace std;
5
6 int main()
7 {
8     IntRange3 range(5, 10);
9     int userValue;
10
11     cout << "Enter a value in the range 5 - 10: ";
12     try
13     {
14         userValue = range.getInput();
15         cout << "You entered " << userValue << endl;
16     }
17     catch (IntRange3::OutOfRange ex)
18     {
19         cout << "That value " << ex.value
20         << " is out of range.\n";
21     }
22     cout << "End of the program.\n";
23     return 0;
24 }
```

### 程序输出（示例输入以粗体显示）

```
Enter a value in the range 5 - 10: 12[Enter]
That value 12 is out of range.
End of the program.
```

## 处理 new 抛出的 bad_alloc 异常

如果 new 运算符无法分配请求的存储空间，则会抛出类型为 bad_alloc 的系统定义异常。例如，以下程序（程序 16-5）尝试在 try 块中使用 new 运算符分配一个包含两个整数的数组。如果分配失败，则生成的 bad_alloc 异常会在附加的 catch 块中被捕获，程序会显示适当的错误消息后终止。如果分配成功，程序将继续打印两个数字 10 和 20。bad_alloc 类型定义在头文件 new 中，引用它的程序必须包含该头文件。

```
1 // This program demonstrates the use of the bad_alloc
2 // exception.
3 #include <iostream>
4 #include <cstdlib>
5 #include <new> // Needed to use bad_alloc
6 using namespace std;
7
8 int main()
9 {
10    int *p;
11    try
12    {
13       p = new int[2];
14       p[0] = 10;
15       p[1] = 20;
16    }
17    catch(bad_alloc)
18    {
19       cout << "Memory cannot be allocated.";
20       exit(1);
21    }
22    cout << p[0] << " " << p[1];
23    return 0;
24 }
```

```
Program Output
10 20
```

## 展开栈

如果在具有能够处理异常的 catch 块的 try 块中抛出异常，控制权将从抛出点转移到 catch 块。假设 catch 块执行完毕且未抛出进一步异常、未从函数返回或未终止程序，则执行将继续在附加到 try 块的 catch 块序列之后的第一条语句处。

如果函数不包含能够处理异常的 catch 块，则控制权将传出该函数，异常会在调用函数中的调用点自动重新抛出。通过此过程，异常可以沿函数调用链向后传播，直到异常被抛出自具有能够处理它的 catch 块的 try 块。如果永远找不到这样的 try 块，异常最终会被抛出自 main 函数，导致程序终止。将未捕获异常从函数传播到其调用者的此过程称为展开函数调用栈。

## 重新抛出异常

try 块可以嵌套。例如，请查看此代码段：

```
void main()
{
    try
    {
        doSomething();
    }
    catch(exception1)
    {
        Code to handle exception 1
    }
    catch(exception2)
    {
        Code to handle exception 2
    }
}
```

在此 try 块中，调用了函数 doSomething。有两个 catch 块，一个处理 exception1，另一个处理 exception2。如果 doSomething 函数包含一个 try 块，则它嵌套在所示的 try 块内。

使用嵌套 try 块时，有时需要内部异常处理程序将异常传递给外部异常处理程序。有时，当抛出特定异常时，内部和外部 catch 块都必须执行操作。这些情况要求内部 catch 块重新抛出异常，以便外部 catch 块可以捕获它。

catch 块可以使用不带参数的 throw 语句重新抛出异常。例如，假设 doSomething 函数（在上面的 try 块中调用）执行的代码可能会抛出 exception1 或 exception3。假设我们不想在 doSomething 中处理 exception1 错误，而是想将其重新抛出到外部块。以下代码段说明了如何执行此操作。

```
void doSomething()
{
    try
    {
        Code that can throw exceptions 1 and 3
    }
    catch(exception1)
    {
        throw; // Rethrow the exception
    }
    catch(exception3)
    {
        Code to handle exception 3
    }
}
```

当第一个 catch 块捕获 exception1 时，throw; 语句只是再次抛出异常。外部 try/catch 构造中的 catch 块（在此例中为 main 函数中的 catch 块）将随后处理该异常。

## 检查点

- 16.1 try 块和 catch 块之间有什么区别？
- 16.2 如果抛出异常但未捕获，会发生什么？
- 16.3 如果可能抛出多个异常，catch 块如何知道捕获哪个异常？
- 16.4 catch 块处理异常后，程序执行在哪里恢复？
- 16.5 异常如何将信息传递给异常处理程序？

## 函数模板

概念：函数模板是一种“泛型”函数，可以处理不同的数据类型。程序员编写函数的规范，但用参数替代数据类型。当编译器遇到对该函数的调用时，它会生成代码来处理调用中使用的特定数据类型。

重载函数使编程变得方便，因为对于执行类似操作的一组函数，只需记住一个函数名。然而，每个函数仍必须单独编写。例如，请考虑以下重载的 square 函数。

```
int square(int number)
{
   return number * number;
}

double square(double number)
{
   return number * number;
}
```

这两个函数之间的唯一区别在于它们的返回值和参数的数据类型。在这种情况下，编写函数模板比编写重载函数更方便。函数模板允许你编写一个可与多种不同数据类型一起使用的函数定义，而不必为每个使用的数据类型编写单独的函数。

函数模板不是实际函数，而是编译器用来生成一个或多个函数的“模具”。编写函数模板时，不必为参数、返回值或局部变量指定实际类型。相反，你使用类型参数来指定泛型数据类型。当编译器遇到对该函数的调用时，它会检查其参数的数据类型，并生成可与这些数据类型一起使用的函数代码。

