```
= extent<T, D>::value;

// 23.15.6, type relations
template<class T, class U> inline constexpr bool is_same_v
    = is_same<T, U>::value;
template<class Base, class Derived> inline constexpr bool is_base_of_v
    = is_base_of<Base, Derived>::value;
template<class From, class To> inline constexpr bool is_convertible_v
    = is_convertible<From, To>::value;
template<class Fn, class... ArgTypes> inline constexpr bool is_invocable_v
    = is_invocable<Fn, ArgTypes...>::value;
template<class R, class Fn, class... ArgTypes> inline constexpr bool is_invocable_r_v
    = is_invocable_r<R, Fn, ArgTypes...>::value;
template<class Fn, class... ArgTypes> inline constexpr bool is_nothrow_invocable_v
    = is_nothrow_invocable<Fn, ArgTypes...>::value;
template<class R, class Fn, class... ArgTypes> inline constexpr bool is_nothrow_invocable_r_v
    = is_nothrow_invocable_r<R, Fn, ArgTypes...>::value;

// 23.15.8, logical operator traits
template<class B> inline constexpr bool conjunction_v = conjunction<B>::value;
template<class B> inline constexpr bool disjunction_v = disjunction<B>::value;
template<class B> inline constexpr bool negation_v = negation<B>::value;
}
```

1 The behavior of a program that adds specializations for any of the templates defined in this subclause is undefined unless otherwise specified.

2 Unless otherwise specified, an incomplete type may be used to instantiate a template in this subclause.

# 23.15.3 Helper classes [meta.help]

```
namespace std {
    template <class T, T v>
    struct integral_constant {
        static constexpr T value = v;
        using value_type = T;
        using type = integral_constant<T, v>;
        constexpr operator value_type() const noexcept { return value; }
        constexpr value_type operator()() const noexcept { return value; }
    };
}
```

1 The class template integral_constant, alias template bool_constant, and its associated typedef-names true_type and false_type are used as base classes to define the interface for various type traits.

# 23.15.4 Unary type traits [meta.unary]

1 This subclause contains templates that may be used to query the properties of a type at compile time.

2 Each of these templates shall be a UnaryTypeTrait (23.15.1) with a base characteristic of true_type if the corresponding condition is true, otherwise false_type.

# 23.15.4.1 Primary type categories [meta.unary.cat]

1 The primary type categories correspond to the descriptions given in section 6.9 of the C++ standard.

2 For any given type T, the result of applying one of these templates to T and to cv T shall yield the same result.

[Note: For any given type T, exactly one of the primary type categories has a value member that evaluates to true. — end note]