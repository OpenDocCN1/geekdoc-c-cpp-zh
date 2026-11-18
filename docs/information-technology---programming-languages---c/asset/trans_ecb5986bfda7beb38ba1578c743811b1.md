

## 20.2.1 运算符

为避免从 `operator==` 重复定义 `operator!=`，以及从 `operator<` 重复定义运算符 `>`、`<=` 和 `>=`，库提供了以下内容：

```cpp
template <class T> bool operator!=(const T& x, const T& y);
```

- 2 要求：类型 T 是 EqualityComparable（表 17）。
- 3 返回：!(x == y)。

```cpp
template <class T> bool operator<(const T& x, const T& y);
```

- 4 要求：类型 T 是 LessThanComparable（表 18）。
- 5 返回：y < x。

```cpp
template <class T> bool operator>(const T& x, const T& y);
```

- 6 要求：类型 T 是 LessThanComparable（表 18）。
- 7 返回：!(y < x)。

```cpp
template <class T> bool operator<=(const T& x, const T& y);
```

- 8 要求：类型 T 是 LessThanComparable（表 18）。
- 9 返回：!(x < y)。

10 在本库中，每当为 `operator!=`、`operator>`、`operator>=` 或 `operator<=` 提供声明，且未明确提供要求和语义时，其要求和语义均按本条款规定。

## 20.2.2 swap

```cpp
template<class T> void swap(T& a, T& b) noexcept(see below);
```

- 1 备注：noexcept 内部的表达式等价于：
  ```
  is_nothrow_move_constructible<T>::value &&
  is_nothrow_move_assignable<T>::value
  ```

- 2 要求：类型 T 应为 MoveConstructible（表 20）和 MoveAssignable（表 22）。
- 3 效果：交换两个位置中存储的值。

```cpp
template<class T, size_t N>
void swap(T (&a)[N], T (&b)[N]) noexcept(noexcept(swap(*a, *b)));
```

- 4 要求：对于范围 [0,N) 中的所有 i，a[i] 与 b[i] 可互换（17.6.3.2）。
- 5 效果：swap_ranges(a, a + N, b)

## 20.2.3 forward/move 辅助函数 [forward]

库提供模板辅助函数，以简化对左值应用移动语义，并简化转发函数的实现。

```cpp
template <class T> T&& forward(typename remove_reference<T>::type& t) noexcept;
template <class T> T&& forward(typename remove_reference<T>::type&& t) noexcept;
```

返回：static_cast<T&&>(t)。

如果第二种形式用左值引用类型实例化，则程序格式错误。

```cpp
[Example:
template <class T, class A1, class A2>
shared_ptr<T> factory(A1&& a1, A2&& a2) {
  return shared_ptr<T>(new T(std::forward<A1>(a1), std::forward<A2>(a2)));
}

struct A {
  A(int&, const double&);
};

void g() {
  shared_ptr<A> sp1 = factory<A>(2, 1.414); // error: 2 will not bind to int&
  int i = 2;
  shared_ptr<A> sp2 = factory<A>(i, 1.414); // OK
}
```
-- 示例结束]

在第一次调用 factory 中，A1 被推断为 int，因此 2 作为右值转发到 A 的构造函数。在第二次调用 factory 中，A1 被推断为 int&，因此 i 作为左值转发到 A 的构造函数。在两种情况下，A2 都被推断为 double，因此 1.414 作为右值转发到 A 的构造函数。

```cpp
template <class T> typename remove_reference<T>::type&& move(T&& t) noexcept;
```

返回：static_cast<typename remove_reference<T>::type&&>(t)。

```cpp
[Example:
template <class T, class A1>
shared_ptr<T> factory(A1&& a1) {
  return shared_ptr<T>(new T(std::forward<A1>(a1)));
}

struct A {
  A();
  A(const A&); // copies from lvalues
  A(A&&); // moves from rvalues
};

void g() {
  A a;
  shared_ptr<A> sp1 = factory<A>(a); // "a" binds to A(const A&)
  shared_ptr<A> sp2 = factory<A>(std::move(a)); // "a" binds to A(A&&)
}
```
-- 示例结束]

在第一次调用 factory 中，A1 被推断为 A&&，因此 a 作为非 const 左值转发。这绑定到构造函数 A(const A&&)，该构造函数从 a 复制值。在第二次调用 factory 中，由于调用了 std::move(a)，A1 被推断为 A，因此 a 作为右值转发。这绑定到构造函数 A(A&&)，该构造函数从 a 移动值。

```cpp
template <class T> typename conditional< is_nothrow_move_constructible<T>::value && is_copy_constructible<T>::value, const T&, T&&>::type move_if_noexcept(T& x) noexcept;
```

返回：std::move(x)

## 20.2.4 函数模板 declval [declval]

库提供函数模板 declval，以简化作为未求值操作数出现的表达式的定义（第 5 章）。

```cpp
template <class T> typename add_rvalue_reference<T>::type declval() noexcept; // as unevaluated operand
```

备注：如果此函数被 odr-used（3.2），则程序格式错误。

备注：declval 的模板参数 T 可以是不完整类型。

```cpp
[Example: template <class To, class From> decltype(static_cast<To>(declval<From>())) convert(From&&); ]
```

声明一个函数模板 convert，仅当类型 From 可以显式转换为类型 To 时，它才参与重载决策。另一个示例请参见类模板 common_type（20.9.7.6）。

## 20.3 对 [pairs]

### 20.3.1 总则 [pairs.general]

库提供异构值对的模板。库还提供匹配的函数模板以简化它们的构造，并提供多个模板，使得对 pair 对象的访问就像它们是 tuple 对象一样（参见 20.4.2.5 和 20.4.2.6）。

### 20.3.2 类模板 pair [pairs.pair]

```cpp
// defined in header <utility> namespace std { template <class T1, class T2> struct pair { typedef T1 first_type; typedef T2 second_type; T1 first; T2 second; pair(const pair&) = default; pair(pair&&) = default; }
```

§ 20.3.2

```cpp
constexpr pair();
pair(const T1& x, const T2& y);
template<class U, class V> pair(U&& x, V&& y);
template<class U, class V> pair(const pair<U, V>& p);
template<class U, class V> pair(pair<U, V>&& p);
template <class... Args1, class... Args2>
pair(piecewise_construct_t,
     tuple<Args1...> first_args, tuple<Args2...> second_args);
template<class T1, class T2> pair(const pair<T1, T2>& p);
template<class U, class V> pair& operator=(const pair<U, V>& p);
pair& operator=(pair&& p) noexcept(see below);
template<class U, class V> pair& operator=(pair<U, V>&& p);
void swap(pair& p) noexcept(see below);
};
```

- pair 的构造函数和成员函数不应抛出异常，除非为该操作指定调用的某个逐元素操作抛出异常。

```cpp
constexpr pair();
```

- 要求：is_default_constructible<first_type>::value 为 true 且 is_default_constructible<second_type>::value 为 true。
- 效果：对 first 和 second 进行值初始化。

```cpp
pair(const T1& x, const T2& y);
```

- 要求：is_copy_constructible<first_type>::value 为 true 且 is_copy_constructible<second_type>::value 为 true。
- 效果：构造函数用 x 初始化 first，用 y 初始化 second。

```cpp
template<class U, class V> pair(U&& x, V&& y);
```

- 要求：is_constructible<first_type, U&&>::value 为 true 且 is_constructible<second_type, V&&>::value 为 true。
- 效果：构造函数用 std::forward<U>(x) 初始化 first，用 std::forward<V>(y) 初始化 second。
- 备注：如果 U 不能隐式转换为 first_type 或 V 不能隐式转换为 second_type，则此构造函数不应参与重载决策。

```cpp
template<class U, class V> pair(const pair<U, V>& p);
```

- 要求：is_constructible<first_type, const U&>::value 为 true 且 is_constructible<second_type, const V&>::value 为 true。
- 效果：从参数的对应成员初始化成员。
- 备注：除非 const U& 能隐式转换为 first_type 且 const V& 能隐式转换为 second_type，否则此构造函数不应参与重载决策。

```cpp
template<class U, class V> pair(pair<U, V>&& p);
```

§ 20.3.2

- 12 要求：`is_constructible<first_type, U&&>::value` 为 true 且 `is_constructible<second_type, V&&>::value` 为 true。
- 13 效果：构造函数用 `std::forward<U>(p.first)` 初始化 `first`，用 `std::forward<V>(p.second)` 初始化 `second`。
- 14 备注：除非 `U` 能隐式转换为 `first_type` 且 `V` 能隐式转换为 `second_type`，否则此构造函数不应参与重载决策。

```cpp
template<class... Args1, class... Args2>
pair(piecewise_construct_t,
tuple<Args1...> first_args, tuple<Args2...> second_args);
```

- 15 要求：`is_constructible<first_type, Args1&&...>::value` 为 true 且 `is_constructible<second_type, Args2&&...>::value` 为 true。
- 16 效果：构造函数通过转发 `first_args` 的元素获得类型为 `Args1...` 的参数来初始化 `first`，并通过转发 `second_args` 的元素获得类型为 `Args2...` 的参数来初始化 `second`。（在此，在元组对象中转发类型为 `U` 的元素 `x` 意味着调用 `std::forward<U>(x)`。）这种构造形式，即为 `first` 和 `second` 分别在单独的元组对象中提供构造函数参数，称为 `piecewise construction`。

```cpp
pair operator=(const pair& p);
```

- 17 要求：`is_copy_assignable<first_type>::value` 为 true 且 `is_copy_assignable<second_type>::value` 为 true。
- 18 效果：将 `p.first` 赋值给 `first`，将 `p.second` 赋值给 `second`。
- 19 返回：`*this`。

```cpp
template<class U, class V> pair& operator=(const pair<U, V>& p);
```

- 20 要求：`is_assignable<first_type&, const U&>::value` 为 true 且 `is_assignable<second_type&, const V&>::value` 为 true。
- 21 效果：将 `p.first` 赋值给 `first`，将 `p.second` 赋值给 `second`。
- 22 返回：`*this`。

```cpp
pair operator=(pair&& p) noexcept(see below);
```

- 23 备注：`noexcept` 内部的表达式等价于：
  ```
  is_nothrow_move_assignable<T1>::value &&
  is_nothrow_move_assignable<T2>::value
  ```

- 24 要求：`is_move_assignable<first_type>::value` 为 true 且 `is_move_assignable<second_type>::value` 为 true。
- 25 效果：用 `std::forward<first_type>(p.first)` 赋值给 `first`，用 `std::forward<second_type>(p.second)` 赋值给 `second`。
- 26 返回：`*this`。

- 27 要求：`is_assignable<first_type&, U&&>::value` 为 true 且 `is_assignable<second_type&, V&&>::value` 为 true。

