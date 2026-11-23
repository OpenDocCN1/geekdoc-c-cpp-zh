# FIGURE 15-8 Implementation of the HashMap class

```
/*
 * File: hashmapi1.cpp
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