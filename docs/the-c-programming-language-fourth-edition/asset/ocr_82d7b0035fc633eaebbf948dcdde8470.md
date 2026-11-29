For examples of enable_if and conditional, see §28.3.1.1 and §28.4.

It is often useful to find a type that can be used for operations on more than one type, such as the result of an addition of two values of related but different types. The type function common_type finds such common types. A type is the common type of itself (obviously):

# 1026 Utilities

# Chapter

# 35

```
template<typename ...T>
struct common_type;
template<typename T>
struct common_type<T> {
    using type = T;
};
```

The common type of two types is what the rules for ?: (§11.1.3) give us: template<typename T, typename U>

```
struct common_type<T, U> {
    using type = decltype(true ? declval<T>() : declval<U>());
};
```

The declval<T>() type function returns the type of an unevaluated variable of type T.

The common type for N types is found by applying the rules for N==1 and N==2 recursively: template<typename T, typename U, typename ... V>