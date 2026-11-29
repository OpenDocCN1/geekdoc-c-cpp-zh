
## 7.9 Unordered Containers

The hash table, one important data structure for collections, was not part of the first version of the C++ standard library. They were not part of the original STL and the committee decided that the proposal for their inclusion in C++98 came too late. (At some point you have to stop introducing features and focus on the details. Otherwise, you never finish the work.) However, with TR1, containers with the characteristics of hash tables finally came into the standard.

Nevertheless, even before TR1, several implementations of hash tables were available in the C++ community. Libraries typically provided four kinds of hash tables: hash_set, hash_multiset, hash_map, and hash_multimap. However, those hash tables have been implemented slightly differently. With TR1, a consolidated group of hash table-based containers was introduced. The features provided for the standardized classes combined existing implementations and didn't match any of them completely. To avoid name clashes, therefore, different class names were chosen. The decision was to provide all the existing associative containers with the prefix unordered_. This also demonstrates the most important difference between ordinary and the new associative containers: With the hash table-based implementations, the elements have no defined order. See [N1456:HashTable] for details about the design decisions for all the unordered containers.

Strictly speaking, the C++ standard library calls unordered containers “unordered associative containers.” However, I will just use “unordered containers” when I refer to them. With “associative containers,” I still refer to the “old” associative containers, which are provided since C++98 and implemented as binary trees (set, multiset, map, and multimap).

### Unordered Set/Multiset:

### Unordered Map/Multimap:

![](img/12dcf0d57e9ed461434b4913ccb9487f_368_0.png)

Figure 7.16. Unordered Containers

Conceptually, unordered containers contain all the elements you insert in an arbitrary order (see Figure 7.16). That is, you can consider the container to be a bag: you can put in elements, but when you open the bag to do something with all the elements, you access them in a random order. So, in contrast with (multi)sets and (multi)maps, there is no sorting criterion; in contrast with sequence containers, you have no semantics to put an element into a specific position;

- Unordered sets and multisets store single values of a specific type; whereas in unordered maps and multimaps, the elements are key/value pairs, where the key is used to store and find a specific element, including its associated value.
- Unordered sets and maps allow no duplicates, whereas unordered multisets and multimaps do.

To use an unordered set or multiset, you must include the header file <unordered_set>. To use an unordered map or multimap, you must include the header file <unordered_map>:
#include <unordered_set>
#include <unordered_map>

There, the types are defined as class templates inside namespace std:

```
namespace std {
    template <typename T,
        typename Hash = hash<T>,
        typename EqPred = equal_to<T>,
        typename Allocator = allocator<T> >
    class unordered_set;

    template <typename T,
        typename Hash = hash<T>,
        typename EqPred = equal_to<T>,
        typename Allocator = allocator<T> >
    class unordered_multiset;

    template <typename Key, typename T,
        typename Hash = hash<Key>,
        typename EqPred = equal_to<Key>,
        typename Allocator = allocator<pair<const Key, T> > >
    class unordered_map;

    template <typename Key, typename T,
        typename Hash = hash<Key>,
        typename EqPred = equal_to<Key>,
        typename Allocator = allocator<pair<const Key, T> > >
    class unordered_multimap;
}
```

The elements of an unordered set or multiset may have any type T that is comparable.

For unordered maps and multimaps, the first template parameter is the type of the element's key, and the second template parameter is the type of the element's associated value. The elements of an unordered map or an unordered multimap may have any types Key and T that meet the following two requirements:

- 1. Both key and value must be copyable or movable.
- 2. The key must be comparable with the equivalence criterion.

Note that the element type (value_type) is a pair<const Key, T>.

The optional second/third template parameter defines the hash function. If a special hash function is not passed, the default hash function<hash> is used, which is provided as a function object in <functional> for all integral types, all floating-point types, pointers, strings, and some special types.14 For all other value types, you must pass your own hash function, which is explained in Section 7.9.2, page 363, and Section 7.9.7, page 377.

The optional third/fourth template parameter defines an equivalence criterion: a predicate that is used to find elements. It should return whether two values are equal. If a special compare criterion is not passed, the default criterion equal_to<> is used, which compares the elements by comparing them with operator == (see Section 10.2.1, page 487, for details about equal_to<>()).

The optional fourth/fifth template parameter defines the memory model (see Chapter 19). The default memory model is the model allocator, which is provided by the C++ standard library.

### 7.9.1 Abilities of Unordered Containers

All standardized unordered container classes are implemented as hash tables, which nonetheless still have a variety of implementation options. As usual, the C++ standard library does not specify all these implementation details to allow a variety of possible implementation options, but a few of the specified abilities of unordered containers are based on the following assumptions (see [N1456:HashTable]):

- The hash table uses the “chaining” approach, whereby a hash code is associated with a linked list. (This technique, also called “open hashing” or “closed addressing,” should not be confused with “open addressing” or “closed hashing.”)

- Whether these linked lists are singly or doubly linked is open to the implementers. For this reason, the standard guarantees only that the iterators are “at least” forward iterators.

- Various implementation strategies are possible for rehashing:

- With the traditional approach, a complete reorganization of the internal data happens from time to time as a result of a single insert or erase operation.

- With incremental hashing, a resizing of the number of bucket or slots is performed gradually, which is especially useful in real-time environments, where the price of enlarging a hash table all at once can be too high.

Unordered containers allow both strategies and give no guarantee that conflicts with either of them.

Figure 7.17 shows the typical internal layout of an unordered set or multiset according to the minimal guarantees given by the C++ standard library. For each value to store, the hash function maps it to a bucket (slot) in the hash table. Each bucket manages a singly linked list containing all the elements for which the hash function yields the same value.

Figure 7.18 shows the typical internal layout of an unordered map or multimap according to the minimal guarantees given by the C++ standard library. For each element to store, which is a key/value pair, the hash function maps the value of the key to a bucket (slot) in the hash table. Each bucket manages a singly linked list containing all the elements for which the hash function yields the same value.

The major advantage of using a hash table internally is its incredible running-time behavior. Assuming that the hashing strategy is well chosen and well implemented, you can guarantee 

![](img/12dcf0d57e9ed461434b4913ccb9487f_371_0.png)

Figure 7.17. Internal Structure of Unordered Sets and Multisets

![](img/12dcf0d57e9ed461434b4913ccb9487f_371_1.png)

Figure 7.18. Internal Structure of Unordered Maps and Multimaps

amortized constant time for insertions, deletions, and element search ("amortized" because the occasional rehashing happens that occurs can be a large operation with a linear complexity).

The expected behavior of nearly all the operations on unordered containers, including copy construction and assignment, element insertion and lookup, and equivalence comparison, depends on the quality of the hash function. If the hash function generates equal values for different elements,
