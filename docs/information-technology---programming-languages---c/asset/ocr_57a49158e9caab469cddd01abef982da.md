# Table 102 — Associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `a.clear()` | `void` | `a.erase(a.begin(), a.end())` | linear in `a.size()`. |
| `a.find(k)` | `iterator; const_iterator` for constant `a.` | post: `a.empty()` returns true returns an iterator pointing to an element with the key equivalent to `k`, or `a.end()` if such an element is not found | logarithmic |
| `a.count(k)` | `size_type` | returns the number of elements with key equivalent to `k` | `log(a.size()) + a.count(k)` |
| `a.lower_bound(k)` | `iterator; const_iterator` for constant `a.` | returns an iterator pointing to the first element with key not less than `k`, or `a.end()` if such an element is not found. | logarithmic |
| `a.upper_bound(k)` | `iterator; const_iterator` for constant `a.` | returns an iterator pointing to the first element with key greater than `k`, or `a.end()` if such an element is not found. | logarithmic |
| `a.equal_range(k)` | `pair<iterator, iterator>; pair<const_iterator, const_iterator>` for constant `a.` | equivalent to `make_pair(a.lower_bound(k), a.upper_bound(k))`. | logarithmic |

9 The `insert` and `emplace` members shall not affect the validity of iterators and references to the container, and the erase members shall invalidate only iterators and references to the erased elements.

10 The fundamental property of iterators of associative containers is that they iterate through the containers in the non-descending order of keys where non-descending is defined by the comparison that was used to construct them. For any two dereferenceable iterators `i` and `j` such that distance from `i` to `j` is positive, `value_comp(*j, *i) == false`

11 For associative containers with unique keys the stronger condition holds, `value_comp(*i, *j) != false.`

12 When an associative container is constructed by passing a comparison object the container shall not store a pointer or reference to the passed object, even if that object is passed by reference. When an associative container is copied, either through a copy constructor or an assignment operator, the target container shall then use the comparison object from the container being copied, as if that comparison object had been passed to the target container in its constructor.

# 23.2.4.1 Exception safety guarantees

1 For associative containers, no `clear()` function throws an exception. `erase(k)` does not throw an exception unless that exception is thrown by the container’s `Compare` object (if any).