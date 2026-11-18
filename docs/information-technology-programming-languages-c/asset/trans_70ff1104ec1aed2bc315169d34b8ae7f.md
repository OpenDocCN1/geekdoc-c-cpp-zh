

效果：等效于返回 bool(x) ? *x < v : true；

```
template <class T, class U> constexpr bool operator<(const U& v, const optional<T>& x);
```
要求：表达式 v < *x 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? v < *x : false；

```
template <class T, class U> constexpr bool operator<(const optional<T>& x, const U& v);
```
要求：表达式 *x < v 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? *x < v : true；

```
template <class T, class U> constexpr bool operator<=(const U& v, const optional<T>& x);
```
要求：表达式 v <= *x 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? v <= *x : false；

```
template <class T, class U> constexpr bool operator>(const optional<T>& x, const U& v);
```
要求：表达式 *x > v 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? *x > v : false；

```
template <class T, class U> constexpr bool operator>(const U& v, const optional<T>& x);
```
要求：表达式 v > *x 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? v > *x : true；

```
template <class T, class U> constexpr bool operator>=(const optional<T>& x, const U& v);
```
要求：表达式 *x >= v 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? *x >= v : false；

```
template <class T, class U> constexpr bool operator>=(const U& v, const optional<T>& x);
```
要求：表达式 v >= *x 应当格式正确，且其结果应当可转换为 bool。
效果：等效于返回 bool(x) ? v >= *x : true；

## 23.6.9 专用算法 [optional.specalg]

```
template <class T> void swap(optional<T>& x, optional<T>& y) noexcept(noexcept(x.swap(y)));
```
效果：调用 x.swap(y)。
备注：除非 is_move_constructible_v<T> 为 true 且 is_swappable_v<T> 为 true，否则此函数不应参与重载决议。

```
template <class T> constexpr optional<decay_t<T>> make_optional(T&& v);
```
返回：optional<decay_t<T>>(std::forward<T>(v))。

```
template <class T, class... Args>
constexpr optional<T> make_optional(Args&&... args);
```
效果：等效于返回 optional<T>(in_place, std::forward<Args>(args)...)；

```
template <class T, class U, class... Args>
constexpr optional<T> make_optional(initializer_list<U> il, Args&&... args);
```
效果：等效于返回 optional<T>(in_place, il, std::forward<Args>(args)...)；

## 23.6.10 哈希支持 [optional.hash]

```
template <class T> struct hash<optional<T>>;
```

特化版 `hash<optional<T>>` 当且仅当 `hash<remove_const_t<T>>` 启用时启用（23.14.15）。启用后，对于类型 `optional<T>` 的对象 `o`，如果 `bool(o) == true`，则 `hash<optional<T>>()(o)` 应当求得与 `hash<remove_const_t<T>>()(*o)` 相同的值；否则其求得的值未指定。成员函数不保证为 noexcept。

## 23.7 变体 [variant]

### 23.7.1 总则 [variant.general]

变体对象持有并管理一个值的生存期。如果变体持有一个值，则该值的类型必须是传递给 variant 的模板参数类型之一。这些模板参数称为备选类型。

### 23.7.2 头文件 <variant> 概要 [variant.syn]

```
namespace std {
// 23.7.3, class template variant
template <class... Types>
class variant;

// 23.7.4, variant helper classes
template <class T> struct variant_size; // not defined
template <class T> struct variant_size<const T>;
template <class T> struct variant_size<volatile T>;
template <class T> struct variant_size<const volatile T>;
template <class... Types>
struct variant_size<variant<Types...>>;
template <class T> inline constexpr size_t variant_size_v = variant_size<T>::value;

template <size_t I, class T> struct variant_alternative; // not defined
template <size_t I, class T> struct variant_alternative<I, const T>;
template <size_t I, class T> struct variant_alternative<I, volatile T>;
template <size_t I, class T> struct variant_alternative<I, const volatile T>;
template <size_t I, class T> struct variant_alternative<I, T>;
template <size_t I, class T>
using variant_alternative_t = typename variant_alternative<I, T>::type;

template <size_t I, class... Types>
struct variant_alternative<I, variant<Types...>>;
inline constexpr size_t variant_npos = -1;

// 23.7.5, value access
template <class T, class... Types>
constexpr bool holds_alternative(const variant<Types...>&) noexcept;

template <size_t I, class... Types>
constexpr variant_alternative_t<I, variant<Types...>>& get(variant<Types...>&);
template <size_t I, class... Types>
constexpr variant_alternative_t<I, variant<Types...>>&& get(variant<Types...>&&);
template <size_t I, class... Types>
constexpr const variant_alternative_t<I, variant<Types...>>& get(const variant<Types...>&);
template <size_t I, class... Types>
constexpr const variant_alternative_t<I, variant<Types...>>& get(const variant<Types...>&);
}
```

```
template <size_t I, class... Types>
constexpr const variant_alternative_t<I, variant<Types...>>&& get(const variant<Types...>&&);
```

```
template <class T, class... Types>
constexpr T& get(variant<Types...>&);
template <class T, class... Types>
constexpr T&& get(variant<Types...>&&);
template <class T, class... Types>
constexpr const T& get(const variant<Types...>&);
template <class T, class... Types>
constexpr const T&& get(const variant<Types...>&&);
```

```
template <size_t I, class... Types>
constexpr add_pointer_t<variant_alternative_t<I, variant<Types...>>>
get_if(variant<Types...>*) noexcept;
template <size_t I, class... Types>
constexpr add_pointer_t<const variant_alternative_t<I, variant<Types...>>>
get_if(const variant<Types...>*) noexcept;
```

```
template <class T, class... Types>
constexpr add_pointer_t<T>
get_if(variant<Types...>*) noexcept;
template <class T, class... Types>
constexpr add_pointer_t<const T>
get_if(const variant<Types...>*) noexcept;
```

```
// 23.7.6, relational operators
template <class... Types>
constexpr bool operator==(const variant<Types...>&, const variant<Types...>&);
template <class... Types>
constexpr bool operator!=(const variant<Types...>&, const variant<Types...>&);
template <class... Types>
constexpr bool operator<(const variant<Types...>&, const variant<Types...>&);
template <class... Types>
constexpr bool operator>(const variant<Types...>&, const variant<Types...>&);
template <class... Types>
constexpr bool operator<=(const variant<Types...>&, const variant<Types...>&);
template <class... Types>
constexpr bool operator>=(const variant<Types...>&, const variant<Types...>&);
```

```
// 23.7.7, visitation
template <class Visitor, class... Variants>
constexpr see_below visit(Visitor&&, Variants&&...);
```

```
// 23.7.8, class monostate
struct monostate;
```

```
// 23.7.9, monostate relational operators
constexpr bool operator<(monostate, monostate) noexcept;
constexpr bool operator>(monostate, monostate) noexcept;
constexpr bool operator<=(monostate, monostate) noexcept;
constexpr bool operator>=(monostate, monostate) noexcept;
constexpr bool operator==(monostate, monostate) noexcept;
constexpr bool operator!=(monostate, monostate) noexcept;
```

```
template <class... Types>
void swap(variant<Types...>& x, variant<Types...>& y) noexcept(see below);

// 23.7.11, class bad_variant_access
class bad_variant_access;

// 23.7.12, hash support
template <class T> struct hash;
template <class... Types> struct hash<variant<Types...>>;
template <> struct hash<monostate>;

// 23.7.13, allocator-related traits
template <class T, class Alloc> struct uses_allocator;
template <class... Types, class Alloc> struct uses_allocator<variant<Types...>, Alloc>;
}
```

### 23.7.3 类模板 variant [variant.variant]

```
namespace std {
template <class... Types>
class variant {
public:
// 23.7.3.1, constructors
constexpr variant() noexcept(see below);
variant(const variant&);
variant(variant&&) noexcept(see below);
template <class T>
constexpr variant(T&&) noexcept(see below);
template <class T, class... Args>
constexpr explicit variant(in_place_type_t<T>, Args&&...);
template <class T, class U, class... Args>
constexpr explicit variant(in_place_type_t<T>, initializer_list<U>, Args&&...);
template <size_t I, class... Args>
constexpr explicit variant(in_place_index_t<I>, Args&&...);
template <size_t I, class U, class... Args>
constexpr explicit variant(in_place_index_t<I>, initializer_list<U>, Args&&...);
// allocator-extended constructors
template <class Alloc>
variant(allocator_arg_t, const Alloc&);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, const variant&);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, variant&&);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, const T&);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, T&&);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, in_place_type_t<T>,
initializer_list<U>, Args&&...);
```

