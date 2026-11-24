occData, is the base address of the already initialized array. The second argument, occData+sizeof(occData)/sizeof(int) is the address that is one greater than the location of the last element of the array. The formula first determines the number of elements in occData by dividing its size (in bytes) by the size of its element (in bytes). The number of elements is added to the address for the beginning of the array to produce the address for the end of the array. C++ automatically casts these addresses into iterators of the appropriate type as they are passed to the constructor. The constructor is designed so that the address just beyond the end of the array is a sentinel value— it doesn’t copy that location into the vector.

Lastly, the vector template provides a copy constructor that lets us simply pass another vector as an argument, and a new vector is created with the same size and content.

# The list Template

Now that we’ve seen how vector works, we can quickly introduce the remaining containers. Many of their operations have similar functionality. For example, list also defines back, begin, clear, empty, end, erase, front, insert, push_back, rbegin, rend, and size, with essentially the same meanings as for vector. Because it is a linked implementation, list does not define a capacity or reserve. Also, because it doesn’t support random access, the [] operator is not overloaded, nor is the at operation supported.

The same four forms of constructors are also defined for list. That is, we can create a list with zero elements, a list with a specific number of elements initialized to a default value, a list initialized from an array or another container, or a list created by using a copy constructor. The following table describes some additional operators that list supports.

| Name | Parameters | Description |
|---|---|---|
| merge | list | Inserts the elements of the parameter list into the current list, in order. The elements are deleted from the parameter list. If the lists were already sorted, the result is a sorted list containing both sets of elements. |