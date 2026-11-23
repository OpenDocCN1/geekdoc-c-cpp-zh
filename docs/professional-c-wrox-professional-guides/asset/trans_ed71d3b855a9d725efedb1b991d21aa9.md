

> 没有异常规范列表的函数可以抛出任何类型的异常。带有 noexcept 或空异常规范列表的函数不应该抛出任何异常。

## 意外异常

遗憾的是，C++ 中的异常规范列表不会在编译时强制执行。调用 `readIntegerFile()` 的代码不需要捕获异常规范列表中列出的异常。这种行为与其他语言（例如 Java）不同，Java 要求函数或方法捕获异常，或在其自身的函数或方法异常规范列表中声明异常。

此外，你可以这样实现 `readIntegerFile()`：

```cpp
void readIntegerFile(const string& fileName, vector<int>& dest)
    throw(invalid_argument, runtime_error)
{
    throw 5;
}
```

*来自 ReadIntegerFileUnexpectedExceptions.cpp 的代码片段*

尽管异常规范列表明 `readIntegerFile()` 不会抛出 int，但这段显然抛出 int 的代码仍然可以编译和运行。然而，它不会按你的预期工作。假设你编写了这个带有 `int` 块的 `main()` 函数：

```cpp
int main()
{
    vector<int> myInts;
    const string fileName = "IntegerFile.txt";
    try
    {
        readIntegerFile(fileName, myInts);
    }
    catch (int x)
    {
        cerr << "Caught int" << endl;
    }
    return 0;
}
```

*来自 ReadIntegerFileUnexpectedExceptions.cpp 的代码片段*

当程序运行且 `readIntegerFile()` 抛出 `int` 异常时，程序将终止。它不允许 `main()` 捕获 `int`。

> 异常规范列表不能阻止函数抛出未列出的异常类型，但它们会阻止异常离开函数，从而导致运行时错误。

截至撰写本文时，所有版本的 Microsoft Visual C++（最高至 2010 版）尚不支持前面解释的函数异常规范列表。因此，前面的 main() 函数将捕获 int 异常，因为 Visual C++ 只是忽略了 throw(invalid_argument, runtime_error) 规范，并会发出类似“warning C4290: C++ exception specification ignored except to indicate a function is not __declspec(nothrow)”的警告。未来的版本可能会支持此功能。

你可以更改此行为。当函数抛出其异常规范列表中未列出的异常时，C++ 会调用一个名为 unexpected() 的特殊函数。unexpected() 的内置实现会调用 terminate()。然而，正如你可以设置自己的 terminate_handler 一样，你也可以设置自己的 unexpected_handler。与 terminate_handler 不同，你实际上可以在 unexpected_handler 中做一些除了终止程序之外的事情。你的函数版本必须要么抛出一个新异常，要么终止程序——它不能只是正常退出函数。如果它抛出一个新异常，该异常将替换意外异常，就好像最初抛出的是新异常一样。如果这个替换异常也不在异常规范列表中，程序将做两件事之一。如果函数的异常规范列表指定了 bad_exception，则会抛出 bad_exception。否则，程序将终止。unexpected() 的自定义实现通常用于将意外异常转换为预期异常。例如，你可以这样编写 unexpected() 的版本：

```cpp
void myUnexpected()
{
    cerr << "Unexpected exception!" << endl;
    throw runtime_error("");
}
```

*来自 ReadIntegerFileUnexpectedExceptions.cpp 的代码片段*

这段代码将意外异常转换为 runtime_error 异常，而 readIntegerFile() 函数的异常规范列表中包含该异常。

你可以在 main() 中使用 set_unexpected() 函数设置这个意外异常处理程序。与 set_terminate() 类似，set_unexpected() 返回当前处理程序。unexpected() 函数在整个程序中生效，而不仅仅是针对这个函数，因此你应该在不再需要特殊处理程序的代码完成后重置处理程序：

```cpp
int main()
{
    vector<int> myInts;
    const string fileName = "IntegerFile.txt";
    unexpected_handler old_handler = set_unexpected(myUnexpected);
    try {
        readIntegerFile(fileName, myInts);
    } catch (const invalid_argument& e) {
        cerr << "Unable to open file " << fileName << endl;
        return 1;
    } catch (const runtime_error& e) {
        cerr << "Error reading file " << fileName << endl;
        return 1;
    } catch (int x) {
        cerr << "Caught int: " << endl;
    }
    set_unexpected(old_handler);
    // Remainder of function omitted
}
```

*来自 ReadIntegerFileUnexpectedExceptions.cpp 的代码片段*

现在 main() 通过将 readIntegerFile() 抛出的任何异常转换为 runtime_error 来处理它们。然而，与 set_terminate() 一样，我们建议审慎使用此功能。unexpected()、set_unexpected() 和 bad_exception 均在 <exception> 头文件中声明。

## 重写方法中的异常规范列表更改

当你在子类中重写虚方法时，可以更改异常规范列表，只要使其比超类中的异常规范列表更严格即可。以下更改属于更严格的范畴：

- 从列表中移除异常
- 添加超类异常规范列表中出现的异常的子类
- 将其设为 noexcept 方法

以下更改不属于更严格的范畴：

- 向列表中添加不是超类异常规范列表中异常子类的异常
- 完全移除异常规范列表

> 如果在重写方法时更改异常规范列表，请记住，任何调用超类方法版本的代码都必须能够调用子类版本。因此，你不能添加异常。

例如，假设你有以下超类：

```cpp
class Base
{
public:
    virtual void func() throw(exception) { cout << "Base!\n"; }
};
```

*来自 ThrowListsVirtualMethods/CorrectOne.cpp 的代码片段*

你可以编写一个重写 `func()` 并指定其不抛出任何异常的子类：

![](img/54b594caaf7430c479dc1b5dd490a4e6_366_0.png)

```cpp
class Derived : public Base
{
    public:
        virtual void func() noexcept { cout << "Derived!\n"; }
};
```

*来自 ThrowListsVirtualMethods/CorrectOne.cpp 的代码片段*

你还可以重写 `func()`，使其同时抛出 runtime_error 和 exception，因为 runtime_error 是 exception 的子类。

![](img/54b594caaf7430c479dc1b5dd490a4e6_366_1.png)

```cpp
class Derived : public Base
{
    public:
        virtual void func() throw(exception, runtime_error)
        { cout << "Derived!\n"; }
};
```

*来自 ThrowListsVirtualMethods/CorrectTwo.cpp 的代码片段*

然而，你不能完全移除异常规范列表，因为这意味着 `func()` 可能抛出任何异常。

作为第二个示例，假设 `Base` 如下所示：

![](img/54b594caaf7430c479dc1b5dd490a4e6_366_2.png)

```cpp
class Base
{
    public:
        virtual void func() throw(runtime_error) { cout << "Base!\n"; }
};
```

*来自 ThrowListsVirtualMethods/Broken.cpp 的代码片段*

然后你不能在 `Derived` 中使用这样的异常规范列表重写 `func()`：

![](img/54b594caaf7430c479dc1b5dd490a4e6_366_3.png)

```cpp
class Derived : public Base
{
    public:
        virtual void func() throw(exception) // ERROR!
        { cout << "Derived!\n"; }
};
```

*来自 ThrowListsVirtualMethods/Broken.cpp 的代码片段*

exception 是 runtime_error 的超类，因此你不能用 exception 替换 runtime_error。

## 异常规范列表有用吗？

既然有机会在函数原型中指定其行为，不利用这一点似乎很浪费。特定函数抛出的异常是其接口的重要组成部分，应尽可能详细地记录。

遗憾的是，当今使用的大多数 C++ 代码（包括标准库）都不遵循这一建议。这使得你在使用这些代码时难以确定可能抛出哪些异常。此外，无法指定模板化函数和方法的异常特性。当你甚至不知道将使用哪些类型来实例化模板时，你就无法确定这些类型的方法可能抛出哪些异常。作为最后一个问题，异常规范列表的语法和强制执行有些晦涩。

因此，我们将决定权留给你。

## 异常与多态

如前所述，你实际上可以抛出任何类型的异常。然而，类是最有用的异常类型。事实上，异常类通常以层次结构编写，以便你在捕获异常时可以使用多态。

## 标准异常层次结构

你已经见过 C++ 标准异常层次结构中的几个异常：exception、runtime_error 和 invalid_argument。图 10-3 显示了完整的层次结构：

![](img/54b594caaf7430c479dc1b5dd490a4e6_367_0.png)

图 10-3

C++ 标准库抛出的所有异常都是此层次结构中类的对象。层次结构中的每个类都支持 what() 方法，该方法返回描述异常的 const char* 字符串。你可以在错误消息中使用此字符串。

