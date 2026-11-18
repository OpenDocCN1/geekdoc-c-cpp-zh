
## Table 91 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `X()`<br>`X a;` | `X` | `Requires: hasher and key_equal are DefaultConstructible.<br>Effects: Constructs an empty container with an unspecified number of buckets, using hasher() as the hash function and key_equal() as the key equality predicate.` | `constant` |
| `X(i, j, n, hf, eq)`<br>`X a(i, j, n, hf, eq);` | `X` | `Requires: value_type is EmplaceConstructible into X from *i.<br>Effects: Constructs an empty container with at least n buckets, using hf as the hash function and eq as the key equality predicate, and inserts elements from [i, j) into it.` | `Average case O(N) (N is distance(i, j)), worst case O(N^2)` |
| `X(i, j, n, hf)`<br>`X a(i, j, n, hf);` | `X` | `Requires: key_equal is DefaultConstructible.<br>value_type is EmplaceConstructible into X from *i.<br>Effects: Constructs an empty container with at least n buckets, using hf as the hash function and key_equal() as the key equality predicate, and inserts elements from [i, j) into it.` | `Average case O(N) (N is distance(i, j)), worst case O(N^2)` |
| `X(i, j, n)`<br>`X a(i, j, n);` | `X` | `Requires: hasher and key_equal are DefaultConstructible.<br>value_type is EmplaceConstructible into X from *i.<br>Effects: Constructs an empty container with at least n buckets, using hasher() as the hash function and key_equal() as the key equality predicate, and inserts elements from [i, j) into it.` | `Average case O(N) (N is distance(i, j)), worst case O(N^2)` |

## Table 91 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| X(i, j)<br>X a(i, j); | X | Requires: hasher and key_equal are DefaultConstructible. value_type is EmplaceConstructible into X from *i. Effects: Constructs an empty container with an unspecified number of buckets, using hasher() as the hash function and key_equal() as the key equality predicate, and inserts elements from [i, j) into it. | Average case O(N) (N is distance(i, j)), worst case O(N^2) |
| X(il) | X | Same as X(il.begin(), il.end()). | Same as X(il.begin(), il.end()). |
| X(il, n) | X | Same as X(il.begin(), il.end(), n). | Same as X(il.begin(), il.end(), n). |
| X(il, n, hf) | X | Same as X(il.begin(), il.end(), n, hf). | Same as X(il.begin(), il.end(), n, hf). |
| X(il, n, hf, eq) | X | Same as X(il.begin(), il.end(), n, hf, eq). | Same as X(il.begin(), il.end(), n, hf, eq). |
| X(b)<br>X a(b); | X | Copy constructor. In addition to the requirements of Table 83, copies the hash function, predicate, and maximum load factor. | Average case linear in b.size(), worst case quadratic. |
| a = b | X& | Copy assignment operator. In addition to the requirements of Table 83, copies the hash function, predicate, and maximum load factor. | Average case linear in b.size(), worst case quadratic. |
| a = il | X& | Requires: value_type is CopyInsertable into X and CopyAssignable. Effects: Assigns the range [il.begin(), il.end()) into a. All existing elements of a are either assigned to or destroyed. | Same as a = X(il). |
| b.hash_function() | hasher | Returns b's hash function. | constant |

## Table 91 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `b.key_eq()` | `key_equal` | Returns b's key equality predicate. | constant |
| `a_uniq.emplace(args)` | `pair<iterator, bool>` | Requires: value_type shall be EmplaceConstructible into X from args. Effects: Inserts a value_type object t constructed with std::forward<Args>(args)... and only if there is no element in the container with key equivalent to the key of t. The bool component of the returned pair is true if and only if the insertion takes place, and the iterator component of the pair points to the element with key equivalent to the key of t. | Average case O(1), worst case O(a_uniq.size()). |
| `a_eq.emplace(args)` | `iterator` | Requires: value_type shall be EmplaceConstructible into X from args. Effects: Inserts a value_type object t constructed with std::forward<Args>(args)... and returns the iterator pointing to the newly inserted element. | Average case O(1), worst case O(a_eq.size()). |
| `a.emplace_hint(p, args)` | `iterator` | Requires: value_type shall be EmplaceConstructible into X from args. Effects: Equivalent to a.emplace(std::forward<Args>(args)...). Return value is an iterator pointing to the element with key equivalent to the newly inserted element. The const_iterator p is a hint pointing to where the search should start. Implementations are permitted to ignore the hint. | Average case O(1), worst case O(a.size()). |

## Table 91 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `a_uniq.insert(t)` | `pair<iterator, bool>` | Requires: If t is a non-const rvalue expression, value_type shall be MoveInsertable into X; otherwise, value_type shall be CopyInsertable into X. Effects: Inserts t if and only if there is no element in the container with key equivalent to the key of t. The bool component of the returned pair indicates whether the insertion takes place, and the iterator component points to the element with key equivalent to the key of t. | Average case O(1), worst case O(a_uniq.size()) |
| `a_eq.insert(t)` | iterator | Requires: If t is a non-const rvalue expression, value_type shall be MoveInsertable into X; otherwise, value_type shall be CopyInsertable into X. Effects: Inserts t, and returns an iterator pointing to the newly inserted element. | Average case O(1), worst case O(a_eq.size()) |
| `a.insert(p, t)` | iterator | Requires: If t is a non-const rvalue expression, value_type shall be MoveInsertable into X; otherwise, value_type shall be CopyInsertable into X. Effects: Equivalent to a.insert(t). Return value is an iterator pointing to the element with the key equivalent to that of t. The iterator p is a hint pointing to where the search should start. Implementations are permitted to ignore the hint. | Average case O(1), worst case O(a.size()) |
| `a.insert(i, j)` | void | Requires: value_type shall be EmplaceConstructible into X from *i. Requires: i and j are not iterators in a. Equivalent to a.insert(t) for each element in [i,j). | Average case O(N), where N is distance(i, j). Worst case O(N * (a.size() + 1)) |

## Table 91 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `a.insert(il)` | `void` | Same as `a.insert(il.begin(), il.end())`. | Same as `a.insert( il.begin(), il.end())`. |
| `a_uniq.insert(nh)` | `insert_return_type` | Requires: nh is empty or `a_uniq.get_allocator() == nh.get_allocator()`. Effects: If nh is empty, has no effect. Otherwise, inserts the element owned by nh if and only if there is no element in the container with a key equivalent to `nh.key()`. Postconditions: If nh is empty, inserted is false, position is `end()`, and node is empty. Otherwise if the insertion took place, inserted is true, position points to the inserted element, and node is empty; if the insertion failed, inserted is false, node has the previous value of nh, and position points to an element with a key equivalent to `nh.key()`. | Average case O(1), worst case O(`a_uniq.size()`). |
| `a_eq.insert(nh)` | `iterator` | Requires: nh is empty or `a_eq.get_allocator() == nh.get_allocator()`. Effects: If nh is empty, has no effect and returns `a_eq.end()`. Otherwise, inserts the element owned by nh and returns an iterator pointing to the newly inserted element. Postconditions: nh is empty. | Average case O(1), worst case O(`a_eq.size()`). |
