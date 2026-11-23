
standard library provides a bitset class that abstracts this bit field manipulation, so you shouldn't need to use the bit manipulation operators anymore.

The <bitset> header file defines the bitset container, but this is not a container in the normal sense, in that it does not implement a specific data structure in which you insert and remove elements; they have a fixed size and don't support iterators. You can think of them as a sequence of Boolean values that you can read and write. However, unlike the normal way this is handled in C programming, the bitset is not limited to the size of an int or other elementary data types. Thus, you can have a 40-bit bitset, or a 213-bit bitset. The implementation will use as much storage as it needs to implement N bits when you declare your bitset with bitset<N>.

## Unordered Associative Containers / Hash Tables

C++11 adds the concept of hash tables, also called unordered associative containers. Four hash tables are introduced:

- unordered_map
- unordered_set
- unordered_multimap
- unordered_multiset

Better names would have been hash_map, hash_set, and so on. Unfortunately, hash tables were not part of the C++ standard library before C++11, which means a lot of third-party libraries implemented hash tables themselves by using names with a prefix hash like hash_map. Because of this, the C++ standard committee decided to use the prefix unordered instead of hash to avoid name clashes.

These unordered associative containers behave similar to their ordered counterparts. An unordered_map is similar to a standard map except that the standard map sorts its elements while the unordered_map doesn't sort its elements.

Insertion, deletion, and lookup with these unordered associative containers can be done on average in constant time. In a worst case scenario it will be in linear time. Lookup of elements in an unordered container can be much faster than with a normal map or set, especially when there are lots of elements in the container.

Chapter 12 explains how these unordered associative containers work and why they are also called hash tables.

## Summary of STL Containers

The following table summarizes the containers provided by the STL. It uses the big-O notation introduced in Chapter 2 to present the performance characteristics on a container of N elements. An N/A entry in the table means that the operation is not part of the container semantics.

| CONTAINER CLASS NAME | CONTAINER TYPE | INSERTION PERFORMANCE | DELETION PERFORMANCE | LOOKUP PERFORMANCE |
| :--- | :--- | :--- | :--- | :--- |
| vector | Sequential | Amortized O(1) at end; O(N/p) for an insert at position p | Amortized O(1) at end; O(N/p) for a delete at position p | O(1) |
| **When to Use:** Need quick lookup. Don't mind slow insertion/deletion. Whenever you would use a standard C-style array that should dynamically grow/shrink in size. | | | | |
| list | Sequential | O(1) | O(1) | O(N); Statistically O(N/2) |
| **When to Use:** Need quick insertion/deletion. Don't mind slow lookup. | | | | |
| deque | Sequential | Amortized O(1) at beginning or end; O(min(N-p, p)) for an insert at position p | Amortized O(1) at beginning or end; O(min(N-p, p)) for a delete at position p | O(1) |
| **When to Use:** Not usually needed; use a vector or list instead. | | | | |
| array (C++11) | Sequential | N/A | N/A | O(1) |
| **When to Use:** When you need a fixed-size array to replace a standard C-style array. | | | | |
| forward_list (C++11) | Sequential | O(1) | O(1) | O(N); Statistically O(N/2) |
| **When to Use:** When you need the benefits of a list but require only forward iteration. | | | | |
| queue | Container Adapter | O(1) | O(1) | N/A |
| **When to Use:** When you want a FIFO structure | | | | |
| priority_queue | Container Adapter | O(log(N)) | O(log(N)) | N/A |
| **When to Use:** When you want a FIFO structure with priority. | | | | |
| stack | Container Adapter | O(1) | O(1) | N/A |
| **When to Use:** When you want a FILO/LIFO structure. | | | | |
| set multiset | Sorted Associative | O(log(N)) | O(log(N)) | O(log(N)) |
| **When to Use:** When you want a sorted collection of elements with equal lookup, insertion, and deletion times. | | | | |
| map multimap | Sorted Associative | O(log(N)) | O(log(N)) | O(log(N)) |
| **When to Use:** When you want a sorted collection to associate keys with values with equal lookup, insertion, and deletion times. | | | | |
| bitset | Special | N/A | N/A | O(1) |
| **When to Use:** When you want a collection of flags. | | | | |
| unordered_map unordered_multimap | Unordered associative / hash table | Average case O(1); worst case O(N) | Average case O(1); worst case O(N) | Average case O(1); worst case O(N) |
| **When to Use:** When you want to associate keys with values with equal lookup, insertion, and deletion times and don't require the elements to be sorted. Performance can be better than with a normal map but that depends on the elements. | | | | |
| unordered_set unordered_multiset | Unordered associative / hash table | Average case O(1); worst case O(N) | Average case O(1); worst case O(N) | Average case O(1); worst case O(N) |
| **When to Use:** When you want a collection of elements with equal lookup, insertion, and deletion times and don't require the elements to be sorted. Performance can be better than with a normal set but that depends on the elements. | | | | |

Note that strings are technically containers as well. They can be thought of as vectors of characters. Thus, some of the algorithms described in the material that follows also work on strings.

## STL Algorithms

In addition to containers, the STL provides implementations of many generic algorithms. An algorithm is a strategy for performing a particular task, such as sorting or searching. These algorithms are also implemented as templates, so they work on most of the different container types. Note that the algorithms are not generally part of the containers. The STL takes the approach of separating the data (containers) from the functionality (algorithms). Although this approach seems counter to the spirit of object-oriented programming, it is necessary in order to support generic programming in the STL. The guiding principle of orthogonality maintains that algorithms and containers are independent, with (almost) any algorithm working with (almost) any container.

> Although the algorithms and containers are theoretically independent, some containers provide certain algorithms in the form of class methods because the generic algorithms do not perform well on those particular containers. For example, sets provide their own find() algorithm that is faster than the generic find() algorithm. You should use the container-specific method form of the algorithms, if provided, because it is generally more efficient or appropriate for the container at hand.

Note that the generic algorithms do not work directly on the containers. They use an intermediary called an iterator. Each container in the STL provides an iterator that supports traversing the elements in the container in a sequence. The different iterators for the various containers adhere to standard interfaces, so algorithms can perform their work by using iterators without worrying about the underlying container implementation.

This section gives an overview of what kind of algorithms are available in the STL without giving all the fine points. The Standard Library Reference resource on the website (www.wrox.com) contains the exact prototypes of all the algorithms. The following chapters go deeper in on iterators, algorithms, and containers with coding examples.

> Iterators mediate between algorithms and containers. They provide a standard interface to traverse the elements of a container in sequence, so that any algorithm can work on any container.

There are approximately 60 algorithms in the STL (depending on how you count them), generally divided into several different categories. In addition, C++11 adds several new algorithms to the STL. The categories tend to vary slightly from book to book. This book uses the following five categories: utility, non-modifying, modifying, sorting, and set. Some of the categories can be subdivided further. Note that whenever the following algorithms are specified as working on a “sequence” of elements, that sequence is presented to the algorithm via iterators.
