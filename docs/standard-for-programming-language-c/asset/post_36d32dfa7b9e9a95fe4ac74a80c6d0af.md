
## 20.6.10 Hash support [optional.hash]

```
template <class T> struct hash<optional<T>>;
```

The specialization hash<optional<T>> is enabled (20.14.15) if and only if hash<remove_const_t<T>> is enabled. When enabled, for an object o of type optional<T>, if bool(o) == true, then hash<optional<T>>()(o) shall evaluate to the same value as hash<remove_const_t<T>>()(*o); otherwise it evaluates to an unspecified value.

## 20.7 Variants [variant]

### 20.7.1 In general [variant.general]

A variant object holds and manages the lifetime of a value. If the variant holds a value, that value's type has to be one of the template argument types given to variant. These template arguments are called alternatives.

### 20.7.2 Header <variant> synopsis [variant.syn]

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

### 20.7.6, relational operators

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

### 20.7.7, visitation

```
template <class Visitor, class... Variants>
constexpr see below visit(Visitor&&, Variants&&...);
```

### 20.7.8, class monostate

```
struct monostate;
```

### 20.7.9, monostate relational operators

```
constexpr bool operator==(monostate, monostate) noexcept;
constexpr bool operator<(monostate, monostate) noexcept;
constexpr bool operator>(monostate, monostate) noexcept;
constexpr bool operator<=(monostate, monostate) noexcept;
constexpr bool operator>=(monostate, monostate) noexcept;
constexpr bool operator!=(monostate, monostate) noexcept;
```

### 20.7.10, specialized algorithms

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

### 20.7.3 Class template variant [variant.variant]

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

- 1 Any instance of variant at any given time either holds a value of one of its alternative types, or it holds no value. When an instance of variant holds a value of alternative type T, it means that a value of type T, referred to as the variant object's contained value, is allocated within the storage of the variant object. Implementations are not permitted to use additional storage, such as dynamic memory, to allocate the contained value. The contained value shall be allocated in a region of the variant storage suitably aligned for all types in Types.... It is implementation-defined whether over-aligned types are supported.
- 2 All types in Types... shall be (possibly cv-qualified) object types that are not arrays.
- 3 A program that instantiates the definition of variant with no template arguments is ill-formed.

### 20.7.3.1 Constructors [variant.ctor]

1 In the descriptions that follow, let i be in the range [0, sizeof...(Types)), and T_i be the i^th type in Types....

```
constexpr variant() noexcept(see below);
```

- 1 Effects: Constructs a variant holding a value-initialized value of type T0.
- 2 Postconditions: valueless_by_exception() is false and index() is 0.
- 3 Throws: Any exception thrown by the value-initialization of T0.
- 5 Remarks: This function shall be constexpr if and only if the value-initialization of the alternative type T0 would satisfy the requirements for a constexpr function. The expression inside noexcept is equivalent to is_nothrow_default_constructible_v<T0>. This function shall not participate
