

template<class E> exception_ptr make_exception_ptr(E e) noexcept;

11 效果：创建一个 exception_ptr 对象，该对象引用 e 的副本，仿佛执行 try { throw e; } catch(...) { return current_exception(); }

12 [注：此函数出于便利和效率原因提供。— 结束注]

### 18.8.6 嵌套异常

```
namespace std {
class nested_exception {
public:
nested_exception() noexcept;
nested_exception(const nested_exception&) noexcept = default;
nested_exception& operator=(const nested_exception&) noexcept = default;
virtual ~nested_exception() = default;
// access functions
[[noreturn]] void rethrow_nested() const;
exception_ptr nested_ptr() const noexcept;
};
[[noreturn]] template<class T> void throw_with_nested(T&& t);
template <class E> void rethrow_if_nested(const E& e);
}
```

1 类 nested_exception 设计用于通过多重继承作为混入（mixin）使用。它捕获当前正在处理的异常并将其存储以供后续使用。

2 [注：nested_exception 具有虚析构函数以使其成为多态类。可以使用 dynamic_cast 检测其存在。— 结束注]

```
nested_exception() noexcept;
```

3 效果：构造函数调用 current_exception() 并存储返回的值。

```
[[noreturn]] void rethrow_nested() const;
```

4 效果：如果 nested_ptr() 返回空指针，则该函数调用 terminate()。否则，它抛出由 *this 捕获的存储异常。

```
exception_ptr nested_ptr() const noexcept;
```

5 返回：此 nested_exception 对象捕获的存储异常。

```
[[noreturn]] template <class T> void throw_with_nested(T&& t);
```

令 U 为 remove_reference<T>::type。

6 要求：U 应为可拷贝构造。

7 抛出：如果 U 是非联合类类型且未从 nested_exception 派生，则抛出一种未指定类型的异常，该异常公开派生自 U 和 nested_exception，并由 std::forward<T>(t) 构造；否则为 std::forward<T>(t)。

```
template <class E> void rethrow_if_nested(const E& e);
```

8 效果：如果 e 的动态类型公开且无歧义地派生自 nested_exception，则调用 dynamic_cast<const nested_exception&>(e).rethrow_nested()。

## 18.9 初始化列表 [support.initlist]

头文件 <initializer_list> 定义一种类型。

```
Header <initializer_list> synopsis
namespace std {
template<class E> class initializer_list {
public:
    typedef E value_type;
    typedef const E& reference;
    typedef const E& const_reference;
    typedef size_t size_type;

    typedef const E* iterator;
    typedef const E* const_iterator;

    initializer_list() noexcept;

    size_t size() const noexcept; // number of elements
    const E* begin() const noexcept; // first element
    const E* end() const noexcept; // one past the last element
};

// 18.9.3 initializer list range access
template<class E> const E* begin(initializer_list<E> il) noexcept;
template<class E> const E* end(initializer_list<E> il) noexcept;
}
```

2 类型为 initializer_list<E> 的对象提供对类型 E 的对象数组的访问。[注：一对指针或指针加长度将是 initializer_list 明显的表示形式。initializer_list 用于按 8.5.4 规定实现初始化列表。复制初始化列表不会复制底层元素。— 结束注]

### 18.9.1 初始化列表构造函数 [support.initlist.cons]

```
initializer_list() noexcept;
```

- 1 效果：构造一个空的 initializer_list 对象。
- 2 后条件：size() == 0

### 18.9.2 初始化列表访问 [support.initlist.access]

```
const E* begin() const noexcept;
```

- 1 返回：指向数组开头的指针。如果 size() == 0，begin() 和 end() 的值未指定，但它们应相同。

```
const E* end() const noexcept;
```

返回：begin() + size()

```
size_t size() const noexcept;
```

返回：数组中的元素数量。

复杂度：常数时间。

### 18.9.3 初始化列表范围访问

```
template<class E> const E* begin(initializer_list<E> il) noexcept;
```

返回：il.begin()。

```
template<class E> const E* end(initializer_list<E> il) noexcept;
```

返回：il.end()。

## 18.10 其他运行时支持

- 1. 头文件 <csetjmp>（非本地跳转）、<csignal>（信号处理）、<cstdalign>（对齐）、<cstdarg>（可变参数）、<cstdbool>（__bool_true_false_are_defined）。<cstdlib>（运行时环境 getenv()、system()）和 <ctime>（系统时钟 clock()、time()）提供与 C 代码的进一步兼容性。
- 2. 这些头文件的内容分别与标准 C 库头文件 <setjmp.h>、<signal.h>、<cstdalign.h>、<cstdarg.h>、<cstdbool.h>、<cstdlib.h> 和 <ctime.h> 相同，并有以下更改：
- 3. ISO C 对头文件 <cstdarg.h> 中 va_start() 宏的第二个参数所施加的限制，在此国际标准中有所不同。参数 parmN 是函数定义的可变参数列表中最右侧参数的标识符（即 ... 之前的那个参数）。227 如果参数 parmN 被声明为函数、数组或引用类型，或与传递没有对应参数的参数时所得类型不兼容的类型，则行为未定义。
  - 另请参见：ISO C 4.8.1.1。
- 4. 函数签名 longjmp(jmp_buf jbuf, int val) 在此国际标准中行为受到更多限制。如果将 setjmp/longjmp 调用对替换为 catch 和 throw 会为任何自动对象调用任何非平凡析构函数，则该调用对具有未定义行为。
  - 另请参见：ISO C 7.10.4, 7.8, 7.6, 7.12。
- 5. 对函数 getenv 的调用不会引入数据竞争（17.6.5.9），前提是没有任何内容修改环境。[注：对 POSIX 函数 setenv 和 putenv 的调用会修改环境。— 结束注]
- 6. 对 setlocale 函数的调用可能与其他对 setlocale 函数的调用或与受当前 C 语言环境影响的函数的调用引入数据竞争。实现应表现得好像除了 locale::global() 之外的库函数都不调用 setlocale 函数。
- 7. 头文件 <cstdalign> 和头文件 <stdalign.h> 不得定义名为 alignas 的宏。
- 8. 头文件 <cstdbool> 和头文件 <stdbool.h> 不得定义名为 bool、true 或 false 的宏。

227) 注：即使对 parmN 的类型重载了单目运算符 &，va_start 也必须按规定工作。

C 和 C++ 语言的公共子集由所有可能出现在格式正确的 C++ 程序和符合标准的 C 程序中的声明、定义和表达式组成。POF（“普通旧函数”）是仅使用此公共子集中的特性，并且不直接或间接使用任何不是 POF 的函数的函数，但可以使用第 29 条中定义的非成员函数。所有信号处理程序应具有 C 链接。在符合标准的 C 程序中可用作信号处理程序的 POF，在 C++ 程序中用作信号处理程序时不会产生未定义行为。在 C++ 程序中用作信号处理程序的任何其他函数的行为由实现定义。228

## Table 34 — 头文件 <csetjmp> 概要

| 类型 | 名称 |
|---|---|
| 宏： | setjmp |
| 类型： | jmp_buf |
| 函数： | longjmp |

## Table 35 — 头文件 <csignal> 概要

| 类型 | 名称 |
|---|---|
| 宏： | SIGABRT SIGILL SIGSEGV SIG_DFL SIG_IGN SIGFPE SIGINT SIGTERM SIG_ERR |
| 类型： | sig_atomic_t |
| 函数： | raise signal |

## Table 36 — 头文件 <cstdalign> 概要

| 类型 | 名称 |
|---|---|
| 宏： | __alignas_is_defined |

## Table 37 — 头文件 <cstdarg> 概要

| 类型 | 名称 |
|---|---|
| 宏： | va_arg va_end va_start |
| 宏： | va_copy |
| 类型： | va_list |

## Table 38 — 头文件 <cstdbool> 概要

| 类型 | 名称 |
|---|---|
| 宏： | __bool_true_false_are_defined |

## Table 39 — 头文件 <cstdlib> 概要

| 类型 | 名称 |
|---|---|
| 函数： | getenv system |

228) 特别是，使用异常处理的信号处理程序很可能会出现问题。此外，调用 std::exit 可能导致对象销毁，包括标准库实现中的对象，这通常会在信号处理程序中产生未定义行为（参见 1.9）。

