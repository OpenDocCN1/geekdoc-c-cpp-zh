

exception (see Section 4.3, page 41). All other functions do *not* check. A range error results in undefined behavior. Calling operator [], front(), and back() for an empty container always results in undefined behavior:

```
std::vector<Elem> coll;        // empty!
coll[5] = elem;                // RUNTIME ERROR => undefined behavior
std::cout << coll.front();     // RUNTIME ERROR => undefined behavior
```

So, you must ensure that the index for operator [] is valid and that the container is not empty when either front() or back() is called:

```
std::vector<Elem> coll;        // empty!
if (coll.size() > 5) {
    coll[5] = elem;            // OK
}
if (!coll.empty()) {
    cout << coll.front();      // OK
}
coll.at(5) = elem;             // throws out_of_range exception
```

Note that this code is OK only in single-threaded environments. In multithreaded contexts, you need synchronization mechanisms to ensure that coll is not modified between the check for its size and the access to the element (see Section 18.4.3, page 984, for details).

## 迭代器函数

Vectors provide the usual operations to get iterators (Table 7.13). Vector iterators are random-access iterators (see Section 9.2, page 433, for a discussion of iterator categories). Thus, in principle you could use all algorithms of the STL.

The exact type of these iterators is implementation defined. For vectors, however, the iterators returned by begin(), cbegin(), end(), and cend() are often ordinary pointers, which is fine because vectors usually use a C-style array for the elements and ordinary pointers provide the interface of random-access iterators. However, you can't count on the fact that the iterators are ordinary pointers. For example, if a safe version of the STL that checks range errors and other potential problems is used, the iterator type is usually an auxiliary class. See Section 9.2.6, page 440, for a nasty difference between iterators implemented as pointers and iterators implemented as classes.

Iterators remain valid until an element with a smaller index gets inserted or removed or until reallocation occurs and capacity changes (see Section 7.3.1, page 270).

## 插入和删除元素

Table 7.14 shows the operations provided for vectors to insert or to remove elements. As usual when using the STL, you must ensure that the arguments are valid. Iterators must refer to valid positions, and the beginning of a range must have a position that is not behind the end.

| Operation | Effect |
| :--- | :--- |
| c.begin() | Returns a random-access iterator for the first element |
| c.end() | Returns a random-access iterator for the position after the last element |
| c.cbegin() | Returns a constant random-access iterator for the first element (since C++11) |
| c.cend() | Returns a constant random-access iterator for the position after the last element (since C++11) |
| c.rbegin() | Returns a reverse iterator for the first element of a reverse iteration |
| c.rend() | Returns a reverse iterator for the position after the last element of a reverse iteration |
| c.crbegin() | Returns a constant reverse iterator for the first element of a reverse iteration (since C++11) |
| c.crend() | Returns a constant reverse iterator for the position after the last element of a reverse iteration (since C++11) |

### 表 7.13. 向量的迭代器操作

As usual, it is up to the programmer to ensure that the container is not empty when pop_back() is called. For example:

```
std::vector<Elem> coll; // empty!
coll.pop_back(); // RUNTIME ERROR => undefined behavior
if (!coll.empty()) {
    coll.pop_back(); // OK
}
```

However, note that in a multithreaded context you have to ensure that coll doesn't get modified between the check for being empty and pop_back() (see Section 18.4.3, page 984).

Regarding performance, you should consider inserting and removing happens faster when

- Elements are inserted or removed at the end.
- The capacity is large enough on entry.
- Multiple elements are inserted by a single call rather than by multiple calls.

Inserting or removing elements invalidates references, pointers, and iterators that refer to the following elements. An insertion that causes reallocation invalidates all references, iterators, and pointers.

Vectors provide no operation to remove elements directly that have a certain value. You must use an algorithm to do this. For example, the following statement removes all elements that have the value val:

```
std::vector<Elem> coll;
...
// remove all elements with value val
coll.erase(remove(coll.begin(), coll.end(),
                  val),
           coll.end());
```

This statement is explained in Section 6.7.1, page 218.

| Operation | Effect |
| :--- | :--- |
| c.push_back(elem) | Appends a copy of elem at the end |
| c.pop_back() | Removes the last element (does not return it) |
| c.insert(pos, elem) | Inserts a copy of elem before iterator position pos and returns the position of the new element |
| c.insert(pos, n, elem) | Inserts n copies of elem before iterator position pos and returns the position of the first new element (or pos if there is no new element) |
| c.insert(pos, beg, end) | Inserts a copy of all elements of the range [beg,end) before iterator position pos and returns the position of the first new element (or pos if there is no new element) |
| c.insert(pos, initlist) | Inserts a copy of all elements of the initializer list initlist before iterator position pos and returns the position of the first new element (or pos if there is no new element; since C++11) |
| c.emplace(pos, args...) | Inserts a copy of an element initialized with args before iterator position pos and returns the position of the new element (since C++11) |
| c.emplace_back(args...) | Appends a copy of an element initialized with args at the end (returns nothing; since C++11) |
| c.erase(pos) | Removes the element at iterator position pos and returns the position of the next element |
| c.erase(beg, end) | Removes all elements of the range [beg,end) and returns the position of the next element |
| c.resize(num) | Changes the number of elements to num (if size() grows new elements are created by their default constructor) |
| c.resize(num, elem) | Changes the number of elements to num (if size() grows new elements are copies of elem) |
| c.clear() | Removes all elements (empties the container) |

### 表 7.14. 向量的插入和删除操作

To remove only the first element that has a certain value, you must use the following statements:

```
std::vector<Elem> coll;
...
// remove first element with value val
std::vector<Elem>::iterator pos;
pos = find(coll.begin(), coll.end(),
           val);
if (pos != coll.end()) {
    coll.erase(pos);
}
```

## 7.3.3 将向量用作 C 风格数组

As for class array<>, the C++ standard library guarantees that the elements of a vector are in contiguous memory. Thus, you can expect that for any valid index i in vector v, the following yields true:

```
&v[i] == &v[0] + i
```

This guarantee has some important consequences. It simply means that you can use a vector in all cases in which you could use a dynamic array. For example, you can use a vector to hold data of ordinary C-strings of type char* or const char*:

```
std::vector<char> v; // create vector as dynamic array of chars
```

```
v.resize(41); // make room for 41 characters (including '\0')
```

```
strcpy(v.data(), "hello, world"); // copy a C-string into the vector
```

```
printf("%s\n", &v[0]); // print contents of the vector as C-string
```

Note, however, that since C++11, you don't have to use the expression &a[0] to get direct access to the elements in the vector, because the member function data() is provided for this purpose:

```
std::vector<char> v; // create static array of 41 chars
```

```
strcpy(v.data(), "hello, world"); // copy a C-string into the array
```

```
printf("%s\n", v.data()); // print contents of the array as C-string
```

Of course, you have to be careful when you use a vector in this way (just as you always have to be careful when using ordinary C-style arrays and pointers). For example, you have to ensure that the size of the vector is big enough to copy some data into it and that you have an '\0' element at the end if you use the contents as a C-string. However, this example shows that whenever you need an array of type T for any reason, such as for an existing C library, you can use a vector<T> and pass the address of the first element.

Note that you must not pass an iterator as the address of the first element. Iterators of vectors have an implementation-specific type, which may be totally different from an ordinary pointer:

```
printf("%s\n", v.begin()); // ERROR (might work, but not portable)
```

```
printf("%s\n", v.data()); // OK (since C++11)
```

```
printf("%s\n", &v[0]); // OK, but data() is better
```

## 7.3.4 异常处理

Vectors provide only minimal support for logical error checking. The only member function for which the standard requires that it may throw an exception is at(), which is the safe version of the subscript operator (see Section 7.3.2, page 274). In addition, the standard requires that only the usual standard exceptions may occur, such as bad_alloc for a lack of memory or exceptions of user-defined operations.

If functions called by a vector (functions for the element type or functions that are user-supplied) throw exceptions, the C++ standard library provides the following guarantees:

