| Operation | Effect |
| :--- | :--- |
| c = c2 | Assigns all elements of c2 to c |
| c = rv | Move assigns all elements of the rvalue rv to c (since C++11) |
| c = ilist | Assigns all elements of the initializer list ilist to c (since C++11) |
| c.assign(n, elem) | Assigns n copies of element elem |
| c.assign(beg, end) | Assigns the elements of the range [beg,end) |
| c.assign(initlist) | Assigns all the elements of the initializer list initlist |
| c1.swap(c2) | Swaps the data of c1 and c2 |
| swap(c1, c2) | Swaps the data of c1 and c2 |

# Table 7.21. Assignment Operations of Lists

| Operation | Effect |
| :--- | :--- |
| c.front() | Returns the first element (no check whether a first element exists) |
| c.back() | Returns the last element (no check whether a last element exists) |

# Table 7.22. Direct Element Access of Lists

As usual, these operations do _not_ check whether the container is empty. If the container is empty, calling these operations results in undefined behavior. Thus, the caller must ensure that the container contains at least one element. For example:

```
std::list<Elem> coll; // empty!
std::cout << coll.front(); // RUNTIME ERROR => undefined behavior
if (!coll.empty()) {
 std::cout << coll.back(); // OK
}
```

Note that this code is OK only in single-threaded environments. In multithreaded contexts, you need synchronization mechanisms to ensure that coll is not modified between the check for its size and the access to the element (see Section 18.4.3, page 984, for details).

# Iterator Functions

To access all elements of a list, you must use iterators. Lists provide the usual iterator functions (Table 7.23). However, because a list has no random access, these iterators are only bidirectional. Thus, you can't call algorithms that require random-access iterators. All algorithms that manipulate the order of elements a lot, especially sorting algorithms, are in this category. However, for sorting the elements, lists provide the special member function sort() (see Section 8.8.1, page 422).