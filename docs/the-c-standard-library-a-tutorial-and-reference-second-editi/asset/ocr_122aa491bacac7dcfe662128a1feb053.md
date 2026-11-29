# 5.1.2 Tuples

Tuples were introduced in TR1 to extend the concept of *pairs* to an arbitrary number of elements. That is, tuples represent a heterogeneous list of elements for which the types are specified or deduced at compile time.

However, with TR1 using the language features of C++98, it was not possible to define a template for a variable number of elements. For this reason, implementations had to specify all possible numbers of elements a tuple could have. The recommendation in TR1 was to support at least ten arguments, which meant that tuples were usually defined as follows, although some implementations did provide more template parameters:

```
```cpp
template <typename T0 = ..., typename T1 = ..., typename T2 = ...,
          typename T3 = ..., typename T4 = ..., typename T5 = ...,
          typename T6 = ..., typename T7 = ..., typename T8 = ...,
          typename T9 = ...>
class tuple;
```
```

That is, class *tuple* has at least ten template parameters of different types, with an implementation-specific default value used to give unused tuple elements a default type with no abilities. This was in fact an emulation of variadic templates, which in practice, however, was quite cumbersome and very limited.

With C++11, variadic templates were introduced to enable templates to accept an arbitrary number of template arguments (see *Section 3.1.9, page 26*). As a consequence, the declaration for class *tuple*, which happens in `<tuple>`, is now reduced to the following:

```
```cpp
namespace std {
    template <typename... Types>
    class tuple;
}
```
```

# Tuple Operations

In principle, the tuple interface is very straightforward:

+   - You can create a tuple by declaring it either explicitly or implicitly with the convenience function `make_tuple()`.
+   - You can access elements with the `get<>()` function template.

Here is a basic example of this interface:

```
```cpp
// util/tuple1.cpp

#include <tuple>
#include <iostream>
#include <complex>
#include <string>
using namespace std;
```
```