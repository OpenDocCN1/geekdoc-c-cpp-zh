```
// Test copy construction and copy assignment.
hash_map<int, int> myHash2(other);
hash_map<int, int> myHash3;
myHash3 = myHash2;

// Test move construction and move assignment.
hash_map<int, int> myHash4(std::move(myHash3));
myHash5 = std::move(myHash4);
```

The output is as follows:

```
4 maps to 40
cannot find 4 in map
4 maps to 60
```

# Making hash_map a Standard Library Container

The basic hash_map shown in the previous section follows the spirit, but not the letter, of the Standard Library. For most purposes, the preceding implementation is good enough. However, if you want to use the Standard Library algorithms on your hash_map, you must do a bit more work. The C++ standard specifies methods and type aliases that a data structure must provide in order to qualify as a Standard Library container.

# Required Type Aliases

The C++ standard specifies that every Standard Library container must provide the following public type aliases.

| TYPE NAME | DESCRIPTION |
| :--- | :--- |
| value_type | The element type stored in the container |
| reference | A reference to the element type stored in the container |
| const_reference | A const reference to the element type stored in the container |
| iterator | The type for iterating over elements of the container |
| const_iterator | A version of iterator for iterating over const elements of the container |
| size_type | A type that can represent the number of elements in the container; this is usually just size_t (from <cstddef>). |
| difference_type | A type that can represent the difference of two iterators for the container; this is usually just ptrdiff_t (from <cstddef>). |

Here are the definitions for the hash_map class template of all these type aliases except iterator and const_iterator. Writing an iterator is covered in detail in a subsequent section. Note that value_type (plus key_type and mapped_type, which are discussed later) was already defined in