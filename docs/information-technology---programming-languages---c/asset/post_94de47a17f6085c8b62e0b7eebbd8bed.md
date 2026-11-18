
## Table 101 — Optional sequence container operations (continued)

| Expression | Return type | Operational semantics | Container |
|---|---|---|---|
| a.back() | reference; const_reference for constant a | { auto tmp = a.end(); --tmp; return *tmp; } | basic_string, array, deque, list, vector |
| a.emplace_front(args) | void | Prepends an object of type T constructed with std::forward<Args>(args)... Requires: T shall be EmplaceConstructible into X from args. | deque, forward_list, list |
| a.emplace_back(args) | void | Appends an object of type T constructed with std::forward<Args>(args)... Requires: T shall be EmplaceConstructible into X from args. For vector, T shall also be MoveInsertable into X. | deque, list, vector |
| a.push_front(t) | void | Prepends a copy of t. Requires: T shall be CopyInsertable into X. | deque, forward_list, list |
| a.push_front(rv) | void | Prepends a copy of rv. Requires: T shall be MoveInsertable into X. | deque, forward_list, list |
| a.push_back(t) | void | Appends a copy of t. Requires: T shall be CopyInsertable into X. | basic_string, deque, list, vector |
| a.push_back(rv) | void | Appends a copy of rv. Requires: T shall be MoveInsertable into X. | basic_string, deque, list, vector |
| a.pop_front() | void | Destroys the first element. Requires: a.empty() shall be false. | deque, forward_list, list |
| a.pop_back() | void | Destroys the last element. Requires: a.empty() shall be false. | basic_string, deque, list, vector |
| a[n] | reference; const_reference for constant a | *(a.begin() + n) | basic_string, array, deque, vector |

## Table 101 — Optional sequence container operations (continued)

| Expression | Return type | Operational semantics | Container |
| :--- | :--- | :--- | :--- |
| a.at(n) | reference; const_reference for constant a | *(a.begin() + n) | basic_string, array, deque, vector |

17 The member function at() provides bounds-checked access to container elements. at() throws out_of_range if n >= a.size().

## 23.2.4 Associative containers [associative.reqmts]

1 Associative containers provide fast retrieval of data based on keys. The library provides four basic kinds of associative containers: set, multiset, map and multimap.

2 Each associative container is parameterized on Key and an ordering relation Compare that induces a strict weak ordering (25.4) on elements of Key. In addition, map and multimap associate an arbitrary type T with the Key. The object of type Compare is called the comparison object of a container.

3 The phrase “equivalence of keys” means the equivalence relation imposed by the comparison and not the operator== on keys. That is, two keys k1 and k2 are considered to be equivalent if for the comparison object comp, comp(k1, k2) == false && comp(k2, k1) == false. For any two keys k1 and k2 in the same container, calling comp(k1, k2) shall always returns the same value.

4 An associative container supports unique keys if it may contain at most one element for each key. Otherwise, it supports equivalent keys. The set and map classes support unique keys; the multiset and multimap classes support equivalent keys. For multiset and multimap, insert, emplace, and erase preserve the relative ordering of equivalent elements.

5 For set and multiset the value type is the same as the key type. For map and multimap it is equal to pair<const Key, T>. Keys in an associative container are immutable.

6 iterator of an associative container is of the bidirectional iterator category. For associative containers where the value type is the same as the key type, both iterator and const_iterator are constant iterators. It is unspecified whether or not iterator and const_iterator are the same type. [Note: iterator and const_iterator have identical semantics in this case, and iterator is convertible to const_iterator. Users can avoid violating the One Definition Rule by always using const_iterator in their function parameter lists. — end note]

7 The associative containers meet all the requirements of Allocator-aware containers (23.2.1), except that for map and multimap, the requirements placed on value_type in Table 96 apply instead to key_type and mapped_type. [Note: For example, in some cases key_type and mapped_type are required to be CopyAssignable even though the associated value_type, pair<const key_type, mapped_type>, is not CopyAssignable. — end note]

8 In Table 102, X denotes an associative container class, a denotes a value of X, a_uniq denotes a value of X when X supports unique keys, a_eq denotes a value of X when X supports multiple keys, u denotes an identifier, i and j satisfy input iterator requirements and refer to elements implicitly convertible to value_type, [i, j) denotes a valid range, p denotes a valid const iterator to a, q denotes a valid dereferenceable const iterator to a, [q1, q2) denotes a valid range of const iterators in a, il designates an object of type initializer_list<value_type>, t denotes a value of X::value_type, k denotes a value of X::key_type and c denotes a value of type X::key_compare. A denotes the storage allocator used by X, if any, or std::allocator<X::value_type> otherwise, and m denotes an allocator of a type convertible to A.

## Table 102 — Associative container requirements (in addition to container)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `X::key_type` | `Key` | `Requires: Key is Destructible.` | compile time |
| `mapped_type (map and multimap only)` | `T` | `Requires: T is Destructible.` | compile time |
| `X::key_compare` | `Compare` | `defaults to less<key_type>` | compile time |
| `X::value_compare` | `a binary predicate type` | `is the same as key_compare for set and multiset; is an ordering relation on pairs induced by the first component (i.e., Key) for map and multimap.` | compile time |
| `X(c) X a(c);` | | `Requires: key_compare is CopyConstructible. Effects: Constructs an empty container. Uses a copy of c as a comparison object.` | constant |
| `X() X a;` | | `Requires: key_compare is DefaultConstructible. Effects: Constructs an empty container. Uses Compare() as a comparison object` | constant |
| `X(i,j,c) X a(i,j,c);` | | `Requires: key_compare is CopyConstructible. value_type is EmplaceConstructible into X from *i. Effects: Constructs an empty container and inserts elements from the range [i, j) into it; uses c as a comparison object.` | `N log N in general (N has the value distance(i, j)); linear if [i, j) is sorted with value_comp()` |
| `X(i,j) X a(i,j);` | | `Requires: key_compare is DefaultConstructible. value_type is EmplaceConstructible into X from *i. Effects: Same as above, but uses Compare() as a comparison object` | same as above |

## Table 102 — Associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| --- | --- | --- | --- |
| `X(il);` | | Same as `X(il.begin(), il.end())`. | same as `X(il.begin(), il.end())`. |
| `a = il` | `X&` | Requires: T is CopyInsertable into X and CopyAssignable. Effects: Assigns the range `[il.begin(), il.end())` into `a`. All existing elements of `a` are either assigned to or destroyed. | `N log N` in general (where `N` has the value `il.size() + a.size()`); linear if `[il.begin(), il.end())` is sorted with `value_comp()`. |
| `a.key_comp()` | `X::key_compare` | returns the comparison object out of which `a` was constructed. | constant |
| `a.value_comp()` | `X::value_compare` | returns an object of `value_compare` constructed out of the comparison object | constant |
| `a_uniq.emplace(args)` | `pair<iterator, bool>` | Requires: T shall be EmplaceConstructible into X from args. Effects: Inserts a T object `t` constructed with `std::forward<Args>(args)`... if and only if there is no element in the container with key equivalent to the key of `t`. The bool component of the returned pair is true if and only if the insertion takes place, and the iterator component of the pair points to the element with key equivalent to the key of `t`. | logarithmic |
| `a_eq.emplace(args)` | `iterator` | Requires: T shall be EmplaceConstructible into X from args. Effects: Inserts a T object `t` constructed with `std::forward<Args>(args)`... and returns the iterator pointing to the newly inserted element. If a range containing elements equivalent to `t` exists in `a_eq`, `t` is inserted at the end of that range. | logarithmic |
