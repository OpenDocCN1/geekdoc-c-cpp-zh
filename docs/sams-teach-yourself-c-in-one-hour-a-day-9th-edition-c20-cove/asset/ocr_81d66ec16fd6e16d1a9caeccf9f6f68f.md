processed.

# Note

> You might have noticed the use of the ellipsis (...) in Listing 14.7. An ellipsis used with a template tells the compiler that the template class or function may accept an arbitrary number of template arguments of any type.

Variable templates are a powerful addition to C++ that can be applied in mathematical processing as well as to accomplish certain simple tasks. Programmers using variable templates save themselves the repetitive effort of implementing functions in various overloaded versions; thus, they make it possible to create code that is shorter and simpler to maintain.

# Note

> You can use the operator `sizeof...()` to determine the number of template arguments passed in a call to a variable template. In Listing 14.7, you could use this operator inside a function like `sum()` as shown here:

```
int arrNums[sizeof...(Rest)];
// length of array evaluated using sizeof...() at compile tim
```

> You must not confuse `sizeof...()` with `sizeof(Type)`. The latter returns the size of a type, while the former returns the number of template arguments sent to a variadic template.

The support of variable templates has also ushered in standard support for tuples. `std::tuple` is a class template that implements a tuple. It can be instantiated with a varying number of member elements and types. These may be individually accessed using the standard library function `std::get`. Listing 14.8 demonstrates the instantiation and use of a `std::tuple`.

# Input

# Listing 14.8 Instantiating and Using a `std::tuple`

```
0: #include <iostream>
1: #include <tuple>
2: #include <string>
3: using namespace std;
4:
5: template <typename tupleType>
6: void DisplayTupleInfo(tupleType& tup)
```