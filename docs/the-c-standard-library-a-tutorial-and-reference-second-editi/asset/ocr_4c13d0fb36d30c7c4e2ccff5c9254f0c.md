# Inserting and Removing Elements

Table 7.39 shows the operations provided for sets and multisets to insert and remove elements.

| Operation | Effect |
|---|---|
| `c.insert(val)` | Inserts a copy of `val` and returns the position of the new element and, for sets, whether it succeeded |
| `c.insert(pos, val)` | Inserts a copy of `val` and returns the position of the new element (`pos` is used as a hint pointing to where the insert should start the search) |
| `c.insert(beg, end)` | Inserts a copy of all elements of the range `[beg,end)` (returns nothing) |
| `c.insert(initlist)` | Inserts a copy of all elements in the initializer list `initlist` (returns nothing, since C++11) |
| `c.emplace(args...)` | Inserts a copy of an element initialized with `args` and returns the position of the new element and, for sets, whether it succeeded (since C++11) |
| `c.emplace_hint(pos, args...)` | Inserts a copy of an element initialized with `args` and returns the position of the new element (`pos` is used as a hint pointing to where the insert should start the search) |
| `c.erase(val)` | Removes all elements equal to `val` and returns the number of removed elements |
| `c.erase(pos)` | Removes the element at iterator position `pos` and returns the following position (returned nothing before C++11) |
| `c.erase(beg, end)` | Removes all elements of the range `[beg,end)` and returns the following position (returned nothing before C++11) |
| `c.clear()` | Removes all elements (empties the container) |

# Table 7.39. Insert and Remove Operations of Sets and Multisets

As usual when using the STL, you must ensure that the arguments are valid. Iterators must refer to valid positions, and the beginning of a range must have a position that is not behind the end.

Inserting and removing is faster if, when working with multiple elements, you use a single call for all elements rather than multiple calls.

For multisets, since C++11 it is guaranteed that `insert()`, `emplace()`, and `erase()` preserve the relative ordering of equivalent elements, and that inserted elements are placed at the end of existing equivalent values.

Note that the return types of the inserting functions `insert()` and `emplace()` differ as follows: