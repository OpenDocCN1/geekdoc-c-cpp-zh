

虽然我们可以将任何数据指针转换为 void 指针，但不能解引用 void 指针。要访问 void 指针所指向的对象，我们需要先将 void 指针转换为其他指针类型。为此，我们可以使用下一章中描述的显式转换函数 static_cast：

```
#include <iostream>

int main()
{
    int x = 123;
    int* pint = &x;
    void* pvoid = pint; // convert from int pointer
    int* pint2 = static_cast<int*>(pvoid); // cast a void pointer to int
    // pointer
    std::cout << *pint2; // dereference a pointer
}
```

数组可以隐式转换为指针。当我们将数组名赋值给指针时，指针指向数组的第一个元素。示例：

```
#include <iostream>

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };
    int* p = arr; // pointer to the first array element
    std::cout << *p;
}
```

在这种情况下，我们有从类型 int[] 到类型 int* 的隐式转换。当用作函数参数时，数组会转换为指针。更准确地说，它会转换为指向数组第一个元素的指针。在这种情况下，数组会丢失其维度，并被认为退化为指针。示例：

```
#include <iostream>

void myfunction(int arg[])
{
    std::cout << arg;
}

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };
    myfunction(arr);
}
```

在这里，`arr` 参数会转换为指向数组第一个元素的指针。由于 `arg` 现在是一个指针，打印它会输出类似于 `012FF6D8` 的指针值。而不是它所指向的值。要输出它所指向的值，我们需要解引用指针：

```
#include <iostream>

void myfunction(int arg[])
{
    std::cout << *arg;
}

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };
    myfunction(arr);
}
```

话虽如此，重要的是要采用以下做法：优先使用 `std::vector` 和 `std::array` 容器，而不是原始数组和指针。

### 33.2 显式转换

我们可以显式地将一种类型的值转换为另一种类型。让我们从 `static_cast` 函数开始。该函数在可隐式转换的类型之间进行转换。该函数的签名是：

```
static_cast<type_to_convert_to>(value_to_convert_from)
```

如果我们想要从 double 转换为 int，我们可以这样写：

```
int main()
{
    auto myinteger = static_cast<int>(123.456);
}
```

优先使用这个详细的函数，而不是隐式转换，因为 static_cast 是在可转换类型之间进行转换的惯用方式。该函数执行编译时转换。

以下显式转换函数应谨慎且很少使用。它们是 dynamic_cast 和 reinterpret_cast。dynamic_cast 函数将基类指针转换为派生类指针，反之亦然，沿着继承链向上转换。示例：

```
#include <iostream>

class MyBaseClass {
public:
    virtual ~MyBaseClass() {}
};

class MyDerivedClass : public MyBaseClass {};

int main()
{
    MyBaseClass* base = new MyDerivedClass;
    MyDerivedClass* derived = new MyDerivedClass;

    // base to derived
    if (dynamic_cast<MyDerivedClass*>(base))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }

    // derived to base
    if (dynamic_cast<MyBaseClass*>(derived))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }

    delete base;
    delete derived;
}
```

如果转换成功，结果是指向基类或派生类的指针，具体取决于我们的用例。如果无法进行转换，结果是值为 nullptr 的指针。

要使用此函数，我们的类必须是多态的，这意味着我们的基类应至少有一个虚函数。要尝试将某个不相关的类转换为继承链中的某个类，我们将使用：

```
#include <iostream>

class MyBaseClass {
public:
    virtual ~MyBaseClass() {}
};

class MyDerivedClass : public MyBaseClass {};
class MyUnrelatedClass {};

int main()
{
    MyBaseClass* base = new MyDerivedClass;
    MyDerivedClass* derived = new MyDerivedClass;
    MyUnrelatedClass* unrelated = new MyUnrelatedClass;

    // base to derived
    if (dynamic_cast<MyUnrelatedClass*>(base))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }
    // derived to base
    if (dynamic_cast<MyUnrelatedClass*>(derived))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }

    delete base;
    delete derived;
    delete unrelated;
}
```

这将失败，因为 `dynamic_cast` 只能在继承链内的相关类之间进行转换。在现实中，我们几乎永远不需要在现实世界中使用 `dynamic_cast`。

第三种也是最危险的转换是 `reinterpret_cast`。最好避免使用它，因为它不提供任何保证。考虑到这一点，我们将跳过其描述并进入下一章。

重要：`static_cast` 函数可能是我们大多数时间都会使用的唯一转换。

## 第 34 章

### 异常

如果程序中发生错误，我们希望能够以某种方式处理它。一种方法是通过异常。异常是一种机制，我们在 try 块中尝试执行一些代码，如果发生错误，则会抛出异常。控制权随后转移到处理该异常的 catch 子句。try/catch 块的结构如下：

```
int main()
{
    try
    {
        // your code here
        // throw an exception if there is an error
    }
    catch (type_of_the_exception e)
    {
        // catch and handle the exception
    }
}
```

一个简单的 try/catch 示例如下：

```
#include <iostream>
int main()
{
    try
    {
        std::cout << "Let's assume some error occurred in our program." << '\n';
        std::cout << "We throw an exception of type int, for example." << '\n';
        std::cout << "This signals that something went wrong." << '\n';
        throw 123; // throw an exception if there is an error
    }
    catch (int e)
    {
        // catch and handle the exception
        std::cout << "Exception raised." << '\n';
        std::cout << "The exception has a value of " << e << '\n';
    }
}
```

解释：在这里，我们尝试执行 try 块内的代码。如果发生错误，我们会抛出一个表示出了问题的异常。在我们的例子中，异常的类型是 int，但它可以是任何类型。当异常被抛出时，控制权转移到处理异常的 catch 子句。在我们的例子中，它处理类型为 int 的异常。

我们可以抛出不同类型的异常，例如 std::string：

```
#include <iostream>
#include <string>

int main()
{
    try
    {
        std::cout << "Let's assume some error occurred in our program." << '\n';
        std::cout << "We throw an exception of type string, for example." << '\n';
        throw std::string("Some string error"); // throw an exception
        // if there is an error
    }
    catch (const std::string& e)
    {
        // catch and handle the exception
        std::cout << "String exception raised!" << '\n';
        std::cout << "The exception has a value of: " << e << '\n';
    }
}
```

我们可以抛出多个异常。它们可以是不同的类型。在这种情况下，我们有一个 try 和多个 catch 块。每个 catch 块处理一个不同的异常。

```
#include <iostream>
#include <string>

int main()
{
    try
    {
        throw 123;
        // the following will not execute as
        // the control has been transferred to a catch clause
        throw std::string("Some string error");
    }
    catch (int e)
    {
        std::cout << "Integer exception raised! The value is " << e << '\n';
    }
    catch (const std::string& e)
    {
        // catch and handle the exception
        std::cout << "String exception raised!" << '\n';
        std::cout << "The exception has a value of: " << e << '\n';
    }
}
```

在这里，我们在 try 块中抛出多个异常。第一个是 int 类型，第二个是 std::string 类型。一旦抛出第一个异常，程序的控制权就会转移到 catch 子句。这意味着 try 块内剩余的代码将不会被执行。

