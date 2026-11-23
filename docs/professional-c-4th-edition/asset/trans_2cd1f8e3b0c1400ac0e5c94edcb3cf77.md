

建议你编写的所有异常类都直接或间接继承自标准异常类。如果项目中的每个人都遵循这条规则，你就知道程序中的每个异常都将派生自 `exception`（假设你没有使用违反此规则的第三方库）。此准则使通过多态性进行异常处理变得容易得多。

例如，`invalid_argument` 和 `runtime_error` 并不能很好地捕获 `readIntegerFile()` 中的文件打开和读取错误。你可以为文件错误定义自己的错误层次结构，从通用的 `FileError` 类开始：

```cpp
class FileError : public exception
{
public:
    FileError(string_view fileName) : mFileName(fileName) {}

    virtual const char* what() const noexcept override {
        return mMessage.c_str();
    }

    string_view getFileName() const noexcept { return mFileName; }

protected:
    void setMessage(string_view message) { mMessage = message; }

private:
    string mFileName;
    string mMessage;
};
```

作为良好的编程公民，你应该将 `FileError` 作为标准异常层次结构的一部分。将其集成作为 `exception` 的子类似乎很合适。当你从 `exception` 派生时，可以覆盖 `what()` 方法，其原型如所示，并且必须返回一个 const `char*` 字符串，该字符串在对象销毁前始终有效。对于 `FileError`，此字符串来自 `mMessage` 数据成员。`FileError` 的派生类可以使用受保护的 `setMessage()` 方法设置消息。通用的 `FileError` 类还包含一个文件名，以及一个用于该文件名的公共访问器。

`readIntegerFile()` 中的第一个异常情况发生在无法打开文件时。因此，你可能希望编写一个从 `FileError` 派生的 `FileOpenError` 异常：

```cpp
class FileOpenError : public FileError
{
public:
    FileOpenError(string_view fileName) : FileError(fileName)
    {
        setMessage("Unable to open "s + fileName.data());
    }
};
```

`FileOpenError` 异常将 `mMessage` 字符串更改为表示文件打开错误。

`readIntegerFile()` 中的第二个异常情况发生在无法正确读取文件时。此异常包含文件中的错误行号，以及 `what()` 返回的错误消息字符串中的文件名，这可能很有用。以下是从 `FileError` 派生的 `FileReadError` 异常：

```cpp
class FileReadError : public FileError
{
public:
    FileReadError(string_view fileName, size_t lineNumber)
        : FileError(fileName), mLineNumber(lineNumber)
    {
        ostringstream ostr;
        ostr << "Error reading " << fileName << " at line "
             << lineNumber;
        setMessage(ostr.str());
    }

    size_t getLineNumber() const noexcept { return mLineNumber; }

private:
    size_t mLineNumber;
};
```

当然，为了正确设置行号，你需要修改 `readIntegerFile()` 函数以跟踪读取的行数，而不是直接读取整数。以下是使用新异常的新 `readIntegerFile()` 函数：

```cpp
vector<int> readIntegerFile(string_view fileName)
{
    ifstream inputStream(fileName.data());
    if (inputStream.fail()) {
        // We failed to open the file: throw an exception
        throw FileOpenError(fileName);
    }

    vector<int> integers;
    size_t lineNumber = 0;
    while (!inputStream.eof()) {
        // Read one line off of the file
        string line;
        getline(inputStream, line);
        ++lineNumber;

        // Create a string stream out of the line
        istringstream lineStream(line);

        // Read the integers one-by-one and add them to a vector
        int temp;
        while (lineStream >> temp) {
            integers.push_back(temp);
        }

        if (!lineStream.eof()) {
            // We did not reach the end of the string stream.
            // This means that some error occurred while reading this line.
            // Throw an exception.
            throw FileReadError(fileName, lineNumber);
        }
    }
    return integers;
}
```

现在，调用 `readIntegerFile()` 的代码可以使用多态性来捕获 `FileError` 类型的异常，如下所示：

```cpp
try {
    myInts = readIntegerFile(fileName);
} catch (const FileError& e) {
    cerr << e.what() << endl;
    return 1;
}
```

编写其对象将用作异常的类时有一个技巧。当一段代码抛出异常时，抛出的对象或值会被移动或复制，使用移动构造函数或复制构造函数。因此，如果你编写的类的对象将作为异常抛出，你必须确保这些对象可复制和/或可移动。这意味着如果你有动态分配的内存，你的类必须有析构函数，但也必须有复制构造函数和复制赋值运算符，和/或移动构造函数和移动赋值运算符，参见第 9 章。

> 警告 作为异常抛出的对象总是至少被移动或复制一次。

异常可能被复制多次，但前提是你按值而不是按引用捕获异常。

> 注意 按引用（最好是 const 引用）捕获异常对象，以避免不必要的复制。

## 嵌套异常

在处理第一个异常期间，可能会触发第二个异常情况，从而需要抛出第二个异常。不幸的是，当你抛出第二个异常时，你当前正在尝试处理的第一个异常的所有信息都将丢失。C++ 为这个问题提供的解决方案称为嵌套异常，它允许你在新异常的上下文中嵌套一个已捕获的异常。如果你调用第三方库中的某个函数，该函数抛出某种类型 a 的异常，但你代码中只想要另一种类型 b 的异常，这也很有用。在这种情况下，你捕获库中的所有异常，并将它们嵌套在类型 B 的异常中。

你使用 `std::throw_with_nested()` 来抛出一个在其中嵌套了另一个异常的异常。第二个异常的捕获处理程序可以使用 `dynamic_cast()` 来访问表示第一个异常的 `nested_exception`。以下示例演示了嵌套异常的用法。此示例定义了一个 `MyException` 类，它从 `exception` 派生，并在其构造函数中接受一个字符串。

```cpp
class MyException : public std::exception
{
public:
    MyException(string_view message) : mMessage(message) {}
    virtual const char* what() const noexcept override {
        return mMessage.c_str();
    }
private:
    string mMessage;
};
```

当你正在处理第一个异常并且需要抛出一个在其中嵌套了第一个异常的第二个异常时，你需要使用 `std::throw_with_nested()` 函数。以下 `doSomething()` 函数抛出一个 `runtime_error`，该异常会在捕获处理程序中立即被捕获。捕获处理程序写入一条消息，然后使用 `throw_with_nested()` 函数抛出一个在其中嵌套了第一个异常的第二个异常。请注意，异常的嵌套是自动发生的。预定义的 `__func__` 变量在第 1 章中讨论。

```cpp
void doSomething()
{
    try
    {
        throw runtime_error("Throwing a runtime_error exception");
    }
    catch (const runtime_error& e) {
        cout << __func__ << " caught a runtime_error" << endl;
        cout << __func__ << " throwing MyException" << endl;
        throw_with_nested(
            MyException("MyException with nested runtime error"));
    }
}
```

以下 `main()` 函数演示了如何处理带有嵌套异常的异常。代码调用 `doSomething()` 函数，并有一个针对 `MyException` 类型异常的捕获处理程序。当它捕获此类异常时，会写入一条消息，然后使用 `dynamic_cast()` 来访问嵌套异常。如果内部没有嵌套异常，结果将是一个空指针。如果内部有嵌套异常，则会在 `nested_exception` 上调用 `rethrow_nested()` 方法。这将导致嵌套异常被重新抛出，然后你可以在另一个 try/catch 块中捕获它。

```cpp
int main()
{
    try
    {
        doSomething();
    }
    catch (const MyException& e) {
        cout << __func__ << " caught MyException: " << e.what() << endl;
    }
}
```

