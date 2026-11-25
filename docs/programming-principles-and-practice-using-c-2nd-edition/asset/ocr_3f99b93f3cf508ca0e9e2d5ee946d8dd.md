# A.5.5 Logical expressions

C++ provides logical operators for integer types:

### Bitwise logical operations

| x&y | bitwise and of x and y |
|---|---|
| x|y | bitwise or of x and y |
| x^y | bitwise exclusive or of x and y |

### Logical operations

| x&&y | logical and; returns true or false; evaluate y only if x is true |
|---|---|
| x||y | logical or; returns true or false; evaluate y only if x is false |

The bitwise operators do their operation on each bit of their operands, whereas the logical operators (&& and ||) treat a 0 as the value false and anything else as the value true. The definitions of the operations are:

| & | 0 | 1 | | | | 0 | 1 | | ^ | 0 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | | 0 | 0 | 1 | | 0 | 0 | 1 |
| 1 | 0 | 1 | | 1 | 1 | 1 | | 1 | 1 | 0 |

# A.5.6 new and delete

Memory on the free store (dynamic store, heap) is allocated using new and deallocated ("freed") using delete (for individual objects) or delete[] (for an array). If memory is exhausted, new throws a bad_alloc exception. A successful new operation allocates at least 1 byte and returns a pointer to the allocated object. The type of object allocated is specified after new. For example:

```
int* p1 = new int; // allocate an uninitialized int
int* p2 = new int(7); // allocate an int initialized to 7
int* p3 = new int[100]; // allocate 100 uninitialized ints
// ...
delete p1; // deallocate individual object
delete p2;
delete[] p3; // deallocate array
```