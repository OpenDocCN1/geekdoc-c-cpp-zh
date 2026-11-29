
## 7.6.2 Forward List Operations

### Create, Copy, and Destroy

The ability to create, copy, and destroy forward lists is the same as it is for every sequence container. See Table 7.27 for the forward list operations that do this. See also Section 7.12.1, page 254, for some remarks about possible initialization sources.

| Operation | Effect |
| :--- | :--- |
| `forward_list<Elem> c` | Default constructor; creates an empty forward list without any elements |
| `forward_list<Elem> c(c2)` | Copy constructor; creates a new forward list as a copy of c2 (all elements are copied) |
| `forward_list<Elem> c = c2` | Copy constructor; creates a new forward list as a copy of c2 (all elements are copied) |
| `forward_list<Elem> c(rv)` | Move constructor; creates a new forward list, taking the contents of the rvalue rv (since C++11) |
| `forward_list<Elem> c = rv` | Move constructor; creates a new forward list, taking the contents of the rvalue rv (since C++11) |
| `forward_list<Elem> c(n)` | Creates a forward list with n elements created by the default constructor |
| `forward_list<Elem> c(n, elem)` | Creates a forward list initialized with n copies of element elem |
| `forward_list<Elem> c(beg, end)` | Creates a forward list initialized with the elements of the range [beg, end) |
| `forward_list<Elem> c(initlist)` | Creates a forward list initialized with the elements of initializer list initlist (since C++11) |
| `forward_list<Elem> c = initlist` | Creates a forward list initialized with the elements of initializer list initlist (since C++11) |
| `c.~forward_list()` | Destroys all elements and frees the memory |

Table 7.27. Constructors and Destructor of Forward Lists

### Nonmodifying Operations

With one exception, forward lists provide the usual operations for size and comparisons: Forward lists provide no size() operation. The reason is that it is not possible to store the current number of elements in constant time. And to make the fact visible that size() is an expensive operation, it is not provided. If you have to compute the number of elements, you can use distance() (see Section 9.3.3, page 445):

```
#include <forward_list>
#include <iterator>
```

```
std::forward_list<int> fl;
...
std::cout << "fl_size(): " << std::distance(fl.begin(), fl.end())
<< std::endl;
```

But note that `distance()` is a call with linear complexity here.

See Table 7.28 for a complete list of the nonmodifying operations of forward lists and Section 7.1.2, page 254, for more details about the other operations.

| Operation | Effect |
| :--- | :--- |
| `c.empty()` | Returns whether the container is empty |
| `c.max_size()` | Returns the maximum number of elements possible |
| `c1 == c2` | Returns whether c1 is equal to c2 (calls == for the elements) |
| `c1 != c2` | Returns whether c1 is not equal to c2 (equivalent to !(c1 == c2)) |
| `c1 < c2` | Returns whether c1 is less than c2 |
| `c1 > c2` | Returns whether c1 is greater than c2 (equivalent to c2 < c1) |
| `c1 <= c2` | Returns whether c1 is less than or equal to c2 (equivalent to !(c2 < c1)) |
| `c1 >= c2` | Returns whether c1 is greater than or equal to c2 (equivalent to !(c1 < c2)) |

### Assignments

Forward lists also provide the usual assignment operations for sequence containers (Table 7.29). As usual, the insert operations match the constructors to provide different sources for initialization (see Section 7.1.2, page 254, for details).

| Operation | Effect |
| :--- | :--- |
| `c = c2` | Assigns all elements of c2 to c |
| `c = rv` | Move assigns all elements of the rvalue rv to c (since C++11) |
| `c = initlist` | Assigns all elements of the initializer list initlist to c (since C++11) |
| `c.assign(n, elem)` | Assigns n copies of element elem |
| `c.assign(beg, end)` | Assigns the elements of the range [beg, end) |
| `c.assign(initlist)` | Assigns all the elements of the initializer list initlist |
| `c1.swap(c2)` | Swaps the data of c1 and c2 |
| `swap(c1, c2)` | Swaps the data of c1 and c2 |

### Element Access

To access all elements of a forward list, you must use range-based for loops (see Section 3.14, page 17), specific operations, or iterators. In contrast to lists, the only element you can access directly is the first element, if any. For this reason, only front() is provided to access elements directly (Table 7.30).

| Operation | Effect |
|---|---|
| `c.front()` | Returns the first element (no check whether a first element exists) |

Table 7.30. Direct Element Access of Forward Lists

As usual, this operation does not check whether the container is empty. If the container is empty, calling front() results in undefined behavior. In addition, in multithreaded contexts, you need synchronization mechanisms to ensure that coll is not modified between the check for its size and the access to an element (see Section 18.4.3, page 984).

### Iterator Functions

To access all elements of a forward list, you must use iterators. However, because you can traverse elements only in forward order, the iterators are forward iterators, and no support for reverse iterators is provided (Table 7.31).

Thus, you can't call algorithms that require bidirectional iterators or random-access iterators. All algorithms that manipulate the order of elements a lot, especially sorting algorithms, are in this category. However, for sorting the elements, forward lists provide the special member function sort() (see Section 8.8.1, page 422).

In addition, before_begin() and cbefore_begin() are provided to yield the position of a virtual element before the first element, which is necessary to be able to modify the next element even if the next element is the first element.

| Operation | Effect |
|---|---|
| `c.begin()` | Returns a bidirectional iterator for the first element |
| `c.end()` | Returns a bidirectional iterator for the position after the last element |
| `c.cbegin()` | Returns a constant bidirectional iterator for the first element (since C++11) |
| `c.cend()` | Returns a constant bidirectional iterator for the position after the last element (since C++11) |
| `c.before_begin()` | Returns a forward iterator for the position before the first element |
| `c.cbefore_begin()` | Returns a constant forward iterator for the position before the first element |

Table 7.31. Iterator Operations of Forward Lists

Note that before_begin() and cbefore_begin() do not represent a valid position of a forward list. Therefore, dereferencing these positions results in undefined behavior. Thus, using any ordinary algorithm with before_begin() as first argument passed results in a runtime error:

```
// RUNTIME ERROR: before_begin() is only valid with _after() operations
std::copy(flist.before_begin(), flist.end(),
...);
```

Besides copying and assignments, the only valid operations for return values of before_begin() are ++, --, and !=.

### Inserting and Removing Elements

Table 7.32 shows the operations provided for forward lists to insert and remove elements. Due to the nature of lists in general and forward lists in particular, we have to discuss them in detail.

First, the usual general hints apply:

- As usual when using the STL, you must ensure that the arguments are valid. Iterators must refer to valid positions, and the beginning of a range must have a position that is not behind the end.
- Inserting and removing is faster if, when working with multiple elements, you use a single call for all elements rather than multiple calls.

Then, as for lists, forward lists provide special implementations of the remove() algorithms (see Section 17.1.1, page 575). These member functions are faster than the remove() algorithms because they manipulate only inner pointers rather than the elements. For more details, see the description of these operations for lists in Section 7.5.2, page 294.

Note that for all insert, emplace, and erase member functions provided for forward lists, you have a problem: They usually get a position of an element, where you have to insert a new element or must delete. But this requires a modification of the preceding element, because there the pointer to the next element has to get modified. For lists, you can just go back to the previous element to manipulate it, but for forward lists, you can't. For this reason, the member functions behave differently than for lists, which is reflected by the name of the member functions. All end with _after, which means that they insert a new element after the one passed (i.e., they append) or delete the element after the element passed.

In combination with before_begin() to ensure that the first element is covered, when you use these member functions, a typical access of forward lists is as follows (see Figure 7.9):

```
std::forward_list<int> flist = { 1, 2, 3 };
```

```
// insert 77, 88, and 99 at the beginning:
flist.insert_after(flist.before_begin(), // position
{ 77, 88, 99 }); // values
```

Note that calling an_after member function with end() or cend() results in undefined behavior because to append a new element at the end of a forward list, you have to pass the position of the last element (or before_begin() if none):

```
// RUNTIME ERROR: appending element after end is undefined behavior
flist.insert_after(flist.end(), 9999);
```
