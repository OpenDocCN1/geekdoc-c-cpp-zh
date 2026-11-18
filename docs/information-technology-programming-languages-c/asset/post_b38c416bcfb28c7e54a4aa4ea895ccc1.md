
deduced for that parameter.

- (15.2) — It has an Allocator template parameter and a type that does not qualify as an allocator is deduced for that parameter.

- (15.3) — It has a Compare template parameter and a type that qualifies as an allocator is deduced for that parameter.

### 26.2.6.1 Exception safety guarantees [associative.reqmts.except]

- 1 For associative containers, no clear() function throws an exception. erase(k) does not throw an exception unless that exception is thrown by the container's Compare object (if any).

- 2 For associative containers, if an exception is thrown by any operation from within an insert or emplace function inserting a single element, the insertion has no effect.

- 3 For associative containers, no swap function throws an exception unless that exception is thrown by the swap of the container's Compare object (if any).

### 26.2.7 Unordered associative containers [unord.req]

- 1 Unordered associative containers provide an ability for fast retrieval of data based on keys. The worst-case complexity for most operations is linear, but the average case is much faster. The library provides four unordered associative containers: unordered_set, unordered_map, unordered_multiset, and unordered_multimap.

- 2 Unordered associative containers conform to the requirements for Containers (26.2), except that the expressions a == b and a != b have different semantics than for the other container types.

- 3 Each unordered associative container is parameterized by Key, by a function object type Hash that meets the Hash requirements (20.5.3.4) and acts as a hash function for argument values of type Key, and by a binary predicate Pred that induces an equivalence relation on values of type Key. Additionally, unordered_map and unordered_multimap associate an arbitrary mapped type T with the Key.

- 4 The container's object of type Pred — denoted by hash — is called the hash function of the container. The container's object of type Pred — denoted by pred — is called the key equality predicate of the container.

- 5 Two values k1 and k2 of type Key are considered equivalent if the container's key equality predicate returns true when passed those values. If k1 and k2 are equivalent, the container's hash function shall return the same value for both. [Note: Thus, when an unordered associative container is instantiated with a non-default Pred parameter it usually needs a non-default Hash parameter as well. — end note] For any two keys k1 and k2 in the same container, calling pred(k1, k2) shall always return the same value. For any key k in a container, calling hash(k) shall always return the same value.

- 6 An unordered associative container supports unique keys if it may contain at most one element for each key. Otherwise, it supports equivalent keys. unordered_set and unordered_map support unique keys. unordered_multiset and unordered_multimap support equivalent keys. In containers that support equivalent keys, elements with equivalent keys are adjacent to each other in the iteration order of the container. Thus, although the absolute order of elements in an unordered container is not specified, its elements are grouped into equivalent-key groups such that all elements of each group have equivalent keys. Mutating operations on unordered containers shall preserve the relative order of elements within each equivalent-key group unless otherwise specified.

- 7 For unordered_set and unordered_multiset the value type is the same as the key type. For unordered_map and unordered_multimap it is pair<const Key, T>.

- 8 For unordered containers where the value type is the same as the key type, both iterator and const_iterator are constant iterators. It is unspecified whether or not iterator and const_iterator are the same type. [Note: iterator and const_iterator have identical semantics in this case, and iterator is convertible to const_iterator. Users can avoid violating the one-definition rule by always using const_iterator in their function parameter lists. — end note]

- 9 The elements of an unordered associative container are organized into buckets. Keys with the same hash code appear in the same bucket. The number of buckets is automatically increased as elements are added to an unordered associative container, so that the average number of elements per bucket is kept below a bound. Rehashing invalidates iterators, changes ordering between elements, and changes which buckets elements appear in, but does not invalidate pointers or references to elements. For unordered_multiset and unordered_multimap, rehashing preserves the relative ordering of equivalent elements.

- 10 The unordered associative containers meet all the requirements of Allocator-aware containers (26.2.1), except that for unordered_map and unordered_multimap, the requirements placed on value_type in Table 83 apply instead to key_type and mapped_type. [ Note: For example, key_type and mapped_type are sometimes required to be CopyAssignable even though the associated value_type, pair<const key_type, mapped_type>, is not CopyAssignable. — end note ]

- 11 In Table 91: X denotes an unordered associative container class, a denotes a value of type X, a2 denotes a value of a type with nodes compatible to type X (Table 88), b denotes a possibly const value of type X, a_uniq denotes a value of type X when X supports unique keys, a_eq denotes a value of type X when X supports equivalent keys, i and j denote input iterators that refer to value_type, [1, ) denotes a valid range, p and q2 denote valid constant iterators to a, q and q1 denote valid dereferenceable constant iterators to a, r denotes a valid dereferenceable iterator to a, [q1, q2) denotes a valid range in a, l denotes a value of type initializer_list<value_type>, t denotes a value of type X::value_type, k denotes a value of type key_type, hf denotes a possibly const value of type hasher, eq denotes a possibly const value of type key_equal, n denotes a value of type size_type, z denotes a value of type float, and nh denotes a non-const rvalue of type X::node_type.

### Table 91 — Unordered associative container requirements (in addition to container)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| X::key_type | Key | | compile time |
| X::mapped_type (unordered_map and unordered_multimap only) | T | | compile time |
| X::value_type (unordered_set and unordered_multiset only) | Key | Requires: value_type is Erasable from X | compile time |
| X::value_type (unordered_map and unordered_multimap only) | pair<const Key, T> | Requires: value_type is Erasable from X | compile time |
| X::hasher | Hash | Hash shall be a unary function object type such that the expression hf(k) has type size_t. | compile time |
| `X::key_equal` | `Pred` | `Requires: Pred is CopyConstructible. Pred shall be a binary predicate that takes two arguments of type key. Pred is an equivalence relation.` | `compile time` |
| `X::local_iterator` | `An iterator type whose category, value type, difference type, and pointer and reference types are the same as X::iterator's.` | `A local_iterator object may be used to iterate through a single bucket, but may not be used to iterate across buckets.` | `compile time` |
| `X::const_local_iterator` | `An iterator type whose category, value type, difference type, and pointer and reference types are the same as X::const_iterator's.` | `A const_local_iterator object may be used to iterate through a single bucket, but may not be used to iterate across buckets.` | `compile time` |
| `X::node_type` | `a specialization of node_handle class template, such that the public nested types are the same types as the corresponding types in X.` | `see 26.2.4` | `compile time` |
| `X(n, hf, eq) X a(n, hf, eq);` | `X` | `Effects: Constructs an empty container with at least n buckets, using hf as the hash function and eq as the key equality predicate.` | `O(n)` |
| `X(n, hf) X a(n, hf);` | `X` | `Requires: key_equal is DefaultConstructible. Effects: Constructs an empty container with at least n buckets, using hf as the hash function and key_equal() as the key equality predicate.` | `O(n)` |
| `X(n) X a(n);` | `X` | `Requires: hasher and key_equal are DefaultConstructible. Effects: Constructs an empty container with at least n buckets, using hasher() as the hash function and key_equal() as the key equality predicate.` | `O(n)` |
