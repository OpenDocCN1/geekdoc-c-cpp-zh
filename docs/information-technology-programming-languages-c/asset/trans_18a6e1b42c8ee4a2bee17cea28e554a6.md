

## 表 39 — optional::swap(optional<T>) 的效果

| | *this 包含一个值 | *this 不包含一个值 |
|---|---|---|
| **rhs 包含一个值** | 调用 swap(*(this), rhs) | 以表达式 std::move(*rhs) 为对象类型 T 进行直接非列表初始化的方式初始化 *this 的包含值；随后执行 rhs.val->T::~T()；后置条件是 *this 包含一个值且 rhs 不包含一个值 |
| **rhs 不包含一个值** | 以表达式 std::move(*(this)) 为对象类型 T 进行直接非列表初始化的方式初始化 rhs 的包含值；随后执行 val->T::~T()；后置条件是 *this 不包含一个值且 rhs 包含一个值 | 无效果 |

2 返回：val.

3 抛出：无。

4 备注：这些函数应为 constexpr 函数。

```
constexpr const T& operator*() const&;
constexpr T& operator*() &;
```

5 要求：*this 包含一个值.

6 返回：*val.

7 抛出：无。

8 备注：这些函数应为 constexpr 函数.

```
constexpr T&& operator*() &&;
constexpr const T&& operator*() const&&;
```

9 要求：*this 包含一个值.

10 效果：等效于：return std::move(*val);

```
constexpr explicit operator bool() const noexcept;
```

11 返回：当且仅当 *this 包含一个值时返回 true.

12 备注：此函数应为 constexpr 函数.

```
constexpr bool has_value() const noexcept;
```

13 返回：当且仅当 *this 包含一个值时返回 true.

14 备注：此函数应为 constexpr 函数.

- `constexpr const T& value() const&;`
- `constexpr T& value() &;`

15 效果：等效于：
    return bool(*this) ? *val : throw bad_optional_access();

- `constexpr T&& value() &&;`
- `constexpr const T&& value() const&&;`

16 效果：等效于：
    return bool(*this) ? std::move(*val) : throw bad_optional_access();

- `template <class U> constexpr T value_or(U&& v) const&;`

17 效果：等效于：
    return bool(*this) ? **this : static_cast<T>(std::forward<U>(v));

18 备注：如果 is_copy_constructible_v<T>&& is_convertible_v<U&&, T> 为 false，则程序格式错误.

- `template <class U> constexpr T value_or(U&& v) &&;`

19 效果：等效于：
    return bool(*this) ? std::move(**this) : static_cast<T>(std::forward<U>(v));

20 备注：如果 is_move_constructible_v<T>&& is_convertible_v<U&&, T> 为 false，则程序格式错误.

## 23.6.6 修改器 [optional.mod]

```
void reset() noexcept;
```

1 效果：如果 *this 包含一个值，则调用 val->~T() 销毁包含的值；否则无效果.

2 后置条件：*this 不包含一个值.

## 23.6.4 无值状态指示器 [optional.nullopt]

```
struct nullopt_t { see below };
inline constexpr nullopt_t nullopt(unspecified);
```

1 结构体 nullopt_t 是一个空结构体类型，用作唯一类型以指示 optional 对象不包含值的状态。特别是，optional<T> 具有一个以 nullopt_t 作为单个参数的构造函数；这表示构造一个不包含值的 optional 对象.

2 类型 nullopt_t 不应具有默认构造函数或初始化列表构造函数，且不应为聚合体.

## 23.6.5 类 bad_optional_access [optional.bad.access]

```
class bad_optional_access : public exception {
public:
bad_optional_access();
};
```

1 类 bad_optional_access 定义了作为异常抛出的对象类型，用于报告尝试访问不包含值的 optional 对象的值的情况。

```
bad_optional_access();
```

2 效果：构造 bad_optional_access 类的一个对象。

后置条件：what() 返回一个实现定义的 NTBS.

## 23.6.6 关系运算符 [optional.relops]

```
template <class T, class U> constexpr bool operator==(const optional<T>& x, const optional<U>& y);
Requires: The expression *x == *y shall be well-formed and its result shall be convertible to bool.
[Note: T need not be EqualityComparable. -- end note]
Returns: If bool(x) != bool(y), false; otherwise if bool(x) == false, true; otherwise *x == *y.
Remarks: Specializations of this function template for which *x == *y is a core constant expression shall be constexpr functions.
```

```
template <class T, class U> constexpr bool operator!=(const optional<T>& x, const optional<U>& y);
Requires: The expression *x != *y shall be well-formed and its result shall be convertible to bool.
Returns: If bool(x) != bool(y), true; otherwise, if bool(x) == false, false; otherwise *x != *y.
Remarks: Specializations of this function template for which *x != *y is a core constant expression shall be constexpr functions.
```

```
template <class T, class U> constexpr bool operator<(const optional<T>& x, const optional<U>& y);
Requires: *x < *y shall be well-formed and its result shall be convertible to bool.
Returns: If !y, false; otherwise, if !x, true; otherwise *x < *y.
Remarks: Specializations of this function template for which *x < *y is a core constant expression shall be constexpr functions.
```

```
template <class T, class U> constexpr bool operator>(const optional<T>& x, const optional<U>& y);
Requires: The expression *x > *y shall be well-formed and its result shall be convertible to bool.
Returns: If !x, false; otherwise, if !y, true; otherwise *x > *y.
Remarks: Specializations of this function template for which *x > *y is a core constant expression shall be constexpr functions.
```

```
template <class T, class U> constexpr bool operator<=(const optional<T>& x, const optional<U>& y);
Requires: The expression *x <= *y shall be well-formed and its result shall be convertible to bool.
Returns: If !x, true; otherwise, if !y, false; otherwise *x <= *y.
Remarks: Specializations of this function template for which *x <= *y is a core constant expression shall be constexpr functions.
```

```
template <class T, class U> constexpr bool operator>=(const optional<T>& x, const optional<U>& y);
Requires: The expression *x >= *y shall be well-formed and its result shall be convertible to bool.
Returns: If !y, true; otherwise, if !x, false; otherwise *x >= *y.
Remarks: Specializations of this function template for which *x >= *y is a core constant expression shall be constexpr functions.
```

## 23.6.7 与 nullopt 的比较 [optional.nullops]

```
template <class T> constexpr bool operator==(const optional<T>& x, nullopt_t) noexcept;
template <class T> constexpr bool operator==(nullopt_t, const optional<T>& x) noexcept;
Returns: !x.
```

- 2. `template <class T> constexpr bool operator!=(const optional<T>& x, nullopt_t) noexcept;`
   `template <class T> constexpr bool operator!=(nullopt_t, const optional<T>& x) noexcept;`
   返回：bool(x).

- 3. `template <class T> constexpr bool operator<(const optional<T>& x, nullopt_t) noexcept;`
   返回：false.

- 4. `template <class T> constexpr bool operator<(nullopt_t, const optional<T>& x) noexcept;`
   返回：bool(x).

- 5. `template <class T> constexpr bool operator<=(const optional<T>& x, nullopt_t) noexcept;`
   返回：!x.

- 6. `template <class T> constexpr bool operator<=(nullopt_t, const optional<T>& x) noexcept;`
   返回：true.

- 7. `template <class T> constexpr bool operator>(const optional<T>& x, nullopt_t) noexcept;`
   返回：bool(x).

- 8. `template <class T> constexpr bool operator>(nullopt_t, const optional<T>& x) noexcept;`
   返回：false.

- 9. `template <class T> constexpr bool operator>=(const optional<T>& x, nullopt_t) noexcept;`
   返回：true.

- 10. `template <class T> constexpr bool operator>=(nullopt_t, const optional<T>& x) noexcept;`
    返回：!x.

## 23.6.8 与 T 的比较 [optional.comp_with_t]

- 1. `template <class T, class U> constexpr bool operator==(const optional<T>& x, const U& v);`
   要求：表达式 *x == v 应格式正确且其结果应可转换为 bool。
   [注：T 无需为 EqualityComparable。— 结束注]
   效果：等效于：return bool(x) ? *x == v : false；

- 2. `template <class T, class U> constexpr bool operator==(const U& v, const optional<T>& x);`
   要求：表达式 v == *x 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? v == *x : false；

- 3. `template <class T, class U> constexpr bool operator!=(const optional<T>& x, const U& v);`
   要求：表达式 v == *x 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? v == *x : false；

- 4. `template <class T, class U> constexpr bool operator!=(const U& v, const optional<T>& x);`
   要求：表达式 v == *x 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? v == *x : false；

- 5. `template <class T, class U> constexpr bool operator<(const optional<T>& x, const U& v);`
   要求：表达式 *x < v 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? *x < v : true；

- 6. `template <class T, class U> constexpr bool operator<(const U& v, const optional<T>& x);`
   要求：表达式 v < *x 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? v < *x : true；

- 7. `template <class T, class U> constexpr bool operator<=(const optional<T>& x, const U& v);`
   要求：表达式 v <= *x 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? v <= *x : true；

- 8. `template <class T, class U> constexpr bool operator<=(const U& v, const optional<T>& x);`
   要求：表达式 v <= *x 应格式正确且其结果应可转换为 bool。
   效果：等效于：return bool(x) ? v <= *x : true；

- 9. `template <class T, class U> constexpr bool operator>(const optional<T>& x, const U& v);`
   要求：表达式 *x > v 应格式正确且其结果应可转换为 bool。

