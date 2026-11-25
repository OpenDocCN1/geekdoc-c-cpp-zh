# Terms

| reserve() | deep copy | shallow copy | move assignment |
|---|---|---|---|
| capacity | default constructor | move construction | list initialization |
| copy assignment | essential operations | begin() | end() |
| copy constructor | explicit constructor | && | push_back() |
| resize() | size | comparison | traversal |
| rule of zero | rule of all | == and != | |

# Exercises

+   [1] Define class Matrix to represent a two-dimensional matrix of doubles. A constructor should take two integer arguments specifying the number of rows and columns, e.g., Matrix(3,4) has 3 rows and 4 columns. Provide Matrix with operators = (assignment), == (equality), [ ] (subscript), and + (addition of corresponding elements). The subscript operator should take a pair of indices, e.g., m(2,3) yields the element 3 of the 2nd row. Indexing should be zero-based. Range check your indices. Reject operations on two Matrices with different dimensions. If your compiler doesn’t allow multiple arguments for [ ], use ( ) instead. Store the elements of your Matrix in a single vector. Test Matrix.

+   [2] Provide << and >> for your Matrix.

+   [3] Make the representation of Matrix private. What would be a more complete set of members for Matrix? For example, would you like a += operator? What would be a good set of constructors? Make a list and give a brief argument for each operation. Implement and test your more complete Matrix.

+   [4] Implement a row(i) member function that returns a vector that is a copy of the ith row. Implement a column(i) member function that returns a vector that is a copy of the ith column.

# Postscript

The standard-library vector is built from lower-level memory management facilities, such as pointers and arrays, and its primary role is to help us avoid the complexities of those facilities. Whenever we design a class, we must consider the essential operations: initialization, copying, moving, and destruction. In addition, we should consider what further operations are needed for that kind of type. For most types: == and !=. For containers: list initialization and assignment, begin(), end(), and swap(). The ultimate aim of such operations is to give us a type a coherent and familiar semantics. Finally, we dramatically increase the flexibility of our Vector by adding operations that allow us to change a Vector’s size: push_back(), resize(), and reserve().

The essential operations allow us to control the lifetime of an object and to move objects between scopes. It is the foundation of reliable and efficient resource management. Other operators allow us to model concepts from application domains as types or sets of types. That’s the basis for C++’s direct support for the kind of concepts we work with, the kind of entities that get drawn on our doodlepads and whiteboards.