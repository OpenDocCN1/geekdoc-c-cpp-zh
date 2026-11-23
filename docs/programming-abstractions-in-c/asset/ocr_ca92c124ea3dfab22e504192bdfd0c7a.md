```
FIGURE 18-3 The cmpfn.h interface

/*
 * File: cmpfn.h
 *
 * This interface exports a template function for comparing values of an
 * unspecified type. Most clients will have no need to use this interface
 * explicitly. Its primary purpose is to provide a default comparison
 * function that allows maps and sets to use the standard operators defined
 * for their base type.
 */
#ifndef _cmpfn_h
#define _cmpfn_h

/*
 * Function: operatorCmp
 * Usage: int sign = operatorCmp(v1, v2);
 * ------------------------------
 * This template function is a generic function that compares two values
 * using the built-in == and < operators. It is supplied as a convenience
 * * for those situations where a comparison function is required, and the
 * * type has a built-in ordering that you would like to use.
 */
template <typename Type>
int operatorCmp(Type v1, Type v2) {
   if (v1 == v2) return 0;
   if (v1 < v2) return -1;
   return 1;
}

#endif
```

# 18.3 Implementation strategies for sets

As was the case for maps, there are two common strategies for implementing the Set class. The approach chosen by the designers of the Standard Template Library was to use a balanced binary tree as the underlying representation. Other languages, however, typically implement sets using a hashing strategy, which is somewhat more efficient. The primary advantage of using a balanced binary tree is that doing so makes it easy to iterate through the elements of the set in sorted order.

The Java language seeks to satisfy as many clients as possible by offering both a TreeSet and a HashSet class. The Set class in the Stanford libraries, like its counterpart in the STL, corresponds to the TreeSet approach, although the libraries also export a HashSet class, which you will have a chance to implement in exercise 5.