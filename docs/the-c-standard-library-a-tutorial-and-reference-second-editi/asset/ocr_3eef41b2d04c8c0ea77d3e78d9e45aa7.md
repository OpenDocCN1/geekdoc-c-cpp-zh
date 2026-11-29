+   The differences are as follows:
+   
+   * No initializer list can be used to initialize the vector.
+   * Members begin() and end() are not provided, so you have to use begin() and end() instead. But you can still use const_iterators.
+   * Instead of using auto, you always have to declare the iterators explicitly.
+   * Instead of range-based for loops, you have to use iterators to output each element.

# ## 6.4.1 Ranges

All algorithms process one or more *ranges* of elements. Such a range might, but is not required to, embrace all elements of a container. Therefore, to be able to handle subsets of container elements, you pass the beginning and the end of the range as two separate arguments rather than the whole collection as one argument.

This interface is flexible but dangerous. The caller must ensure that the first and second arguments define a *valid* range. A range is valid if the end of the range is *reachable from* the beginning by iterating through the elements. This means that it is up to the programmer to ensure that both iterators belong to the same container and that the beginning is not behind the end. Otherwise, the behavior is undefined, and endless loops or forbidden memory access may result. In this respect, iterators are just as unsafe as ordinary pointers. But undefined behavior also means that an implementation of the STL is free to find such kinds of errors and handle them accordingly. The following paragraphs show that ensuring that ranges are valid is not always as easy as it sounds. See Section 6.12, page 245, for more details about the pitfalls and safe versions of the STL.

Every algorithm processes *half-open* ranges. Thus, a range is defined so that it includes the position used as the beginning of the range but excludes the position used as the end. This concept is often described by using the traditional mathematical notations for half-open ranges:

$[begin,end)$
or
$(begin,end]$

In this book, I use the first alternative.

The half-open-range concept has the advantages that it is simple and avoids special handling for empty collections (see Section 6.3, page 189). However, it also has some disadvantages. Consider the following example:

```
```cpp
// stl/fnd1.cpp
#include <algorithm>
#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<int> coll;
```
```