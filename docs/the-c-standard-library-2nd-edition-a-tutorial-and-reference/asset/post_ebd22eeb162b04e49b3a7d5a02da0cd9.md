
by switching some pointers instead of copying element by element. So whenever you no longer need a container, which gets copied, you should use the move constructor.

## Assignments and swap()

If you assign containers, you copy all elements of the source container and remove all old elements in the destination container. Thus, assignment of containers is relatively expensive.

Since C++11, you can use the move assignment semantics instead (see Section 3.1.5, page 21). All containers provide move assignment operators (array<> implicitly again), declared for values, which internally just swap pointers to the memory of values rather than copying all values. The exact behavior is not specified, but the guarantee of constant complexity for this operation leads to an implementation like this. The C++ standard library simply specifies that after a move assignment, the container on the left-hand side of the assignment has the elements that the container on the right-hand side of the assignment had before. The contents of the container on the right-hand side are undefined afterward:

```
std::vector<int> v1;
std::vector<int> v2;
...
// move contents of v1 into v2, state of v1 undefined afterward
v2 = std::move(v1);
```

So, for performance reasons, you should use this way of assignment if after an assignment, the contents of the container on the right-hand side are no longer used.

In addition and since C++98, all containers provide a swap() member function to swap contents of two containers. In fact, it swaps only some internal pointers that refer to the data (elements, allocator, sorting criterion, if any). So, swap() is guaranteed to have only constant complexity, not the linear complexity of a copy assignment. Iterators and references to elements of a container follow swapped elements. So, after swap(), iterators and references still refer to the elements they referred to before, which, however, are in a different container then.

Note that for containers of type array<>, the behavior of swap() is slightly different. Because you can't internally just swap pointers, swap() has linear complexity, and iterators and references refer to the same container but different elements afterward.

## Size Operations

For (almost) all container classes, three size operations are provided:

- 1. empty() returns whether the number of elements is zero (begin()==end()). You should prefer it over size()==0, because it might be implemented more efficiently than size(), and size() is not provided for forward lists.

- 2. size() returns the current number of elements of the container. This operation is not provided for forward_list<> because it couldn't have constant complexity there.

- 3. max_size() returns the maximum number of elements a container might contain. This value is implementation defined. For example, a vector typically contains all elements in a single block of memory, so there might be relevant restrictions on PCs. Otherwise, `max_size()` is usually the maximum value of the type of the index.

## Comparisons

For all but unordered containers, the usual comparison operators ==, !=, <, >, and >= are defined according to the following three rules:

- 1. Both containers must have the same type.

- 2. Two containers are equal if their elements are equal and have the same order. To check equality of elements, operator == is used.

- 3. To check whether a container is less than another container, a lexicographical comparison is done (see Section 11.5.4, page 548).

For unordered containers, only the operators == and != are defined. They return true when each element in one container has an equal element in the other container. The order doesn't matter (that's why they are unordered containers).

Because the operators <, <=, >, and >= are not provided for unordered container, only the operators == and != are a common container requirement. Before C++11 all comparison operators were required. Since C++11 there is a table of "optional comparisons requirements" that covers the remaining four comparison operators.

To compare containers with different types, you must use the comparing algorithms of Section 11.5.4, page 542.

## Element Access

All containers provide an iterator interface, which means that range-based for loops are supported (see Section 3.1.4, page 17). Thus, the easiest way to get access to all elements since C++11 is as follows:

```
for (const auto& elem : coll) {
    std::cout << elem << std::endl;
}
```

To be able to manipulate the elements, you should skip the const:

```
for (auto& elem : coll) {
    elem = ...;
}
```

To operate with positions (for example, to be able to insert, delete, or move elements around), you can always use iterators yielded by cbegin() and cend() for read-only access:

```
for (auto pos=coll.cbegin(); pos!=coll.cend(); ++pos) {
    std::cout << *pos << std::endl;
}
```

and iterators yielded by begin() and end() for write access:

```
for (auto pos=coll.begin(); pos!=coll.end(); ++pos) {
    *pos = ...;
}
```

Before C++11, you had to, and still can, declare the type of the iterator explicitly for read access:

colltype::const_iterator pos;
for (pos=coll.begin(); pos!=coll.end(); ++pos) {
  ...;
}

or for write access

colltype::iterator pos;
for (pos=coll.begin(); pos!=coll.end(); ++pos) {
  ...;
}

All containers except vectors and deques guarantee that iterators and references to elements remain valid if other elements are deleted. For vectors, only the elements before the point of erase remain valid.

If you remove all elements by using clear(), for vectors, deques, and strings any past-the-end iterator returned by end() or cend() may become invalid.

If you insert elements, only lists, forward lists, and associative containers guarantee that iterators or references to elements remain valid. For vectors, this guarantee is given if insertions don't exceed the capacity. For unordered containers, that guarantee is given to references in general but to iterators only when no rehashing happens, which is guaranteed as long as insertions of the number of resulting elements is less than the bucket count times the maximum load factor.

### 7.1.3 Container Types

All containers provide common type definitions, which are listed in Table 7.3.

| Type | Req | Effect |
| :--- | :--- | :--- |
| size_type | Yes | Unsigned integral type for size values |
| difference_type | Yes | Signed integral type for difference values |
| value_type | Yes | Type of the elements |
| reference | Yes | Type of element references |
| const_reference | Yes | Type of constant element references |
| iterator | Yes | Type of iterators |
| const_iterator | Yes | Type of iterators to read-only elements |
| pointer | – | Type of pointers to elements (since C++11) |
| const_pointer | – | Type of pointers to read-only elements (since C++11) |

Table 7.3. Common Types Defined by All Container Classes

## 7.2 Arrays

An array — an instance of the container class `array<>` — models a static array. It wraps an ordinary static C-style array providing the interface of an STL container (Figure 7.1). Conceptually, an array is a sequence of elements with constant size. Thus, you can neither add nor remove elements to change the size. Only a replacement of element values is possible.

![](img/8a9501e41ef5a1a81950dd243b7e272b_289_0.png)

Figure 7.1. Structure of an Array

Class `array<>`, introduced to the C++ standard library with TR1, results from a useful wrapper class for ordinary C-style arrays Bjarne Stroustrup introduced in his book [Stroustrup:C++]. It is safer and has no worse performance than an ordinary array.

To use an array, you must include the header file `<array>`:

```
#include <array>
```

There, the type is defined as a class template inside namespace `std`:

```
namespace std {
    template <typename T, size_t N>
    class array;
}
```

The elements of an array may have any type T.

The second template parameter specifies the number of elements the array has throughout its lifetime. Thus, `size()` always yields N.

Allocator support is not provided.

### 7.2.1 Abilities of Arrays

Arrays copy their elements into their internal static C-style array. The elements always have a certain order. Thus, arrays are a kind of _ordered collection_. Arrays provide _random access_. Thus, you can access every element directly in constant time, provided that you know its position. The iterators are random-access iterators, so you can use any algorithm of the STL.

If you need a sequence with a fixed number of elements, class `array<>` has the best performance because memory is allocated on the stack (if possible), reallocation never happens, and you have random access.
