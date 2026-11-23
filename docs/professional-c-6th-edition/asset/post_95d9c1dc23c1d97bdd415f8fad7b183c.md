
| NAME | SYNOPSIS | COMPLEXITY |
| :--- | :--- | :--- |
| `find_end()` | Finds the last subsequence in a sequence that matches another sequence or whose elements are equivalent, as specified by a predicate. | `O(M*(N-M))` |
| `search()` | Finds the first subsequence in a sequence that matches another sequence or whose elements are equivalent, as specified by a predicate. | `O(N*M)` |
| `search_n()` | Finds the first instance of n consecutive elements that are equal to a given value or relate to that value according to a predicate. | `O(N)` |

search() accepts an optional extra parameter to specify the searching algorithm to use (default_searcher, boyer_moore_searcher, or boyer_moore_horspool_searcher). With the Boyer-Moore searchers, the worst-case complexity is O(N*M) when the pattern is not found, and O(N*M) when the pattern is found.

## Comparison Algorithms

The following comparison algorithms are provided. None of them requires the source sequences to be ordered. All of them have a linear worst-case complexity:

| NAME | SYNOPSIS |
| :--- | :--- |
| `equal()` | Determines whether two sequences are equal by checking whether parallel elements are equal or match a predicate. |
| `mismatch()` | Returns the first element in each sequence that does not match the element in the same location in the other sequence. |
| `lexicographical_compare()` | Compares two sequences to determine their “lexicographical” ordering. This algorithm compares each element of the first sequence with its equivalent element in the second. If one element is less than the other, that sequence is lexicographically first. If the elements are equal, it compares the next elements in order. |
| `lexicographical_compare_three_way()` | Compares two sequences to determine their “lexicographical” ordering using three-way comparisons and returns a comparison category type (`strong_ordering`, `weak_ordering`, or `partial_ordering`). |
| `all_of()` | Returns `true` if a given predicate returns `true` for all the elements in the sequence or if the sequence is empty; `false` otherwise. |
| `any_of()` | Returns true if a given predicate returns true for at least one element in the sequence; false otherwise. |
| `none_of()` | Returns true if a given predicate returns false for all the elements in the sequence or if the sequence is empty; false otherwise. |

## Counting Algorithms

The following counting algorithms are available. None of them requires the source sequences to be ordered. All of them have a linear worst-case complexity:

| NAME | SYNOPSIS |
| :--- | :--- |
| `count()` | Counts the number of elements matching a value or that cause a predicate to return true. |
| `count_if()` | return true. |

## Modifying Sequence Algorithms

The modifying algorithms modify some or all of the elements in a sequence. Some of them modify elements in place so that the original sequence changes. Others copy the results to a different sequence so that the original sequence remains unchanged. All of them have a linear worst-case complexity.

The following table summarizes the modifying algorithms:

| NAME | SYNOPSIS |
| :--- | :--- |
| `copy()` | Copies elements from one sequence to another. |
| `copy_backward()` | |
| `copy_if()` | Copies elements for which a predicate returns true from one sequence to another. |
| `copy_n()` | Copies n elements from one sequence to another. |
| `fill()` | Sets all elements in the sequence to a new value. |
| `fill_n()` | Sets the first n elements in the sequence to a new value. |
| `generate()` | Calls a given function to generate a new value for each element in the sequence. |
| `generate_n()` | Calls a given function to generate a new value for the first n elements in the sequence. |
| `move()`<br>`move_backward()` | Moves elements from one sequence to another using efficient move semantics (see Chapter 9). |
| `remove()`<br>`remove_if()`<br>`remove_copy()`<br>`remove_copy_if()` | Removes all elements that match a given value or that cause a predicate to return true, either in place or by copying the results to a different sequence. |
| `replace()`<br>`replace_if()`<br>`replace_copy()`<br>`replace_copy_if()` | Replaces all elements matching a value or that cause a predicate to return true with a new element, either in place or by copying the results to a different sequence. |
| `reverse()`<br>`reverse_copy()` | Reverses the order of the elements in the sequence, either in place or by copying the results to a different sequence. |
| `rotate()`<br>`rotate_copy()` | Swaps the first and second “halves” of the sequence, either in place or by copying the results to a different sequence. The two subsequences to be swapped need not be equal in size. |
| `sample()` | Selects n random elements from the sequence. |
| `shift_left()`<br>`shift_right()` | Shifts the elements in a sequence left or right by a given number of positions. Elements are moved to their new position. Elements that fall off either end of the sequence are removed. `shift_left()` returns an iterator to the end of the new sequence; `shift_right()` returns an iterator to the beginning of the new sequence. |
| `shuffle()`<br>`random_shuffle()` | Shuffles the sequence by randomly reordering the elements. It is possible to specify the properties of the random number generator used for shuffling. `random_shuffle()` is deprecated since C++14, and is removed starting with C++17. |
| `transform()` | Calls a unary function on each element of a sequence or a binary function on parallel elements of two sequences, and stores the results in a destination sequence. If the source and destination sequences are the same, the transformation happens in-place. |
| `unique()`<br>`unique_copy()` | Removes consecutive duplicates from the sequence, either in place or by copying results to a different sequence. |

## Operational Algorithms

Operational algorithms execute a function on individual elements of a sequence. There are two operational algorithms provided. Both have a linear complexity and do not require the source sequence to be ordered:

| NAME | SYNOPSIS |
| :--- | :--- |
| `for_each()` | Executes a function on each element in the sequence. The sequence is specified with a begin and end iterator. |
| `for_each_n()` | Similar to `for_each()` but only processes the first `n` elements in the sequence. The sequence is specified by a begin iterator and a number of elements (`n`). |

## Swap Algorithms

The C++ Standard Library provides the following swap algorithms:

| NAME | SYNOPSIS |
| :--- | :--- |
| `iter_swap()` | Swaps two elements or sequences of elements. |
| `swap_ranges()` | |

## Partitioning Algorithms

A sequence is partitioned on a certain predicate, if all elements for which the predicate returns `true` are before all elements for which it returns `false`. The first element in the sequence that does not satisfy the predicate is called the _partition point_. The Standard Library provides the following partition algorithms:

| NAME | SYNOPSIS | COMPLEXITY |
| :--- | :--- | :--- |
| `is_partitioned()` | Returns `true` if all elements for which a predicate returns `true` are before all elements for which it returns `false`. | Linear |
| `partition()` | Sorts the sequence such that all elements for which a predicate returns `true` are before all elements for which it returns `false`, without preserving the original order of the elements within each partition. | Linear |
| `stable_partition()` | Sorts the sequence such that all elements for which a predicate returns `true` are before all elements for which it returns `false`, while preserving the original order of the elements within each partition. | Linear logarithmic |
| `partition_copy()` | Copies elements from one sequence to two different sequences. The target sequence is selected based on the result of a predicate, either `true` or `false`. | Linear |
| `partition_point()` | Returns an iterator such that all elements before this iterator return `true` for a predicate and all elements after this iterator return `false` for that predicate. | Logarithmic |
