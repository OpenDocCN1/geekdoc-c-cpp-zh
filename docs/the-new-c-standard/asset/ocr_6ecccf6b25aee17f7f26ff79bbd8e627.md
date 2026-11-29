```
    * The object pointed to by p may be interpreted as
* having type (char [2+N]) when referenced through r.
* */
memcpy(r+N, *_N);
```

70  NOTE When referenced, an object may be interpreted as having a particular type; see 6.3.2.1.

# **Commentary**

A reference is also an access requires the bits making up an object to be interpreted as a value. This requires that it be interpreted as having a particular type. A reference that does not interpret the contents of an object, for instance an argument to the memcpy library function, does not need to interpret it as having a particular type. The issue of the type of an object, when it is referenced, is dealt with in detail elsewhere.

**C++**

> *The properties of an object are determined when the object is created.*

This referenced/creation difference, compared to C, is possible in C++ because it contains the **new** and **delete** operators (as language keywords) for dynamic-storage allocation. The type of the object being created is known at the point of creation, which is not the case when the malloc library function is used (one of the reasons for the introduction of the concept of effective type in C99).

# **Coding Guidelines**

A guideline recommendation dealing with the types that may be used to reference a given object is discussed elsewhere.

# **Example**

```
1 static int glob;

2
3 void f(void)
4 {   unsigned char *p_uc = (unsigned char *)&glob;

5
6  glob = 3;  /* Object glob interpreted to have type int. */
7  *p_uc = 3; /* Same object interpreted as an array of unsigned char. */
8
9 }
10
```

# 3.15

**71 parameter**
*   formal parameter
*   *formal argument (deprecated)*

object declared as part of a function declaration or definition that acquires a value on entry to the function, or an identifier from the comma-separated list bounded by the parentheses immediately following the macro name in a function-like macro definition

# **Commentary**

The term *formal argument* is rarely used. The term *formal parameter* is sometimes seen in documents written by people with a mathematically oriented computer science education.