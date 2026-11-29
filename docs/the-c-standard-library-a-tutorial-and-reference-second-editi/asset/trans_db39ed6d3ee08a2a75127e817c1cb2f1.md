

## 处理错误代码和错误条件

对于错误代码和错误条件，C++ 标准库提供了两种不同的类型：类 std::error_code 和类 std::error_condition。这可能会让人觉得处理错误相当复杂。然而，该库的设计使得你始终可以使用对象或枚举值来比较错误代码与错误条件。例如，对于任何类型为 std::error_code 或 std::error_condition 的错误对象 ec，以下操作是可能的：

```cpp
if (ec == std::errc::invalid_argument) { // check for specific error condition
  ...
}
if (ec == std::future_errc::no_state) { // check for specific error code
  ...
}
```

因此，当仅为了检查特定错误代码或条件而处理错误时，代码与条件之间的区别并不重要。

为了能够处理错误代码和错误条件，类 std::system_error（包括其派生类 std::ios_base::failure）和类 std::future_error 提供了额外的非虚成员函数 code()，该函数返回类 std::error_code 的对象。

```cpp
namespace std {
  class system_error : public runtime_error {
  public:
    virtual const char* what() const noexcept;
    const error_code& code() const noexcept;
  };
  ...
  class future_error : public logic_error {
  public:
    virtual const char* what() const noexcept;
    const error_code& code() const noexcept;
  };
  ...
};
```

严格来说，这些声明位于不同的头文件中，且 what() 在此处未被声明为虚函数，但其虚拟性继承自基类。

然后，类 error_code 提供了获取错误某些详细信息的成员函数：

```cpp
namespace std {
  class error_code {
  public:
    ...
    const error_category& category() const noexcept;
    int value() const noexcept;
    string message() const;
    explicit operator bool() const noexcept;
    error_condition default_error_condition() const noexcept;
    ...
  };
}
```

此接口由以下设计驱动：

- 不同的库可能对不同的错误代码使用相同的整数值。因此，每个错误都有一个类别和一个值。只有在类别内部，每个值才是唯一的，并具有明确指定的含义。
- message() 产生一条相应的消息，该消息通常是 what() 对于所有异常所产生内容的一部分，尽管这不是必须的。
- operator bool() 产生是否设置了错误代码（0 是表示“无错误”的值）。在捕获异常时，此运算符通常应产生 true。
- default_error_condition() 返回相应的 error_condition，同样提供 category()、value()、message() 和 operator bool()。

```cpp
namespace std {
class error_condition {
public:
  const error_category& category() const noexcept;
  int value() const noexcept;
  string message() const;
  explicit operator bool() const noexcept;
  ...
};
...
}
```

类 std::error_category 提供以下接口：

```cpp
namespace std {
class error_category {
public:
  virtual const char* name() const noexcept = 0;
  virtual string message(int ev) const = 0;
  virtual error_condition default_error_condition(int ev) const noexcept;
  bool operator == (const error_category& rhs) const noexcept;
  bool operator != (const error_category& rhs) const noexcept;
  ...
};
}
```

这里，name() 产生类别的名称。message() 和 default_error_condition() 根据传递的值返回消息和默认错误条件（这就是相应的 error_code 成员函数所调用的内容）。运算符 == 和 != 允许你比较错误类别。

C++ 标准库定义了以下类别名称：

- "iostream" 用于类型为 ios_base::failure 的 I/O 流异常
- "generic" 用于类型为 system_error 的系统异常，其中值对应于 POSIX errno 值
- "system" 用于类型为 system_error 的系统异常，其中值不对应于 POSIX errno 值
- "future" 用于类型为 future_error 的异常

对于每个类别，都提供了返回该类别的全局函数：

```cpp
const error_category& generic_category() noexcept; // in <system_error>
const error_category& system_category() noexcept; // in <system_error>
const error_category& iostream_category(); // in <ios>
const error_category& future_category() noexcept; // in <future>
```

因此，对于错误类别对象 e，你还可以调用以下内容来判断它是否为 I/O 失败：

```cpp
if (e.code().category() == std::iostream_category())
```

以下代码演示了如何使用泛型函数处理（此处为打印）不同的异常

```cpp
// util/exception.hpp
#include <exception>
#include <system_error>
#include <future>
#include <iostream>

template <typename T>
void processCodeException (const T& e)
{
    using namespace std;
    auto c = e.code();
    cerr << "-- category: " << c.category().name() << endl;
    cerr << "-- value: " << c.value() << endl;
    cerr << "-- msg: " << c.message() << endl;
    cerr << "-- def category: " << c.default_error_condition().category().name() << endl;
    cerr << "~ def value: "
         << c.default_error_condition().value() << endl;
    cerr << "~ def msg: "
         << c.default_error_condition().message() << endl;
}
```

很可能是一个疏忽，iostream_category() 未声明为 noexcept。

```cpp
void processException()
{
    using namespace std;
    try {
        throw; // rethrow exception to deal with it here
    }
    catch (const ios_base::failure& e) {
        cerr << "~ I/O EXCEPTION: " << e.what() << endl;
        processCodeException(e);
    }
    catch (const system_error& e) {
        cerr << "~ SYSTEM EXCEPTION: " << e.what() << endl;
        processCodeException(e);
    }
    catch (const future_error& e) {
        cerr << "~ FUTURE EXCEPTION: " << e.what() << endl;
        processCodeException(e);
    }
    catch (const bad_alloc& e) {
        cerr << "~ BAD ALLOC EXCEPTION: " << e.what() << endl;
    }
    catch (const exception& e) {
        cerr << "~ EXCEPTION: " << e.what() << endl;
    }
    catch (...) {
        cerr << "~ EXCEPTION (unknown)" << endl;
    }
}
```

这允许按以下方式处理异常：

```cpp
try {
    ...
}
catch (...) {
    processException();
}
```

## 其他成员

标准异常类的其余成员用于创建、复制、赋值和销毁异常对象。

请注意，除了 `what()` 和 `code()` 之外，对于任何标准异常类，都不提供描述异常种类的其他成员。例如，没有可移植的方法来查明异常的上下文或范围错误的错误索引。因此，对异常的可移植评估只能打印从 `what()` 返回的消息：

```cpp
try {
    ...
} catch (const std::exception& error) {
    // print implementation-defined error message
    std::cerr << error.what() << std::endl;
}
...
```

唯一可能的其他评估可能是对异常确切类型的解释。例如，当抛出 bad_alloc 异常时，程序可能会尝试获取更多内存。

## 4.3.3 使用类 exception_ptr 传递异常

自 C++11 起，C++ 标准库提供了将异常存储到类型为 exception_ptr 的对象中以便稍后或在其他上下文中处理的功能：

```cpp
#include <exception>
```

```cpp
std::exception_ptr eptr; // object to hold exceptions (or nullptr)

void foo ()
{
    try {
        throw ...;
    }
    catch (...) {
        eptr = std::current_exception(); // save exception for later processing
    }
}

void bar ()
{
    if (eptr != nullptr) {
        std::rethrow_exception(eptr); // process saved exception
    }
}
```

current_exception() 返回一个指向当前正在处理的异常的 exception_ptr 对象。current_exception() 返回的值在 exception_ptr 引用它期间始终有效。rethrow_exception() 重新抛出存储的异常，使得 bar() 的行为就像在 foo() 中最初抛出的异常是在 bar() 内部发生的一样。

此功能在线程之间传递异常时特别有用（参见第 18.2.1 节，第 964 页）。

## 4.3.4 抛出标准异常

你可以在自己的库或程序中抛出标准异常。所有提供 what() 接口的逻辑错误和运行时错误标准异常类都只有针对 std::string 和（自 C++11 起）针对 const char* 的构造函数。此处传递的值将成为 what() 返回的描述。例如，类 logic_error 定义如下：

```cpp
namespace std {
class logic_error : public exception {
public:
  explicit logic_error (const string& whatString);
  explicit logic_error (const char* whatString); // since C++11
};
... 
};
```

类 std::system_error 提供了通过传递错误代码、what() 字符串和可选类别来创建异常对象的功能：

```cpp
namespace std {
class system_error : public runtime_error {
public:
  system_error (error_code ec, const string& what_arg);
  system_error (error_code ec, const char* what_arg);
  system_error (error_code ec);
  system_error (int ev, const error_category& ecat,
                const string& what_arg);
  system_error (int ev, const error_category& ecat,
                const char* what_arg);
};
... 
};
```

为了提供 error_code 对象，提供了 make_error_code() 便捷函数，它们仅接受错误代码值。

类 std::ios_base::failure 提供接受 what() 字符串和（自 C++11 起）可选 error_code 对象的构造函数。类 std::future_error 仅提供接受单个 error_code 对象的构造函数。

