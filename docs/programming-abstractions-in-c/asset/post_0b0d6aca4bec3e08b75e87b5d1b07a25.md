
The decision of the C++ designers not to include hash maps in the Standard Template Library makes a certain amount of sense. The performance advantage of hashing is not that large in practice; moreover, having a single map abstraction reduces the conceptual complexity of the libraries. As a student of computer science, however, it is essential for you to learn about hashing as you study algorithms and data structures. For one thing, it is extremely important in practice, and there are many languages for which the library designers made the opposite decision by including hashing as the only option. For another, hashing surely ranks as one of the most elegant algorithmic discoveries from the early history of the computing field, even though no one is sure who actually came up with the idea.

## Designing the data structure

The first step toward implementing a hash table is to design the data structure. As the preceding section suggests, each hash code serves as an index into an array of linked lists. Each list is traditionally called a bucket. Whenever you call put or get, you select the appropriate bucket by applying the hash function to the key. That function gives you an integer, which is likely to be larger than the number of buckets you have in your hash table. You can, however, convert an arbitrarily large nonnegative hash code into a bucket number by dividing the hash code by the number of buckets and taking the remainder. Thus, if the number of buckets is stored in the variable nBuckets and the function hashCode computes the hash code for a given key, you can use the following line to compute the bucket number:

```
int bucket = hashCode(key) % nBuckets;
```

A bucket number represents an index into an array, each of whose elements is a pointer to the first cell in a list of key/value pairs. Colloquially, computer scientists say that a key hashes to a bucket if the hash function applied to the key returns that bucket number. Thus, the common property that links all the keys in a single linked list is that they all hash to the same bucket. Having two or more different keys hash to the same bucket is called collision.

To help you visualize the representation of a hash table, Figure 15-6 shows how the abbreviations for the 50 states fit into a table with 13 buckets. The abbreviations AK, KS, ME, RI, and VT all hash to bucket #0; AL, MS, NY, OR, SC, and WA all hash to bucket #1; and so on. By distributing the keys among the buckets, the get and put functions have a much shorter list to search.

The private section of the HashMap class must contain the instance variables and type definitions necessary to represent the data structure depicted in Figure 15-6. The private section of the object contains three instance variables: a dynamic array containing linked lists of the individual entries (buckets), the size of that array (nBuckets), and the number of entries in the hash table (count).

**FIGURE 15-6 Hash table containing the state abbreviations**

buckets
nBuckets = 13
count = 50
0
1
2
3
4
5
6
7
8
9
10
11
12

| Row | Items |
|---|---|
| 1 | VT Vermont, RI Rhode Island, ME Maine, KS Kansas, AK Alaska |
| 2 | WA Washington, SC South Carolina, OR Oregon, NY New York, MS Mississippi, AL Alabama |
| 3 | SD South Dakota, NM New Mexico, MT Montana, LA Louisiana, DE Delaware, AZ Arizona |
| 4 | TX Texas |
| 5 | PA Pennsylvania, OH Ohio, MI Michigan, CA California |
| 6 | NC North Carolina, IL Illinois, CO Colorado |
| 7 | UT Utah, TN Tennessee, ND North Dakota, KY Kentucky, GA Georgia |
| 8 | VA Virginia, OK Oklahoma, NE Nebraska, IN Indiana, IA Iowa, AR Arkansas |
| 9 | HI Hawaii |
| 10 | WV West Virginia, WI Wisconsin, MN Minnesota, MA Massachusetts |
| 11 | NH New Hampshire, MO Missouri, ID Idaho, FL Florida, CT Connecticut |
| 12 | NV Nevada |
| 13 | WY Wyoming, NJ New Jersey, MD Maryland |

Each of the elements in the `buckets` array is a linked list of the key/value pairs that hash to that bucket. The cells in the chain are similar to those you have seen in the earlier linked list examples except for the fact that each cell contains both a key and a value. The definition for the `Cell` structure for this list therefore looks like this:

```
struct Cell {
  KeyType key;
  ValueType value;
  Cell *link;
};
```

The definition of this structure and the declarations of the instance variables appear in the `hashmappriv.h` file shown in Figure 15-7.

If you look at the declaration of the instance variable `buckets` in Figure 15-7, the syntax may initially seem confusing. Up to now, the dynamic arrays you've created for the other collection classes have been declared as pointers to the base type. Here, the declaration reads

```
Cell **buckets;
```

As in the earlier examples, `buckets` is a dynamic array and is therefore represented in C++ as a pointer to the initial element in the array. Each element, moreover, is a pointer to the first cell in the linked-list chain of key/value pairs. The `buckets` variable is therefore a pointer to a pointer to a cell, which accounts for the double star.

In addition to the definition of the `Cell` structure and the instance variables, the `hashmappriv.h` file defines a private method called `findCell` that searches for a key in a linked-list chain. This method is used in the `get`, `put`, and `containsKey` methods to avoid duplicating the common code. The code for `findCell` fits the standard pattern for looping through the cells of a linked list. The only unusual thing about `findCell` is that the implementation appears in the `hashmappriv.h` file. Up to now, this book has imposed a rigid separation of prototypes and implementations between the `.h` and the `.cpp` files. For template classes, that separation is less important because the compiler needs access to the complete implementation in any case. The typical client won't look at either the `hashmappriv.h` or the `hashmapimpl.cpp` file, and it therefore doesn't enhance the principle of information hiding to enforce that separation.

Particularly given the fact that the code to process the linked list is already provided in the `findCell` method, the implementation of the `HashMap` class is straightforward. The code appears in the `hashmapimpl.cpp` file in Figure 15-8.

**FIGURE 15-7 Contents of the hashmappriv.h file**

```c
/* File: hashmappriv.h
 *
 * This file contains the private section of the hashmap.h interface.
 */

/* Notes on the representation
 *
 * The HashMap class is represented using a hash table that keeps the
 * key/value pairs in an array of buckets, where each bucket is a
 * linked list of elements that share the same hash code.  If two or
 * more keys have the same hash code (which is called a "collision"),
 * each of those keys will be on the same list.
 */

private:

/* Type definition for cells in the bucket chain */
struct Cell {
   KeyType key;
   ValueType value;
   Cell *link;
};

/* Instance variables */
Cell **buckets;    /* Dynamic array of pointers to cells */
int nBuckets;      /* The number of buckets in the array */
int count;         /* The number of entries in the map */

/* Private methods */

/*
 * Private method: findCell
 * Usage: Cell *cp = findCell(bucket, key);
 *
 * Finds a cell in the chain for the specified bucket that matches key.
 * If a match is found, the return value is a pointer to the cell containing
 * the matching key.  If no match is found, the function returns NULL.
 * Given that this method is already embedded in a file marked private,
 * it has no reason to implement it here rather than doing so in the
 * hashmappriv.cpp file.
 */
Cell *findCell(int bucket, KeyType key) {
   Cell *cp = buckets[bucket];
   while (cp != NULL && key != cp->key) {
      cp = cp->link;
   }
   return cp;
}
```

**FIGURE 15-8 Implementation of the HashMap class**

```cpp
/*
 * File: hashmapimpl.cpp
 *
 * This file contains the private section of the hashmap.cpp interface.
 * Because of the way C++ compiles templates, this code must be
 * available to the compiler when it reads the header file.
 */

#ifndef _hashmap_h
#include "error.h"

/* Constant definitions */

const int INITIAL_BUCKET_COUNT = 101;

/*
 * Implementation notes: HashMap constructor and destructor
 *
 * The constructor allocates the array of buckets and initializes
 * each bucket to the empty list. The destructor must free the memory,
 * but can do so by calling clear.
 */

template <typename KeyType, typename ValueType>
HashMap<KeyType, ValueType>::HashMap() {
   nBuckets = INITIAL_BUCKET_COUNT;
   buckets = new Cell*[nBuckets];
   for (int i = 0; i < nBuckets; i++) {
      buckets[i] = NULL;
   }
   count = 0;
}

template <typename KeyType, typename ValueType>
HashMap<KeyType, ValueType>::~HashMap() {
   clear();
}

/*
 * Implementation notes: size, isEmpty
 *
 * These methods are simple because the structure stores the entry count.
 */

template <typename KeyType, typename ValueType>
int HashMap<KeyType, ValueType>::size() {
   return count;
}

template <typename KeyType, typename ValueType>
bool HashMap<KeyType, ValueType>::isEmpty() {
   return count == 0;
}
```
