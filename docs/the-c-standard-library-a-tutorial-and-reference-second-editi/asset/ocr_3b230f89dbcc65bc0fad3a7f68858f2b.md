| Trait | Effect |
| :--- | :--- |
| `remove_const<T>` | Corresponding type without const |
| `remove_volatile<T>` | Corresponding type without volatile |
| `remove_cv<T>` | Corresponding type without const and volatile |
| `add_const<T>` | Corresponding const type |
| `add_volatile<T>` | Corresponding volatile type |
| `add_cv<T>` | Corresponding const volatile type |
| `make_signed<T>` | Corresponding signed nonreference type |
| `make_unsigned<T>` | Corresponding unsigned nonreference type |
| `remove_reference<T>` | Corresponding nonreference type |
| `add_lvalue_reference<T>` | Corresponding lvalue reference type (rvalues become lvalues) |
| `add_rvalue_reference<T>` | Corresponding value reference type (lvalues remain lvalues) |
| `remove_pointer<T>` | Referred type for pointers (same type otherwise) |
| `add_pointer<T>` | Type of pointer to corresponding nonreference type |

Table 5.16. Traits for Type Modifications

whereas type const int& might be reduced and/or extended:

```
typedef const int& T;
// const int&
add_const<T>::type // const int&
add_lvalue_reference<T>::type // const int& (yes, lvalue remains lvalue)
add_rvalue_reference<T>::type // const int*
make_signed<T>::type // undefined behavior
make_unsigned<T>::type // undefined behavior
remove_const<T>::type // const int
remove_reference<T>::type // const int
remove_pointer<T>::type // const int&
```

Note again that a reference to a constant type is not constant, so you can't remove constness. Note that add_pointer<> implies the application of remove_reference<>. However, make_signed<> and make_unsigned<> require that the arguments be either integral or enumeration types, except bool, so passing references results in undefined behavior.

Note that add_lvalue_reference<> converts an rvalue reference into an lvalue reference, whereas add_rvalue_reference<> does not convert an lvalue reference into an rvalue reference (the type remains as it was). Thus, to convert an lvalue into an rvalue reference, you have to call:

```
add_rvalue_reference<remove_reference<T>::type>::type
```

# Other Type Traits

Table 5.17 lists all remaining type traits. They query special properties, check type relations, or provide more complicated type transformations.