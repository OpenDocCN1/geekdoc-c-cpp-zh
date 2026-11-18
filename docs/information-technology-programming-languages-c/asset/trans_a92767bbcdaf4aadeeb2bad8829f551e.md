

```
// 23.2.3, swap
template <class T>
void swap(T& a, T& b) noexcept(see below);
template <class T, size_t N>
void swap(T (a)[N], T (b)[N]) noexcept(is_nothrow_swappable_v<T>);

// 23.2.4, exchange
template <class T, class U = T>
T exchange(T& obj, U&& new_val);

// 23.2.5, forward/move
template <class T>
constexpr T&& forward(remove_reference_t<T>& t) noexcept;
template <class T>
constexpr T&& forward(remove_reference_t<T>&& t) noexcept;
template <class T>
constexpr remove_reference_t<T>&& move(T&&) noexcept;
template <class T>
constexpr conditional_t<
!is_nothrow_move_constructible_v<T>&& is_copy_constructible_v<T>, const T&, T&&>
move_if_noexcept(T& x) noexcept;

// 23.2.6, as_const
template <class T>
constexpr add_const_t<T>& as_const(T& t) noexcept;
template <class T>
void as_const(const T&&) = delete;

// 23.2.7, declval
template <class T>
add_rvalue_reference_t<T> declval() noexcept; // as unevaluated operand

// 23.3, Compile-time integer sequences
template <class T, T... I>
struct integer_sequence;
template <size_t... I>
using index_sequence = integer_sequence<size_t, I...>;
template <class T, T N>
using make_integer_sequence = integer_sequence<T, see below>;
template <size_t N>
using make_index_sequence = make_integer_sequence<size_t, N>;
template <class... T>
using index_sequence_for = make_index_sequence<sizeof...(T)>;

// 23.4, class template pair
template <class T1, class T2>
struct pair;

// 23.4.3, pair specialized algorithms
template <class T1, class T2>
constexpr bool operator==(const pair<T1, T2>&, const pair<T1, T2>&);
template <class T1, class T2>
constexpr bool operator< (const pair<T1, T2>&, const pair<T1, T2>&);
```

```
template <class T1, class T2>
constexpr bool operator==(const pair<T1, T2>&, const pair<T1, T2>&);

template <class T1, class T2>
constexpr bool operator!=(const pair<T1, T2>&, const pair<T1, T2>&);

template <class T1, class T2>
constexpr bool operator<(const pair<T1, T2>&, const pair<T1, T2>&);

template <class T1, class T2>
constexpr bool operator>(const pair<T1, T2>&, const pair<T1, T2>&);

template <class T1, class T2>
constexpr bool operator<=(const pair<T1, T2>&, const pair<T1, T2>&);

template <class T1, class T2>
constexpr bool operator>=(const pair<T1, T2>&, const pair<T1, T2>&);

template <class T1, class T2>
void swap(pair<T1, T2>& x, pair<T1, T2>& y) noexcept(noexcept(x.swap(y)));

template <class T1, class T2>
constexpr pair see below make_pair(T1&&, T2&&);

// 23.4.4, tuple-like access to pair
template <class I> class tuple_size;

template <size_t I, class T1, class T2> struct tuple_element<I, pair<T1, T2>>;

template <class T1, class T2> struct tuple_size<pair<T1, T2>>;

template <class T1, class T2> struct tuple_element<0, pair<T1, T2>>;

template <class T1, class T2> struct tuple_element<1, pair<T1, T2>>;

template<size_t I, class T1, class T2>
constexpr tuple_element_t<I, const pair<T1, T2>>& get(const pair<T1, T2>&) noexcept;

template<size_t I, class T1, class T2>
constexpr tuple_element_t<I, T1>& get(pair<T1, T2>&) noexcept;

template<size_t I, class T1, class T2>
constexpr tuple_element_t<I, T1>&& get(pair<T1, T2>&&) noexcept;

template<size_t I, class T1, class T2>
constexpr tuple_element_t<I, const T1>&& get(const pair<T1, T2>&&) noexcept;

template <class T1, class T2>
constexpr T1& get(pair<T1, T2>& p) noexcept;

template <class T1, class T2>
constexpr T1&& get(pair<T1, T2>&& p) noexcept;

template <class T1, class T2>
constexpr const T1& get(const pair<T1, T2>& p) noexcept;

template <class T1, class T2>
constexpr const T1&& get(const pair<T1, T2>&& p) noexcept;

template <class T2, class T1>
constexpr T2& get(pair<T1, T2>& p) noexcept;

template <class T2, class T1>
constexpr T2&& get(pair<T1, T2>&& p) noexcept;

template <class T2, class T1>
constexpr const T2& get(const pair<T1, T2>& p) noexcept;

template <class T2, class T1>
constexpr const T2&& get(const pair<T1, T2>&& p) noexcept;

// 23.4.5, pair piecewise construction
struct piecewise_construct_t {
explicit piecewise_construct_t() = default;
};
inline constexpr piecewise_construct_t piecewise_construct{};
template <class... Types> class tuple; // defined in <tuple> (23.5.8)
```

```
// in-place construction
struct in_place_t {
    explicit in_place_t() = default;
};
inline constexpr in_place_t in_place{};
template <class T>
struct in_place_type_t {
    explicit in_place_type_t() = default;
};
template <class T> inline constexpr in_place_type_t<T> in_place_type{};
template <size_t I>
struct in_place_index_t {
    explicit in_place_index_t() = default;
};
template <size_t I> inline constexpr in_place_index_t<I> in_place_index{};
```

```
// floating-point format for primitive numerical conversion
enum class chars_format {
    scientific = unspecified,
    fixed = unspecified,
    hex = unspecified,
    general = fixed | scientific
};
```

```
// 23.2.8, primitive numerical output conversion
struct to_chars_result {
    char* ptr;
    error_code ec;
};
to_chars_result to_chars(char* first, char* last, see below value, int base = 10);
to_chars_result to_chars(char* first, char* last, float value);
to_chars_result to_chars(char* first, char* last, double value);
to_chars_result to_chars(char* first, char* last, long double value);
to_chars_result to_chars(char* first, char* last, float value,
    chars_format fmt);
to_chars_result to_chars(char* first, char* last, double value,
    chars_format fmt);
to_chars_result to_chars(char* first, char* last, long double value,
    chars_format fmt);
to_chars_result to_chars(char* first, char* last, float value,
    chars_format fmt, int precision);
to_chars_result to_chars(char* first, char* last, double value,
    chars_format fmt, int precision);
to_chars_result to_chars(char* first, char* last, long double value,
    chars_format fmt, int precision);
```

```
// 23.2.9, primitive numerical input conversion
struct from_chars_result {
    const char* ptr;
    error_code ec;
};
```

```
from_chars_result from_chars(const char* first, const char* last,
                             see below& value, int base = 10);

from_chars_result from_chars(const char* first, const char* last, float& value,
                             chars_format fmt = chars_format::general);
from_chars_result from_chars(const char* first, const char* last, double& value,
                             chars_format fmt = chars_format::general);
from_chars_result from_chars(const char* first, const char* last, long double& value,
                             chars_format fmt = chars_format::general);
from_chars_result from_chars(const char* first, const char* last, long double& value,
                             chars_format fmt = chars_format::general);
}
```

1 头文件 <utility> 定义了本章中描述的多种类型和函数模板。它还定义了模板 pair 以及各种作用于 pair 对象的函数模板。

2 类型 chars_format 是一种掩码类型（20.4.2.1.4），其元素为 scientific、fixed 和 hex。

## 23.2.2 运算符 [operators]

1 为避免从 operator== 重复定义 operator!=，以及从 operator< 重复定义运算符 >、<、<= 和 >=，该库提供了以下内容：

```
template <class T> bool operator!=(const T& x, const T& y);
```

2 要求：类型 T 是 EqualityComparable（表 20）。

3 返回：!(x == y)。

```
template <class T> bool operator>(const T& x, const T& y);
```

4 要求：类型 T 是 LessThanComparable（表 21）。

5 返回：y < x。

```
template <class T> bool operator<=(const T& x, const T& y);
```

6 要求：类型 T 是 LessThanComparable（表 21）。

7 返回：!(y < x)。

```
template <class T> bool operator>=(const T& x, const T& y);
```

8 要求：类型 T 是 LessThanComparable（表 21）。

9 返回：!(x < y)。

10 在本库中，每当为 operator!=、operator>、operator>= 或 operator<= 提供声明，且未明确提供要求和语义时，其要求和语义均按本章规定。

## 23.2.3 swap [utility.swap]

```
template <class T>
void swap(T& a, T& b) noexcept(see below);
```

1 备注：除非 is_move_constructible_v<T>&& is_move_assignable_v<T> 为 true，否则此函数不参与重载决议。noexcept 内的表达式等价于：

```
is_nothrow_move_constructible_v<T>&& is_nothrow_move_assignable_v<T>
```

2 要求：类型 T 必须是 MoveConstructible（表 23）且是 MoveAssignable（表 25）。

3 效果：交换两个位置中存储的值。

