# 8.3.5 Pointers and Recursive Types

A type constructor that does not correspond to a set operation is the reference or pointer constructor, which constructs the set of all addresses that refer to a specified type. In C the declaration

```
typedef int* IntPtr;
```

constructs the type of all addresses where integers are stored. If x is a variable of type IntPtr, then it can be dereferenced to obtain a value of type integer: *x = 10 assigns the integer value 10 to the location given by x. Of course, x must have previously been assigned a valid address; this is usually accomplished dynamically by a call to an allocation function such as malloc in C. (Pointer variables were discussed in Chapter 7.)

The same declaration as the foregoing in Ada is:

```
type IntPtr is access integer;
```

Pointers are implicit in languages that perform automatic memory management. For example, in Java all objects are implicitly pointers that are allocated explicitly (using the new operator like C++) but deallocated automatically by a garbage collector. Functional languages like Scheme, ML, or Haskell also use implicit pointers for data but do both the allocation and deallocation automatically, so that there is no syntax for pointers (and no new operation).

Sometimes languages make a distinction between pointers and references, a reference being the address of an object under the control of the system, which cannot be used as a value or operated on in any way (although it may be copied), while a pointer can be used as a value and manipulated by the programmer (including possibly using arithmetic operators on it). In this sense, pointers in Java are actually references, because, except for copying and the new operation, they are under the control of the system. C++ is perhaps the only language where both pointers and references exist together, although in a somewhat uneasy relationship. Reference types are created in C++ by a postfix & operator, not to be confused with the prefix address-of & operator, which returns a pointer. For example:

```
double r = 2.3;
double& s = r; // s is a reference to r - C++ only!
s += 1; // r and s are now both 3.3
cout << r << endl; // prints 3.3
```

This can also be implemented in C++ (also valid in C) using pointers:

```
double r = 2.3;
double* p = &r; // p has value = address of r
*p += 1; // r is 3.3
cout << r << endl; // prints 3.3
```

References in C++ are essentially constant pointers that are dereferenced every time they are used (Stroustrup [1997], p. 98). For example, in the preceding code, s += 1 is the same as r += 1 (s is dereferenced first), while p += 1 increments the pointer value of p, so that p is now pointing to a different location (actually 8 bytes higher, if a double occupies 8 bytes).