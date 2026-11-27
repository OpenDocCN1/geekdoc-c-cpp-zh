# Table 42 — Type property predicates (continued)

| Template | Condition | Preconditions |
|---|---|---|
| `template <class T, class... Args><br>struct is_nothrow_constructible;` | `is_constructible_v<T, Args...> is true and the variable definition for is_constructible, as defined below, is known not to throw any exceptions (5.3.7).` | `T and all types in the parameter pack Args shall be complete types, cv void, or arrays of unknown bound.` |
| `template <class T><br>struct is_nothrow_default_constructible;` | `is_nothrow_constructible_v<T> is true.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct is_nothrow_copy_constructible;` | `For a referenceable type T, the same result as is_nothrow_constructible_v<T, const T&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct is_nothrow_move_constructible;` | `For a referenceable type T, the same result as is_nothrow_constructible_v<T, T&&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T, class U><br>struct is_nothrow_assignable;` | `is_assignable_v<T, U> is true and the assignment is known not to throw any exceptions (5.3.7).` | `T and U shall be complete types, cv void, or arrays of unknown bound.` |
| `template <class T><br>struct is_nothrow_copy_assignable;` | `For a referenceable type T, the same result as is_nothrow_assignable_v<T&, const T&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct is_nothrow_move_assignable;` | `For a referenceable type T, the same result as is_nothrow_assignable_v<T&, T&&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T, class U><br>struct is_nothrow_swappable_with;` | `is_swappable_with_v<T, U> is true and each swap expression of the definition of is_swappable_with<T, U> is known not to throw any exceptions (5.3.7).` | `T and U shall be complete types, cv void, or arrays of unknown bound.` |
| `template <class T><br>struct is_nothrow_swappable;` | `For a referenceable type T, the same result as is_nothrow_swappable_with_v<T&, T&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |