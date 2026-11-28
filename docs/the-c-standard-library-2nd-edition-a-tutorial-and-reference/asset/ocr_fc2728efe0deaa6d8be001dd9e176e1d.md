| Operation | Effect |
|---|---|
| `c.key_comp()` | Returns the comparison criterion |
| `c.value_comp()` | Returns the comparison criterion for values as a whole (an object that compares the key in a key/value pair) |
| `c.empty()` | Returns whether the container is empty (equivalent to `size()==0` but might be faster) |
| `c.size()` | Returns the current number of elements |
| `c.max_size()` | Returns the maximum number of elements possible |
| `c1 == c2` | Returns whether `c1` is equal to `c2` (calls `==` for the elements) |
| `c1 != c2` | Returns whether `c1` is not equal to `c2` (equivalent to `!(c1==c2)`) |
| `c1 < c2` | Returns whether `c1` is less than `c2` |
| `c1 > c2` | Returns whether `c1` is greater than `c2` (equivalent to `c2<c1`) |
| `c1 <= c2` | Returns whether `c1` is less than or equal to `c2` (equivalent to `!(c2<c1)`) |
| `c1 >= c2` | Returns whether `c1` is greater than or equal to `c2` (equivalent to `!(c1<c2)`) |

Table 7.41. Nonmodifying Operations of Maps and Multimaps

Checking whether a container is less than another container is done by a lexicographical comparison (see Section 11.5.4, page 548). To compare containers of different types (different sorting criterion), you must use the comparing algorithms of Section 11.5.4, page 542.

# Special Search Operations

As for sets and multisets, maps and multimaps provide special search member functions that perform better because of their internal tree structure (Table 7.42).

| Operation | Effect |
|---|---|
| `c.count(val)` | Returns the number of elements with key `val` |
| `c.find(val)` | Returns the position of the first element with key `val` (or `end()` if none found) |
| `c.lower_bound(val)` | Returns the first position where an element with key `val` would get inserted (the first element with a key `>= val`) |
| `c.upper_bound(val)` | Returns the last position where an element with key `val` would get inserted (the first element with a key `> val`) |
| `c.equal_range(val)` | Returns a range with all elements with a key equal to `val` (i.e., the first and last positions, where an element with key `val` would get inserted) |

Table 7.42. Special Search Operations of Maps and Multimaps

The find() member function searches for the first element that has the appropriate key and returns its iterator position. If no such element is found, find() returns end() of the container. You can't use the find() member function to search for an element that has a certain value. Instead, you have