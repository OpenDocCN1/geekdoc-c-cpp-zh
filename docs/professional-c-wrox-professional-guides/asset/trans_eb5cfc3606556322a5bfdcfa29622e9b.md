

如果抛出异常，则 `throw` 之后或导致抛出的调用之后的任何代码都不会执行，但控制会立即转到与抛出的异常类型匹配的正确 `catch` 块。

如果 `catch` 块没有执行控制转移（例如返回值、抛出新异常或重新抛出异常），则该 `catch` 块的最后一条语句之后将执行“其余代码”。

演示异常处理的最简单示例是避免除以零。此示例抛出类型为 `invalid_argument` 的异常，该异常需要 `<stdexcept>` 头文件。

![](img/54b594caaf7430c479dc1b5dd490a4e6_353_0.png)

```
int SafeDivide(int num, int den)
{
    if (den == 0)
        throw invalid_argument("Divide by zero");
    return num / den;
}
int main()
{
    try
    {
        cout << SafeDivide(5, 2) << endl;
        cout << SafeDivide(10, 0) << endl;
        cout << SafeDivide(3, 3) << endl;
    }
    catch (const invalid_argument& e)
    {
        cout << "Caught exception: " << e.what() << endl;
    }
    return 0;
}
```

代码片段来自 SafeDivide/SafeDivide.cpp

输出如下：

```
2
Caught exception: Divide by zero
```

`throw` 是 C++ 中的关键字，也是抛出异常的唯一方式。`throw` 行中的 `invalid_argument()` 部分表示你正在构造一个类型为 `invalid_argument` 的新对象以进行抛出。

`throw` 关键字也可用于重新抛出当前异常。例如：

![](img/54b594caaf7430c479dc1b5dd490a4e6_353_1.png)

```
void g() { throw 2; }
void f()
{
    try
    {
        g();
    }
    catch (int i)
    {
        cout << "caught in f: " << i << endl;
        throw; // rethrow
    }
}
```

```
int main()
{
    try {
        f();
    } catch (int i) {
        cout << "caught in main: " << i << endl;
    }
    return 0;
}
```

代码片段来自 Rethrow/rethrow.cpp

此示例生成以下输出：

```
caught in f: 2
caught in main: 2
```

让我们回到 readIntegerFile() 函数。最可能发生的问题是文件打开失败。这是抛出异常的完美场景。此代码抛出类型为 exception 的异常，该异常需要 <exception> 头文件。语法如下：

```
#include <exception>
void readIntegerFile(const string& fileName, vector<int>& dest)
{
    ifstream istr;
    int temp;
    istr.open(fileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        throw exception();
    }
    // Read the integers one by one and add them to the vector.
    while (istr >> temp) {
        dest.push_back(temp);
    }
}
```

代码片段来自 ReadIntegerFile/BasicExceptions.cpp

如果函数无法打开文件并执行 throw exception(); 行，则其余函数将被跳过，控制权转移到最近的异常处理程序。

在代码中抛出异常最有用的情况是你同时也编写处理异常的代码。异常处理是一种“尝试”代码块的方式，并指定另一块代码来响应可能出现的任何问题。在以下 main() 函数中，catch 语句会对 try 块内抛出的任何类型为 exception 的异常做出反应，即打印错误消息。如果 try 块在未抛出异常的情况下完成，则跳过 catch 块。你可以将 try/catch 块视为增强版的 if 语句。如果在 try 块中抛出异常，则执行 catch 块。否则，跳过它。

![](img/54b594caaf7430c479dc1b5dd490a4e6_354_0.png)

```
int main()
{
    vector<int> myInts;
    const string fileName = "IntegerFile.txt";
    try {
        readIntegerFile(fileName, myInts);
    } catch (const exception& e) {
        cerr << "Unable to open file " << fileName << endl;
        return 1;
    }

    for (size_t i = 0; i < myInts.size(); i++) {
        cout << myInts[i] << " ";
    }
    cout << endl;

    return 0;
}
```

代码片段来自 ReadIntegerFile/BasicExceptions.cpp

> 默认情况下，流不抛出异常，但你可以通过调用其 exceptions() 方法来指示流在出现错误条件时抛出异常。然而，C++ 创建者 Bjarne Stroustrup 喜欢直接处理流状态，而不是使用异常（《C++ 程序设计语言》，第三版）。本书在这方面遵循他的风格。

## 异常类型

你可以抛出任何类型的异常。前面的示例抛出类型为 exception 的对象，但异常不必是对象。你可以像这样抛出一个简单的 int：

```
void readIntegerFile(const string& fileName, vector<int>& dest)
{
    // Code omitted
    istr.open(fileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        throw 5;
    }
    // Code omitted
}
```

代码片段来自 ReadIntegerFile/ThrowInt.cpp

然后还需要更改 catch 语句：

```
try {
    readIntegerFile(fileName, myInts);
} catch (int e) {
    cerr << "Unable to open file " << fileName << endl;
    return 1;
}
```

代码片段来自 ReadIntegerFile/ThrowInt.cpp

或者，你可以抛出一个 char* C 风格字符串。这种技术有时很有用，因为字符串可以包含关于异常的信息。

```
void readIntegerFile(const string& fileName, vector<int>& dest)
{
    // Code omitted
    istr.open(fileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        throw "Unable to open file";
    }
    // Code omitted
}
```

代码片段来自 ReadIntegerFile/ThrowCharStar.cpp

当你捕获 char* 异常时，可以打印结果：

```
try {
    readIntegerFile(fileName, myInts);
} catch (const char* e) {
    cerr << e << endl;
}
return 1;
```

代码片段来自 ReadIntegerFile/ThrowCharStar.cpp

> 在现代编程中，应避免使用 8 位 char* C 风格字符串。应使用在第 14 章中详细讨论的 Unicode 字符串。

尽管有前面的示例，但通常应将对象作为异常抛出，原因有二：

- 对象通过其类名传递信息。
- 对象可以存储信息，包括描述异常的字符串。

C++ 标准库定义了许多预定义异常类，你也可以编写自己的异常类。详情将在本章后面介绍。

## 通过 const 和引用捕获异常对象

在前面的示例中，readIntegerFile() 抛出类型为 exception 的对象，catch 行如下：

```
} catch (const exception& e) {
```

但是，没有要求通过 const 引用捕获对象。你可以按值捕获对象，如下所示：

```
} catch (exception e) {
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_357_0.png)

代码片段来自 ReadIntegerFileCatchByValue.cpp

或者，你可以通过引用（不带 const）捕获对象：

```
} catch (exception& e) {
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_357_1.png)

代码片段来自 ReadIntegerFileCatchByNonConstReference.cpp

此外，如你在 char* 示例中所见，你可以捕获异常指针，前提是抛出的是异常指针。

> 建议通过 const 引用捕获异常。

## 抛出和捕获多个异常

文件打开失败不是 readIntegerFile() 可能遇到的唯一问题。如果数据格式不正确，从文件读取数据可能会导致错误。以下是 readIntegerFile() 的一个实现，如果无法打开文件或正确读取数据，则抛出异常：

```
void readIntegerFile(const string& fileName, vector<int>& dest)
{
    ifstream istr;
    int temp;
    istr.open(fileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        throw exception();
    }
    // Read the integers one by one and add them to the vector.
    while (istr >> temp) {
        dest.push_back(temp);
    }
    if (istr.eof()) {
        // We reached the end-of-file.
        istr.close();
    }
```

