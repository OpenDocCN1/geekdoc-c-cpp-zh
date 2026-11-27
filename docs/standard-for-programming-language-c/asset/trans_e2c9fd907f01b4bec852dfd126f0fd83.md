

## 20.6.10 哈希支持 [optional.hash]

```
template <class T> struct hash<optional<T>>;
```

专用化 hash<optional<T>> 仅在 hash<remove_const_t<T>> 被启用时启用（20.14.15）。启用时，对于类型 optional<T> 的对象 o，如果 bool(o) == true，则 hash<optional<T>>()(o) 应计算为与 hash<remove_const_t<T>>()(*o) 相同的值；否则计算为未指定的值。

## 20.7 变体 [variant]

### 20.7.1 总览 [variant.general]

变体对象持有并管理值的生命周期。如果变体持有一个值，该值的类型必须是传递给 variant 的模板参数类型之一。这些模板参数称为备选类型。

### 20.7.2 头文件 <variant> 概要 [variant.syn]

```
namespace std {
// 20.7.3, template class variant
template <class... Types>
class variant;

// 20.7.4, variant helper classes
template <class T> struct variant_size; // not defined
template <class T> struct variant_size<const T>;
template <class T> struct variant_size<volatile T>;
template <class T> struct variant_size<const volatile T>;
template <class T>
constexpr size_t variant_size_v = variant_size<T>::value;

template <class... Types>
struct variant_size<variant<Types...>>;

template <size_t I, class T> struct variant_alternative; // not defined
template <size_t I, class T> struct variant_alternative<I, const T>;
template <size_t I, class T> struct variant_alternative<I, volatile T>;
template <size_t I, class T> struct variant_alternative<I, const volatile T>;
template <size_t I, class T>
using variant_alternative_t = typename variant_alternative<I, T>::type;

template <size_t I, class... Types>
struct variant_alternative<I, variant<Types...>>;

constexpr size_t variant_npos = -1;

// 20.7.5, value access
template <class T, class... Types>
constexpr bool holds_alternative(const variant<Types...>&) noexcept;

template <size_t I, class... Types>
constexpr variant_alternative_t<I, variant<Types...>>& get(variant<Types...>&);
template <size_t I, class... Types>
constexpr variant_alternative_t<I, variant<Types...>>&& get(variant<Types...>&&);
template <size_t I, class... Types>
constexpr const variant_alternative_t<I, variant<Types...>>& get(const variant<Types...>&);
template <size_t I, class... Types>
constexpr const variant_alternative_t<I, variant<Types...>>& get(const variant<Types...>&&);

template <class T, class... Types>
constexpr T& get(variant<Types...>&&);
template <class T, class... Types>
constexpr T&& get(variant<Types...>&&);
template <class T, class... Types>
constexpr const T& get(const variant<Types...>&&);
template <class T, class... Types>
constexpr const T&& get(const variant<Types...>&&);

template <size_t I, class... Types>
constexpr add_pointer_t<variant_alternative_t<I, variant<Types...>>>
get_if(variant<Types...>*) noexcept;
template <size_t I, class... Types>
constexpr add_pointer_t<const variant_alternative_t<I, variant<Types...>>>
get_if(const variant<Types...>*) noexcept;

template <class T, class... Types>
constexpr add_pointer_t<T>
get_if(variant<Types...>*) noexcept;
template <class T, class... Types>
constexpr add_pointer_t<const T>
get_if(const variant<Types...>*) noexcept;
```

### 20.7.6 关系运算符

```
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

### 20.7.7 访问

```
template <class Visitor, class... Variants>
constexpr see below visit(Visitor&&, Variants&&...);
```

### 20.7.8 类 monostate

```
struct monostate;
```

### 20.7.9 monostate 关系运算符

```
constexpr bool operator==(monostate, monostate) noexcept;
constexpr bool operator<(monostate, monostate) noexcept;
constexpr bool operator>(monostate, monostate) noexcept;
constexpr bool operator<=(monostate, monostate) noexcept;
constexpr bool operator>=(monostate, monostate) noexcept;
constexpr bool operator!=(monostate, monostate) noexcept;
```

### 20.7.10 专用算法

```
template <class... Types>
void swap(variant<Types...>&, variant<Types...>&) noexcept(see below);
// 20.7.11, class bad_variant_access
class bad_variant_access;
// 20.7.12, hash support
template <class T> struct hash;
template <class... Types> struct hash<variant<Types...>>;
template <> struct hash<monostate>;
// 20.7.13, allocator-related traits
template <class T, class Alloc> struct uses_allocator;
template <class... Types, class Alloc> struct uses_allocator<variant<Types...>, Alloc>;
}
```

### 20.7.3 类模板 variant [variant.variant]

```
namespace std {
template <class... Types>
class variant {
public:
// 20.7.3.1, constructors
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
variant(allocator_arg_t, const Alloc&, T&&);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, in_place_type_t<T>, Args&&...);
template <class Alloc>
variant(allocator_arg_t, const Alloc&, in_place_type_t<T>,
initializer_list<U>, Args&&...);
template <class Alloc, size_t I, class... Args>
variant(allocator_arg_t, const Alloc&, in_place_index_t<I>, Args&&...);
template <class Alloc, size_t I, class U, class... Args>
  variant(allocator_arg_t, const Alloc&, in_place_index_t<I>,
          initializer_list<U>, Args&&...);
// 20.7.3.2, destructor
~variant();
// 20.7.3.3, assignment
variant& operator=(const variant&);
variant& operator=(variant&&) noexcept(see below);
template <class T> variant& operator=(T&&) noexcept(see below);
// 20.7.3.4, modifiers
template <class T, class... Args>
  void emplace(Args&&...);
template <class T, class U, class... Args>
  void emplace(initializer_list<U>, Args&&...);
template <size_t I, class... Args>
  void emplace(Args&&...);
template <size_t I, class U, class... Args>
  void emplace(initializer_list<U>, Args&&...);
// 20.7.3.5, value status
constexpr bool valueless_by_exception() const noexcept;
constexpr size_t index() const noexcept;
// 20.7.3.6, swap
void swap(variant&) noexcept(see below);
};
```

- 1 变体的任意实例在任意时刻要么持有一个备选类型的值，要么不持有任何值。当变体实例持有备选类型 T 的值时，意味着类型 T 的值（称为变体对象的包含值）被分配在变体对象的存储空间内。实现不允许使用额外存储（如动态内存）来分配包含值。包含值应分配在变体存储空间中适合所有 Types... 类型的对齐区域内。是否支持过度对齐类型由实现定义。
- 2 Types... 中的所有类型必须是（可能带 cv 限定的）非数组对象类型。
- 3 用无模板参数实例化 variant 定义的程序是格式错误的。

### 20.7.3.1 构造函数 [variant.ctor]

1 在以下描述中，令 i 在范围 [0, sizeof...(Types)) 内，T_i 为 Types... 中的第 i 个类型。

```
constexpr variant() noexcept(see below);
```

- 1 效果：构造持有类型 T0 的值初始化值的变体。
- 2 后置条件：valueless_by_exception() 为 false 且 index() 为 0。
- 3 抛出：T0 的值初始化抛出的任何异常。
- 5 备注：仅当备选类型 T0 的值初始化满足 constexpr 函数的要求时，此函数才应为 constexpr。noexcept 内的表达式等价于 is_nothrow_default_constructible_v<T0>。此函数不应参与

