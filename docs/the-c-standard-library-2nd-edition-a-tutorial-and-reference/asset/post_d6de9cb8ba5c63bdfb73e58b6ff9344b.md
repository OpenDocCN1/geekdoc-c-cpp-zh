
```cpp
int main ( )
{
    set<int> c;
    
    c.insert(1);
    c.insert(2);
    c.insert(4);
    c.insert(5);
    c.insert(6);
    
    cout << "lower_bound(3): " << *c.lower_bound(3) << endl;
    cout << "upper_bound(3): " << *c.upper_bound(3) << endl;
    cout << "equal_range(3): " << *c.equal_range(3).first << " " 
                << *c.equal_range(3).second << endl;
    cout << endl;
    cout << "lower_bound(5): " << *c.lower_bound(5) << endl;
    cout << "upper_bound(5): " << *c.upper_bound(5) << endl;
    cout << "equal_range(5): " << *c.equal_range(5).first << " " 
                << *c.equal_range(5).second << endl;
}
```

The output of the program is as follows:

```
lower_bound(3): 4
upper_bound(3): 4
equal_range(3): 4 4

lower_bound(5): 5
upper_bound(5): 6
equal_range(5): 5 6
```

If you use a multiset instead of a set, the program has the same output.

## Assignments

As listed in Table 7.37, Sets and multisets provide only the fundamental assignment operations that all containers provide (see Section 7.1.2, page 258).

For these operations, both containers must have the same type. In particular, the type of the comparison criteria must be the same, although the comparison criteria themselves may be different. See Section 7.7.5, page 328, for an example of different sorting criteria that have the same type. If the criteria are different, they will also get assigned or swapped.

| Operation | Effect |
| :--- | :--- |
| `c = c2` | Assigns all elements of `c2` to `c` |
| `c = rv` | Move assigns all elements of the rvalue `rv` to `c` (since C++11) |
| `c = initlist` | Assigns all elements of the initializer list `initlist` to `c` (since C++11) |
| `c1.swap(c2)` | Swaps the data of `c1` and `c2` |
| `swap(c1, c2)` | Swaps the data of `c1` and `c2` |

Table 7.37. Assignment Operations of Sets and Multisets

# Iterator Functions

Sets and multisets do not provide direct element access, so you have to use range-based `for` loops (see Section 3.1.4, page 17) or iterators. Sets and multisets provide the usual member functions for iterators (Table 7.38).

| Operation | Effect |
| :--- | :--- |
| `c.begin()` | Returns a bidirectional iterator for the first element |
| `c.end()` | Returns a bidirectional iterator for the position after the last element |
| `c.cbegin()` | Returns a constant bidirectional iterator for the first element (since C++11) |
| `c.cend()` | Returns a constant bidirectional iterator for the position after the last element (since C++11) |
| `c.rbegin()` | Returns a reverse iterator for the first element of a reverse iteration |
| `c.rend()` | Returns a reverse iterator for the position after the last element of a reverse iteration |
| `c.crbegin()` | Returns a constant reverse iterator for the first element of a reverse iteration (since C++11) |
| `c.crend()` | Returns a constant reverse iterator for the position after the last element of a reverse iteration (since C++11) |

Table 7.38. Iterator Operations of Sets and Multisets

As with all associative container classes, the iterators are bidirectional iterators (see Section 9.2.4, page 437). Thus, you can’t use them in algorithms that are provided only for random-access iterators, such as algorithms for sorting or random shuffling.

More important is the constraint that, from an iterator’s point of view, all elements are considered constant. This is necessary to ensure that you can’t compromise the order of the elements by changing their values. However, as a result, you can’t call any modifying algorithm on the elements of a set or a multiset. For example, you can’t call the `remove()` algorithm, because it “removes” by overwriting “removed” elements with the following elements (see Section 6.7.2, page 221, for a detailed discussion of this problem). To remove elements in sets and multisets, you can use only member functions provided by the container.

# Inserting and Removing Elements

**Table 7.39** shows the operations provided for sets and multisets to insert and remove elements.

| Operation | Effect |
| :--- | :--- |
| `c.insert(val)` | Inserts a copy of `val` and returns the position of the new element and, for sets, whether it succeeded |
| `c.insert(pos, val)` | Inserts a copy of `val` and returns the position of the new element (`pos` is used as a hint pointing to where the insert should start the search) |
| `c.insert(beg, end)` | Inserts a copy of all elements of the range `[beg, end)` (returns nothing) |
| `c.insert(initlist)` | Inserts a copy of all elements in the initializer list `initlist` (returns nothing; since C++11) |
| `c.emplace(args, ...)` | Inserts a copy of an element initialized with `args` and returns the position of the new element and, for sets, whether it succeeded (since C++11) |
| `c.emplace_hint(pos, args, ...)` | Inserts a copy of an element initialized with `args` and returns the position of the new element (`pos` is used as a hint pointing to where the insert should start the search) |
| `c.erase(val)` | Removes all elements equal to `val` and returns the number of removed elements |
| `c.erase(pos)` | Removes the element at iterator position `pos` and returns the following position (returned nothing before C++11) |
| `c.erase(beg, end)` | Removes all elements of the range `[beg, end)` and returns the following position (returned nothing before C++11) |
| `c.clear()` | Removes all elements (empties the container) |

**Table 7.39. Insert and Remove Operations of Sets and Multisets**

As usual when using the STL, you must ensure that the arguments are valid. Iterators must refer to valid positions, and the beginning of a range must have a position that is not beyond the end.

Inserting and removing is faster if, when working with multiple elements, you use a single call for all elements rather than multiple calls.

For multisets, since C++11 it is guaranteed that `insert()`, `emplace()`, and `erase()` preserve the relative ordering of equivalent elements, and that inserted elements are placed at the end of existing equivalent values.

Note that the return types of the inserting functions `insert()` and `emplace()` differ as follows:

**Sets** provide the following interface:¹⁰

```
pair<iterator,bool>    insert (const value_type& val);
iterator             insert (const_iterator posHint,
                         const value_type& val);

template <typename... Args>
pair<iterator, bool> emplace (Args&&... args);
template <typename... Args>
iterator             emplace_hint (const_iterator posHint,
                              Args&&... args);
```

**Multisets** provide the following interface:¹⁰

```
iterator             insert (const value_type& val);
iterator             insert (const_iterator posHint,
                         const value_type& val);

template <typename... Args>
iterator             emplace (Args&&... args);
template <typename... Args>
iterator             emplace_hint (const_iterator posHint,
                              Args&&... args);
```

The difference in return types results because multisets allow duplicates, whereas sets do not. Thus, the insertion of an element might fail for a set if it already contains an element with the same value. Therefore, the return type for a set returns two values by using a pair structure (pair is discussed in **Section 5.1.1, page 60**):

- The member *second* of the *pair* structure returns whether the insertion was successful.
- The member *first* of the pair structure returns the position of the newly inserted element or the position of the still existing element.

In all other cases, the functions return the position of the new element or of the existing element if the set already contains an element with the same value.

The following example shows how to use this interface to insert a new element into a set. It tries to insert the element with value 3.3 into the set c:

```
std::set<double> c;
...
if (c.insert(3.3).second) {
  std::cout << "3.3 inserted" << std::endl;
}
else {
  std::cout << "3.3 already exists" << std::endl;
}
```

If you also want to process the new or old positions, the code gets more complicated:

> ¹⁰ Before C++11, only insert() was provided, and posHint had type iterator instead of const_iterator.
