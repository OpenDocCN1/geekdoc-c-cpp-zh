```
```cpp
for (auto iter = doubleVector.begin();
     iter != doubleVector.end(); ++iter) {
   *iter /= max;
   cout << *iter << " ";
}
```

Code snippet from TestScores/TestScoresIterator.cpp
```

In this example, the compiler will automatically derive the type of the variable iter based on the right-hand side of the initializer, which in this case is the result of the call to begin().

Using the range-based for loop of C++11, the loop can be simplified even further. The range-based for loop is introduced in Chapter 1. The following code does exactly the same as the previous implementations of the loop:

```
```cpp
for (auto d : doubleVector) {
  d /= max;
  cout << d << " ";
}
```

Code snippet from TestScores/TestScoresIterator.cpp
```

This looks much more elegant than the other versions of the loop.

# Accessing Fields of Object Elements

If the elements of your container are objects, you can use the -> operator on iterators to call methods or access members of those objects. For example, the following small program creates a vector of 10 strings, then iterates over all of them appending a new string to the old one:

```
```cpp
vector<string> stringVector(10, "hello");
for (auto it = stringVector.begin(); it != stringVector.end(); ++it) {
  it->append(" there");
}
```

Code snippet from VectorIterators/AccessingFields.cpp
```

Or, using the range-based for loop, it can be written as follows:

```
```cpp
vector<string> stringVector(10, "hello");
for (auto& stx : stringVector) {
  stx.append(" there");
}
```

Code snippet from VectorIterators/AccessingFields.cpp
```

# const_iterator

The normal iterator is read/write. However, if you call begin() and end() on a const object, you receive a const_iterator. The const_iterator is read-only; you cannot modify the