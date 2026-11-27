# 20.6.10 Hash support [optional.hash]

```
template <class T> struct hash<optional<T>>;
```

The specialization hash<optional<T>> is enabled (20.14.15) if and only if hash<remove_const_t<T>> is enabled. When enabled, for an object o of type optional<T>, if bool(o) == true, then hash<optional<T>>()(o) shall evaluate to the same value as hash<remove_const_t<T>>()(*o); otherwise it evaluates to an unspecified value.

# 20.7 Variants [variant]

# 20.7.1 In general [variant.general]

A variant object holds and manages the lifetime of a value. If the variant holds a value, that value's type has to be one of the template argument types given to variant. These template arguments are called alternatives.

# 20.7.2 Header <variant> synopsis [variant.syn]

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
}
```