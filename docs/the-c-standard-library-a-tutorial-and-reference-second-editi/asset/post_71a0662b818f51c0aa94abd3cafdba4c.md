
However, after the call, you don't know the exact criterion that is the difference between the first and the second parts. Both parts may, in fact, have elements with the same value as the nth element.

- For `partition()`, you pass the exact sorting criterion that serves as the difference between the first and the second parts. For example:

```
// move all elements less than seven to the front
vector<int>::iterator pos;
pos = partition (coll.begin(), coll.end(), // range
                 [] (int elem){ // criterion
                     return elem<7;
                 });
```

Here, after the call, you don't know how many elements are owned by the first and the second parts. The return value pos refers to the first element of the second part that contains all elements that don't match the criterion, if any.

- `stable_partition()` behaves similarly to `partition()` but has an additional ability. It guarantees that the order of the elements in both parts remains stable according to their relative positions to the other elements in the same part.

You can always pass the sorting criterion to all sorting algorithms as an optional argument. The default sorting argument is the function object `less<>`, so that elements are sorted in ascending order according to their values. Note that the sorting criterion has to define a `strict weak ordering` on the values. A criterion, where values are compared as equal or less, such as operator `<=`, does not fit this requirement. See Section 7.7, page 314, for details.

As with modifying algorithms, you can't use an associative container as a destination, because the elements of the associative containers are considered to be constant.

Lists and forward lists do not provide random-access iterators, so you can't call sorting algorithms for them either. However, both provide a member function `sort()` to sort their elements; see Section 8.8.1, page 422.

## Sorted-Range Algorithms

Sorted-range algorithms require that the ranges on which they operate are sorted according to their sorting criterion. Table 11.8 lists all C++ standard library algorithms that are especially written for sorted ranges. As for associative containers, these algorithms have the advantage of a better complexity.

The first five sorted-range algorithms in Table 11.8 are nonmodifying, searching only according to their purpose. The other algorithms combine two sorted input ranges and write the result to a destination range. In general, the result of these algorithms is also sorted.

## Numeric Algorithms

These algorithms combine numeric elements in different ways. Table 11.9 lists the numeric algorithms of the C++ standard library. If you understand the names, you get an idea of the purpose of the algorithms. However, these algorithms are more flexible and more powerful than they may seem at first. For example, by default, `accumulate()` processes the sum of all elements. When you use strings as elements, you concatenate them by using this algorithm. When you switch from operator + to operator *, you get the product of all elements. As another example, you should know that adjacent_difference() and partial_sum() transfer a range of absolute values into a range of relative values and vice versa.

Both accumulate() and inner_product() process and return a single value without modifying the ranges. The other algorithms write the results to a destination range that has the same number of elements as the source range.

| Name | Effect | Page |
| :--- | :--- | :--- |
| binary_search() | Returns whether the range contains an element | 608 |
| includes() | Returns whether each element of a range is also an element of another range | 609 |
| lower_bound() | Finds the first element greater than or equal to a given value | 611 |
| upper_bound() | Finds the first element greater than a given value | 611 |
| equal_range() | Returns the range of elements equal to a given value | 613 |
| merge() | Merges the elements of two ranges | 614 |
| set_union() | Processes the sorted union of two ranges | 616 |
| set_intersection() | Processes the sorted intersection of two ranges | 617 |
| set_difference() | Processes a sorted range that contains all elements of a range that are not part of another range | 618 |
| set_symmetric_difference() | Processes a sorted range that contains all elements that are in exactly one of two ranges | 619 |
| inplace_merge() | Merges two consecutive sorted ranges | 622 |
| partition_point() | Returns the partitioning element for a range partitioned into elements fulfilling and elements not fulfilling a predicate (since C++11) | 552 |

Table 11.8. Algorithms for Sorted Ranges

| Name | Effect | Page |
| :--- | :--- | :--- |
| accumulate() | Combines all element values (processes sum, product, and so forth) | 623 |
| inner_product() | Combines all elements of two ranges | 625 |
| adjacent_difference() | Combines each element with its predecessor | 628 |
| partial_sum() | Combines each element with all its predecessors | 627 |

Table 11.9. Numeric Algorithms

## 11.3 Auxiliary Functions

The rest of this chapter discusses the algorithms in detail and includes at least one example of each algorithm. To simplify the examples, I use some auxiliary functions so that you can concentrate on the essence of the examples:

```
// algo/algostuff.hpp

#ifndef ALGOSTUFF_HPP
#define ALGOSTUFF_HPP

#include <array>
#include <vector>
#include <deque>
#include <list>
#include <forward_list>
#include <set>
#include <map>
#include <unordered_set>
#include <unordered_map>
#include <algorithm>
#include <iterator>
#include <functional>
#include <numeric>
#include <iostream>
#include <sstream>
#include <string>
```

```
// INSERT_ELEMENTS (collection, first, last)
// - fill values from first to last into the collection
// - NOTE: NO half-open range
template <typename T>
inline void INSERT_ELEMENTS (T& coll, int first, int last)
{
    for (int i=first; i<=last; ++i) {
        coll.insert(coll.end(), i);
    }
}
```

```
// PRINT_ELEMENTS()
// - prints optional string optcstr followed by
//   all elements of the collection coll
// - separated by spaces
template <typename T>
inline void PRINT_ELEMENTS (const T& coll,
                                const std::string& optcstr="")
{
    std::cout << optcstr;
    for (auto elem : coll) {
        std::cout << elem << ' ';
    }
    std::cout << std::endl;
}

// PRINT_MAPPED_ELEMENTS()
// - prints optional string optcstr followed by
// - all elements of the key/value collection coll
// - separated by spaces
template <typename T>
inline void PRINT_MAPPED_ELEMENTS (const T& coll,
                                   const std::string& optcstr="")
{
    std::cout << optcstr;
    for (auto elem : coll) {
        std::cout << '[' << elem.first
                  << ',' << elem.second << "] ";
    }
    std::cout << std::endl;
}

#endif /*ALGOSTUFF_HPP*/
```

First, algostuff.hpp includes all header files that may be necessary to implement the examples, so the program doesn't have to do it. Second, it defines three auxiliary functions:

- INSERT_ELEMENTS() inserts elements into the container that is passed as the first argument. These elements get the values from the value passed as the second argument up to the value passed as the third argument. These elements get the values from the value passed as the second argument up to the value passed as the third argument. Both argument values are included, so this is not a half-open range.
- PRINT_ELEMENTS() prints all elements of the container that is passed as the first argument, separated by spaces. You can pass a second argument optionally for a string that is used as a prefix in front of the elements (see Section 6.6, page 216).
- PRINT_MAPPED_ELEMENTS() is the same for containers with a key/value pair: map, multimap, unordered map, and unordered multimap.

Since C++11, PRINT_MAPPED_ELEMENTS() could also be defined as partial specialization of PRINT_ELEMENTS(). However, to avoid requiring too many new language features, both functions are defined separately.
