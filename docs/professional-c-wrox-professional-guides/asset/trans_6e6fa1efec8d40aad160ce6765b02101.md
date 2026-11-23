

} else {
    // Some other error. Throw an exception.
    istr.close();
    throw exception();
}
}

代码片段来自 ReadIntegerFile/ThrowingMultipleBasic.cpp

您在 main() 中的代码无需更改，因为它已经捕获了类型为 exception 的异常。但是，该异常现在可能在两种不同的情况下抛出，因此您应相应地修改错误消息：

```
try {
    readIntegerFile(fileName, myInts);
} catch (const exception& e) {
    cerr << "Unable either to open or to read " << fileName << endl;
    return 1;
}
```

代码片段来自 ReadIntegerFile/ThrowingMultipleBasic.cpp

或者，您也可以从 readIntegerFile() 抛出两种不同类型的异常，以便调用者可以判断发生了哪个错误。以下是 readIntegerFile() 的一个实现：如果无法打开文件，则抛出类 invalid_argument 的异常对象；如果无法读取整数，则抛出类 runtime_error 的对象。invalid_argument 和 runtime_error 均为定义在头文件 <stdexcept> 中的类，属于 C++ 标准库的一部分。

```
#include <stdexcept>
void readIntegerFile(const string& fileName, vector<int>& dest)
{
    ifstream istr;
    int temp;
    istr.open(fileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        throw invalid_argument("**");
    }
    // Read the integers one by one and add them to the vector.
    while (istr >> temp)
        dest.push_back(temp);
    if (istr.eof()) {
        // We reached the end-of-file.
        istr.close();
    } else {
        // Some other error. Throw an exception.
        istr.close();
        throw runtime_error("**");
    }
}
```

代码片段来自 ReadIntegerFile/ThrowingTwoTypes.cpp

invalid_argument 和 runtime_error 没有公共默认构造函数，只有字符串构造函数。

现在 main() 可以使用两个 catch 语句同时捕获 invalid_argument 和 runtime_error：

```
try {
    readIntegerFile(fileName, myInts);
} catch (const invalid_argument& e) {
    cerr << "Unable to open file " << fileName << endl;
    return 1;
} catch (const runtime_error& e) {
    cerr << "Error reading file " << fileName << endl;
    return 1;
}
```

代码片段来自 ReadIntegerFile/ThrowingTwoTypes.cpp

如果在 try 块内抛出异常，编译器会将异常类型与相应的 catch 处理程序进行匹配。因此，如果 readIntegerFile() 无法打开文件并抛出一个 invalid_argument 对象，则它会被第一个 catch 语句捕获。如果 readIntegerFile() 无法正确读取文件并抛出一个 runtime_error，则第二个 catch 语句将捕获该异常。

## 匹配与 const

您希望捕获的异常类型中指定的 const 属性对匹配目的没有影响。也就是说，以下行匹配任何类型为 runtime_error 的异常。

```
} catch (const runtime_error& e) {
```

以下行也匹配任何类型为 runtime_error 的异常：

```
} catch (runtime_error& e) {
```

## 匹配任何异常

您可以编写一行 catch 语句，使用以下示例中所示的特殊语法来匹配任何可能的异常：

```
try {
    readIntegerFile(fileName, myInts);
} catch (...) {
    cerr << "Error reading or opening file " << fileName << endl;
    return 1;
}
```

代码片段来自 ReadIntegerFile/MatchingAnyException.cpp

三个点并非笔误。它们是一个通配符，可匹配任何异常类型。在调用文档不完善的代码时，此技术可用于确保捕获所有可能的异常。但是，在您对抛出异常的集合有完整信息的情况下，此技术被认为是次优的，因为它以相同的方式处理每种异常类型。最好显式匹配异常类型并采取适当的、有针对性的措施。

匹配任何异常的 catch 块的一个可能用途是作为默认 catch 处理程序。当抛出异常时，catch 处理程序会按照它们在代码中出现的顺序进行查找。以下示例展示了如何编写显式处理 invalid_argument 和 runtime_error 异常的 catch 处理程序，以及如何为所有其他异常包含一个默认 catch 处理程序。

```
try {
    // Code that can throw exceptions
} catch (const invalid_argument& e) {
    // Handle invalid_argument exception
} catch (const runtime_error& e) {
    // Handle runtime_error exception
} catch (...) {
    // Handle all other exceptions
}
```

## 未捕获的异常

如果您的程序抛出了任何未捕获的异常，程序将终止。基本上，对 main() 函数的调用周围有一个 try/catch 结构，用于捕获所有未处理的异常，大致如下：

```
try {
    main(argc, argv);
} catch (...) {
    // issue error message and terminate program
}
```

然而，这通常不是您想要的行为。异常的目的在于给予您的程序处理和纠正不良或意外情况的机会。

![](img/54b594caaf7430c479dc1b5dd490a4e6_360_0.png)

即使您无法处理某个特定异常，也应编写代码来捕获它，并打印或显示适当的错误消息。

如果存在未捕获的异常，也可以更改程序的行为。当程序遇到未捕获的异常时，它会调用内置的 terminate() 函数，该函数调用 <cstdlib> 中的 abort() 来终止程序。您可以通过向 set_terminate() 传递指向无参数且无返回值的回调函数的指针来设置自己的 terminate_handler。terminate()、set_terminate() 和 terminate_handler 均在 <exception> 头文件中声明。以下代码展示了其工作原理的高级概述。

```
try {
    main(argc, argv);
} catch (...) {
    if (terminate_handler != nullptr) {
        terminate_handler();
        abort();
    } else {
        terminate();
    }
}
// normal termination code
```

在对这个功能过于兴奋之前，您应该知道，您的回调函数仍然必须终止程序，否则 abort() 仍会被调用。它不能只是忽略错误。但是，您可以使用它在退出前打印一条有用的错误消息。以下是一个 main() 函数示例，该函数不捕获 readIntegerFile() 抛出的异常。相反，它将 terminate_handler 设置为一个在退出前打印错误消息的回调：

```
void myTerminate()
{
    cout << "Uncaught exception!" << endl;
    exit(1);
}

int main()
{
    vector<int> myInts;
    const string fileName = "IntegerFile.txt";
    set_terminate(myTerminate);
    readIntegerFile(fileName, myInts);
    for (size_t i = 0; i < myInts.size(); i++) {
        cout << myInts[i] << " ";
    }
    cout << endl;
    return 0;
}
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_361_0.png)

代码片段来自 ReadIntegerFile/TerminateHandler.cpp

虽然本示例未显示，但 set_terminate() 在设置新处理程序时会返回旧的 terminate_handler。terminate_handler() 适用于整个程序，因此在完成需要新 terminate_handler 的代码后，重置旧的 terminate_handler 被视为良好风格。在此例中，整个程序都需要新的 terminate_handler，因此重置它没有意义。

虽然了解 set_terminate() 很重要，但它不是一种非常有效的异常处理方法。我们建议尝试单独捕获和处理每个异常，以提供更精确的错误处理。

## 抛出列表

C++ 允许您指定函数或方法打算抛出的异常。此规范称为 *抛出列表* 或 *异常规范*。以下是前面示例中带有适当抛出列表的 `readIntegerFile()` 函数：

```
void readIntegerFile(const string& fileName, vector<int>& dest)
    throw(invalid_argument, runtime_error)
{
    // Remainder of the function is the same as before
}
```

代码片段来自 ReadIntegerFileThrowList.cpp

抛出列表显示了可以从函数抛出的异常类型。请注意，函数原型中也必须提供抛出列表：

```
void readIntegerFile(const string& fileName, vector<int>& dest)
    throw(invalid_argument, runtime_error);
```

代码片段来自 ReadIntegerFileThrowList.cpp

您不能仅根据抛出列表中不同的异常来重载函数。

如果函数或方法未指定抛出列表，则它可以抛出任何异常。您已在 `readIntegerFile()` 函数的先前实现中见过此行为。如果您想指定函数或方法不抛出任何异常，则需要像这样使用 `noexcept`：

```
void readIntegerFile(const string& fileName, vector<int>& dest) noexcept;
```

代码片段来自 ReadIntegerFileNoexcept.cpp

> `noexcept` 关键字是随 C++11 引入的。如果您的编译器尚未符合 C++11 标准，则应将 `noexcept` 关键字替换为 `throw()`。但是，请务必记住，C++11 已弃用空 `throw()` 列表，这意味着它可能会在未来的编译器中消失。

如果这种行为让您感到反直觉，您并不孤单。但是，最好接受它并继续前进。

