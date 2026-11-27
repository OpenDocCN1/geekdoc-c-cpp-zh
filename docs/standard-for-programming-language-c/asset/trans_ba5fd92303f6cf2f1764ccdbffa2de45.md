

bad_typeid() noexcept;

2 效果：构造 bad_typeid 类的一个对象。

bad_typeid(const bad_typeid&) noexcept;
bad_typeid& operator=(const bad_typeid&) noexcept;

3 效果：复制 bad_typeid 类的一个对象。

const char* what() const noexcept override;

4 返回：实现定义的 NTBS。

5 备注：该消息可能是以空字符结尾的多字节字符串（17.4.2.1.5.2），适合转换并显示为 wstring（21.3, 22.4.1.4）

## 18.8 异常处理 [support.exception]

1 头文件 <exception> 定义了与 C++ 程序中异常处理相关的多种类型和函数。

### 18.8.1 头文件 <exception> 概要 [exception.syn]

```
namespace std {
class exception;
class bad_exception;
class nested_exception;

using terminate_handler = void (*)();
terminate_handler get_terminate() noexcept;
terminate_handler set_terminate(terminate_handler f) noexcept;
[[noreturn]] void terminate() noexcept;

int uncaught_exceptions() noexcept;

using exception_ptr = unspecified;

exception_ptr current_exception() noexcept;
[[noreturn]] void rethrow_exception(exception_ptr p);
template<class E> exception_ptr make_exception_ptr(E e) noexcept;

template <class T> [[noreturn]] void throw_with_nested(T& t);
template <class E> void rethrow_if_nested(const E& e);
}
```

另请参见：15.5。

### 18.8.2 类 exception [exception]

```
namespace std {
class exception {
public:
exception() noexcept;
exception(const exception&) noexcept;
exception& operator=(const exception&) noexcept;
virtual ~exception();
virtual const char* what() const noexcept;
};
}
```

1 类 exception 定义了由 C++ 标准库组件和某些表达式抛出的异常对象的基类，用于报告程序执行期间检测到的错误。

2 每个从类 exception 派生的标准库类 T 都应具有公开可访问的拷贝构造函数和公开可访问的拷贝赋值运算符，且不以异常退出。这些成员函数应满足以下后置条件：如果两个对象 lhs 和 rhs 的动态类型均为 T 且 lhs 是 rhs 的副本，则 strcmp(lhs.what(), rhs.what()) 应等于 0。

```
exception() noexcept;
```

```
exception(const exception& rhs) noexcept;
exception& operator=(const exception& rhs) noexcept;
```

4 效果：复制一个异常对象。

5 后置条件：如果 this 和 rhs 的动态类型均为 exception，则表达式 strcmp(what(), rhs.what()) 的值应等于 0。

```
virtual ~exception();
```

6 效果：销毁类 exception 的一个对象。

```
virtual const char* what() const noexcept;
```

7 返回：实现定义的 NTBS。

8 备注：该消息可能是以空字符结尾的多字节字符串（17.4.2.1.5.2），适合转换并显示为 wstring（21.3, 22.4.1.4）。返回值在获取它的异常对象被销毁或对该异常对象调用非 const 成员函数之前保持有效。

### 18.8.3 类 bad_exception [bad.exception]

```
namespace std {
class bad_exception : public exception {
public:
bad_exception() noexcept;
bad_exception(const bad_exception&) noexcept;
bad_exception& operator=(const bad_exception&) noexcept;
const char* what() const noexcept override;
};
}
```

1 类 bad_exception 定义了当当前活动异常对象复制失败时，current_exception（18.8.6）调用返回的 exception_ptr 所引用对象的类型。

```
bad_exception() noexcept;
```

2 效果：构造 bad_exception 类的一个对象。

```
bad_exception(const bad_exception&) noexcept;
bad_exception& operator=(const bad_exception&) noexcept;
```

3 效果：复制 bad_exception 类的一个对象。

```
const char* what() const noexcept override;
```

4 返回：实现定义的 NTBS。

5 备注：该消息可能是以空字符结尾的多字节字符串（17.4.2.1.5.2），适合转换并显示为 wstring（21.3, 22.4.1.4）。

### 18.8.4 异常终止 [exception.terminate]

#### 18.8.4.1 类型 terminate_handler [terminate.handler]

```
using terminate_handler = void (*)();
```

1 由 std::terminate() 在终止异常处理时调用的处理程序函数的类型。

2 所需行为：terminate_handler 应终止程序的执行而不返回给调用者。

3 默认行为：实现的默认 terminate_handler 调用 abort()。

#### 18.8.4.2 set_terminate [set.terminate]

```
terminate_handler set_terminate(terminate_handler f) noexcept;
```

1 效果：将 f 指定的函数设置为终止异常处理的当前处理程序函数。

2 备注：未指定空指针值是否指定默认 terminate_handler。

3 返回：之前的 terminate_handler。

#### 18.8.4.3 get_terminate [get.terminate]

```
terminate_handler get_terminate() noexcept;
```

1 返回：当前的 terminate_handler。[注：这可能是一个空指针值。——结束注]

#### 18.8.4.4 terminate [terminate]

```
[[noreturn]] void terminate() noexcept;
```

1 备注：当出于多种原因（15.5.1）必须放弃异常处理时，由实现调用。也可由程序直接调用。

2 效果：调用一个 terminate_handler 函数。如果在调用 set_terminate 期间有活动异常，则未指定将调用哪个 terminate_handler 函数。否则调用当前的 terminate_handler 函数。[注：在此上下文中，默认 terminate_handler 始终被视为可调用的处理程序。——结束注]

### 18.8.5 uncaught_exceptions [uncaught.exceptions]

```
int uncaught_exceptions() noexcept;
```

1 返回：未捕获异常的数量（15.5.2）。

2 备注：当 uncaught_exceptions() > 0 时，抛出异常可能导致调用 std::terminate()（15.5.1）。

### 18.8.6 异常传播 [propagation]

```
using exception_ptr = unspecified;
```

1 类型 exception_ptr 可用于引用异常对象。

2 exception_ptr 应满足 NullablePointer（17.5.3.3）的要求。

3 两个非空的 exception_ptr 类型值当且仅当引用同一异常时才等价且相等。

4 exception_ptr 的默认构造函数生成该类型的空值。

5 exception_ptr 不得隐式转换为任何算术、枚举或指针类型。

[ 注：实现可能使用引用计数的智能指针作为 exception_ptr。——结束注 ]

为确定数据竞争的存在，对 exception_ptr 对象的操作只应访问和修改 exception_ptr 对象本身，而不应访问它们引用的异常。对引用同一异常对象的 exception_ptr 对象使用 rethrow_exception 不会引入数据竞争。[ 注：如果 rethrow_exception 重新抛出同一异常对象（而非副本），则对该重新抛出异常对象的并发访问可能引入数据竞争。引用特定异常的 exception_ptr 对象数量的变化不会引入数据竞争。——结束注 ]

```
exception_ptr current_exception() noexcept;
```

返回：一个 exception_ptr 对象，引用当前正在处理的异常（15.3）或当前正在处理的异常的副本，或者如果没有正在处理的异常，则返回一个空的 exception_ptr 对象。被引用对象至少应在存在引用它的 exception_ptr 对象期间保持有效。如果函数需要分配内存且尝试失败，则返回引用 bad_alloc 实例的 exception_ptr 对象。未指定两次连续调用 current_exception 的返回值是否引用同一异常对象。[ 注：也就是说，未指定 current_exception 每次调用时是否创建新副本。——结束注 ] 如果复制当前异常对象的尝试抛出异常，则函数返回引用抛出异常的 exception_ptr，或者如果不可能，则返回引用 bad_exception 实例的 exception_ptr。[ 注：抛出异常的拷贝构造函数也可能失败，因此实现可以替换 bad_exception 对象以避免无限递归。——结束注 ]

```
[[noreturn]] void rethrow_exception(exception_ptr p);
```

要求：p 不得为空指针。

抛出：p 引用的异常对象。

```
template<class E> exception_ptr make_exception_ptr(E e) noexcept;
```

效果：创建一个引用 e 副本的 exception_ptr 对象，仿如：

```
try {
    throw e;
} catch(...) {
    return current_exception();
}
```

[ 注：出于便利和效率原因提供此函数。——结束注 ]

### 18.8.7 nested_exception

```
namespace std {
class nested_exception {
public:
    nested_exception() noexcept;
    nested_exception(const nested_exception&) noexcept = default;
    nested_exception& operator=(const nested_exception&) noexcept = default;
    virtual ~nested_exception() = default;
};
// access functions
[[noreturn]] void rethrow_nested() const;
exception_ptr to_throw_ptr() const noexcept;
};
template<class T> [[noreturn]] void throw_with_nested(T&& t);
```

