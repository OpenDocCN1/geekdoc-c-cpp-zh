```
template <typename T> void Array<T>::setElementAt(std::size_t x, const T& val)
{
    if (x >= m_size) {
        // Allocate AllocSize past the element the client wants.
        resize(x + AllocSize);
    }
    m_elements[x] = val;
}
```

```
template <typename T> std::size_t Array<T>::getSize() const noexcept
{
    return m_size;
}
```

Pay attention to the exception-safe implementation of the `resize()` member function. First, it creates a new array of appropriate size using `make_unique()` and stores it in a `unique_ptr`. Then, all elements are copied from the old array to the new array. If anything goes wrong while copying the values, the `unique_ptr` cleans up the newly allocated memory automatically. Finally, when both the allocation of the new array and copying all the elements is successful, that is, no exceptions have been thrown, only then do we delete the old `m_elements` array and assign the new array to it. The last line has to use `release()` to release the ownership of the new array from the `unique_ptr`; otherwise, the array would get destroyed when the destructor for the `unique_ptr` is called.

To guarantee strong exception safety (see Chapter 14, “Handling Errors”), `resize()` copies elements from the old array to the newly allocated array. Chapter 26, “Advanced Templates,” discusses and implementation a `move_assign_if_noexcept()` helper function. This helper function can be used in the implementation of `resize()` so that elements are moved from the old array to the new array, but only if the move assignment operator of the element type is marked as `noexcept`. If that’s not the case, the elements are copied. With that change, whether elements are moved or copied, strong exception safety remains guaranteed.

Here is a small example of how you could use this class:

```
Array<int> myArray;
for (size_t i { 0 }; i < 20; i += 2) {
    myArray.setElementAt(i, 100);
}
for (size_t i { 0 }; i < 20; ++i) {
    print("{} ", myArray.getElementAt(i));
}
```

The output is as follows:

100 0 100 0 100 0 100 0 100 0 100 0 100 0 100 0

As you can see, you never have to tell the array how much space you need. It allocates as much space as it requires to store the elements you give it.

> **NOTE** This is not a memory efficient implementation. If you create an array and only assign a value to the element with index 4000, then it allocates memory for 4004 elements, all zero initialized except for the element with index 4000.