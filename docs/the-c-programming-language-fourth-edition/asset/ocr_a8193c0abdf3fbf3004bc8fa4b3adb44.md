using Iterator_category = typename
std::iterator_traits<Iter>::iterator_category; // Iter's category y If you don't want to know what kind of "compile-time type magic" is used to provide the standard-library features, you are free to ignore facilities such as iterator_traits. But then you can't use the techniques they support to improve your own code.

# Chapter 5

# 5.4.2.2 Type Predicates

A standard-library type predicate is a simple type function that answers a fundamental question about types. For example:

```
bool b1 = Is_arithmetic<int>();
```

```
// yes, int is an arithmetic type
```

```
bool b2 = Is_arithmetic<string>(); // no, std::str ing is not an arithmetic
```

type These predicates are found in <type_traits> and described in §35.4.1. Other examples are is_class, is_pod, is_literal_type, has_virtual_destructor, and is_base_of. They are most useful when we write templates. For example:

```
template<typename Scalar>
class complex {
Scalar re, im;
public:
static_assert(Is_arithmetic<Scalar>(), "Sorr y, I only suppor t complex
of arithmetic types");
```