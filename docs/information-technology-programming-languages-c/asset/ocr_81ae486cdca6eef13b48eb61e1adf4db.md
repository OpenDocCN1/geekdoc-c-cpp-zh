# 23.5.2 Header <tuple> synopsis

```
namespace std {
// 23.5.5, class template tuple
template <class... Types>
class tuple;

// 23.5.3.4, tuple creation functions
inline constexpr unspecified ignore;

template <class... TTypes>
constexpr tuple<VTypes...> make_tuple(TTypes&&...);

template <class... TTypes>
constexpr tuple<TTypes&&...> forward_as_tuple(TTypes&&...) noexcept;

template <class... TTypes>
constexpr tuple<TTypes&...> tie(TTypes&...) noexcept;

template <class... Tuples>
constexpr tuple<Types...> tuple_cat(Tuples&&...);

// 23.5.3.5, calling a function with a tuple of arguments
template <class F, class Tuple>
constexpr decltype(apply) apply(F&& f, Tuple&& t);

template <class T, class Tuple>
constexpr T make_from_tuple(Tuple&& t);

// 23.5.5.6, tuple helper classes
template <class T> class tuple_size; // not defined
template <class T> class tuple_size<const T>;
template <class T> class tuple_size<volatile T>;
template <class T> class tuple_size<const volatile T>;

template <class... Types> class tuple_size<tuple<Types...>>;

template <size_t I, class T> class tuple_element; // not defined
template <size_t I, class T> class tuple_element<I, const T>;
template <size_t I, class T> class tuple_element<I, volatile T>;
template <size_t I, class T> class tuple_element<I, const volatile T>;

template <size_t I, class... Types>
class tuple_element<I, tuple<Types...>>;

template <size_t I, class T>
using tuple_element_t = typename tuple_element<I, T>::type;

// 23.5.3.7, element access
template <size_t I, class... Types>
constexpr tuple_element_t<I, tuple<Types...>>& get(tuple<Types...>&) noexcept;
template <size_t I, class... Types>
constexpr tuple_element_t<I, tuple<Types...>>&& get(tuple<Types...>&&) noexcept;
template <size_t I, class... Types>
constexpr const tuple_element_t<I, tuple<Types...>>& get(const tuple<Types...>&) noexcept;
```