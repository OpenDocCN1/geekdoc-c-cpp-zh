
## Loop Unrolling

A second example of template metaprogramming is to unroll loops at compile time instead of executing the loop at run time. Note that loop unrolling should be done only when you really need it, for example in performance critical code. The compiler is usually smart enough to unroll loops that can be unrolled for you.

This example again uses template recursion because it needs to do something in a loop at compile time. On each recursion, the Loop class template instantiates itself with i-1. When it hits 0, the recursion stops.

```cpp
template <int i>
class Loop
{
    public:
        template <typename FuncType>
        static void run(FuncType func) {
            Loop<i - 1>::run(func);
            func(i);
        }
};
```

```cpp
template <>
class Loop<0>
{
    public:
        template <typename FuncType>
        static void run(FuncType /* func */) { }
};
```

The Loop template can be used as follows:

```cpp
void doWork(int i) { printf("doWork()", i); }

int main()
{
    Loop<3>::run(doWork);
}
```

This code causes the compiler to unroll the loop and to call the function doWork() three times in a row. The output of the program is as follows:

```
doWork(1)
doWork(2)
doWork(3)
```

## Printing Tuples

This example uses template metaprogramming to print the individual elements of an std::tuple. Tuples are explained in Chapter 24, “Additional Vocabulary Types.” They allow you to store any number of values, each with its own specific type. A tuple has a fixed size and fixed value types, determined at compile time. However, tuples don’t have any built-in mechanism to iterate over their elements. The following example shows how you can use template metaprogramming to iterate over the elements of a tuple at compile time.

As is often the case with template metaprogramming, this example is again using template recursion. The `TuplePrint` class template has two template parameters: the `tuple` type, and an integer, initialized with the size of the tuple. It then recursively instantiates itself in the constructor and decrements the integer on every call. A partial specialization of `TuplePrint` stops the recursion when this integer hits 0. The `main()` function shows how this `TuplePrint` class template can be used.

```cpp
template <typename TupleType, int N>
class TuplePrint
{
    public:
        explicit TuplePrint(const TupleType& t) {
            TuplePrint<TupleType, N - 1> tp ( t );
            println("{}", get<N - 1>(t));
        }
};

template <typename TupleType>
class TuplePrint<TupleType, 0>
{
    public:
        explicit TuplePrint(const TupleType&) { }
};

int main()
{
    using MyTuple = tuple<int, string, bool>;
    MyTuple t1 { 16, "Test", true };
    TuplePrint<MyTuple, tuple_size<MyTuple>::value> tp { t1 };
}
```

The `TuplePrint` statement in `main()` looks a bit complicated because it requires the exact type and size of the tuple as template arguments. This can be simplified by introducing a helper function template that automatically deduces the template parameters. The simplified implementation is as follows:

```cpp
template <typename TupleType, int N>
class TuplePrintHelper
{
    public:
        explicit TuplePrintHelper(const TupleType& t) {
            TuplePrintHelper<TupleType, N - 1> tp { t };
            println("{}", get<N - 1>(t));
        }
};

template <typename TupleType>
class TuplePrintHelper<TupleType, 0>
{
    public:
        explicit TuplePrintHelper(const TupleType&) { }
};
```

```cpp
template <typename T>
void tuplePrint(const T& t)
{
    TuplePrintHelper<T, tuple_size<T>::value> tph { t };
}

int main()
{
    tuple t1 { 16, "Test", true };
    tuplePrint(t1);
}
```

The first change made here is renaming the original TuplePrint class template to TuplePrintHelper. The code then implements a small function template called tuplePrint(). It accepts the tuple's type as a template type parameter and accepts a reference to the tuple itself as a function parameter. The body of that function instantiates the TuplePrintHelper class template. The main() function shows how to use this simplified version. You don't need to specify the function template parameter because the compiler can deduce this automatically from the supplied argument.

## constexpr if

constexpr if, introduced earlier in this chapter, can be used to simplify a lot of template metaprogramming techniques. For example, you can simplify the previous code for printing elements of a tuple using constexpr if, as follows. The template recursion base case is not needed anymore, because the recursion is stopped with the constexpr if statement.

```cpp
template <typename TupleType, int N>
class TuplePrintHelper
{
public:
    explicit TuplePrintHelper(const TupleType& t) {
        if constexpr (N > 1) {
            TuplePrintHelper<TupleType, N - 1> tp { t };
        }
        println("{}", get<N - 1>(t));
    }
};
```

```cpp
template <typename T>
void tuplePrint(const T& t)
{
    TuplePrintHelper<T, tuple_size<T>::value> tph { t };
}
```

Now we can even get rid of the class template itself and replace it with a simple function template called tuplePrintHelper():

```cpp
template <typename TupleType, int N>
void tuplePrintHelper(const TupleType& t)
{
    if constexpr (N > 1) {
        tuplePrintHelper<TupleType, N - 1>(t);
    }
    println("{}", get<N - 1>(t));
}
```

```cpp
template <typename T>
void tuplePrint(const T& t)
{
	tuplePrintHelper<T, tuple_size<T>::value>(t);
}
```

This can be simplified even more. Both function templates can be combined into one, as follows:

```cpp
template <typename TupleType, int N = tuple_size<TupleType>::value>
void tuplePrint(const TupleType& t)
{
	if constexpr (N > 1) {
		tuplePrint<TupleType, N - 1>(t);
	}
	println("{}", get<N - 1>(t));
}
```

It can still be called the same as before:

```cpp
tuple t1 { 16, "Test's", true };
tuplePrint(t1);
```

## Using a Compile-Time Integer Sequence with Folding

C++ supports compile-time integer sequences using std::integer_sequence, defined in <utility>. A common use case with template metaprogramming is to generate a compile-time sequence of indices, that is, an integer sequence of type size_t. For this, a helper std::index_sequence is available. You can use std::make_index_sequence to generate an index sequence of the same length as the length of a given parameter pack.

The tuple printer can be implemented using variadic templates, compile-time index sequences, and fold expressions as follows:

```cpp
template <typename Tuple, size_t... Indices>
void tuplePrintHelper(const Tuple& t, index_sequence<Indices...>)
{
	(println("{}", get<Indices>(t)), ...);
}
```

```cpp
template <typename... Args>
void tuplePrint(const tuple<Args...>& t)
{
	tuplePrintHelper(t, make_index_sequence<sizeof...(Args)>{});
}
```

It can be called in the same way as before:

```cpp
tuple t1 { 16, "Test's", true };
tuplePrint(t1);
```

With this call, the unary right fold expression in the tuplePrintHelper() function template expands to the following:

```
(println("{}", get<0>(t)),
(println("{}", get<1>(t)),
println("{}", get<2>(t))));
```

## Type Traits

Type traits allow you to make decisions based on types at compile time. For example, you can verify that a type is derived from another type, is convertible to another type, is integral, and so on. The C++ Standard Library comes with a large selection of type traits. All type traits-related functionality is defined in <type_traits>. Type traits are divided into separate categories. The following list gives a couple of examples of the available type traits in each category. Consult a Standard Library reference (see Appendix B, “Annotated Bibliography”) for a complete list.

- Primary type categories
  - is_void
  - is_integral
  - is_floating_point
  - is_pointer
  - is_function
  - ...
- Type properties
  - is_const
  - is_polymorphic
  - is_unsigned
  - is_constructible
  - is_copy_constructible
  - is_move_constructible
  - is_assignable
  - is_trivially_copyable
  - is_swappable
  - is_nothrow_swappable
  - has_virtual_destructor
  - has_unique_object_representations
  - is_scoped_enum*
  - is_implicit_lifetime*
  - ...
- Property queries
  - alignment_of
  - rank
  - extent
- Composite type categories
  - is_arithmetic
  - is_reference
  - is_object
  - is_scalar
  - ...
- Type relationships
  - is_same
  - is_base_of
  - is_convertible
  - is_invocable
  - is_nothrow_invocable
  - ...
- const-volatile modifications
  - remove_const
  - add_const
  - ...
- Sign modifications
  - make_signed
  - make_unsigned
- Array modifications
  - remove_extent
  - remove_all_extents
- Logical operator traits
  - conjunction
  - disjunction
  - negation
