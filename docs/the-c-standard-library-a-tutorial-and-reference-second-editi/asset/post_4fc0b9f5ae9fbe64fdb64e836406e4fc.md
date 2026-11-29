
```cpp
// print maximum of floating-point types
  cout << "max(float): "
        << numeric_limits<float>::max() << endl;
  cout << "max(double): "
        << numeric_limits<double>::max() << endl;
  cout << "max(long double): "
        << numeric_limits<long double>::max() << endl;
  cout << endl;

  // print whether char is signed
  cout << "is_signed(char): "
        << numeric_limits<char>::is_signed << endl;
  cout << endl;

  // print whether numeric limits for type string exist
  cout << "is_specialized(string): "
        << numeric_limits<string>::is_specialized << endl;
```

The output of this program is platform dependent. Here is a possible output of the program:

```
max(short): 32767
max(int):    2147483647
max(long):   2147483647

max(float):  3.40282e+38
max(double): 1.79769e+308
max(long double): 1.79769e+308

is_signed(char): false

is_specialized(string): false
```

The last line shows that no numeric limits are defined for the type string. This makes sense because strings are not numeric values. However, this example shows that you can query for any arbitrary type whether or not it has numeric limits defined.

## 5.4 Type Traits and Type Utilities

Almost everything in the C++ standard library is template based. To support the programming of templates, sometimes called metaprogramming, template utilities are provided to help both programmers and library implementers.

Type traits, which were introduced with TR1 and extended with C++11, provide a mechanism to define behavior depending on types. They can be used to optimize code for types that provide special abilities.

Other utilities, such as reference and function wrappers, might also be helpful.

### 5.4.1 Purpose of Type Traits

A type trait provides a way to deal with the properties of a type. It is a template, which at compile time yields a specific type or value based on one or more passed template arguments, which are usually types.

Consider the following example:

```cpp
template <typename T>
void foo (const T& val)
{
    if (std::is_pointer<T>::value) {
        std::cout << "foo() called for a pointer" << std::endl;
    }
    else {
        std::cout << "foo() called for a value" << std::endl;
    }
    ...
}
```

Here, the trait std::is_pointer, defined in <type_traits>, is used to check whether type T is a pointer type. In fact, is_pointer<> yields either a type true_type or a type false_type, for which ::value either yields true or false. As a consequence, foo() will output foo() called for a pointer if the passed parameter val is a pointer.

Note, however, that you can't do something like:

```cpp
template <typename T>
void foo (const T& val)
{
    std::cout << (std::is_pointer<T>::value ? *val : val)
              << std::endl;
}
```

The reason is that code is generated for both *val and val. Even when passing an int so that the expression is_pointer<T>::value yields false at compile time, the code expands to:

```cpp
cout << (false ? *val : val) << endl;
```

And this won't compile, because *val is an invalid expression for ints.
But you can do the following:

```cpp
// foo() implementation for pointer types:
template <typename T>
void foo_impl (const T& val, std::true_type)
{
 std::cout << "foo() called for pointer to " << *val
 << std::endl;
}
```

```cpp
// foo() implementation for non-pointer types:
template <typename T>
void foo_impl (const T& val, std::false_type)
{
 std::cout << "foo() called for value to " << val
 << std::endl;
}
```

```cpp
template <typename T>
void foo (const T& val)
{
 foo_impl (val, std::is_pointer<T>());
}
```

Here, inside foo(), the expression
std::is_pointer<T>()
at compile time yields std::true_type or std::false_type, which defines which of the provided foo_impl() overloads gets instantiated.

Why is that better than providing two overloads of foo(): one for ordinary types and one for pointer types?

```cpp
template <typename T>
void foo (const T& val); // general implementation
```

```cpp
template <typename T>
void foo<T*>(const T& val); // partial specialization for pointers
```

One answer is that sometimes, too many overloads are necessary. In general, the power of type traits comes more from the fact that they are building blocks for generic code, which can be demonstrated by two examples.

### Flexible Overloading for Integral Types

In [Becker:LibExt], Pete Becker gives a nice example that I modified slightly here. Suppose that you have a function foo() that should be implemented differently for integral and floating-point type arguments. The usual approach would be to overload this function for all available integral and floating-point types:21

```cpp
void foo (short);
    // provide integral version
void foo (unsigned short);
void foo (int);
...
void foo (float);
    // provide floating-point version
void foo (double);
void foo (long double);
```

This repetition is not only tedious but also introduces the problem that it might not work for new integral or floating-point types, either provided by the standard, such as long long, or provided as user-defined types.

With the type traits, you can provide the following instead:

```cpp
template <typename T>
void foo_impl (T val, true_type);
    // provide integral version
template <typename T>
void foo_impl (T val, false_type);
    // provide floating-point version
template <typename T>
void foo (T val)
{
    foo_impl (val, std::is_integral<T>());
}
```

Thus, you provide two implementations — one for integral and one for floating-point types — and choose the right implementation according to what std::is_integral<> yields for the type.

### Processing the Common Type

Another example for the usability of type traits is the need to process the “common type” of two or more types. This is a type I could use to deal with the values of two different types, provided there is a common type. For example, it would be an appropriate type of the minimum or the sum of two values of different types. Otherwise, if I want to implement a function that yields the minimum of two values of different types, which return type should it have:

```cpp
template <typename T1, typename T2>
??? min (const T1& x, const T2& y);
```

21 According to the C++ standard, the term integral type includes bool and character types, but that's not meant here.

Using the type traits, you can simply use the `std::common_type<>` to declare this type:

```cpp
template <typename T1, typename T2>
typename std::common_type<T1,T2>::type min (const T1& x, const T2& y);
```

For example, the expression `std::common_type<T1,T2>::type` yields `int` if both arguments are `int`, `long` if one is `int` and the other is `long`, or `std::string` if one is a `string` and the other is a `string` literal (type `const char*`).

How does it do that? Well, it simply uses the rules implemented for operator `? :`, which has to yield one result type based on the types of both operands. In fact, `std::common_type<>` is implemented as follows:

```cpp
template <typename T1, typename T2>
struct common_type<T1,T2> {
    typedef decltype(true? declval<T1>(): declval<T2>()) type;
};
```

where `decltype` is a new keyword in C++11 (see *Section 3.1.11, page 32*) to yield the type of an expression, and `declval<>` is an auxiliary trait to provide a declared value of the passed type without evaluating it (generating an rvalue reference for it).

Thus, when operator `? :` is able to find a common type, `common_type<>` will yield it. If not, you can still provide an overload of `common_type<>` (this, for example, is used by the `chrono` library to be able to combine durations; see *Section 5.7.2, page 145*).

## 5.4.2 Type Traits in Detail

The type traits are usually defined in `<type_traits>`.

### (Unary) Type Predicates

As introduced in *Section 5.4.1, page 122*, the type predicates yield `std::true_type` if a specific property applies and `std::false_type` if not. These types are specialization of the helper `std::integral_constant`, so: their corresponding value members yield `true` or `false`:

```cpp
namespace std {

    template <typename T, T val>
    struct integral_constant {
        static constexpr T value = val;
        typedef T value_type;

        typedef integral_constant<T,val> type;
        constexpr operator value_type() {
            return value;
        }
    };

    typedef integral_constant<bool,true>  true_type;
    typedef integral_constant<bool,false> false_type;
}
```
