
For example, an inventory-tracking program in a busy bookstore might want to use a set to store the books. The list of books in stock must be updated whenever books arrive or are sold, so insertion and deletion should be quick. Customers also need the ability to look for a specific book, so the program should provide fast lookup as well.

> NOTE A set could be an option instead of a vector or list if you need order and want equal performance for insertion, deletion, and lookup. It could also be an option if you want to enforce that there are no duplicate elements.

Note that a set does not allow duplicate elements. That is, each element in a set must be unique. If you want to store duplicate elements, you must use a multiset, also defined in the <set> header file.

## map and multimap

The <map> header defines the map class template, which is an associative array. You can use it as an array in which index can be any type; for example, a string. A map stores key/value pairs, and keeps its elements in sorted order, based on the keys, not the values. It also provides an operator[], which a set does not provide. In most other respects, it is identical to a set. You could use a map when you want to associate keys and values. For example, in the preceding bookstore example, you might want to store the books in a map where the key is the ISBN number of the book and the value is a Book object containing detailed information for that specific book.

A multimap, also defined in <map>, has the same relation to a map as a multiset does to a set. Specifically, a multimap is a map that allows duplicate keys.

> NOTE The set and map containers are called associative containers because they associate keys and values. This term is confusing when applied to sets, because in sets the keys are themselves the values. Both containers sort their elements, so they are called sorted or ordered associative containers.

## Unordered Associative Containers / Hash Tables

The Standard Library supports hash tables, also called unordered associative containers. There are four unordered associative containers:

- unordered_map
- unordered_multimap
- unordered_set
- unordered_multiset

The first two containers are defined in <unordered_map>, and the other two containers in <unordered_set>. Better names would have been hash_map, hash_set, and so on. Unfortunately, hash tables were not part of the C++ Standard Library before C++11, which means a lot of third-party libraries implemented hash tables themselves by using names with "hash" as a prefix, like hash_map. Because of this, the C++ standard committee decided to use the prefix "unordered" instead of "hash" to avoid name clashes.

These unordered associative containers behave similar to their ordered counterparts. An unordered_map is similar to a standard map except that the standard map sorts its elements while the unordered_map doesn't sort its elements.

Insertion, deletion, and lookup with these unordered associative containers can be done on average in constant time. In a worst-case scenario, it will be in linear time. Lookup of elements in an unordered container can be much faster than with a normal map or set, especially when there are a lot of elements in the container.

Chapter 17 explains how these unordered associative containers work and why they are also called hash tables.

## bitset

C and C++ programmers commonly store a set of flags in a single int or long, using one bit for each flag. They set and access these bits with the bitwise operators: &, |, ^, ~, <<, and >>. The C++ Standard Library provides a bitset class that abstracts this bit field manipulation, so you shouldn't need to use the bit manipulation operators anymore.

The <bitset> header file defines the bitset container, but this is not a container in the normal sense, in that it does not implement a specific data structure in which you insert and remove elements. A bitset has a fixed size and does not support iterators. You can think of them as a sequence of Boolean values that you can read and write. However, unlike the C-style way of handling bits, the bitset is not limited to the size of an int or other elementary data types. Thus, you can have a 40-bit bitset, or a 213-bit bitset. The implementation will use as much storage as it needs to implement N bits when you declare your bitset with bitset<N>.

## Summary of Standard Library Containers

The following table summarizes the containers provided by the Standard Library. It uses the big-O notation introduced in Chapter 4 to present the performance characteristics on a container of N elements. An N/A entry in the table means that the operation is not part of the container semantics.

| CONTAINER CLASS NAME | CONTAINER TYPE | INSERT PERFORMANCE | DELETE PERFORMANCE | LOOKUP PERFORMANCE |
| :--- | :--- | :--- | :--- | :--- |
| vector | Sequential | Amortized O(1) at the end; O(N) otherwise. | O(1) at the end; O(N) otherwise. | O(1) |
| **When to Use:** This should be your default container. Only use another container after using a profiler to confirm it is faster than a vector. | | | | |
| list | Sequential | O(1) at the beginning and the end, and once you are at the position where you want to insert the element. | O(1) at the beginning and the end, and once you are at the position where you want to delete the element. | O(1) to access the first or last element; O(N) otherwise. |
| **When to Use:** Rarely. You should use a vector, unless a profiler tells you a list is faster for your use case. | | | | |
| forward_list | Sequential | O(1) at the beginning, and once you are at the position where you want to insert the element. | O(1) at the beginning, and once you are at the position where you want to delete the element. | O(1) to access the first element; O(N) otherwise. |
| **When to Use:** Rarely. You should use a vector, unless a profiler tells you a forward_list is faster for your use case. | | | | |
| deque | Sequential | O(1) at the beginning or end; O(N) otherwise. | O(1) at the beginning or end; O(N) otherwise. | O(1) |
| **When to Use:** Not usually needed; use a vector instead. | | | | |
| array | Sequential | N/A | N/A | O(1) |
| **When to Use:** When you need a fixed-size array to replace a standard C-style array. | | | | |
| queue | Container adaptor | Depends on the underlying container; O(1) for list and deque. | Depends on the underlying container; O(1) for list and deque. | N/A |
| **When to Use:** When you want a FIFO structure. | | | | |
| priority_queue | Container adaptor | Depends on the underlying container; amortized O(log(N)) for vector, O(log(N)) for deque. | Depends on the underlying container; O(log(N)) for vector and deque. | N/A |
| **When to Use:** When you want a queue with priority. | | | | |
| stack | Container adaptor | Depends on the underlying container; O(1) for list and deque, amortized O(1) for vector. | Depends on the underlying container; O(1) for list, vector, and deque. | N/A |
| **When to Use:** When you want a FILO/LIFO structure. | | | | |
| set<br>multiset | Sorted associative | O(log(N)) | O(log(N)) | O(log(N)) |
| **When to Use:** When you want a sorted collection of elements with equal lookup, insertion, and deletion times. Use a set when you want a collection of elements without duplicates. | | | | |
| map<br>multimap | Sorted associative | O(log(N)) | O(log(N)) | O(log(N)) |
| **When to Use:** When you want a sorted collection to associate keys with values, that is, an associative array, with equal lookup, insertion, and deletion times. | | | | |
| unordered_map<br>unordered_multimap | Unordered associative / hash table | Average case O(1); worst case O(N). | Average case O(1); worst case O(N). | Average case O(1); worst case O(N). |
| **When to Use:** When you want to associate keys with values with equal lookup, insertion, and deletion times, and you don't require the elements to be sorted. Performance can be better than with a normal map, but that depends on the elements. | | | | |
| unordered_set<br>unordered_multiset | Unordered associative / hash table | Average case O(1); worst case O(N). | Average case O(1); worst case O(N). | Average case O(1); worst case O(N). |
| **When to Use:** When you want a collection of elements with equal lookup, insertion, and deletion times, and you don't require the elements to be sorted. Performance can be better than with a normal set, but that depends on the elements. | | | | |
| bitset | Special | N/A | N/A | O(1) |
| **When to Use:** When you want a collection of flags. | | | | |
