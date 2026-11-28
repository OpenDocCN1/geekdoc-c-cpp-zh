| Trait | Effect |
| :--- | :--- |
| `is_void<T>` | Type void |
| `is_integral<T>` | Integral type (including bool, char, char16_t, char32_t, wchar_t) |
| `is_floating_point<T>` | Floating-point type (float, double, long double) |
| `is_arithmetic<T>` | Integral (including bool and characters) or floating-point type |
| `is_signed<T>` | Signed arithmetic type |
| `is_unsigned<T>` | Unsigned arithmetic type |
| `is_const<T>` | const qualified |
| `is_volatile<T>` | volatile qualified |
| `is_array<T>` | Ordinary array type (not std::array) |
| `is_enum<T>` | Enumeration type |
| `is_union<T>` | Union type |
| `is_class<T>` | Class/struct type but not a union type |
| `is_function<T>` | Function type |
| `is_reference<T>` | Lvalue or rvalue reference |
| `is_lvalue_reference<T>` | Lvalue reference |
| `is_rvalue_reference<T>` | Rvalue reference |
| `is_pointer<T>` | Pointer type (including function pointer but not pointer to nonstatic member) |
| `is_member_pointer<T>` | Pointer to nonstatic member |
| `is_member_object_pointer<T>` | Pointer to a nonstatic data member |
| `is_member_function_pointer<T>` | Pointer to a nonstatic member function |
| `is_fundamental<T>` | void, integral (including bool and characters), floating-point, or std::nullptr_t |
| `is_scalar<T>` | Integral (including bool and characters), floating-point, enumeration, pointer, member pointer, std::nullptr_t |
| `is_object<T>` | Any type except void, function, or reference |
| `is_compound<T>` | Array, enumeration, union, class, function, reference, or pointer |
| `is_trivial<T>` | Scalar, trivial class, or arrays of these types |
| `is_trivially_copyable<T>` | Scalar, trivially copyable class, or arrays of these types |
| `is_standard_layout<T>` | Scalar, standard layout class, or arrays of these types |
| `is_pod<T>` | Plain old data type (type where memcpy() works to copy objects) |
| `is_literal_type<T>` | Scalar, reference, class, or arrays of these types |

Table 5.13. Traits to Check Type Properties

Table 5.13 lists the type predicates provided for all types. Table 5.14 lists the traits that clarify details of class types.