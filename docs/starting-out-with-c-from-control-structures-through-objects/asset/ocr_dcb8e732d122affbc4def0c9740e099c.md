# 7.11 If You Plan to Continue in Computer Science: Introduction to the STL vector

CONCEPT: The Standard Template Library offers a vector data type, which in many ways, is superior to standard arrays.

The Standard Template Library (STL) is a collection of data types and algorithms that you may use in your programs. These data types and algorithms are programmer-defined. They are not part of the C++ language, but were created in addition to the built-in data types. If you plan to continue your studies in the field of computer science, you should become familiar with the STL. This section introduces one of the STL data types. For more information on the STL, see Chapter 16.

> NOTE: Many older compilers do not support the STL.

The data types that are defined in the STL are commonly called containers. They are called containers because they store and organize data. There are two types of containers in the STL: sequence containers and associative containers. A sequence container organizes data in a sequential fashion, similar to an array. Associative containers organize data with keys, which allow rapid, random access to elements stored in the container.

In this section you will learn to use the vector data type, which is a sequence container. A vector is like an array in the following ways:

+   - A vector holds a sequence of values, or elements.
+   - A vector stores its elements in contiguous memory locations.
+   - You can use the array subscript operator [ ] to read the individual elements in the vector.

However, a vector offers several advantages over arrays. Here are just a few:

+   - You do not have to declare the number of elements that the vector will have.
+   - If you add a value to a vector that is already full, the vector will automatically increase its size to accommodate the new value.
+   - vectors can report the number of elements they contain.

# Defining a vector

To use vectors in your program, you must include the vector header file with the following statement:

```
#include <vector>
```

> NOTE: To use the vector data type, you must have the using namespace std; statement in your program.