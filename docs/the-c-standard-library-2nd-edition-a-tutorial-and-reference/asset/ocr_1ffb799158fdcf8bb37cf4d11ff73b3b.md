| Trait | Effect |
| :--- | :--- |
| `is_empty<T>` | Class with no members, virtual member functions, or virtual base classes |
| `is_polymorphic<T>` | Class with a (derived) virtual member function |
| `is_abstract<T>` | Abstract class (at least one pure virtual function) |
| `has_virtual_destructor<T>` | Class with virtual destructor |
| `is_default_constructible<T>` | Class enables default construction |
| `is_copy_constructible<T>` | Class enables copy construction |
| `is_move_constructible<T>` | Class enables move construction |
| `is_copy_assignable<T>` | Class enables copy assignment |
| `is_move_assignable<T>` | Class enables move assignment |
| `is_destructible<T>` | Class with callable destructor (not deleted, protected, or private) |
| `is_trivially_default_constructible<T>` | Class enables trivial default construction |
| `is_trivially_copy_constructible<T>` | Class enables trivial copy construction |
| `is_trivially_move_constructible<T>` | Class enables trivial move construction |
| `is_trivially_copy_assignable<T>` | Class enables trivial copy assignment |
| `is_trivially_move_assignable<T>` | Class with trivial move assignment |
| `is_trivially_destructible<T>` | Class with trivial callable destructor |
| `is_nothrow_default_constructible<T>` | Class enables default construction that doesn't throw |
| `is_nothrow_copy_constructible<T>` | Class enables copy construction that doesn't throw |
| `is_nothrow_move_constructible<T>` | Class enables move construction that doesn't throw |
| `is_nothrow_copy_assignable<T>` | Class enables copy assignment that doesn't throw |
| `is_nothrow_move_assignable<T>` | Class enables move assignment that doesn't throw |
| `is_nothrow_destructible<T>` | Class with callable destructor that doesn't throw |

# Table 5.14. Traits to Check Type Properties of Class Types

Note that bool and all character types (char, char16_t, char32_t, and wchar_t) count as integral types and that type std::nullptr_t (see Section 3.1.1, page 14) counts as a fundamental data type.

Most, but not all, of these traits are unary. That is, they use one template argument. For example, is_const<> checks whether the passed type is const:

```
is_const<int>::value //false
is_const<const volatile int>::value //true
```