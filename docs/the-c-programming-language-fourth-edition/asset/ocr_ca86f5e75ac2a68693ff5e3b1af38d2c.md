```
// ...
};
// Binar y +, -, * are provided as nonmember functions
```

# Section 29.3.1

# Scalar Operations

# 29.3.1 Scalar Operations

A scalar arithmetic operation simply applies its operation and right-hand operand to each element.

For example:

```
template<typename T, siz e_t N>
Matrix<T,N>& Matrix<T,N>::operator+=(const T& val)
{
    return apply([&](T& a) { a+=val; }); // using a lambda (§11.4)
}
```

This apply() applies a function (or a function object) to each element of its Matrix: template<typename T, siz e_t N>

```
template<typename T>
Matrix<T,N>& Matrix<T,N>::apply(F f)
{
for (auto& x : elems) f(x);
```