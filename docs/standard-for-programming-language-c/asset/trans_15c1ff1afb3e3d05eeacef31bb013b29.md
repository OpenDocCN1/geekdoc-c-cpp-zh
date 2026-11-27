

EXPLICIT constexpr tuple(const Types&...);

效果：用对应参数的值初始化每个元素。

备注：除非 sizeof...(Types) >= 1 且对所有 i 都有 is_copy_constructible_v<T_i> 为 true，否则此构造函数不参与重载决议。当且仅当至少有一个 i 使得 is_convertible_v<const T_i&, T_i> 为 false 时，构造函数才是 explicit 的。

```
template<class... UTypes> EXPLICIT constexpr tuple(UTypes&&... u);
```

效果：用 std::forward<UTypes>(u) 中的对应值初始化元组中的元素。

备注：除非 sizeof...(Types) == sizeof...(UTypes) 且 sizeof...(Types) >= 1 且对所有 i 都有 is_constructible_v<T_i, U_i&&> 为 true，否则此构造函数不参与重载决议。当且仅当至少有一个 i 使得 is_convertible_v<U_i&&, T_i> 为 false 时，构造函数才是 explicit 的。

```
tuple(const tuple& u) = default;
```

要求：对所有 i 都有 is_copy_constructible_v<T_i> 为 true。

效果：用 u 中的对应元素初始化 *this 的每个元素。

```
tuple(tuple&& u) = default;
```

要求：对所有 i 都有 is_move_constructible_v<T_i> 为 true。

效果：对所有 i，用 std::forward<T_i>(get<i>(u)) 初始化 *this 的第 i 个元素。

```
template<class... UTypes> EXPLICIT constexpr tuple(const tuple<UTypes...>& u);
```

效果：用 u 中的对应元素初始化 *this 的每个元素。

备注：除非满足以下条件，否则此构造函数不参与重载决议：

- sizeof...(Types) == sizeof...(UTypes)，且
- 对所有 i 都有 is_constructible_v<T_i, const U_i&> 为 true，且
- sizeof...(Types) != 1，或（当 Types... 展开为 T 且 UTypes... 展开为 U 时）!is_convertible_v<const U&, T> && !is_constructible_v<T, const tuple<U>&&> && is_same_v<T, U> 为 true。

当且仅当至少有一个 i 使得 is_convertible_v<const U_i&, T_i> 为 false 时，构造函数才是 explicit 的。

```
template <class... UTypes> EXPLICIT constexpr tuple(tuple<UTypes...>&& u);
```

效果：对所有 i，用 std::forward<U_i>(get<i>(u)) 初始化 *this 的第 i 个元素。

备注：除非满足以下条件，否则此构造函数不参与重载决议：

- sizeof...(Types) == sizeof...(UTypes)，且
- 对所有 i 都有 is_constructible_v<T_i, U_i&&> 为 true，且
- sizeof...(Types) != 1，或（当 Types... 展开为 T 且 UTypes... 展开为 U 时）!is_convertible_v<U, T> && !is_constructible_v<T, tuple<U>> && !is_same_v<T, U> 为 true。

当且仅当至少有一个 i 使得 is_convertible_v<U_i&&, T_i> 为 false 时，构造函数才是 explicit 的。

```
template <class U1, class U2> EXPLICIT constexpr tuple(const pair<U1, U2>& u);
```

效果：用 u.first 初始化第一个元素，用 u.second 初始化第二个元素。

备注：除非 sizeof...(Types) == 2，且 is_constructible_v<T0, const U1&> 为 true，且 is_constructible_v<T1, const U2&> 为 true，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<const U1&, T0> 为 false 或 is_convertible_v<const U2&, T1> 为 false 时，构造函数才是 explicit 的。

```
template <class U1, class U2> EXPLICIT constexpr tuple(pair<U1, U2>&& u);
```

效果：用 std::forward<U1>(u.first) 初始化第一个元素，用 std::forward<U2>(u.second) 初始化第二个元素。

备注：除非 sizeof...(Types) == 2，且 is_constructible_v<T0, U1&&> 为 true，且 is_constructible_v<T1, U2&&> 为 true，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<U1&&, T0> 为 false 或 is_convertible_v<U2&&, T1> 为 false 时，构造函数才是 explicit 的。

```
template <class Alloc>
tuple(pair<U1, U2>&& t, const Alloc& a);
template <class Alloc>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, const Types&...);
template <class Alloc, class... UTypes>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, UTypes&&...);
template <class Alloc, class U1, class U2>
tuple(pair<U1, U2>&& t, const Alloc& a, const tuple&);
template <class Alloc, class... UTypes>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, const tuple<UTypes...>&);
template <class Alloc, class... UTypes>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, tuple<UTypes...>&&);
template <class Alloc, class U1, class U2>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, pair<U1, U2>&);
template <class Alloc, class U1, class U2>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, pair<U1, U2>&&);
```

要求：Alloc 必须满足 Allocator 的要求（17.5.3.5）。

效果：等同于前面的构造函数，区别在于每个元素均使用带分配器的构造（20.10.7.2）进行构造。

## 20.5.3.2 赋值 [tuple.assign]

对于每个元组赋值运算符，只有当 Types 中某个类型的赋值抛出异常时才会抛出异常。在以下函数描述中，令 i 在索引范围 [0, sizeof...(Types)) 内，Ti 为 Types 中的第 i 个类型，Ui 为名为 UTypes 的模板参数包中的第 i 个类型，索引从零开始。

```
tuple& operator=(const tuple& u);
```

效果：将 u 的每个元素赋值给 *this 的对应元素。

备注：除非对所有 i 都有 is_copy_assignable_v<Ti> 为 true，否则此运算符应被定义为 deleted。

返回：*this。

```
tuple& operator=(tuple&& u) noexcept(see below);
```

效果：对所有 i，将 std::forward<Ti>(get<i>(u)) 赋值给 get<i>(*this)。

备注：除非对所有 i 都有 is_move_assignable_v<Ti> 为 true，否则此运算符应被定义为 deleted。

备注：noexcept 内部的表达式等价于以下表达式的逻辑与：is_nothrow_move_assignable_v<Ti>，其中 T_i 是 Types 中的第 i 个类型。

返回：*this。

```
template <class... UTypes> tuple& operator=(const tuple<UTypes...>& u);
```

效果：将 u 的每个元素赋值给 *this 的对应元素。

备注：除非 sizeof...(Types) == sizeof...(UTypes) 且对所有 i 都有 is_assignable_v<Ti&, const Ui&> 为 true，否则此运算符不参与重载决议。

返回：*this。

```
template <class... UTypes> tuple& operator=(tuple<UTypes...>&& u);
```

效果：对所有 i，将 std::forward<Ui>(get<i>(u)) 赋值给 get<i>(*this)。

备注：除非对所有 i 都有 is_assignable_v<Ti&, Ui&&> == true 且 sizeof...(Types) == sizeof...(UTypes)，否则此运算符不参与重载决议。

返回：*this。

```
template <class U1, class U2> tuple& operator=(const pair<U1, U2>& u);
```

效果：将 u.first 赋值给 *this 的第一个元素，将 u.second 赋值给 *this 的第二个元素。

备注：除非 sizeof...(Types) == 2，且对 Types 中的第一个类型 T0 有 is_assignable_v<T0&, const U1&> 为 true，且对 Types 中的第二个类型 T1 有 is_assignable_v<T1&, const U2&> 为 true，否则此运算符不参与重载决议。

返回：*this。

```
template <class U1, class U2> tuple& operator=(pair<U1, U2>&& u);
```

效果：将 std::forward<U1>(u.first) 赋值给 *this 的第一个元素，将 std::forward<U2>(u.second) 赋值给 *this 的第二个元素。

备注：除非 sizeof...(Types) == 2，且对 Types 中的第一个类型 T0 有 is_assignable_v<T0&, U1&&> 为 true，且对 Types 中的第二个类型 T1 有 is_assignable_v<T1&, U2&&> 为 true，否则此运算符不参与重载决议。

返回：*this。

## 20.5.3.3 交换 [tuple.swap]

```
void swap(tuple& rhs) noexcept(see below);
```

要求：*this 中的每个元素都必须与 rhs 中的对应元素可交换（17.5.3.2）。

效果：对 *this 中的每个元素及其在 rhs 中的对应元素调用 swap。

备注：noexcept 内部的表达式等价于以下表达式的逻辑与：is_nothrow_swappable_v<Ti>，其中 Ti 是 Types 中的第 i 个类型。

抛出：除非某个逐元素 swap 调用抛出异常，否则不抛出任何异常。

## 20.5.3.4 元组创建函数 [tuple.creation]

在以下函数描述中，参数包 XTypes 的成员按顺序表示为 Xi，其中 i 在 [0, sizeof...(XTypes)) 范围内，索引从零开始。

```
template<class... TTypes> constexpr tuple<TTypes...> make_tuple(TTypes&&... t);
```

