

能够处理它的块。如果永远找不到这样的 try 块，异常最终会被抛出 main 函数，导致程序终止。查找匹配异常处理程序的这个过程称为展开函数调用栈。

### 重新抛出异常

try 块可以嵌套。例如，查看此代码段：

```cpp
void main()
{
    try
    {
        doSomething();
    }
    catch (exception1)
    {
        // Code to handle exception 1
    }
    catch (exception2)
    {
        // Code to handle exception 2
    }
}
```

在此 try 块中调用函数 doSomething。有两个 catch 块，一个处理 exception1，另一个处理 exception2。如果 doSomething 函数包含一个 try 块，则它嵌套在所示的 try 块内。

使用嵌套 try 块时，有时需要内部异常处理程序重新抛出它捕获的异常。有时，当捕获某个异常时，内部和外部 catch 块都必须执行操作。在这些情况下，要求内部 catch 块重新抛出异常，以便外部 catch 块可以捕获它。

catch 块可以使用不带参数的 throw 语句重新抛出异常。例如，假设 doSomething 函数（在上面的 try 块中调用）执行的代码可能会抛出 exception1 或 exception2。假设它想在 doSomething 中处理异常错误，但相反，它想将其重新抛出到外部块。以下代码段说明了如何执行此操作。

```cpp
void doSomething()
{
    try
    {
        // Code that can throw exceptions 1 and 3
        throw(exception);
    }
    catch (exception3)
    {
        // Code to handle exception 3
    }
    catch (...) // Rethrow the exception
    {
        throw;
    }
}
```

当第一个 catch 块捕获异常时，throw 语句只是抛出异常对象。在这种情况下，try/catch 构造中的那个，然后是 main 函数中的那个，将处理异常。

### 检查点

- 16.1 try 块和 catch 块有什么区别？
- 16.2 如果抛出异常但未捕获，会发生什么？
- 16.3 如何抛出多个异常，但只有一个 catch 块知道捕获哪个异常？
- 16.4 catch 块处理异常后，程序执行在哪里恢复？
- 16.5 异常如何将信息传递给异常处理程序？

## 16.2 函数模板

概念：函数模板是一种“泛型”函数，可以处理不同的数据类型。程序员编写函数的规范，但用参数替代数据类型。当编译器遇到对函数的调用时，它会生成代码来处理调用中使用的特定数据类型。

重载函数使编程变得方便，因为对于一组执行类似操作的相关函数，只需记住一个函数名。但是，每个函数仍必须单独编写。例如，考虑以下重载的 square 函数。

```cpp
int square(int number)
{
    return number * number;
}

double square(double number)
{
    return number * number;
}
```

这两个函数之间的唯一区别是它们的参数和返回值的数据类型。以这种方式编写代码比编写重载函数更方便编写函数模板。函数模板允许您编写一个单一的函数定义，该定义适用于许多不同的数据类型，而不是为使用的每个数据类型编写单独的函数。

函数模板不是实际函数，而是编译器用来生成一个或多个函数的“外壳”。使用函数模板时，您不必为参数、返回值或函数体内的变量指定实际类型。相反，您指定一个泛型数据类型。当编译器遇到对函数的调用时，它会生成其参数的数据类型，并生成可与这些数据类型一起使用的函数代码。

以下是 square 函数的函数模板：

```cpp
template<class T>
T square(T number)
{
    return number * number;
}
```

### 编写函数模板

函数模板的开头由关键字 template 后跟尖括号 < 和 > 标记。接下来是一组尖括号，其中包含模板中使用的一个或多个泛型数据类型。泛型数据类型是实际数据类型的占位符。一个代表数据类型的参数名。刚才给出的示例只使用一个，由 T 表示。T 可以是任何字母，但它们由逗号分隔。之后，函数定照常编写，只是类型名被实际数据类型名替换。在示例中，函数头读取：

T 是类型参数，或泛型数据类型。该头定义 square 为返回类型 T 的值并使用名为 number 的类型 T 参数的函数。

如前所述，模板头告诉编译器为 square 使用哪些数据类型，并为 T 填充适当的数据类型。例如，以下调用使用 int 参数：

```cpp
int y, x = 4;
```

此代码将导致编译器生成以下函数：

```cpp
int square(int number)
{
    return number * number;
}
```

而语句

```cpp
double y, d = 6.2;
y = square(d);
```

将导致生成以下函数

```cpp
double square(double)
{
    return number * number;
}
```

程序 16-6 演示了如何使用此函数模板。

### 程序 16-6

```cpp
// This program uses a function template.
#include <iostream>
#include <iomanip>
using namespace std;

// Template definition for square function.
template <class T>
T square(T number)
{
    return number * number;
}

int main()
{
    cout << setprecision(5);
    
    // Get an integer and compute its square.
    cout << "Enter an integer: ";
    int intValue;
    cin >> intValue;
    cout << "The square of that integer is "
         << square(intValue) << endl;
    
    // The compiler creates int square(int) at the first
    // occurrence of a call to square with an int argument.
    cout << "The square is " << square(intValue);
    
    // Get a double and compute its square.
    cout << "Enter a double: ";
    double doubleValue;
    cin >> doubleValue;
    // The compiler creates double square(double) using the first
    // definition of a call to square with a double argument.
    cout << "The square is " << square(doubleValue) << endl;
    return 0;
}
```

**程序输出，示例输入以粗体显示**
Enter an integer: [3][Enter]
The square is 9
Enter a double: 8.5[Enter]
The square is 68.89

**注意：** 函数模板中定义的所有类型参数都必须在函数参数列表中至少出现一次。

由于编译器在图 16-4 中遇到了两次对 square 的调用，一次使用 int 参数，一次使用 double 参数，因此它创建了两个函数实例的代码：一个具有 int 参数和 int 返回类型，另一个具有 double 参数和 double 返回类型。图 16-5 说明了这一点。

图 16-1

![](img/c9f24889fd2f47832bbfd58a740f2229_1520_0.png)

请注意，在图 16-1 中，模板出现在所有对它的调用之前。与常规函数一样，编译器在遇到对模板函数的调用时必须已经知道模板的内容。因此，模板应放置在程序顶部附近或头文件中。

**注意：** 函数模板仅是函数的规范，本身不会导致内存使用。当编译器遇到对模板函数的调用时，会在内存中创建函数的实际实例。

## Swap 函数模板

在许多应用程序中，需要交换同一类型两个变量的值。例如，在对整数数组进行排序时，需要以下函数

```cpp
void swap(int &a, int &b)
{
    int temp;
    temp = a;
    a = b;
    b = temp;
}
```

而在对字符串对象数组进行排序时，需要以下函数

