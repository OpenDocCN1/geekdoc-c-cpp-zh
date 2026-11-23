

## 图 A-19 queue.h 接口（第 3 页，共 3 页）

```
/* Method: peek
 * Usage: ValueType first = queue_peek();
 *
 * Returns the first value in the queue, without removing it. For
 * compatibility with the STL classes, this method is also exported under
 * the name front, in which case it returns the value by reference.
 */
ValueType peek() const;

/* Method: front
 * Usage: ValueType first = queue.front();
 *
 * Returns the first value in the queue by reference.
 */
ValueType & front();

/* Method: back
 * Usage: ValueType last = queue.back();
 *
 * Returns the last value in the queue by reference.
 */
ValueType & back();

#include "private/queuepriv.h"
};

#include "private/queueimpl.cpp"
#endif
```

## 图 A-20 random.h 接口（第 1 页，共 1 页）

```
/*
 * File: random.h
 *
 * This interface exports functions for generating pseudorandom numbers.
 */

#ifndef _random_h
#define _random_h

/*
 * Function: randomInteger
 * Usage: int n = randomInteger(low, high);
 * --------------------------------------------------
 * Returns a random integer in the range low to high, inclusive.
 */

int randomInteger(int low, int high);

/*
 * Function: randomReal
 * Usage: double d = randomReal(low, high);
 * --------------------------------------------------
 * Returns a random real number in the half-open interval [low .. high). A
 * half-open interval includes the first endpoint but not the second, which
 * means that the result is always greater than or equal to low but
 * strictly less than high.
 */

double randomReal(double low, double high);

/*
 * Function: randomChance
 * Usage: if (randomChance(p)) . . .
 * --------------------------------------------------
 * Returns true with the probability indicated by p. The argument p must
 * be a floating-point number between 0 (never) and 1 (always). For
 * example, calling randomChance(.30) returns true 30 percent of the time.
 */

bool randomChance(double p);

/*
 * Function: setRandomSeed
 * Usage: setRandomSeed(seed);
 * --------------------------------------------------
 * Sets the internal random number seed to the specified value. You can
 * use this function to set a specific starting point for the pseudorandom
 * sequence or to ensure that program behavior is repeatable during the
 * debugging phase.
 */

void setRandomSeed(int seed);

#endif
```

## 图 A-21 set.h 接口（第 1 页，共 6 页）

```
/*
 * File: set.h
 *
 * This interface exports the Set class, a collection for efficiently
 * storing a set of distinct elements.
 */

#ifndef _set_h
#define _set_h

#include <iostream>
#include "cmpfn.h"
#include "error.h"
#include "foreach.h"
#include "map.h"
#include "vector.h"

/* Class: Set<ValueType>
 * -----------
 * This template class stores a collection of distinct elements.
 */

template <typename ValueType>
class Set {

public:

/* Constructor: Set
 * Usage: Set<ValueType> set;
 *        Set<ValueType> set(cmpFn);
 * ------------------------------
 * Initializes a set of the specified element type, which is either empty
 * or initialized to match the elements of the C++ array passed as the
 * initializer parameter. The optional cmpFn argument specifies a
 * comparison function, which is called to compare data values. This
 * argument is typically omitted, in which case the implementation uses the
 * operatorCmp function from cmpfn.h, which applies the built-in operators
 * < and == to determine the ordering.
 */

explicit Set(int (*cmpFn)(ValueType, ValueType) = operatorCmp);
```

## 图 A-21 set.h 接口（第 2 页，共 6 页）

```
/* Destructor: ~Set
 * Usage: (usually implicit)
 *
 * Frees any heap storage associated with this set.
 */
~Set();
```

```
/* Method: size
 * Usage: count = set.size();
 *
 * Returns the number of elements in this set.
 */
int size() const;
```

```
/* Method: isEmpty
 * Usage: if (set.isEmpty()) . . .
 *
 * Returns true if this set contains no elements.
 */
bool isEmpty() const;
```

```
/* Method: add
 * Usage: set.add(value);
 *
 * Adds an element to this set, if it was not already there. For
 * compatibility with the STL set class, this method is also exported as
 * insert.
 */
void add(const ValueType & value);
void insert(const ValueType & value);
```

```
/* Method: remove
 * Usage: set.remove(value);
 *
 * Removes an element from this set. If the value was not contained in the
 * set, no error is generated and the set remains unchanged.
 */
void remove(const ValueType & value);
```

## 图 A-21 set.h 接口（第 3 页，共 6 页）

```
/*
* Method: contains
* Usage: if (set.contains(value)) . . .
* Returns true if the specified value is in this set.
*/
bool contains(const ValueType & value) const;
```

```
/*
* Method: isSubsetOf
* Usage: if (set.isSubsetOf(set2)) . . .
* Implements the subset relation on sets. It returns true if every
* element of this set is contained in set2.
*/
bool isSubsetOf(const Set & set2) const;
```

```
/*
* Method: clear
* Usage: set.clear();
* Removes all elements from this set.
*/
void clear();
```

```
/*
* Operator: ==
* Usage: set1 == set2
* Returns true if set1 and set2 contain the same elements.
*/
bool operator==(const Set & set2) const;
```

```
/*
* Operator: !=
* Usage: set1 != set2
* Returns true if set1 and set2 are different.
*/
bool operator!=(const Set & set2) const;
```

## 图 A-21 set.h 接口（第 4 页，共 6 页）

```
/* Operator: +
 * Usage: set1 + set2
 *        set1 + element
 *
 * Returns the union of sets set1 and set2, which is the set of elements
 * that appear in at least one of the two sets. The right hand set can be
 * replaced by an element of the value type, in which case the operator
 * returns a new set formed by adding that element.
 */
Set operator+(const Set & set2) const;
Set operator+(const ValueType & element) const;
```

```
/* Operator: *
 * Usage: set1 * set2
 *
 * Returns the intersection of sets set1 and set2, which is the set of all
 * elements that appear in both.
 */
Set operator*(const Set & set2) const;
```

```
/* Operator: -
 * Usage: set1 - set2
 *        set1 - element
 *
 * Returns the difference of sets set1 and set2, which is all of the
 * elements that appear in set1 but not set2. The right hand set can be
 * replaced by an element of the value type, in which case the operator
 * returns a new set formed by removing that element.
 */
Set operator-(const Set & set2) const;
Set operator-(const ValueType & element) const;
```

```
/* Operator: +=
 * Usage: set1 += set2;
 *        set1 += value;
 *
 * Adds all of the elements from set2 (or the single specified value) to
 * set1. As a convenience, the Set package also overloads the comma
 * operator so that it is possible to initialize a set like this:
 *
 * Set<int> digits;
 * digits += 0, 1, 2, 3, 4, 5, 6, 7, 8, 9;
 */
Set & operator+=(const Set & set2);
Set & operator+=(const ValueType & value);
```

## 图 A-21 set.h 接口（第 5 页，共 6 页）

```
/*
 * Operator: *=
 * Usage: set1 *= set2;
 *
 * Removes any elements from set1 that are not present in set2.
 */
Set & operator*=(const Set & set2);

/*
 * Operator: -=
 * Usage: set1 -= set2;
 *        set1 -= value;
 *
 * Removes the elements from set2 (or the single specified value) from
 * set1.  As a convenience, the Set package also overloads the comma
 * operator so that it is possible to remove multiple elements from a set
 * like this:
 *
 * digits -= 0, 2, 4, 6, 8;
 *
 * which removes the values 0, 2, 4, 6, and 8 from the set digits.
 */
Set & operator-=(const Set & set2);
Set & operator-=(const ValueType & value);

/*
 * Macro: foreach
 * Usage: foreach (ValueType value in set) . . .
 *
 * Iterates over the elements of the set.  The values are returned in
 * ascending order, as defined by the comparison function.
 */
/* The foreach macro is defined in foreach.h */

/*
 * Method: first
 * Usage: ValueType value = set.first();
 *
 * Returns the first value in the set in the order established by the
 * foreach macro.  If the set is empty, first generates an error.
 */
ValueType first() const;

#include "private/setpriv.h"
};

