

常见。访问者应利用类型特性来管理各种类型，因为精确的值类型是实现定义的。

- 复杂度：格式化参数的潜在值类型数量对可调用对象的调用没有影响。

### 示例

```cpp
auto uint_value = visit([] (auto value) {
if constexpr
(is_unsigned_v<decltype(value)>>)
return value;
return 0;
}, arg);
```

## 类模板 arg_store

- template <class Context, class ...Args>

```cpp
class arg_store;
```

格式化参数或其引用存储在类型为 arg_store 的对象中。

## 类模板 basic_args

- template <class Context>

```cpp
class basic_args {
public:
typedef implementation-defined
size_type;

basic_args() noexcept;
template <class ...Args>
basic_args(const arg_store<Context,
Args...>& store);
basic_arg<Context> operator[](size_type i) const;
};
```

通过类型为 basic_args 的对象提供对格式化参数的访问。在复制 basic_args 对象时，不会复制参数。

- basic_args() noexcept;
  效果：构造一个空的 basic_args 对象。
  后条件：(*this)[0]。

- template <class ...Args>
  basic_args(const arg_store<Context, Args...>& store);
  效果：构造一个 basic_args 对象，使你可以访问 store 的参数。

- basic_arg<Context> operator[](size_type i) const;
  要求：i <= basic_args 对象表示的格式化参数数量。
  返回：如果 i 是参数的数量，则 basic_arg 对象表示索引 i 处的参数。否则，返回一个空的 basic_arg 对象。

## 函数模板 make_args

- template <class ...Args>

```cpp
arg_store<Context, Args...> make_args(const Char&... args);
```

效果：该方法返回一个 arg_store 对象，其中包含指向 args 格式化参数的指针或其副本。

返回：使用格式化参数创建 arg_store 对象。

## 格式化上下文

- template <class Char>

```cpp
class basic_context {
public:
    typedef Char char_type;
    typedef basic_args<basic_context> args_type;

    basic_context(const Char* format_str,
                  args_type args);

    const Char* ptr();

    args_type args() const;
};
```

Basic_context 是一种用户定义的类型格式化上下文，它提供对格式化参数以及已解析格式字符串中当前位置的访问。

- basic_context(const Char* format_str, args_type args);
  构造一个包含指向格式化参数和格式字符串的指针的 basic 上下文对象。
  后条件：ptr() == format_str。

- const Char*& ptr();
  以指针形式返回正在解析的格式字符串中的当前位置。

- args_type args() const;
  返回传递给 basic_context 函数对象的 args 对象的副本。

## 格式化缓冲区

- template <class Char>

```cpp
class basic_buffer {
public:
    typedef implementation-defined
    size_type;

    virtual ~basic_buffer();

    size_type size() const noexcept;
    size_type capacity() const noexcept;

    void resize(size_type sz);
    void reserve(size_type n);

    Char* data() noexcept;
    const Char* data() const noexcept;

    void push_back(const Char& x);

    template <class InputIterator>
    void append(InputIterator first,
    InputIterator last);
    virtual locale locale() const;
protected:
    basic_buffer() noexcept;
    void set(Char* s, size_type n)
    noexcept;
    virtual void grow(size_type n) = 0;
};
```

## 格式字符串

- template <class Char>

```cpp
class basic_cstring_view {
public:
basic_cstring_view(const basic_string_view<Char>& str);
basic_cstring_view(const Char* str);
const Char* c_str() const noexcept;
};
```

## 用户定义的类型

如果格式字符串引用用户定义的类型对象，如下所示：

```cpp
X x;
string s = format("{}", x);
```

buf、x、ctx，其中 buf 是格式化缓冲区的引用，x 是 const 引用，ctx 是格式化上下文的引用。在已解析的格式字符串中，ptr() 将指向以下位置之一：

- ? 当前参数的 format-spec 之前
- ' 如果不存在 format-spec。

格式化值函数应读取 format-spec，格式化参数，并将 ctx.ptr() 推进到 "}"，这将终止当前参数的替换字段。

## 错误报告

```cpp
class format_error : public runtime_error
{
public:
    explicit format_error(const string&
    what_arg);
    explicit format_error(const char*
    what_arg);
};
```

类 format_error 指定了格式化库遇到错误时抛出的异常对象的类型。

在本章中，我们学习了如何在数值类型和字符串类型之间转换数据、数值类型的限制和其他属性，以及如何创建已处理和原始用户定义字面量。我们还学习了如何开发字符串辅助库，以及 std::format 用于格式化文本。

## 探索 C++ 函数

### 本章内容

- 默认和删除的函数
- Lambda 表达式和标准算法
- 编写带有可变数量参数的函数模板
- 使用折叠表达式简化可变参数函数模板
- 实现高阶函数 Map 和 Fold

在上一章中，我们学习了如何在数值类型和字符串类型之间转换数据、数值类型的限制和其他属性，以及如何在本章中创建已处理和原始用户定义字面量。我们还学习了如何开发字符串辅助库，以及 std::format 用于格式化文本。

在本章中，我们将把注意力转向 C++ 函数等主题，包括函数处理、表达式等。

## 默认函数的定义是什么？

显式默认函数声明是 C++11 标准引入的一种新的函数声明类型，它允许你通过在函数声明末尾追加“=default”说明符来定义显式默认函数。这会导致编译器为显式默认函数创建默认实现，这些实现比人工实现更高效。当我们定义参数化函数对象时，编译器不会构建默认函数对象。在这种情况下，我们可以使用默认说明符来构造一个默认对象。下面的代码演示了如何操作：

### 示例

```cpp
#include <iostream>
using namespace std;

class B {
public:
// A user-defined
// parameterized constructor
B(int y)
{
    cout << " Parameterized constructor";
}

// Using the default specifier to instruct
B() = default;
};

int main()
{
// executes using defaulted constructor
B b;
// uses parameterized constructor
B y(1);
return 0;
}
```

### 输出

参数化构造函数

在前面的示例中，我们不必提供函数对象 B() 的函数体，因为编译器通过附加说明符“=default”创建了该函数的默认实现。

## 将函数设为默认的限制是什么？

默认函数必须是特殊成员函数（默认函数对象、析构函数等），或者不能有任何默认参数。例如，非特殊成员函数不能被默认化，如下面的代码所示：

### 示例

```cpp
class B {
public:
// func is not a special member,
Error
int func() = default;
// constructor B(int, int) is not
// a special member, Error
B(int, int) = default;
// Error, constructor has a
default argument.
B(int = 0) = default;
};
int main()
{
return 0;
}
```

当我们可以使用“{}”来留空函数体时，使用“=default”有什么好处？

尽管两者的行为可能相似，但使用默认化相比于留空构造函数体仍有优势。以下几点将向你展示：

- 即使它什么也不做，向类型添加用户定义的函数对象也会使其既不是聚合类也不是平凡类。如果你希望你的

