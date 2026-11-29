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

Table 7.13. Iterator Operations of Vectors

As usual, it is up to the programmer to ensure that the container is not empty when pop_back() is called. For example:

```
std::vector<Elem> coll;    // empty!
coll.pop_back();           // RUNTIME ERROR => undefined behavior
if ( !coll.empty() ) {
    coll.pop_back();       // OK
}
```

However, note that in a multithreaded context you have to ensure that coll doesn't get modified between the check for being empty and pop_back() ( see Section 18.4.3, page 984).

+   - Elements are inserted or removed at the end.
+   - The capacity is large enough on entry.
+   - Multiple elements are inserted by a single call rather than by multiple calls.

Inserting or removing elements invalidates references, pointers, and iterators that refer to the following elements. An insertion that causes reallocation invalidates all references, iterators, and pointers. Vectors provide no operation to remove elements directly that have a certain value. You must use an algorithm to do this. For example, the following statement removes all elements that have the value val:

```
std::vector<Elem> coll;
// remove all elements with value val
coll.erase(remove(coll.begin(), coll.end(),
val);
coll.end());
```

This statement is explained in Section 6.7.1, page 218.