# Table 41 — Composite type category predicates (continued)

| Template | Condition | Comments |
| :--- | :--- | :--- |
| `template <class T>
struct is_fundamental;` | T is a fundamental
type (6.9.1) | |
| `template <class T>
struct is_object;` | T is an object type (6.9) | |
| `template <class T>
struct is_scalar;` | T is a scalar type (6.9) | |
| `template <class T>
struct is_compound;` | T is a compound
type (6.9.2) | |
| `template <class T>
struct is_member_pointer;` | T is a pointer to non-static
data member or non-static
member function | |

# 23.15.4.3 Type properties

1 These templates provide access to some of the more important properties of types.

2 It is unspecified whether the library defines any full or partial specializations of any of these templates.

3 For all of the class templates X declared in this subclause, instantiating that template with a template-argument that is a class template specialization may result in the implicit instantiation of the template argument if and only if the semantics of X require that the argument is a complete type.

4 For the purpose of defining the templates in this subclause, a function call expression `declval<T>()` for any type T is considered to be a trivial (6.9, 15) function call that is not an odr-use (6.2) of `declval` in the context of the corresponding definition notwithstanding the restrictions of 23.2.7.

# Table 42 — Type property predicates

| Template | Condition | Preconditions |
| :--- | :--- | :--- |
| `template <class T>
struct is_const;` | T is const-qualified (6.9.3) | |
| `template <class T>
struct is_volatile;` | T is volatile-qualified (6.9.3) | |
| `template <class T>
struct is_trivial;` | T is a trivial type (6.9) | `remove_all_extents_t<T>` shall be a complete type or `cv void`. |
| `template <class T>
struct is_trivially_copyable;` | T is a trivially copyable type (6.9) | `remove_all_extents_t<T>` shall be a complete type or `cv void`. |
| `template <class T>
struct is_standard_layout;` | T is a standard-layout type (6.9) | `remove_all_extents_t<T>` shall be a complete type or `cv void`. |
| `template <class T>
struct is_pod;` | T is a POD type (6.9) | `remove_all_extents_t<T>` shall be a complete type or `cv void`. |