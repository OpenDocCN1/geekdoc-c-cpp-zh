
```cpp
class Vector {
/*
   invariant:
   if 0<=n<sz, elem[n] is element n
   sz<=space;
   if sz<space there is space for (space-sz) doubles after elem[sz-1]
*/
   int sz;             // the size
   double* elem;       // pointer to the elements (or 0)
   int space;          // number of elements plus number of free slots
public:
   Vector() : sz{0}, elem{nullptr}, space{0} { }
   explicit Vector(int s) : sz{s}, elem{new double[s]}, space(s)
   {
      for (int i=0; i<sz; ++i) elem[i]=0;  // elements are initialized
   }
   Vector(initializer_list<double> lst);   // list initializer
   Vector& operator=(initializer_list<double> lst); // list assignment
   Vector(const Vector&);                  // copy constructor
   Vector& operator=(const Vector&);       // copy assignment
   Vector(Vector&&);                       // move constructor
   Vector& operator=(Vector&&);            // move assignment
   ~Vector() { delete[] elem; }            // destructor
   double& operator[] (int n) { return elem[n]; }   // access: return reference
   const double& operator[](int n) const { return elem[n]; }
   int size() const { return sz; }
   int capacity() const { return space; }
   void resize(int newsize);               // growth
   void push_back(double d);
   void reserve(int newalloc);
   double* begin() const { return elem; }  // iteration support
   double* end() const { return elem+sz; }
};
bool operator==(Vector& v1, Vector& v2);
bool operator!=(Vector& v1, Vector& v2);
```

Note how it has the essential operations (§17.5): constructor, default constructor, copy operations, move operations, and destructor. It has an operation for accessing data (subscripting: []) and for providing information about that data (size() and capacity()) and for controlling growth (resize(), push_back(), and reserve()).

## Drill

Write a class Ptr that has as a double* private member called p. Give Ptr the essential operations as described in §17.5. A constructor should take a double argument, allocate a double on the free store, assign the pointer to it to p, and copy the argument into *p. Give Ptr an operator * that allows you to read and write *p. Test Ptr.

## Review

- [1] What is the default meaning of copying for class objects?
- [2] When is the default meaning of copying of class objects appropriate? Inappropriate?
- [3] What is a copy constructor?
- [4] What is a copy assignment?
- [5] What is a move constructor?
- [6] What is a move assignment?
- [7] What is a default constructor?
- [8] What is the difference between a copy constructor and a move constructor?
- [9] What is difference between a copy constructor and a copy assignment?
- [10] What is shallow copy? What is deep copy?
- [11] How does the copy of a vector compare to its source?
- [12] What is the point of copy elision?
- [13] What are the essential operations for a class?
- [14] What is an explicit constructor?
- [15] When would you prefer a constructor not to be explicit?
- [16] How do you define traversal for a container?
- [17] What operators may be invoked implicitly for a class object?
- [18] What operators are often user-defined?
- [19] What is the rule of zero?
- [20] What is the rule of all?
- [21] Why don’t we just always define a vector with a large enough size for all eventualities?
- [22] Which vector operations can change the size of a vector after construction?
- [23] What is the difference between reserve() and resize()?
- [24] How much spare space do we allocate for a new vector?
- [25] When must we copy vector elements to a new location?
- [26] What is the value of a vector after a copy?

## Terms

| reserve() | deep copy | shallow copy | move assignment |
|---|---|---|---|
| capacity | default constructor | move construction | list initialization |
| copy assignment | essential operations | begin() | end() |
| copy constructor | explicit constructor | && | push_back() |
| resize() | size | comparison | traversal |
| rule of zero | rule of all | == and != | |

## Exercises

- [1] Define class Matrix to represent a two-dimensional matrix of doubles. A constructor should take two integer arguments specifying the number of rows and columns, e.g., Matrix(3,4) has 3 rows and 4 columns. Provide Matrix with operators = (assignment), == (equality), [ ] (subscript), and + (addition of corresponding elements). The subscript operator should take a pair of indices, e.g., m(2,3) yields the element 3 of the 2nd row. Indexing should be zero-based. Range check your indices. Reject operations on two Matrices with different dimensions. If your compiler doesn’t allow multiple arguments for [ ], use ( ) instead. Store the elements of your Matrix in a single vector. Test Matrix.

- [2] Provide << and >> for your Matrix.

- [3] Make the representation of Matrix private. What would be a more complete set of members for Matrix? For example, would you like a += operator? What would be a good set of constructors? Make a list and give a brief argument for each operation. Implement and test your more complete Matrix.

- [4] Implement a row(i) member function that returns a vector that is a copy of the ith row. Implement a column(i) member function that returns a vector that is a copy of the ith column.

## Postscript

The standard-library vector is built from lower-level memory management facilities, such as pointers and arrays, and its primary role is to help us avoid the complexities of those facilities. Whenever we design a class, we must consider the essential operations: initialization, copying, moving, and destruction. In addition, we should consider what further operations are needed for that kind of type. For most types: == and !=. For containers: list initialization and assignment, begin(), end(), and swap(). The ultimate aim of such operations is to give us a type a coherent and familiar semantics. Finally, we dramatically increase the flexibility of our Vector by adding operations that allow us to change a Vector’s size: push_back(), resize(), and reserve().

The essential operations allow us to control the lifetime of an object and to move objects between scopes. It is the foundation of reliable and efficient resource management. Other operators allow us to model concepts from application domains as types or sets of types. That’s the basis for C++’s direct support for the kind of concepts we work with, the kind of entities that get drawn on our doodlepads and whiteboards.

## Templates and Exceptions

> Success is never final.
> – Winston Churchill

This chapter completes the design and implementation of the most common and most useful STL container: vector. We show how to specify containers where the element type is a parameter and how to deal with range errors. As usual, the techniques used are generally applicable, rather than simply restricted to the implementation of vector, or even to the implementation of containers. The techniques rely on templates and exceptions, so we show how to define templates and give the basic techniques for resource management that are the keys to good use of exceptions. In this context, we discuss the general resource-management technique called “Resource Acquisition Is Initialization” (RAII), resource-management guarantees, and the standard-library resource-management pointers unique_ptr and shared_ptr.

- §18.1 Templates
- Types as template parameters; Generic programming; Concepts; Containers and inheritance; Value template parameters

- §18.2 Generalizing Vector
- Allocators

- §18.3 Range checking and exceptions
- An aside: design considerations; Module PPP_support

- §18.4 Resources and exceptions
- Potential resource-management problems; Resource acquisition is initialization; Resource-management guarantees; RAII for Vector

- §18.5 Resource-management pointers
- Return by moving unique_ptr; shared_ptr

### 18.1 Templates

Obviously, not all vectors have the same type of elements. We need vectors of doubles, temperature readings, records (of various kinds), strings, operations, GUI buttons, shapes, dates, pointers to windows, etc. The possibilities are endless. We want to freely specify the element type for our Vectors like this:

```cpp
Vector<double>
Vector<int>
Vector<Month>
Vector<Window>    // Vector of pointers to Windows
Vector<Vector<Records>>    // Vector of Vectors of Records
Vector<char>
```

To do that, we must see how to define templates. We have used templates from day one, but until now we haven't had a need to define one. The standard library provides what we have needed so far, but we mustn't believe in magic, so we must examine how the designers and implementers of the standard library provide facilities such as the vector type and the sort() function (§21.5). This is not just of theoretical interest, because – as usual – the tools and techniques used for the standard library are among the most useful for our own code. For example, in Chapter 19 to Chapter 21, we show how templates can be used to implement the standard-library containers and algorithms.

Basically, a template is a mechanism that allows a programmer to use types as parameters for a class or a function. The compiler then generates a specific class or function when we later provide specific types as arguments.

#### 18.1.1 Types as template parameters

We want to make the element type a parameter to our Vector. So we take Vector and replace double with T where T is a parameter that can be given “values” such as double, int, string, Vector<Records>, and Window. The C++ notation for introducing a type parameter T is the template<typename T> prefix, meaning “for all types T”. For example:

```cpp
template<typename T>    // for all types T (just like in math)
class Vector {
    int sz;            // the size
    T* elem;           // a pointer to the elements
    int space;         // size + free space
public:
    Vector(): sz{0}, elem{nullptr}, space{0} { }
    explicit Vector(int s): sz{s}, elem{new T[s]}, space{s}
    {
        for (int i=0; i<sz; ++i) elem[i]=0;    // elements are initialized
    }
    Vector(initializer_list<T>);    // list constructor
    Vector& operator=(initializer_list<T>);    // list assignment
```
