# 7.2 Arrays

An array — an instance of the container class array<> — models a static array. It wraps an ordinary static C-style array providing the interface of an STL container (Figure 7.1). Conceptually, an array is a sequence of elements with constant size. Thus, you can neither add nor remove elements to change the size. Only a replacement of element values is possible.

![](bbox=[0.2, 0.16, 0.8, 0.25])

Figure 7.1. Structure of an Array

Class array<>, introduced to the C++ standard library with TR1, results from a useful wrapper class for ordinary C-style arrays Bjarne Stroustrup introduced in his book [Stroustrup-C++]. It is safer and has no worse performance than an ordinary array.

To use an array, you must include the header file <array>:

```
#include <array>
```

There, the type is defined as a class template inside namespace std:

```
namespace std {
template <typename T, size_t N>
class array;
}
```

The elements of an array may have any type T.

The second template parameter specifies the number of elements the array has throughout its lifetime. Thus, size() always yields N.

Allocator support is not provided.

# 7.2.1 Abilities of Arrays

Arrays copy their elements into their internal static C-style array. The elements always have a certain order. Thus, arrays are a kind of ordered collection. Arrays provide random access. Thus, you can access every element directly in constant time, provided that you know its position. The iterators are random-access iterators, so you can use any algorithm of the STL.

If you need a sequence with a fixed number of elements, class array<> has the best performance because memory is allocated on the stack (if possible), reallocation never happens, and you have random access.