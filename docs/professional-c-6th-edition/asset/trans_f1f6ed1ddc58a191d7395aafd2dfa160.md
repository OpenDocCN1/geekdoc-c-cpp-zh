

## Ordered Associative Containers

The Standard Library provides four ordered associative containers: `set`, `multiset`, `map`, and `multimap`. They are called _sorted_ or _ordered associative containers_ because they sort their elements.

## set

The `set` class template is defined in `<set>`, and, as the name suggests, it is a set of elements, loosely analogous to the notion of a mathematical set: each element is unique, and there is at most one instance of the element in the set. One difference between the mathematical concept of set and `set` as implemented in the Standard Library is that in the Standard Library the elements are kept in an order. The reason for the order is that an order makes it much faster to verify whether a certain element is already in a `set`. When a client enumerates the elements, they’ll come out in the ordering imposed by the type’s `operator<` or a user-defined comparator. The `set` provides logarithmic insertion, deletion, and lookup. This means that, in theory, insertions and deletions are faster than for a `vector` but slower than for a `list`; while lookups are faster than for a `list`, but slower than for a vector. As always, use a profiler to make sure which container is faster for your use case.

You could use a `set` when you need the elements to be in an order, to have equal amounts of insertion/deletion and lookups, and you want to optimize performance of both as much as possible. For example, an inventory-tracking program in a busy bookstore might want to use a `set` to store the books. The list of books in stock must be updated whenever books arrive or are sold, so insertion and deletion should be quick. Customers also need the ability to look for a specific book, so the program should provide fast lookup as well.

Elements in a `set` cannot be modified, because this could invalidate the order of the elements. If you need to change an element, remove that element first and insert a new one with the new value.

> NOTE A `set` could be an option instead of a `vector` or `list` if you need order and want equal performance for insertion, deletion, and lookup. It could also be an option if you want to enforce that there are no duplicate elements.

A `set` does not allow duplicate elements. That is, each element in a `set` must be unique.

## multiset

The `multiset` class template, also defined in `<set>`, is almost identical to `set`, except that a `multiset` can store duplicate elements.

## map

`<map>` defines the `map` class template, which is an _associative array_. You can use it as an array in which the index can be any type, for example, a `string`. A `map` stores key/value pairs and keeps its elements in sorted order, based on the keys, not the values. It also provides an `operator[]`, which a `set` does not provide. In most other respects, it is identical to a `set`. You could use a `map` when you want to associate keys and values. For example, in the earlier bookstore example, you might want to store the books in a `map` where the key is the ISBN number of the book and the value is a `Book` object containing detailed information for that specific book.

## multimap

<map> also defines the multimap class template, which is virtually identical to map, except that a multimap can store elements with duplicate keys.

> NOTE The set, multiset, map, and multimap containers are called associative containers because they associate keys and values. This term might be slightly confusing when applied to sets and multisets, because for these the keys are themselves the values.

## Unordered Associative Containers/Hash Tables

The Standard Library supports hash tables, also called unordered associative containers. There are four unordered associative containers:

- unordered_map and unordered_multimap
- unordered_set and unordered_multiset

The first two containers are defined in <unordered_map>, while the latter two are defined in <unordered_set>. Better names would have been hash_map, hash_set, and so on. Unfortunately, hash tables were not part of the C++ Standard Library before C++11, which means a lot of third-party libraries implemented hash tables themselves by using names with “hash” as a prefix, like hash_map. Because of this, the C++ standard committee decided to use the prefix “unordered” instead of “hash” to avoid name clashes.

These unordered associative containers behave similar to their ordered counterparts. An unordered_map is similar to a standard map except that the standard map sorts its elements, while the unordered_map doesn’t sort its elements.

Insertion, deletion, and lookup with these unordered associative containers can be done on average in constant time. In a worst-case scenario, it will be in linear time. Lookup of elements in an unordered container can be much faster than with a normal map or set, especially when there are a lot of elements in the container.

Chapter 18 explains how these unordered associative containers work and why they are called hash tables.

## Flat Associative Container Adapters

C++23 introduces four flat associative container adapters:

- flat_map and flat_multimap defined in <flat_map>
- flat_set and flat_multiset defined in <flat_set>

These are adapters on top of sequential containers and provide an associative container interface. The adapted sequential containers must support random-access iterators, such as vector and deque. The flat_map and flat_multimap adapters require two underlying sequential containers, one to store the keys and another one to store the values. flat_set and flat_multiset require only one underlying sequential container to store their keys.

The interface provided by these adapters is almost identical to their ordered counterpart associative container. The only difference is that the flat adapters don't provide any of the node-related member functions, as the flat adapters are not node-based data structures. Besides that, they are almost an immediate drop-in replacement for their ordered counterparts.

Chapter 18 gives more details about these flat associative container adapters.

## bitset

C and C++ programmers commonly store a set of flags in a single int or long, using one bit for each flag. Bits are set and accessed with the bitwise operators: &, |, ^, ~, <<, and >>. The C++ Standard Library provides a bitset class that abstracts this bit field manipulation, so you shouldn't need to use the bit manipulation operators anymore for such use cases.

<bitset> defines the bitset container, but this is not a container in the normal sense, in that it does not implement a specific data structure in which you insert and remove elements. A bitset has a fixed size. You can think of them as a sequence of Boolean values that you can read and write. However, unlike the C-style way of handling bits, the bitset is not limited to the size of an int or other elementary data types. Thus, you can have a 40-bit bitset or a 213-bit bitset. The implementation will use as much storage as it needs to implement N bits when you declare your bitset with bitset<N>.

## Summary of Standard Library Containers

The following table summarizes the containers provided by the Standard Library. It uses the big-O notation introduced in Chapter 4 to present the performance characteristics on a container of N elements. An N/A entry in the table means that the operation is not part of the container semantics:

| NAME | TYPE | INSERT PERFORMANCE | DELETE PERFORMANCE | LOOKUP PERFORMANCE |
|---|---|---|---|---|
| vector | Sequential | Amortized O(1) at the end; O(N) otherwise. | O(1) at the end; O(N) otherwise. | O(1) |
| | | When to Use: This should be your default container. Only use another container after a profiler to confirm it is faster than a vector. | | |
| list | Sequential | O(1) at the beginning and the end, and once you are at the position where you want to insert the element. | O(1) at the beginning and the end, and once you are at the position where you want to delete the element. | O(1) to access the first or last element; O(N) otherwise. |
| | | When to Use: Rarely. You should use a vector, unless a profiler tells you a list is faster for your use case. | | |

