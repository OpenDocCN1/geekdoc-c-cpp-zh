

overload resolution unless is_default_constructible_v<Tj> is true. [ 注：另请参见类 monostate。——结束注 ]

variant(const variant& w);

影响：如果 w 包含一个值，则初始化 variant 以保持与 w 相同的备选类型，并使用 get<j>(w) 直接初始化包含的值，其中 j 是 w.index()。否则，初始化 variant 以不包含值。

抛出：由直接初始化任何 Ti 抛出的任何异常，对于所有 i。

备注：除非对所有 i 都有 is_copy_constructible_v<Ti> 为 true，否则此函数不参与重载决议。

variant(variant&& w) noexcept(see below);

影响：如果 w 包含一个值，则初始化 variant 以保持与 w 相同的备选类型，并使用 get<j>(std::move(w)) 直接初始化包含的值，其中 j 是 w.index()。否则，初始化 variant 以不包含值。

抛出：由移动构造任何 Ti 抛出的任何异常，对于所有 i。

备注：noexcept 内部的表达式等价于对所有 i 的 is_nothrow_move_constructible_v<Ti> 的逻辑 AND。除非对所有 i 都有 is_move_constructible_v<Ti> 为 true，否则此函数不参与重载决议。

template <class T> constexpr variant(T&& t) noexcept(see below);

令 Tj 为按以下方式确定的类型：为每个备选类型 Ti 构建一个虚构函数 FUN(Tj)。由重载决议为表达式 FUN(std::forward<T>(t)) 选出的重载 FUN(Tj) 定义了备选类型 Tj，即构造后包含值的类型。

影响：初始化 *this 以保持备选类型 Tj，并仿佛使用 std::forward<T>(t) 进行直接非列表初始化来直接初始化包含的值。

后置条件：holds_alternative<Tj>(*this) 为 true。

抛出：由所选备选类型 Tj 的初始化抛出的任何异常。

备注：除非 is_same_v<decay_t<T>, variant> 为 false，且 decay_t<T> 既不是 in_place_type_t 的特化也不是 in_place_index_t 的特化，且 is_constructible_v<Tj, T> 为 true，且表达式 FUN(std::forward<T>(t))（其中 FUN 为上述虚构函数集）构造良好，否则此函数不参与重载决议。

[ 注：variant<string, string> v("abc"); 是格式错误的，因为两个备选类型都有针对该参数的同样可行的构造函数。——结束注 ]

noexcept 内部的表达式等价于 is_nothrow_constructible_v<Tj, T>。如果 Tj 的选定构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。

template <class T, class... Args> constexpr explicit variant(in_place_type_t<T>, Args&&... args);

影响：使用参数 std::forward<Args>(args)... 初始化类型 T 的包含值。

后置条件：holds_alternative<T>(*this) 为 true。

抛出：调用 T 的选定构造函数时抛出的任何异常。

备注：除非 Types... 中 T 恰好出现一次且 is_constructible_v<T, Args...> 为 true，否则此函数不参与重载决议。如果 T 的选定构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。

```
template <class T, class U, class... Args>
constexpr explicit variant(in_place_type_t<T>, initializer_list<U> il, Args&&... args);
```

影响：仿佛使用参数 il, std::forward<Args>(args)... 构造类型 T 的对象来初始化包含的值。

后置条件：holds_alternative<T>(*this) 为 true。

抛出：调用 T 的选定构造函数时抛出的任何异常。

备注：除非 Types... 中 T 恰好出现一次且 is_constructible_v<T, initializer_list<U>&, Args...> 为 true，否则此函数不参与重载决议。如果 T 的选定构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。

```
template <size_t I, class... Args> constexpr explicit variant(in_place_index_t<I>, Args&&... args);
```

影响：仿佛使用参数 std::forward<Args>(args)... 构造类型 T_I 的对象来初始化包含的值。

后置条件：index() 是 I。

抛出：调用 T_I 的选定构造函数时抛出的任何异常。

备注：除非 I 小于 sizeof...(Types) 且 is_constructible_v<T_I, Args...> 为 true，否则此函数不参与重载决议。如果 T_I 的选定构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。

```
template <size_t I, class U, class... Args>
constexpr explicit variant(in_place_index_t<I>, initializer_list<U> il, Args&&... args);
```

影响：仿佛使用参数 il, std::forward<Args>(args)... 构造类型 T_I 的对象来初始化包含的值。

后置条件：index() 是 I。

备注：除非 I 小于 sizeof...(Types) 且 is_constructible_v<T_I, initializer_list<U>&, Args...> 为 true，否则此函数不参与重载决议。如果 T_I 的选定构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。

```
// allocator-extended constructors
template <class Alloc>
variant(allocator_arg_t, const Alloc& a);
template <class Alloc>
variant(allocator_arg_t, const Alloc& a, const variant& v);
template <class Alloc>
variant(allocator_arg_t, const Alloc& a, variant&& v);
template <class Alloc, class T>
variant(allocator_arg_t, const Alloc& a, T&& t);
template <class Alloc, class T>
variant(allocator_arg_t, const Alloc& a, initializer_list<U> il, Args&&... args);
template <class Alloc>
variant(allocator_arg_t, const Alloc& a, in_place_type_t<T>, Args&&... args);
template <class Alloc>
variant(allocator_arg_t, const Alloc& a, in_place_type_t<T>,
initializer_list<U> il, Args&&... args);
template <class Alloc, size_t I, class... Args>
variant(allocator_arg_t, const Alloc& a, in_place_index_t<I>, Args&&... args);
template <class Alloc, size_t I, class U, class... Args>
variant(allocator_arg_t, const Alloc& a, in_place_index_t<I>,
initializer_list<U> il, Args&&... args);
```

要求：Alloc 应满足分配器（Allocator，17.5.3.5）的要求。影响：等同于前面的构造函数，但包含值使用带分配器构造（uses-allocator construction，20.10.7.2）来构造。

### 20.7.3.2 析构函数 [variant.dtor]

```
~variant();
```

- 1 影响：如果 valueless_by_exception() 为 false，则销毁当前包含的值。
- 2 备注：如果对所有 T_i 都有 is_trivially_destructible_v<T> == true，则此析构函数应为平凡析构函数。

### 20.7.3.3 赋值 [variant.assign]

```
variant& operator=(const variant& rhs);
```

- 1 影响：
  - (1.1) — 如果 *this 和 rhs 都不包含值，则无影响。否则，
  - (1.2) — 如果 *this 包含值但 rhs 不包含，则销毁 *this 中包含的值并将 *this 设置为不包含值。否则，
  - (1.3) — 如果 index() == rhs.index()，则将 rhs 中包含的值赋给 *this 中包含的值。否则，
  - (1.4) — 将 rhs 中包含的值复制到一个临时对象，然后销毁 *this 中包含的任何值。将 *this 设置为保持与 rhs 相同的备选索引，并仿佛使用 std::forward<T_j>(TMP) 直接非列表初始化类型 T_j 的对象来初始化 *this 中包含的值，其中 TMP 是临时对象，j 是 rhs.index()。

- 2 返回：*this。
- 3 后置条件：index() == rhs.index()。
- 4 备注：除非对所有 i 都有 is_copy_constructible_v<T>&& is_copy_assignable_v<T>&& is_move_constructible_v<T>&& is_move_assignable_v<T> 为 true，否则此函数不参与重载决议。
  - (4.1) — 如果在调用 T_j 的复制赋值时抛出异常，则包含值的状态由 T_j 的复制赋值的异常安全保证定义；index() 将为 j。
  - (4.2) — 如果在调用 T_j 的复制构造（其中 j 是 rhs.index()）时抛出异常，则 *this 将保持不变。
  - (4.3) — 如果在调用 T_j 的移动构造时抛出异常，则 variant 将不包含任何值。

```
variant& operator=(variant&& rhs) noexcept(see below);
```

- 5 影响：
  - (5.1) — 如果 *this 和 rhs 都不包含值，则无影响。否则，
  - (5.2) — 如果 *this 包含值但 rhs 不包含，则销毁 *this 中包含的值并将 *this 设置为不包含值。否则，
  - (5.3) — 如果 index() == rhs.index()，则将 get<j>(std::move(rhs)) 赋给 *this 中包含的值，其中 j 是 index()。否则，
  - (5.4) — 销毁 *this 中包含的任何值。将 *this 设置为保持与 rhs 相同的备选索引，并仿佛使用 get<j>(std::move(rhs)) 直接非列表初始化类型 T_j 的对象来初始化 *this 中包含的值，其中 j 是 rhs.index()。

- 6 返回：*this。

