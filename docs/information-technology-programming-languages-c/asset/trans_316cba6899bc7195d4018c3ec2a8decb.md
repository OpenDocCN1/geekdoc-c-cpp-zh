

- [示例：如果 C++ 程序希望对两个包含 double 的向量 a 和 b 进行逐元素加法，并将结果放入 a，它可以执行：
  `transform(a.begin(), a.end(), b.begin(), a.begin(), plus<double>());`
  示例结束]
- [示例：对 a 的每个元素求反：
  `transform(a.begin(), a.end(), a.begin(), negate<double>());`
  示例结束]

## 23.14.2 定义

- 1 以下定义适用于本条款：
- 2 调用签名是返回类型的名称，后跟一个带括号的、由逗号分隔的零个或多个参数类型列表。
- 3 可调用类型是函数对象类型（23.14）或成员指针。
- 4 可调用对象是可调用类型的对象。
- 5 调用包装器类型是持有可调用对象并支持将调用操作转发到该对象的类型。
- 6 调用包装器是调用包装器类型的对象。
- 7 目标对象是调用包装器持有的可调用对象。

## 23.14.3 要求

定义 INVOKE(f, t1, t2, ..., tN) 如下：

- (1.1) — (t1, *f)(t2, ..., tN) 当 f 是类 T 的成员函数指针且 is_base_of_v<T, decay_t<decltype(t1)>> 为真时；
- (1.2) — (t1.get() .*f)(t2, ..., tN) 当 f 是类 T 的成员函数指针且 decay_t<decltype(t1)> 是 reference_wrapper 的特化时；
- (1.3) — ((*t1).*f)(t2, ..., tN) 当 f 是类 T 的成员函数指针且 t1 不满足前两项时；
- (1.4) — t1.*f 当 N == 1 且 f 是类 T 的数据成员指针且 is_base_of_v<T, decay_t<decltype(t1)>> 为真时；
- (1.5) — t1.get() .*f 当 N == 1 且 f 是类 T 的数据成员指针且 decay_t<decltype(t1)> 是 reference_wrapper 的特化时；
- (1.6) — (t1.*f) 当 N == 1 且 f 是类 T 的数据成员指针且 t1 不满足前两项时；
- (1.7) — f(t1, t2, ..., tN) 在所有其他情况下。

- 2 如果 R 是 cv void，则定义 INVOKE<R>(f, t1, t2, ..., tN) 为 static_cast<void>(INVOKE(f, t1, t2, ..., tN))，否则将 INVOKE(f, t1, t2, ..., tN) 隐式转换为 R。

- 3 每个调用包装器（23.14.2）都应是 MoveConstructible。转发调用包装器是一种可以使用任意参数列表进行调用，并将参数作为引用传递给被包装的可调用对象的调用包装器。此转发步骤应确保值参数作为右值引用传递，左值参数作为左值引用传递。简单调用包装器是一种可复构、可复赋且其复制构造函数、移动构造函数和赋值运算符不抛出异常的转发调用包装器。[注：在典型实现中，转发调用包装器具有形式为

```cpp
template<class ... UnboundArgs>
R operator()(UnboundArgs&&... unbound_args) cv-qual;
```
— 结束注]

## 23.14.4 函数模板 invoke [func.invoke]

```cpp
template<class F, class... Args>
invoke_result_t<F, Args...> invoke(F&& f, Args&&... args)
    noexcept(is_nothrow_invocable_v<F, Args...>);
```

- 1 返回：INVOKE(std::forward<F>(f), std::forward<Args>(args)...)（23.14.3）。

## 23.14.4.5 类模板 reference_wrapper [refwrap]

```cpp
namespace std {
template<class T> class reference_wrapper {
public:
    // types:
    using type = T;

    // construct/copy/destroy
    reference_wrapper(T&) noexcept;
    reference_wrapper(const reference_wrapper& x) noexcept; // do not bind to temporary objects
    reference_wrapper(const reference_wrapper& x) noexcept;

    // assignment
    reference_wrapper& operator=(const reference_wrapper& x) noexcept;

    // access
    operator T& () const noexcept;
    T& get() const noexcept;

    // invocation
    template<class... ArgTypes>
    invoke_result_t<T&, ArgTypes...> operator()(ArgTypes&&...) const;
};

template<class T>
reference_wrapper(reference_wrapper<T>) -> reference_wrapper<T>;
}
```

- 1 reference_wrapper<T> 是围绕类型 T 的对象或函数的引用的可复构和可复赋包装器。

- 2 reference_wrapper<T> 应为平凡可复制类型（6.9）。

## 23.14.5.1 reference_wrapper 构造/复制/销毁 [refwrap.const]

```cpp
reference_wrapper(T& t) noexcept;
```

- 1 效果：构造一个存储对 t 引用的 reference_wrapper 对象。

```cpp
reference_wrapper(const reference_wrapper& x) noexcept;
```

- 2 效果：构造一个存储对 x.get() 引用的 reference_wrapper 对象。

## 23.14.5.2 reference_wrapper 赋值 [refwrap.assign]

```cpp
reference_wrapper& operator=(const reference_wrapper& x) noexcept;
```

后置条件：*this 存储对 x.get() 的引用。

## 23.14.5.3 reference_wrapper 访问

```cpp
operator T& () const noexcept;
```

- 1 返回：存储的引用。

```cpp
T& get() const noexcept;
```

- 2 返回：存储的引用。

## 23.14.5.4 reference_wrapper 调用

```cpp
template <class... ArgTypes>
invoke_result_t<T&, ArgTypes...>
operator()(ArgTypes&&... args) const;
```

- 1 返回：INVOKE(get(), std::forward<ArgTypes>(args)...)。（23.14.3）

## 23.14.5.5 reference_wrapper 辅助函数

```cpp
template <class T> reference_wrapper<T> ref(T& t) noexcept;
```

- 1 返回：reference_wrapper<T>(t)。

```cpp
template <class T> reference_wrapper<T> ref(reference_wrapper<T> t) noexcept;
```

- 2 返回：ref(t.get())。

```cpp
template <class T> reference_wrapper<const T> cref(const T& t) noexcept;
```

- 3 返回：reference_wrapper<const T>(t)。

```cpp
template <class T> reference_wrapper<const T> cref(reference_wrapper<T> t) noexcept;
```

- 4 返回：cref(t.get())。

## 23.14.6 算术运算

- 1 库为语言中的所有算术运算符（8.6, 8.7）提供基本函数对象类。

## 23.14.6.1 类模板 plus

```cpp
template <class T = void> struct plus {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 返回：x + y。

```cpp
template <> struct plus<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) + std::forward<U>(u));
using is_transparent = unspecified;
};
```

```cpp
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) + std::forward<U>(u));
```

- 2 返回：std::forward<T>(t) + std::forward<U>(u)。

## 23.14.6.2 类模板 minus

```cpp
template <class T = void> struct minus {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 返回：x - y。

```cpp
template <> struct minus<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) - std::forward<U>(u));
using is_transparent = unspecified;
};
```

```cpp
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) - std::forward<U>(u));
```

- 2 返回：std::forward<T>(t) - std::forward<U>(u)。

## 23.14.6.3 类模板 multiplies

```cpp
template <class T = void> struct multiplies {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 返回：x * y。

```cpp
template <> struct multiplies<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) * std::forward<U>(u));
using is_transparent = unspecified;
};
```

```cpp
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) * std::forward<U>(u));
```

- 2 返回：std::forward<T>(t) * std::forward<U>(u)。

## 23.14.6.4 类模板 divides

```cpp
template <class T = void> struct divides {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 返回：x / y。

```cpp
template <> struct divides<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) / std::forward<U>(u));
using is_transparent = unspecified;
};
```

