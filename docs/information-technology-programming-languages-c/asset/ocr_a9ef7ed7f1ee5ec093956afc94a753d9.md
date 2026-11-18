# Table 42 — Type property predicates (continued)

| Template | Condition | Preconditions |
| :--- | :--- | :--- |
| `template <class T, class... Args><br>struct<br>is_trivially_constructible;` | `is_constructible_v<T, Args...> is true and the variable definition for is_constructible, as defined below, is known to call no operation that is not trivial (6.9, 15).` | `T and all types in the parameter pack Args shall be complete types, cv void, or arrays of unknown bound.` |
| `template <class T><br>struct<br>is_trivially_default_constructible;` | `is_trivially_constructible_v<T> is true.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct<br>is_trivially_copy_constructible;` | `For a referenceable type T, the same result as is_trivially_constructible_v<T, const T&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct<br>is_trivially_move_constructible;` | `For a referenceable type T, the same result as is_trivially_constructible_v<T, T&&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T, class U><br>struct<br>is_trivially_assignable;` | `is_assignable_v<T, U> is true and the assignment, as defined by is_assignable, is known to call no operation that is not trivial (6.9, 15).` | `T and U shall be complete types, cv void, or arrays of unknown bound.` |
| `template <class T><br>struct<br>is_trivially_copy_assignable;` | `For a referenceable type T, the same result as is_trivially_assignable_v<T&, const T&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct<br>is_trivially_move_assignable;` | `For a referenceable type T, the same result as is_trivially_assignable_v<T&, T&&>, otherwise false.` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T><br>struct<br>is_trivially_destructible;` | `is_destructible_v<T> is true and the indicated destructor is known to be trivial.` | `T shall be a complete type, cv void, or an array of unknown bound.` |