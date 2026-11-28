# 7.3.3 Using Vectors as C-Style Arrays

As for class array<>, the C++ standard library guarantees that the elements of a vector are in contiguous memory. Thus, you can expect that for any valid index i in vector v, the following yields true:

```
&v[1] == &v[0] + i
```

This guarantee has some important consequences. It simply means that you can use a vector in all cases in which you could use a dynamic array. For example, you can use a vector to hold data of ordinary C-strings of type char* or const char*:

```
std::vector<char> v; // create vector as dynamic array of chars
```

```
v.resize(41); // make room for 41 characters (including '\0')
```

```
strcpy(v.data(), "hello, world"); // copy a C-string into the vector
```

```
printf("%s\n", &v[0]); // print contents of the vector as C-string
```

Note, however, that since C++11, you don't have to use the expression &a[0] to get direct access to the elements in the vector, because the member function data() is provided for this purpose:

```
std::vector<char,41> v; // create static array of 41 chars
```

```
strcpy(v.data(), "hello, world"); // copy a C-string into the array
```

```
printf("%s\n", v.data()); // print contents of the array as C-string
```

Of course, you have to be careful when you use a vector in this way (just as you always have to be careful when using ordinary C-style arrays and pointers). For example, you have to ensure that the size of the vector is big enough to copy some data into it and that you have an '\0' element at the end if you use the contents as a C-string. However, this example shows that whenever you need an array of type T for any reason, such as for an existing C library, you can use a vector<T> and pass the address of the first element.

Note that you must not pass an iterator as the address of the first element. Iterators of vectors have an implementation-specific type, which may be totally different from an ordinary pointer:

```
printf("%s\n", v.begin()); // ERROR (might work, but not portable)
```

```
printf("%s\n", v.data()); // OK (since C++11)
```

```
printf("%s\n", &v[0]); // OK, but data() is better
```

# 7.3.4 Exception Handling

Vectors provide only minimal support for logical error checking. The only member function for which the standard requires that it may throw an exception is at(), which is the safe version of the subscript operator (see Section 7.3.2, page 274). In addition, the standard requires that only the usual standard exceptions may occur, such as bad_alloc for a lack of memory or exceptions of user-defined operations.

If functions called by a vector (functions for the element type or functions that are user-supplied) throw exceptions, the C++ standard library provides the following guarantees: