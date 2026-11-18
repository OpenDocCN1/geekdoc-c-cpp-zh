

template <class T, class U> constexpr bool operator==(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator==(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator!=(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator!=(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator<(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator<(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator>(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator>(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator<=(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator<=(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator>=(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator>=(const U&, const optional<T>&);

```
// 23.6.9, specialized algorithms
void swap(optional<T>&, optional<T>&) noexcept(see below);
template <class T>
constexpr optional<T> make_optional(T&&);
template <class T, class... Args>
constexpr optional<T> make_optional(Args&&... args);
template <class T, class U, class... Args>
constexpr optional<T> make_optional(initializer_list<U> il, Args&&... args);
}
```

```
// 23.6.10, hash support
template <class T> struct hash;
template <class T> struct hash<optional<T>>;
}
```

- 1 若程序需为引用类型，或为可能带 cv 限定的类型 in_place_t 或 nullopt_t 实例化模板 optional，则该程序格式错误。

## 23.6.3 类模板 optional [optional.optional]

```
template <class T>
class optional {
public:
using value_type = T;

// 23.6.3.1, constructors
constexpr optional() noexcept;
constexpr optional(nullopt_t) noexcept;
constexpr optional(const optional&);
constexpr optional(optional&&) noexcept(see below);
template <class... Args>
constexpr explicit optional(in_place_t, Args&&...);
template <class U, class... Args>
constexpr explicit optional(in_place_t, initializer_list<U>, Args&&...);
template <class U = T>
explicit constexpr optional(U&&);
template <class U>
explicit constexpr optional(const optional<U>&);
template <class U>
explicit constexpr optional(optional<U>&&);

// 23.6.3.2, destructor
~optional();

// 23.6.3.3, assignment
optional& operator=(nullopt_t) noexcept;
optional& operator=(const optional&);
optional& operator=(optional&&) noexcept(see below);
template <class U = T> optional& operator=(U&&);
template <class U> optional& operator=(const optional<U>&);
template <class U> optional& operator=(optional<U>&&);
template <class... Args> T& emplace(Args&&...);
template <class U, class... Args> T& emplace(initializer_list<U>, Args&&...);
// 23.6.3.4, swap
void swap(optional&) noexcept(see below);
```

```
// 23.6.3.5, observers
constexpr const T* operator->() const;
constexpr T* operator->();
constexpr const T& operator*() const&;
constexpr T& operator*() &;
constexpr T&& operator*() &&;
constexpr const T&& operator*() const&&;
constexpr explicit operator bool() const noexcept;
constexpr bool has_value() const noexcept;
constexpr const T& value() const&;
constexpr T& value() &;
constexpr T&& value() &&;
constexpr const T&& value() const&&;
template <class U> constexpr T value_or(U&&) const&;
template <class U> constexpr T value_or(U&&) &&;
```

```
// 23.6.3.6, modifiers
void reset() noexcept;
private:
T *val; // exposition only
};
```

```
template<class T> optional(T) -> optional<T>;
```

- 1 optional<T> 的任意实例在任一时刻要么包含一个值，要么不包含值。当 optional<T> 的实例包含一个值时，意味着一个类型 T 的对象（称为可选对象的包含的值）被分配在 optional 对象的存储空间内。实现不得使用额外存储（如动态内存）来分配其包含的值。包含的值应分配在 optional<T> 存储中适合类型 T 对齐的区域内。当类型 optional<T> 的对象进行上下文转换为 bool 时，若对象包含值，则转换返回 true；否则返回 false。

- 2 成员 val 仅用于说明目的。当 optional<T> 对象包含一个值时，val 指向包含的值。

- 3 T 应为对象类型，并应满足 Destructible（表 27）的要求。[optional.ctor]

### 23.6.3.1 构造函数

```
[optional.ctor]
constexpr optional() noexcept;
constexpr optional(nullopt_t) noexcept;
```

- 1 后置条件：*this 不包含值。

- 2 备注：未初始化任何包含的值。对于每种对象类型 T，这些构造函数应为 constexpr 构造函数（10.1.5）。

constexpr optional(const optional& rhs);

- 3 作用：如果 rhs 包含值，则仿佛使用表达式 *rhs 对类型 T 的对象进行直接非列表初始化来初始化包含的值。

- 4 后置条件：bool(rhs) == bool(*this)。

- 5 抛出：T 的所选构造函数抛出的任何异常。

- 6 备注：除非 is_copy_constructible_v<T> 为 true，否则此构造函数应定义为 deleted。如果 is_trivially_copy_constructible_v<T> 为 true，此构造函数应为 constexpr 构造函数。

constexpr optional(optional&& rhs) noexcept(see below);

- 7 作用：如果 rhs 包含值，则仿佛使用表达式 std::move(*rhs) 对类型 T 的对象进行直接非列表初始化来初始化包含的值。bool(rhs) 保持不变。

- 8 后置条件：bool(rhs) == bool(*this)。

- 9 抛出：T 的所选构造函数抛出的任何异常。

- 10 备注：noexcept 内的表达式等价于 is_nothrow_move_constructible_v<T>。除非 is_move_constructible_v<T> 为 true，否则此构造函数不参与重载决议。如果 is_trivially_move_constructible_v<T> 为 true，此构造函数应为 constexpr 构造函数。

template<class... Args> constexpr explicit optional(in_place_t, Args&&... args);

- 11 作用：仿佛使用参数 std::forward<Args>(args)... 对类型 T 的对象进行直接非列表初始化来初始化包含的值。

- 12 后置条件：*this 包含一个值。

- 13 抛出：T 的所选构造函数抛出的任何异常。

- 14 备注：如果用于初始化的 T 的所选构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。除非 is_constructible_v<T, Args&&...> 为 true，否则此构造函数不参与重载决议。

template<class U, class... Args>
constexpr explicit optional(in_place_t, initializer_list<U> il, Args&&... args);

- 15 作用：仿佛使用参数 il, std::forward<Args>(args)... 对类型 T 的对象进行直接非列表初始化来初始化包含的值。

- 16 后置条件：*this 包含一个值。

- 17 抛出：T 的所选构造函数抛出的任何异常。

- 18 备注：除非 is_constructible_v<T, initializer_list<U>&, Args&&...> 为 true，否则此构造函数不参与重载决议。如果用于初始化的 T 的所选构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。

- 19 [注：以下构造函数被有条件地指定为 explicit。这通常通过声明两个这样的构造函数来实现，其中最多有一个参与重载决议。——结束注]

template<class U = T> explicit constexpr optional(U&& v);

- 20 作用：仿佛使用表达式 std::forward<U>(v) 对类型 T 的对象进行直接非列表初始化来初始化包含的值。

- 21 后置条件：*this 包含一个值。

- 22 抛出：T 的所选构造函数抛出的任何异常。

- 23 备注：如果 T 的所选构造函数是 constexpr 构造函数，则此构造函数应为 constexpr 构造函数。除非 is_constructible_v<T, U&&> 为 true、is_same_v<decay_t<U>, in_place_t> 为 false 且 is_same_v<optional<T>, decay_t<U>> 为 false，否则此构造函数不参与重载决议。当且仅当 is_convertible_v<U&&, T> 为 false 时，此构造函数为 explicit。

```
template <class U> explicit(const optional<U>&& rhs);
```

- 24 作用：如果 rhs 包含值，则仿佛使用表达式 *rhs 对类型 T 的对象进行直接非列表初始化来初始化包含的值。

- 25 后置条件：bool(rhs) == bool(*this)。

- 26 抛出：T 的所选构造函数抛出的任何异常。

- 27 备注：除非满足以下条件，否则此构造函数不参与重载决议：
  - is_constructible_v<T, const U&> 为 true，
  - is_constructible_v<T, optional<U>&&> 为 false，
  - is_constructible_v<T, optional<U&&>&> 为 false，
  - is_constructible_v<T, const optional<U>&&> 为 false，
  - is_constructible_v<T, const optional<U&&>&> 为 false，
  - is_convertible_v<optional<U>&, T> 为 false，
  - is_convertible_v<optional<U&&>, T> 为 false，
  - is_convertible_v<const optional<U>&&, T> 为 false，且
  - is_convertible_v<const optional<U&&>&, T> 为 false。

当且仅当 is_convertible_v<const U&, T> 为 false 时，此构造函数为 explicit。

```
template <class U> explicit(optional<U>&& rhs);
```

- 28 作用：如果 rhs 包含值，则仿佛使用表达式 std::move(*rhs) 对类型 T 的对象进行直接非列表初始化来初始化包含的值。bool(rhs) 保持不变。

- 29 后置条件：bool(rhs) == bool(*this)。

- 30 抛出：T 的所选构造函数抛出的任何异常。

- 31 备注：除非满足以下条件，否则此构造函数不参与重载决议：
  - is_constructible_v<T, const U&> 为 true，
  - is_constructible_v<T, optional<U>&&> 为 false，
  - is_constructible_v<T, optional<U&&>&> 为 false，
  - is_constructible_v<T, const optional<U>&&> 为 false，
  - is_constructible_v<T, const optional<U&&>&> 为 false，
  - is_convertible_v<optional<U>&, T> 为 false，
  - is_convertible_v<optional<U&&>, T> 为 false，
  - is_convertible_v<const optional<U>&&, T> 为 false，且
  - is_convertible_v<const optional<U&&>&, T> 为 false。

当且仅当 is_convertible_v<U&&, T> 为 false 时，此构造函数为 explicit。

### 23.6.3.2 析构函数 [optional.dtor]

```
~optional();
```

- 1 作用：如果 is_trivially_destructible_v<T> 不等于 true 且 *this 包含值，则调用

