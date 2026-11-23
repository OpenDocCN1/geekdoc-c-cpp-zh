```
```cpp
if (binary_search(vectorMerged.cbegin(), vectorMerged.cend(), num)) {
    cout << "That number is in the vector." << endl;
} else {
    cout << "That number is not in the vector." << endl;
}
}
```
```

Code snippet from SortingAlgorithms\SortingAndMerging.cpp

# Other Sorting Algorithms

If you need to write your own sort algorithm, which is unlikely, there are several sorting routines that can be used as building blocks, including `partition()`, `partition_copy()` (C++11), `partial_sort()`, `partial_sort_copy()` (C++11), and `nth_element()`. C++11 also introduces `is_sorted()` and `is_sorted_until()` algorithms; `is_sorted()` returns true if the given range is sorted, while `is_sorted_until()` returns an iterator in the given range such that everything before this iterator is sorted. However, writing your own sort algorithm is a very exotic problem domain not usually operated in, and therefore we do not discuss these further.

The Standard Library Reference resource on the website contains the details in case the need arises to use one of these algorithms.

# random_shuffle

The final “sorting” algorithm is technically more of an “anti-sorting” algorithm; `random_shuffle()` rearranges the elements of a range in a random order with a linear complexity. It’s useful for implementing tasks like shuffling a deck of cards. There are two versions of `random_shuffle()`. The first version requires a start and end iterator for the range that you want to shuffle. For this version, the C++ standard does not define which random number generator the implementation has to use. Most compilers use `rand()` from the standard C library. Note that this requires you to seed the random number generator using `srand()`. The second version of `random_shuffle()` requires a start and end iterator for the range to shuffle and also accepts a third parameter which is a random number generator object that can be specified to adapt the randomness to suit your problem domain, for example uniform distribution, binomial distribution, and so on. Random number generators are discussed in detail in Chapter 16.

# Set Algorithms

The final class of algorithms in the STL is five functions for performing set operations that work on any sorted iterator range. They do not work on unordered associative containers.

The `includes()` function implements standard subset determination, checking if all the elements of one sorted range are included in another sorted range, in any order.

The `set_union()`, `set_intersection()`, `set_difference()`, and `set_symmetric_difference()` algorithms implement the standard semantics of those operations. In set theory, the result of union is all the elements in either set. The result of intersection is all the elements which are in both sets. The result of difference is all the elements in the first set but not the second. The result of symmetric difference is the “exclusive or” of sets: all the elements in one, but not both, sets.