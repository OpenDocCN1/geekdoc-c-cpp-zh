
## 11.2.1 A Brief Introduction

Algorithms were introduced in Chapter 6 along with the STL. In particular, Section 6.4, page 199, and Section 6.7, page 217, discuss the role of algorithms and some important constraints about their use. All STL algorithms process one or more iterator ranges. The first range is usually specified by its beginning and its end. For additional ranges, you generally need to pass only the beginning because the end follows from the number of elements of the first range. The caller must ensure that the ranges are valid. That is, the beginning must refer to a previous or the same element of the same container as the end. Additional ranges must have enough elements.

Algorithms work in overwrite mode rather than in insert mode. Thus, the caller must ensure that destination ranges have enough elements. You can use special insert iterators (see Section 9.4.2, page 454) to switch from overwrite to insert mode.

To increase their flexibility and power, several algorithms allow the user to pass user-defined operations, which they call internally. These operations might be ordinary functions or function objects. If these functions return a Boolean value, they are called *predicates*. You can use predicates for the following tasks:

- You can pass a function, a function object, or a lambda that specifies a unary predicate as the search criterion for a search algorithm. The unary predicate is used to check whether an element fits the criterion. For example, you could search the first element that is less than 50.
- You can pass a function, a function object, or a lambda that specifies a binary predicate as the sorting criterion for a sort algorithm. The binary predicate is used to compare two elements. For example, you could pass a criterion that lets objects that represent a person sort according to the person's last name (see Section 10.11.1, page 476, for an example).
- You can pass a unary predicate as the criterion that specifies for which elements an operation should apply. For example, you could specify that only elements with an odd value should be removed.
- You can specify the numeric operation of numeric algorithms. For example, you could use `accumulate()`, which normally processes the sum of elements, to process the product of all elements.

Note that predicates should not modify their state due to a function call (see Section 10.1.4, page 483). See Section 6.8, page 224, Section 6.9, page 229, Section 6.10, page 233, and Chapter 10 for examples and details about functions, function objects, and lambdas that are used as algorithm parameters.

## 11.2.2 Classification of Algorithms

Different algorithms meet different needs and so can be classified by their main purposes. For example, some algorithms operate as read only, some modify elements, and some change the order of elements. This subsection gives you a brief idea of the functionality of each algorithm and in which aspect it differs from similar algorithms.

The name of an algorithm gives you a first impression of its purpose. The designers of the STL introduced two special suffixes:

1. The `_if` suffix is used when you can call two forms of an algorithm that have the same number of parameters either by passing a value or by passing a function or function object. In this case, the version without the suffix is used for values, and the version with the `_if` suffix is used for functions and function objects. For example, find() searches for an element that has a certain value, whereas find_if() searches for an element that meets the criterion passed as a function, a function object, or a lambda. However, not all algorithms that have a parameter for functions and function objects have the `_if` suffix. When the function or function-object version of an algorithm has an additional argument, it has the same name. For example, min_element() called with two arguments returns the minimum element in the range according to a comparison with operator <. If you pass a third element, it is used as the comparison criterion.

2. The `_copy` suffix is used as an indication that elements are not only manipulated but also copied into a destination range. For example, reverse() reverses the order of elements inside a range, whereas reverse_copy() copies the elements into another range in reverse order.

The following subsections and sections describe the algorithms according to the following classification:

- Nonmodifying algorithms
- Modifying algorithms
- Removing algorithms
- Mutating algorithms
- Sorting algorithms
- Sorted-range algorithms
- Numeric algorithms

Algorithms belonging to more than one category are described in the category I consider to be the most important.

### Nonmodifying Algorithms

Nonmodifying algorithms change neither the order nor the value of the elements they process. These algorithms operate with input and forward iterators; therefore, you can call them for all standard containers. Table 11.1 lists the nonmodifying algorithms of the C++ standard library. See page 515 for nonmodifying algorithms that are provided especially for sorted input ranges.

Historically, one of the most important algorithms was for_each(). for_each() calls an operation provided by the caller for each element. That operation is usually used to process each element of the range individually. For example, you can pass for_each() a function that prints each element or calls a modifying operation for each element. Note, however, that since C++11, the range-based for loop provides this behavior more conveniently and more naturally (see Section 3.1.4, page 17, and Section 6.2.1, page 174). Thus, for_each() might lose its importance over time.

Several of the nonmodifying algorithms perform searching. Unfortunately, the naming scheme of searching algorithms is a mess. In addition, the naming schemes of searching algorithms and searching string functions differ (Table 11.2). As is often the case, there are historical reasons for this. First, the STL and string classes were designed independently. Second, the find_end(),

| Name | Effect | Page |
| :--- | :--- | :--- |
| for_each() | Performs an operation for each element | 519 |
| count() | Returns the number of elements | 524 |
| count_if() | Returns the number of elements that match a criterion | 524 |
| min_element() | Returns the element with the smallest value | 526 |
| max_element() | Returns the element with the largest value | 526 |
| minmax_element() | Returns the elements with the smallest and largest value (since C++11) | 526 |
| find() | Searches for the first element with the passed value | 528 |
| find_if() | Searches for the first element that matches a criterion | 528 |
| find_if_not() | Searches for the first element that does not match a criterion (since C++11) | 528 |
| search_n() | Searches for the first n consecutive elements with certain properties | 531 |
| search() | Searches for the first occurrence of a subrange | 534 |
| find_end() | Searches for the last occurrence of a subrange | 537 |
| find_first_of() | Searches the first of several possible elements | 539 |
| adjacent_find() | Searches for two adjacent elements that are equal (by some criterion) | 540 |
| equal() | Returns whether two ranges are equal | 542 |
| is_permutation() | Returns whether two unordered ranges contain equal elements (since C++11) | 544 |
| mismatch() | Returns the first elements of two sequences that differ | 546 |
| lexicographical_compare() | Returns whether a range is lexicographically less than another range | 548 |
| is_sorted() | Returns whether the elements in a range are sorted (since C++11) | 550 |
| is_sorted_until() | Returns the first unsorted element in a range (since C++11) | 550 |
| is_partitioned() | Returns whether the elements in a range are partitioned in two groups according to a criterion (since C++11) | 552 |
| partition_point() | Returns the partitioning element for a range partitioned into elements fulfilling and elements not fulfilling a predicate (since C++11) | 552 |
| is_heap() | Returns whether the elements in a range are sorted as a heap (since C++11) | 554 |
| is_heap_until() | Returns the first element in a range not sorted as a heap (since C++11) | 554 |
| all_of() | Returns whether all elements match a criterion (since C++11) | 555 |
| any_of() | Returns whether at least one element matches a criterion (since C++11) | 555 |
| none_of() | Returns whether none of the elements matches a criterion (since C++11) | 555 |

Table 11.1. Nonmodifying Algorithms
