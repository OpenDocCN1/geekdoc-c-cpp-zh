# FIGURE 14.11 Interface for the Vector class

```
/* File: vector.h
 *
 * This interface exports the Vector template class, which provides an
 * efficient, safe, convenient replacement for the array type in C++.
 */
#ifndef _vector_h
#define _vector_h

/* Class: Vector<ValueType>
 *
 * This class stores an ordered list of values similar to an array. It
 * supports traditional array selection using square brackets, but also
 * supports inserting and deleting elements.
 */
template <typename ValueType>
class Vector {

public:
/* Constructor: Vector
 * Usage: Vector<ValueType> vec;
 *        Vector<ValueType> vec(n, value);
 * ----------------------------------------------------------
 * Initializes an empty vector.
 */
Vector();
Vector(int n, ValueType value = ValueType());

/* Destructor: ~Vector
 * Usage: (usually implicit)
 * ----------------------------------------------------------
 * Frees any heap storage allocated by this vector.
 */
~Vector();

/* Method: size
 * Usage: int nElems = vec.size();
 * ----------------------------------------------------------
 * Returns the number of elements in this vector.
 */
int size();
```