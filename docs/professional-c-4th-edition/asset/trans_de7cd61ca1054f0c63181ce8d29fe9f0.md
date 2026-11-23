

将错误传递给处理它的代码。异常也可用于传递非错误信息，尽管许多程序员认为这是对异常机制的滥用。

> 异常处理可以跳过调用栈的多个层级。也就是说，一个函数可以处理发生在栈下方多个函数调用处的错误，而中间函数无需编写错误处理代码。返回码要求调用栈的每个层级在上一层级之后显式清理。

在某些编译器中（如今已越来越少），异常处理会为任何带有异常处理程序的函数增加微小的开销。对于大多数现代编译器，存在一种权衡：在不抛出异常的情况下几乎没有开销，而在实际抛出异常时只有轻微开销。这种权衡并非坏事，因为抛出异常应该是例外情况。

C++ 中并未强制执行异常处理。例如，在 Java 中，如果函数未指定可能抛出的异常列表，则不允许抛出任何异常。而在 C++ 中，情况正好相反：函数可以抛出任何它想抛出的异常，除非它指定不会抛出任何异常（使用 noexcept 关键字）！

## 建议

我推荐将异常作为一种有用的错误处理机制。我认为异常提供的结构和错误处理形式化所带来的好处，超过了其不太理想的方面。因此，本章余下部分将聚焦于异常。此外，许多流行的库，如标准库和 Boost，都使用异常，因此你需要做好处理它们的准备。

## 异常机制

文件输入和输出中经常会出现异常情况。以下是一个打开文件、从文件中读取整数列表，并将整数以 std::vector 数据结构返回的函数。缺乏错误处理应该会让你一眼看出。

```cpp
vector<int> readIntegerFile(string_view fileName)
{
    ifstream inputStream(fileName.data());
    // Read the integers one-by-one and add them to a vector.
    vector<int> integers;
    int temp;
    while (inputStream >> temp) {
        integers.push_back(temp);
    }
    return integers;
}
```

以下行会从 ifstream 中持续读取值，直到到达文件末尾或发生错误：

```cpp
while (inputStream >> temp) {
```

如果 >> 运算符遇到错误，它会设置 ifstream 对象的失败位。在这种情况下，bool() 转换运算符返回 false，while 循环终止。流在第 13 章中有更详细的讨论。

你可能会这样使用 readIntegerFile()：

```cpp
const string fileName = "IntegerFile.txt";
vector<int> myInts = readIntegerFile(fileName);
for (const auto& element : myInts) {
    cout << element << " ";
}
cout << endl;
```

本节余下部分将向你展示如何使用异常添加错误处理，但首先，我们需要更深入地了解如何抛出和捕获异常。

### 抛出和捕获异常

使用异常需要在程序中提供两部分：一个 try/catch 构造用于处理异常，以及一个 throw 语句用于抛出异常。两者都必须以某种形式存在，异常机制才能工作。然而，在许多情况下，throw 发生在某个库（包括 C++ 运行时）的深处，程序员永远看不到它，但仍需使用 try/catch 构造来做出反应。

try/catch 构造如下所示：

```cpp
try {
    // ... code which may result in an exception being thrown
} catch (exception-type1 exception-name) {
    // ... code which responds to the exception of type 1
} catch (exception-type2 exception-name) {
    // ... code which responds to the exception of type 2
}
// ... remaining code
```

可能导致抛出异常的代码可能直接包含一个 throw。它也可能调用一个函数，该函数要么直接抛出异常，要么通过未知数量的调用层级调用一个抛出异常的函数。

如果未抛出异常，catch 块中的代码不会执行，随后的“其余代码”将紧跟在 try 块中执行的最后一条语句之后。

如果抛出了异常，throw 之后或导致 throw 的调用之后的任何代码都不会执行；相反，控制权会立即转移到适当的 catch 块，具体取决于抛出的异常类型。

如果 catch 块不执行控制转移——例如，通过返回值、抛出新异常或重新抛出异常——则“其余代码”将在该 catch 块的最后一条语句之后执行。

演示异常处理的最简单示例是避免除以零。此示例抛出类型为 std::invalid_argument 的异常，需要包含 <stdexcept> 头文件：

```cpp
double SafeDivide(double num, double den)
{
    if (den == 0)
        throw invalid_argument("Divide by zero");
    return num / den;
}

int main()
{
    try {
        cout << SafeDivide(5, 2) << endl;
        cout << SafeDivide(10, 0) << endl;
        cout << SafeDivide(3, 3) << endl;
    } catch (const invalid_argument& e) {
        cout << "Caught exception: " << e.what() << endl;
    }

    return 0;
}
```

输出如下：

```
2.5
Caught exception: Divide by zero
```

throw 是 C++ 中的关键字，也是抛出异常的唯一方式。throw 行中的 invalid_argument() 部分表示你正在构造一个类型为 invalid_argument 的新对象以供抛出。它是 C++ 标准库提供的标准异常之一。所有标准库异常构成一个层次结构，将在本章后面讨论。层次结构中的每个类都支持一个 what() 方法，该方法返回一个描述异常的 const char* 字符串。这就是你在异常构造函数中提供的字符串。

让我们回到 readIntegerFile() 函数。最可能发生的问题是文件打开失败。这是抛出异常的完美场景。此代码抛出类型为 std::exception 的异常，需要包含 <exception> 头文件。语法如下所示：

```cpp
vector<int> readIntegerFile(string_view fileName)
{
    ifstream inputStream(fileName.data());
    if (inputStream.fail()) {
        // We failed to open the file: throw an exception
        throw exception();
    }

    // Read the integers one-by-one and add them to a vector
    vector<int> integers;
    int temp;
    while (inputStream >> temp) {
        integers.push_back(temp);
    }

    return integers;
}
```

> 注意 始终在代码文档中记录函数可能抛出的异常，因为你的函数的用户需要知道可能抛出哪些异常，以便妥善处理它们。

如果函数无法打开文件并执行 throw exception(); 行，则函数的其余部分将被跳过，控制权转移到最近的异常处理程序。

在你的代码中抛出异常，最有用的情况是你同时也编写处理异常的代码。异常处理是一种“尝试”代码块的方式，并指定另一块代码来响应可能发生的任何问题。在以下 main() 函数中，catch 语句会响应 try 块中抛出的任何类型为 exception 的异常，方法是打印一条错误消息。如果 try 块在未抛出异常的情况下完成，则会跳过 catch 块。你可以将 try/catch 块视为加强版的 if 语句。如果在 try 块中抛出异常，则执行 catch 块。否则，跳过它。

```cpp
int main()
{
    const string fileName = "IntegerFile.txt";
    vector<int> myInts;
    try {
        myInts = readIntegerFile(fileName);
    } catch (const exception& e) {
        cerr << "Unable to open file " << fileName << endl;
        return 1;
    }
    for (const auto& element : myInts) {
        cout << element << " ";
    }
    cout << endl;
    return 0;
}
```

> 注意 尽管默认情况下流不会抛出异常，但你可以通过调用流的 exceptions() 方法来指示流在出现错误条件时抛出异常。然而，大多数编译器在抛出的流异常中提供无用的信息。对于此类编译器，直接处理流状态可能比使用异常更好。本书不使用流异常。

### 异常类型

你可以抛出任何类型的异常。前面的示例抛出一个类型为 std::exception 的对象，但异常不必是对象。你可以像这样抛出一个简单的 int：

```cpp
vector<int> readIntegerFile(string_view fileName)
{
    ifstream inputStream(fileName.data());
```

