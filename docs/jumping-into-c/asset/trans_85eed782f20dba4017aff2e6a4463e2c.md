

异常并抛出它？创建异常类并无特殊之处——它只是一个普通类。你可以将认为重要的任何字段放入该异常中，并提供访问器方法以读取关于异常的信息。典型的异常将具有如下接口：

```
class Exception
{
public:
    virtual ~Exception () = 0;
    virtual int getErrorCode () = 0;
    virtual string getErrorReport () = 0;
};
```

然后，每种特定的错误都将从 Exception 继承并实现这些虚方法：

```
class FileNotFoundException : public Exception
{
public:
    FileNotFoundException (int err_code, const string& details)
        : _err_code( err_code )
        , _details( details )
    {}

    virtual ~FileNotFoundException ()
    {}

    virtual int getErrorCode ()
    {
        return _err_code;
    }

    virtual string getErrorReport ()
    {
        return _details;
    }

private:
    int _err_code;
    string _details;
};
```

然后，你可以像构造该类的实例一样抛出异常：

```
throw FileNotFoundException( 1, "File not found" );
```

将所有异常都继承自一个共同基类的一个优势是，异常可以由超类捕获。例如，你可以写：

```
catch ( const Exception& e )
{
}
```

它将捕获任何从 Exception 类继承的异常。使用精心定义的异常层次结构，可以让你编写在单个 catch 块中处理各种错误的代码。例如，所有输入和输出错误都可能继承自名为 IOException 的类，从而允许将所有 IO 异常作为一个单元处理——而在需要不同子类进行不同处理的特定情况下，代码仍然可以捕获 IOException 的特定子类。

标准库中原生 C++ 构造的标准超类异常是 std::exception。你不必以此作为父类定义自己的异常层次结构，但如果你正在使用标准库，那么将 std::exception 作为共同基类是有意义的，这样你就可以用它来捕获程序中抛出的所有异常——无论是标准库抛出的还是你自己的代码抛出的。

## 异常规范

好吧，当你遇到错误时可以抛出异常，如果你知道函数会失败，就可以捕获异常。但你究竟如何知道一个函数是否会抛出异常呢？在 C++ 中，你可以使用 **抛出规范** 来指定你预期函数可能抛出的异常。抛出规范是一个异常列表（可能为空），出现在函数声明和函数定义的末尾。

在头文件中：

```
void canFail () throw (FileNotFoundException) ;
void cannotFail () throw () ;
```

在 cpp 文件中：

```
void canFail () throw (FileNotFoundException)
{
     throw FileNotFoundException();
}

void cannotFail () throw ()
{
}
```

异常规范的问题在于，**它们不会在编译时检查**；它们只在运行时检查。更糟的是，如果函数抛出了未预期的异常，你的程序可能会立即终止。这意味着你不能真正依赖异常规范的准确性，但你肯定可以预期它们会导致程序崩溃。一些工具，例如 PC-Lint <http://www.gimpel.com/html/pclt.htm>，提供异常的编译时检查，并缓解人们对异常规范的许多问题。在新的 C++ 标准 C++11 中，完整的异常规范已被弃用，这意味着它们不太可能继续作为语言的一部分存在。84

84 规范保留了声明函数绝不抛出异常的能力，这有时可以提高性能。

## 异常的优点

异常的两个主要好处是：通过将所有错误处理逻辑放入单个 catch 块，而不是进行许多返回码检查，从而简化错误处理逻辑；以及通过提供比错误代码更多的信息来改进错误报告。

第一个好处是允许在单个 catch 块中处理错误，可以将这样的代码：

```
if ( funcCall1() == ERROR )
{
    // handle error
}
if ( funcCall2() == ERROR )
{
    // handle error
}
if ( funcCall3() == ERROR )
{
    // handle error
}
```

变为

```
try
{
    funcCall1();
    funcCall2();
    funcCall3();
}
catch ( const Exception& e )
{
    // handle error
}
```

所有错误处理代码都在一个地方，主线用例非常易于遵循。

第二个好处是允许错误报告附加信息，这也非常有用。使用错误代码时，你只能得到，嗯，错误代码。使用异常时，每个错误都可以提供关于错误的附加信息。例如，`FileNotFoundException` 可以包含文件名。

## 异常的滥用

虽然异常是报告错误的绝佳工具，但由于其能够从函数立即返回到堆栈上较早调用者的能力，它们也可能被滥用。通常，你不应该使用异常来处理预期的非错误情况。例如，理论上你可以使用异常来返回函数的结果，而不是返回一个值。但这既比返回慢得多（处理抛出的异常有一些运行时开销），又会令人困惑。如前所述，使用异常报告错误可以简化函数的主线逻辑。如果你开始将异常作为主线逻辑的一部分，那么你就会失去这种简洁性。

让我们看看如何将使用异常处理主线用例的代码重写为不使用异常，以解析器代码片段为例。解析器是一段读取定义良好的语言（例如 HTML）并解释其结构的代码。解析器通常会有用于解析程序结构单个元素的函数。例如，在 HTML 中可能有用于解析链接和表格的函数。

编写解析器的一种方法是让每个函数 `parseLink` 和 `parseTable` 报告它们是否能够解析下一段文本，如果不能则使用异常：

```
try
{
    parseLink();
    return;
}
catch ( const ParseException& e )
{   // not a link, try the next type
    try
    {
        parseTable();
        return;
    }
    catch ( const ParseException& e )
    {   // not a table, try the next type
    }
}
```

这里的问题是，如果下一段文本既不是链接也不是表格，那并不是错误，而是正常情况。最好这样编写解析器：

```
if ( expectLink() )
{
    parseLink();
}
else if ( expectTable() )
{
    parseTable();
}
```

由于 HTML 通常在几个字符内就指示页面上的下一个元素是什么，你可以轻松编写方法来检查文档的下一部分是链接还是表格，现在你有简单的 if 语句，而不是复杂的异常。

## 异常总结

异常是一种干净的错误报告方式，无需在代码中到处添加特定的错误处理逻辑。得益于栈展开和清理对象的析构函数，异常让你的大部分代码都关注算法的主线逻辑，而不是检查错误代码。

抛出异常确实有一些性能影响，因此你应该在发生错误时使用异常，而不是作为算法控制流的一部分。例如，如果解析器读取到已知始终无效的字符，它可能会抛出异常；但对于可能是文件正常格式一部分的情况，不应该抛出异常。这样可以明确哪些情况是真正的错误。它还通过仅在真正出现问题的罕见情况下运行异常处理，确保代码的最佳性能。这些情况几乎总是导致算法终止，

