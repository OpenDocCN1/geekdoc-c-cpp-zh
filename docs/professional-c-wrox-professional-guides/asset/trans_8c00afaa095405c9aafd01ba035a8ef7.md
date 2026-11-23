
除基础异常类之外的所有异常类都要求你在构造函数中设置由 what() 返回的字符串。这就是为什么你必须在 runtime_error 和 invalid_argument 的构造函数中指定一个字符串。既然你知道这些字符串的用途，就可以让它们更有用。下面是一个示例，其中字符串用于将完整的错误消息传回给调用者：

![](img/54b594caaf7430c479dc1b5dd490a4e6_368_0.png)

```cpp
void readIntegerFile(const string& fileName, vector<int>& dest)
    throw (invalid_argument, runtime_error)
{
    ifstream istr;
    int temp;
    istr.open(fileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        string error = "Unable to open file " + fileName;
        throw invalid_argument(error);
    }
    // Read the integers one by one and add them to the vector.
    while (istr >> temp) {
        dest.push_back(temp);
    }
    if (istr.eof()) {
        // We reached the end-of-file.
        istr.close();
    } else {
        // Some other error. Throw an exception.
        istr.close();
        string error = "Unable to read file " + fileName;
        throw runtime_error(error);
    }
}

int main()
{
    // Code omitted
    try {
        readIntegerFile(fileName, myInts);
    } catch (const invalid_argument& e) {
        cerr << e.what() << endl;
        return 1;
    } catch (const runtime_error& e) {
        cerr << e.what() << endl;
        return 1;
    }
    // Code omitted
}
```

代码片段来自 ExceptionsAndPolymorphismUsingWhat.cpp

## 在类层次结构中捕获异常

异常层次结构最令人兴奋的特性是你可以以多态方式捕获异常。例如，如果你查看 main() 中 readIntegerFile() 调用后面的两个 catch 语句，你会发现它们除了所处理的异常类之外完全相同。幸运的是，invalid_argument 和 runtime_error 都是 exception 的子类，因此你可以用一个针对 exception 类的 catch 语句来替换这两个 catch 语句：

![](img/54b594caaf7430c479dc1b5dd490a4e6_369_0.png)

```cpp
try {
    readIntegerFile(fileName, myInts);
} catch (const exception& e) {
    cerr << e.what() << endl;
    return 1;
}
```

代码片段来自 ExceptionsAndPolymorphism\CatchingPolymorphicallyCorrectOne.cpp

针对异常引用的 catch 语句匹配 exception 的任何子类，包括 invalid_argument 和 runtime_error。请注意，在异常层次结构中越高的位置捕获异常，错误处理就越不具体。你通常应该尽可能在具体的层次上捕获异常。

![](img/54b594caaf7430c479dc1b5dd490a4e6_369_1.png)

> 当你以多态方式捕获异常时，请确保按引用捕获。如果按值捕获异常，可能会遇到对象切片（slicing），在这种情况下，你会丢失对象中的信息。有关对象切片的详细信息，请参见第 8 章。

当使用多个 catch 子句时，catch 子句将按照它们在代码中出现的语法顺序进行匹配；第一个匹配的获胜。如果一个 catch 比后面的一个更包容，它将首先匹配，而更严格的、后来的那个根本不会被执行。因此，你应该将 catch 子句按从最严格到最不严格的顺序排列。例如，假设你想显式捕获 readIntegerFile() 中的 invalid_argument，但将通用的 exception 匹配留给任何其他异常。正确的做法如下：

![](img/54b594caaf7430c479dc1b5dd490a4e6_369_2.png)

```cpp
try {
    readIntegerFile(fileName, myInts);
} catch (const invalid_argument& e) { // List exception subclass first.
    // Take some special action for invalid filenames.
} catch (const exception& e) { // Now list exception
    cerr << e.what() << endl;
    return 1;
}
```

代码片段来自 ExceptionsAndPolymorphism\CatchingPolymorphicallyCorrectTwo.cpp

第一个 catch 语句捕获 invalid_argument 异常，第二个捕获任何其他类型为 exception 的异常。但是，如果你颠倒 catch 语句的顺序，你就得不到相同的结果：

![](img/54b594caaf7430c479dc1b5dd490a4e6_370_0.png)

```cpp
try {
    readIntegerFile(fileName, myInts);
} catch (const exception& e) { // BUG: catching superclass first!
    cerr << e.what() << endl;
    return 1;
} catch (const invalid_argument& e) {
    // Take some special action for invalid filenames.
}
```

按此顺序，任何继承自 exception 类的异常都会被第一个 catch 语句捕获；第二个 catch 子句永远不会被执行。有些编译器在这种情况下会发出警告，但你不应该依赖它。

## 编写你自己的异常类

编写你自己的异常类有两个优势。

- 1. C++ 标准库中的异常数量有限。与其使用名称通用的异常类（例如 runtime_error），不如创建名称对你程序中特定错误更有意义的类。

- 2. 你可以向这些异常添加自己的信息。标准层次结构中的异常只允许你设置一个错误字符串。你可能希望在异常中传递不同的信息。

我们建议你编写的所有异常类都直接或间接继承自标准 exception 类。如果项目中的每个人都遵循这条规则，你就知道程序中的每个异常都将是 exception 的子类（假设你没有使用违反此规则的第三方库）。这条准则使通过多态进行异常处理变得容易得多。

例如，invalid_argument 和 runtime_error 不能很好地捕获 readIntegerFile() 中的文件打开和读取错误。你可以为文件错误定义自己的错误层次结构，从一个通用的 FileError 类开始：

![](img/54b594caaf7430c479dc1b5dd490a4e6_370_1.png)

```cpp
class FileError : public runtime_error
{
public:
    FileError(const string& fileIn)
        : runtime_error(""), mFile(fileIn) {}
    virtual const char* what() const noexcept { return mMsg.c_str(); }
protected:
    string getFileName() { return mFile; }
    string mFile, mMsg;
};
```

作为一名良好的编程公民，你应该将 FileError 纳入标准异常层次结构。将其作为 runtime_error 的子类似乎是合适的。当你编写 runtime_error（或标准层次结构中任何其他异常）的子类时，你需要重写 what() 方法，其原型如所示，并且应该返回一个在对象销毁前始终有效的 const char* 字符串。对于 FileError，这个字符串来自 mMsg 数据成员，该成员在构造函数中设置为 ""。FileError 的子类如果想要不同的消息，必须将这个 mMsg 字符串设置为不同的内容。

通用的 FileError 类还包含一个文件名和用于访问该文件名的访问器。

readIntegerFile() 中的第一个异常情况是文件无法打开。因此，你可能希望编写一个 FileError 的 FileOpenError 子类：

```cpp
class FileOpenError : public FileError
{
public:
    FileOpenError(const string& fileNameIn);
};
FileOpenError::FileOpenError(const string& fileNameIn) : FileError(fileNameIn)
{
    mMsg = "Unable to open " + fileNameIn;
}
```

代码片段来自 ExceptionsAndPolymorphism/WritingExceptions.cpp

![](img/54b594caaf7430c479dc1b5dd490a4e6_371_0.png)

FileOpenError 将 mMsg 字符串更改为表示文件打开错误。

readIntegerFile() 中的第二个异常情况是文件无法正确读取。为这个异常包含文件中的错误行号、文件名以及 what() 返回的错误消息字符串可能很有用。下面是 FileError 的 FileReadError 子类：

```cpp
class FileReadError : public FileError
{
public:
    FileReadError(const string& fileNameIn, int lineNumIn);
    int getLineNum() { return mLineNum; }
protected:
    int mLineNum;
};
FileReadError::FileReadError(const string& fileNameIn, int lineNumIn)
: FileError(fileNameIn), mLineNum(lineNumIn)
{
    ostringstream ostr;
    ostr << "Error reading " << fileNameIn << " at line " << lineNumIn;
    mMsg = ostr.str();
}
```

代码片段来自 ExceptionsAndPolymorphism/WritingExceptions.cpp

![](img/54b594caaf7430c479dc1b5dd490a4e6_371_1.png)
