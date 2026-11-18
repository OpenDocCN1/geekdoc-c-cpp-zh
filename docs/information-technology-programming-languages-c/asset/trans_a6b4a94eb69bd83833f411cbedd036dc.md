

### 23.14.8.3 类模板 logical_not [logical.operations.not]

```cpp
template <class T = void> struct logical_not {
  constexpr bool operator()(const T& x) const;
};
```

- 1 返回：!x。

```cpp
template <> struct logical_not<void> {
  template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
    -> decltype(std::forward<T>(t));

  using is_transparent = unspecified;
};
```

- 2 返回：!std::forward<T>(t)。

### 23.14.9 按位运算 [bitwise.operations]

- 1 库为语言中的所有按位运算符（8.11、8.13、8.12、8.3.1）提供了基本函数对象类。

### 23.14.9.1 类模板 bit_and [bitwise.operations.and]

```cpp
template <class T = void> struct bit_and {
  constexpr T operator()(const T& x, const T& y) const;
};
```

- 1 返回：x & y。

```cpp
template <> struct bit_and<void> {
  template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
    -> decltype(std::forward<T>(t) & std::forward<U>(u));

  using is_transparent = unspecified;
};
```

- 2 返回：std::forward<T>(t) & std::forward<U>(u)。

### 23.14.9.2 类模板 bit_or [bitwise.operations.or]

```cpp
template <class T = void> struct bit_or {
  constexpr T operator()(const T& x, const T& y) const;
};
```

- 1 返回：x | y。

```cpp
template <> struct bit_or<void> {
  template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
    -> decltype(std::forward<T>(t) | std::forward<U>(u));

  using is_transparent = unspecified;
};
```

- 2 返回：std::forward<T>(t) | std::forward<U>(u)。

### 23.14.9.3 类模板 bit_xor [bitwise.operations.xor]

```cpp
template <class T = void> struct bit_xor {
  constexpr T operator()(const T& x, const T& y) const;
};
```

- 1 返回：x ^ y。

```cpp
template <> struct bit_xor<void> {
  template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
    -> decltype(std::forward<T>(t) ^ std::forward<U>(u));

  using is_transparent = unspecified;
};
```

- 2 返回：std::forward<T>(t) ^ std::forward<U>(u)。

### 23.14.9.4 类模板 bit_not [bitwise.operations.not]

```cpp
template <class T = void> struct bit_not {
  constexpr T operator()(const T& x) const;
};
```

- 1 返回：~x。

```cpp
template <> struct bit_not<void> {
  template <class T> constexpr auto operator()(T&& t) const
    -> decltype(std::forward<T>(t));

  using is_transparent = unspecified;
};
```

- 2 返回：~std::forward<T>(t)。

### 23.14.10 函数模板 not_fn [func.not_fn]

```cpp
template <class F> unspecified not_fn(F&& f);
```

- 1 效果：等效于 return call_wrapper(std::forward<F>(f))；其中 call_wrapper 是仅用于说明的类，定义如下：

```cpp
class call_wrapper {
using FD = decay_t<F>;
FD fd;

explicit call_wrapper(F&& f);

public:
call_wrapper(call_wrapper&&) = default;
call_wrapper(const call_wrapper&) = default;

template<class... Args>
auto operator()(Args&&... args) &
-> decltype(declval<invoke_result_t<F&, Args...>>());

template<class... Args>
auto operator()(Args&&... args) const&
-> decltype(declval<invoke_result_t<const F&, Args...>>());

template<class... Args>
auto operator()(Args&&... args) &&
-> decltype(declval<invoke_result_t<F, Args...>>());

template<class... Args>
auto operator()(Args&&... args) const&&
-> decltype(declval<invoke_result_t<const F, Args...>>());

};
```

- 2 要求：FD 应满足 MoveConstructible 的要求。is_constructible_v<FD, F> 应为 true。fd 应为可调用对象（23.14.2）。

- 3 效果：从 std::forward<F>(f) 初始化 fd。

- 4 抛出：构造 fd 时抛出的任何异常。

- 5 效果：等效于：return INVOKE(fd, std::forward<Args>(args)...)；// 参见 23.14.3

- 6 效果：等效于：return INVOKE(std::move(fd), std::forward<Args>(args)...)；// 参见 23.14.3

### 23.14.11 函数对象绑定器

- 1 本小节描述了一种用于绑定可调用对象参数的统一机制。

[func.bind]

### 23.14.11.1 类模板 is_bind_expression [func.bind.isbind]

```cpp
namespace std {
template<class T> struct is_bind_expression; // see below
}
```

- 1 类模板 is_bind_expression 可用于检测由 bind 生成的函数对象。函数模板 bind 使用 is_bind_expression 来检测子表达式。

- 2 is_bind_expression 模板的实例化应满足 UnaryTypeTrait 要求（23.15.1）。实现应提供一个定义，如果 T 是 bind 返回的类型，则其基特性为 true_type，否则其基特性应为 false_type。程序可为用户定义类型 T 特化此模板，使其基特性为 true_type，以指示 T 在 bind 调用中应被视为子表达式。

### 23.14.11.2 类模板 is_placeholder [func.bind.isplace]

```cpp
namespace std {
template<class T> struct is_placeholder; // see below
}
```

- 1 类模板 is_placeholder 可用于检测标准占位符 _1、_2 等等。函数模板 bind 使用 is_placeholder 来检测占位符。

- 2 is_placeholder 模板的实例化应满足 UnaryTypeTrait 要求（23.15.1）。实现应提供一个定义，如果 T 是 std::placeholder::_J 的类型，则其基特性为 integral_constant<int, J>，否则其基特性应为 integral_constant<int, 0>。程序可为用户定义类型 T 特化此模板，使其基特性为 integral_constant<int, N> 且 N > 0，以指示 T 应被视为占位符类型。

### 23.14.11.3 函数模板 bind [func.bind.bind]

- 1 在以下文本中：

- (1.1) FD 是类型 decay_t<F>。
- (1.2) fd 是从 std::forward<F>(f) 构造的类型 FD 的左值。
- (1.3) Ti 是模板参数包 BoundArgs 中的第 i 个类型。
- (1.4) TDi 是类型 decay_t<Ti>。
- (1.5) ti 是函数参数包 bound_args 中的第 i 个参数。
- (1.6) tdi 是从 std::forward<Ti>(ti) 构造的类型 TDi 的左值。
- (1.7) Uj 是转发调用包装器的 UnBoundArgs&&... 参数的第 j 个推导类型。
- (1.8) uj 是与 Uj 关联的第 j 个参数。

```cpp
template<class F, class... BoundArgs>
unspecified bind(F&& f, BoundArgs&&... bound_args);
```

- 2 要求：is_constructible_v<FD, F> 应为 true。对于 BoundArgs 中的每个 Ti，is_constructible_v<TDi, Ti> 应为 true。INVOKE(fd, w1, w2, ..., wN)（23.14.3）对于某些值 w1, w2, ..., wN 应为有效表达式，其中 N 的值为 sizeof... (bound_args)。如下指定的调用包装器 g 的 cv 限定符 cv 不应为 volatile 或 const volatile。

- 3 返回：一个转发调用包装器 g（23.14.3）。g(u1, u2, ..., uN) 的效果应为 INVOKE(fd, std::forward<V1>(v1), std::forward<V2>(v2), ..., std::forward<VN>(vN))，其中绑定参数 v1, v2, ..., vN 的值和类型按以下指定确定。转发调用包装器的拷贝构造函数和移动构造函数应在以下情况下抛出异常：

