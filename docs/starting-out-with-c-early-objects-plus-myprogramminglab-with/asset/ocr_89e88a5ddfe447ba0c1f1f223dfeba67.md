The data types that are defined in the STL are commonly called _containers_. They are called containers because they store and organize data. There are two types of containers in the STL: sequence containers and associative containers. A _sequence container_ organizes data in a sequential fashion, similar to an array. _Associative containers_ organize data with keys, which allow rapid, random access to elements stored in the container.

The vector data type is a sequence container that is like a one-dimensional array in the following ways:

+   - A vector holds a sequence of values, or elements.
+   - A vector stores its elements in contiguous memory locations.
+   - You can use the array subscript operator [ ] to access individual elements in the vector.

However, a vector offers several advantages over arrays. Here are just a few:

+   - You do not have to declare the number of elements that the vector will have.
+   - If you add a value to a vector that is already full, the vector will automatically increase its size to accommodate the new value.
+   - Vectors can report the number of elements they contain.

# Defining a Vector

To use vectors in your program, you must include the vector header file with the following statement:

```
#include <vector>
```

To create a vector object you must use a statement whose syntax is somewhat different from the syntax used in defining a regular variable or array. Here is an example:

```
vector<int> numbers;
```

This statement defines numbers as a vector of ints. Notice that the data type is enclosed in angled brackets, immediately after the word vector. Because a vector expands in size as you add values to it, there is no need to declare a size. However, you can declare a starting size, if you prefer. Here is an example:

```
vector<int> numbers(10);
```

This statement defines numbers as a vector of 10 ints, but this is only a starting size. Its size will expand if you add more than 10 values to it.

NOTE: Notice that if you specify a starting size for a vector, the size declarator is enclosed in parentheses, not square brackets.

When you specify a starting size for a vector, you may also specify an initialization value. The initialization value is copied to each element. Here is an example:

```
vector<int> numbers(10, 2);
```

In this statement, numbers is defined as a vector of 10 ints. Each element in numbers is initialized to the value 2.