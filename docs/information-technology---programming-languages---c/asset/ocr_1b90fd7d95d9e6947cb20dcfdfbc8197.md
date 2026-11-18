```
// 20.9.7.4, array modifications:
template <class T> struct remove_extent;
template <class T> struct remove_all_extents;

// 20.9.7.5, pointer modifications:
template <class T> struct remove_pointer;
template <class T> struct add_pointer;

// 20.9.7.6, other transformations:
template <std::size_t Len, std::size_t Align> struct aligned_storage;
template <class T> struct decay;
template <bool, class T = void> struct enable_if;
template <bool, class T, class T> struct conditional;
template <class T> struct common_type;
template <class T> struct underlying_type;
template <class> class result_of; // not defined
template <class F, class... ArgTypes> class result_of<F(ArgTypes...)>;
} // namespace std
```

1 The behavior of a program that adds specializations for any of the class templates defined in this subclause is undefined unless otherwise specified.

# 20.9.3 Helper classes [meta.help]

```
namespace std {
template <class T, T v>
struct integral_constant {
static constexpr T value = v;
typedef T value_type;
typedef integral_constant<T, v> type;
constexpr operator value_type() const { return value; }
};
typedef integral_constant<bool, true> true_type;
typedef integral_constant<bool, false> false_type;
}
```

1 The class template integral_constant and its associated typedefs true_type and false_type are used as base classes to define the interface for various type traits.

# 20.9.4 Unary type traits [meta.unary]

+   1 This sub-clause contains templates that may be used to query the properties of a type at compile time.

+   2 Each of these templates shall be a UnaryTypeTrait (20.9.1) with a BaseCharacteristic of true_type if the corresponding condition is true, otherwise false_type.

# 20.9.4.1 Primary type categories [meta.unary.cat]

+   1 The primary type categories correspond to the descriptions given in section 3.9 of the C++ standard.

+   2 For any given type T, the result of applying one of these templates to T and to cv-qualified T shall yield the same result.

+   3 [Note: For any given type T, exactly one of the primary type categories has a value member that evaluates to true. — end note]