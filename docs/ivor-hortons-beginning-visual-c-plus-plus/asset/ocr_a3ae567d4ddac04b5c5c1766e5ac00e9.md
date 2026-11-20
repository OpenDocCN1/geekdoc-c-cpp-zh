# STL/CLR Containers

STL/CLR containers can store reference types, handles to reference types, and unboxed value types; they cannot store boxed value types. Most of the time, you will use STL/CLR containers with handles or value types. If you do choose to store reference types in a container, they will be passed by value, and the requirements for storing such objects in an STL/CLR container are essentially the same as for a native STL container. Any reference type stored in an STL/CLR container must at least implement a public copy constructor, a public assignment operator, and a public destructor. These requirements do not apply when you are storing value types or handles to reference types in an STL/CLR container.

Don't forget that the compiler does not supply default versions of the copy constructor and assignment operator for reference types, so when they are needed, you must always define them in your ref classes. Just to remind you, for a type `T` in a C++/CLI class, these functions will be of the form:

```
T(const T% t)    // Copy constructor
{
    // Function body...
}

T% operator=(const T% t)    // Assignment operator
{
    // Function body...
}

~T()    // Destructor
{
    // Function body...
}
```

Some container operations also require a no-arg constructor and the `operator=()` function to be defined. A no-arg constructor may be used if space for elements in a container needs to be allocated when the container is storing objects rather than handles. If you are storing handles to reference types or value types in an associative container such as a set or a map, they must overload at least one comparison operator — the default requirement is for `operator<()`.

# Using Sequence Containers

All the sequence containers provided by STL for native C++ are also available with the STL/CLR. The STL/CLR implements all the operations that the native STL containers support, so the differences tend to be notational, arising from the use of C++/CLI types. Let's explore the differences through some examples.

# TRY IT OUT Storing Handles in a Vector

First, define `Person` as a ref class type:

```
// Person.h
// A class defining a person
#pragma once
```