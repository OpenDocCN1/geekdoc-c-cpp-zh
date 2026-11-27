```
constexpr bool operator==(const tuple<TTypes...>&& t, const tuple<UTypes...>&& u);
```

9 Returns: ! (t < u).

10 [Note: The above definitions for comparison functions do not require `t_equal` (or `u_equal`) to be constructed. It may not even be possible, as `t` and `u` are not required to be copy constructible. Also, all comparison functions are short circuited; they do not perform element accesses beyond what is required to determine the result of the comparison. — end note]

# 20.5.3.9 Tuple traits

```
template <class... Types, class Alloc>
struct uses_allocator<tuple<Types...>, Alloc> : true_type { };
```

1 Requires: Alloc shall be an Allocator (17.5.3.5).

2 [Note: Specialization of this trait informs other library components that `tuple` can be constructed with an allocator, even though it does not have a nested `allocator_type`. — end note]

# 20.5.3.10 Tuple specialized algorithms

```
template <class... Types>
void swap(tuple<Types...>&& x, tuple<Types...>&& y) noexcept(see below);
```

1 Remarks: This function shall not participate in overload resolution unless `is_swappable_v<T>` is true for all `i`, where `0 <= i < sizeof...(Types)`. The expression inside `noexcept` is equivalent to:
noexcept(x.swap(y))

2 Effects: As if by `x.swap(y)`.

# 20.6 Optional objects

# 20.6.1 In general

1 This subclause describes class template `optional` that represents optional objects. An `optional` object is an object that contains the storage for another object and manages the lifetime of this contained object, if any. The contained object may be initialized after the optional object has been initialized, and may be destroyed before the optional object has been destroyed. The initialization state of the contained object is tracked by the optional object.

# 20.6.2 Header <optional> synopsis

```
namespace std {
// 20.6.3, class template optional
template <class T>
class optional;
class optional;

// 20.6.4, no-value state indicator
struct nullopt_t(see below);
constexpr nullopt_t nullopt(unspecified);

// 20.6.5, class bad_optional_access
class bad_optional_access;

// 20.6.6, relational operators
template <class T>
constexpr bool operator==(const optional<T>&, const optional<T>&);
template <class T>
constexpr bool operator!=(const optional<T>&, const optional<T>&);
template <class T>
constexpr bool operator<(const optional<T>&, const optional<T>&);
template <class T>
```