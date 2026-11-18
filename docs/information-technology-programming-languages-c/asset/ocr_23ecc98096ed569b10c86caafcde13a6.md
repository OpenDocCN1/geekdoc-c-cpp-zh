# Table 42 — Type property predicates (continued)

| Template | Condition | Preconditions |
| :--- | :--- | :--- |
| `template <class T>
struct is_nothrow_destructible;` | `is_destructible_v<T> is true and the indicated destructor is known not to throw any exceptions (8.3.7).` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T>
struct has_virtual_destructor;` | `T has a virtual destructor (15.4)` | `If T is a non-union class type, T shall be a complete type.` |
| `template <class T>
struct
has_unique_object_representations;` | `For an array type T, the same result as has_unique_object_representations_v<remove_all_extents_t<T>>, otherwise see below.` | `T shall be a complete type, cv void, or an array of unknown bound.` |

```
is_const_v<const volatile int> // true
is_const_v<const int*> // false
is_const_v<const int&> // false
is_const_v<const int[3]> // false
is_const_v<int const [3]> // false
```

```
remove_const_t<const volatile int> // volatile int
remove_const_t<const int* const> // const int*
remove_const_t<const int&> // const int&
remove_const_t<const int[3]> // int[3]
```

```
// Given:
struct P final { };
union U1 { };
union U2 final { };
// the following assertions hold:
static_assert(is_final_v<int>);
static_assert(is_final_v<P>);
static_assert(is_final_v<U1>);
static_assert(is_final_v<U2>);
```

The predicate condition for a template specialization `is_constructible<T, Args...>` shall be satisfied if and only if the following variable definition would be well-formed for some invented variable `t`:
`T t(declval<Args>()...);`
[Note: These tokens are never interpreted as a function declaration. — end note] Access checking is