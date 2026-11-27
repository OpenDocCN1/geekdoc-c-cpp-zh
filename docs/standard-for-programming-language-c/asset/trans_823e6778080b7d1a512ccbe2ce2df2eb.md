
};

T 应为整数类型。

### 20.3.3 别名模板 make_integer_sequence [intseq.make]

```
template<class T, T N>
using make_integer_sequence = integer_sequence<T, see below>;
```

1 如果 N 为负数，则程序格式不正确。别名模板 make_integer_sequence 表示带有 N 个模板非类型参数的 integer_sequence 特化。类型 make_integer_sequence<T, N> 表示类型 integer_sequence<T, 0, 1, ..., N-1>。[注：make_integer_sequence<int, 0> 表示类型 integer_sequence<int> — 结束注]

## 20.4 对 [pairs]

### 20.4.1 总则 [pairs.general]

1 库提供了一种用于异构值对的模板。库还提供了一个匹配的函数模板以简化它们的构造，以及多个模板，用于以元组对象的方式访问 pair 对象（参见 20.5.3.6 和 20.5.3.7）。

### 20.4.2 类模板 pair [pairs.pair]

```
namespace std {
template <class T1, class T2>
struct pair {
using first_type = T1;
using second_type = T2;

T1 first;
T2 second;

pair(const pair&) = default;
pair(pair&&) = default;
explicit constexpr pair();
explicit constexpr pair(const T1& x, const T2& y);
template<class U1, class U2> explicit constexpr pair(U1&& x, U2&& y);
template<class U1, class U2> explicit constexpr pair(const pair<U1, U2>& p);
template<class U1, class U2> explicit constexpr pair(pair<U1, U2>&& p);
template<class... Args1, class... Args2>
pair(piecewise_construct_t, tuple<Args1...> first_args, tuple<Args2...> second_args);

pair& operator=(const pair& p);
template<class U1, class U2> pair& operator=(const pair<U1, U2>& p);
pair& operator=(pair&& p) noexcept(see below);
template<class U1, class U2> pair& operator=(pair<U1, U2>&& p);

void swap(pair& p) noexcept(see below);
};
```

1 pair 的构造函数和成员函数不得抛出异常，除非为该操作指定调用的某个逐元素操作抛出异常。

2 pair 的默认移动构造函数和复制构造函数分别是 constexpr 函数，当且仅当复制和移动所需的所有逐元素初始化分别满足 constexpr 函数的要求时。

```
explicit constexpr pair();
```

3 效果：对 first 和 second 进行值初始化。

4 备注：除非 is_default_constructible_v<first_type> 为 true 且 is_default_constructible_v<second_type> 为 true，否则此构造函数不参与重载决议。[注：此行为可通过带有默认模板参数的构造函数模板实现。— 结束注] 当且仅当 first_type 或 second_type 之一不可默认构造时，构造函数为 explicit。[注：此行为可通过检查 const first_type& 或 const second_type& 是否可用 {} 初始化的特性来实现。— 结束注]

```
explicit constexpr pair(const T1& x, const T2& y);
```

5 效果：用 x 初始化 first，用 y 初始化 second。

6 备注：除非 is_copy_constructible_v<first_type> 为 true 且 is_copy_constructible_v<second_type> 为 true，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<const first_type&, first_type> 为 false 或 is_convertible_v<const second_type&, second_type> 为 false 时，构造函数为 explicit。

```
template<class U1, class U2> explicit constexpr pair(U1&& x, U2&& y);
```

7 效果：用 std::forward<U1>(x) 初始化 first，用 std::forward<U2>(y) 初始化 second。

8 备注：除非 is_constructible_v<first_type, U1&&> 为 true 且 is_constructible_v<second_type, U2&&> 为 true，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<U1&&, first_type> 为 false 或 is_convertible_v<U2&&, second_type> 为 false 时，构造函数为 explicit。

```
template<class U1, class U2> explicit constexpr pair(const pair<U1, U2>& p);
```

9 效果：从参数的对应成员初始化成员。

10 备注：除非 is_constructible_v<first_type, const U1&> 为 true 且 is_constructible_v<second_type, const U2&> 为 true，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<const U1&, first_type> 为 false 或 is_convertible_v<const U2&, second_type> 为 false 时，构造函数为 explicit。

```
template<class U1, class U2> explicit constexpr pair(pair<U1, U2>&& p);
```

11 效果：用 std::forward<U1>(p.first) 初始化 first，用 std::forward<U2>(p.second) 初始化 second。

12 备注：除非 is_constructible_v<first_type, U1&&> 为 true 且 is_constructible_v<second_type, U2&&> 为 true，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<U1&&, first_type> 为 false 或 is_convertible_v<U2&&, second_type> 为 false 时，构造函数为 explicit。

```
template<class... Args1, class... Args2> pair(piecewise_construct_t, tuple<Args1...> first_args, tuple<Args2...> second_args);
```

13 要求：is_constructible_v<first_type, Args1&...> 为 true 且 is_constructible_v<second_type, Args2&...> 为 true。

14 效果：通过转发 first_args 的元素获得类型为 Args1... 的参数来初始化 first，并通过转发 second_args 的元素获得类型为 Args2... 的参数来初始化 second。（在此，转发元组对象中类型为 U 的元素 x 意味着调用 std::forward<U>(x)。）这种构造形式，即 first 和 second 的构造函数参数分别在单独的元组对象中提供，称为分段构造。

```
pair& operator=(const pair& p);
```

15 效果：将 p.first 赋给 first，将 p.second 赋给 second。

16 备注：除非 is_copy_assignable_v<first_type> 为 true 且 is_copy_assignable_v<second_type> 为 true，否则此运算符应定义为删除。

17 返回：*this。

```
template<class U1, class U2> pair& operator=(const pair<U1, U2>& p);
```

18 效果：将 p.first 赋给 first，将 p.second 赋给 second。

19 备注：除非 is_assignable_v<first_type&, const U1&> 为 true 且 is_assignable_v<second_type&, const U2&> 为 true，否则此运算符不参与重载决议。

20 返回：*this。

```
pair& operator=(pair&& p) noexcept(see below);
```

21 效果：使用 std::forward<first_type>(p.first) 赋给 first，使用 std::forward<second_type>(p.second) 赋给 second。

22 备注：除非 is_move_assignable_v<first_type> 为 true 且 is_move_assignable_v<second_type> 为 true，否则此运算符应定义为删除。

23 备注：noexcept 内的表达式等价于：
is_nothrow_move_assignable_v<T1> && is_nothrow_move_assignable_v<T2>

24 返回：*this。

```
template<class U1, class U2> pair& operator=(pair<U1, U2>&& p);
```

25 效果：使用 std::forward<U1>(p.first) 赋给 first，使用 std::forward<U2>(p.second) 赋给 second。

26 备注：除非 is_assignable_v<first_type&, U1&&> 为 true 且 is_assignable_v<second_type&, U2&&> 为 true，否则此运算符不参与重载决议。

27 返回：*this。

```
void swap(pair& p) noexcept(see below);
```

28 要求：first 必须可与 (17.5.3.2) p.first 交换，second 必须可与 p.second 交换。

29 效果：将 first 与 p.first 交换，将 second 与 p.second 交换。

30 备注：noexcept 内的表达式等价于：
is_nothrow_swappable_v<first_type> && is_nothrow_swappable_v<second_type>

### 20.4.3 专用算法 [pairs.spec]

```
template<class T1, class T2>
constexpr bool operator==(const pair<T1, T2>& x, const pair<T1, T2>& y);
```

1 返回：x.first == y.first && x.second == y.second。

```
template<class T1, class T2>
constexpr bool operator!=(const pair<T1, T2>& x, const pair<T1, T2>& y);
```

返回：!(x == y)。

```
template<class T1, class T2>
constexpr bool operator<(const pair<T1, T2>& x, const pair<T1, T2>& y);
```

返回：x.first < y.first || (!(y.first < x.first) && x.second < y.second)。

```
template <class T1, class T2> constexpr bool operator>(const pair<T1, T2>& x, const pair<T1, T2>& y);
```

返回：y < x。

```
template <class T1, class T2> constexpr bool operator<=(const pair<T1, T2>& x, const pair<T1, T2>& y);
```

返回：!(x < y)。

```
template <class T1, class T2> constexpr bool operator>=(const pair<T1, T2>& x, const pair<T1, T2>& y);
```

返回：!(y < x)。

```
template<class T1, class T2> void swap(pair<T1, T2>& x, pair<T1, T2>& y) noexcept(see below);
```

效果：等效于 x.swap(y)。

备注：除非 is_swappable_v<T1> 为 true 且 is_swappable_v<T2> 为 true，否则此函数不参与重载决议。

```
template <class T1, class T2> constexpr pair<V1, V2> make_pair(T1&& x, T2&& y);
```

返回：pair<V1, V2>(std::forward<T1>(x), std::forward<T2>(y))，其中 V1 和 V2 确定如下：对每个 T1，令 U1 为 decay_t<T1>。如果 U1 是 reference_wrapper 的特化，则 V1 为 U1::type&，否则 V1 为 U1。

[示例：与其写 return pair<int, double>(5, 3.1415926); // 显式类型，C++ 程序可以包含 return make_pair(5, 3.1415926); // 类型被推导 — 结束示例]

### 20.4.4 对的类元组访问 [pair.astuple]

```
template <class T1, class T2> struct tuple_size<pair<T1, T2>> : integral_constant<size_t, 2> { };
```

```
tuple_element<0, pair<T1, T2>>::type
```

1 值：类型 T1。

```
tuple_element<1, pair<T1, T2>>::type
```

2 值：类型 T2。

```
template<size_t I, class T1, class T2> constexpr pair<T1, T2>&& get(pair<T1, T2>& p) noexcept;
template<size_t I, class T1, class T2> constexpr pair<T1, T2>&& get(const pair<T1, T2>& p) noexcept;
template<size_t I, class T1, class T2> constexpr pair<T1, T2>&& get(pair<T1, T2>&& p) noexcept;
template<size_t I, class T1, class T2> constexpr const tuple_element_t<I, pair<T1, T2>>&& get(const pair<T1, T2>&& p) noexcept;
