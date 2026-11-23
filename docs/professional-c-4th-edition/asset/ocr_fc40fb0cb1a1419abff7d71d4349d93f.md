```
template <typename T> void Array<T>::setElementAt(size_t x, const T& val)
{
    if (x >= mSize) {
    // Allocate kAllocSize past the element the client wants
    resize(x + kAllocSize);
    }
    mElements[x] = val;
}
```

```
template <typename T> size_t Array<T>::getSize() const
{
    return mSize;
}
```

Pay some attention to the exception-safe implementation of the resize() method. First, it creates a new array of appropriate size, and stores it in a unique_ptr. Then, all elements are copied from the old array to the new array. If anything goes wrong while copying the values, the unique_ptr cleans up the memory automatically. Finally, when both the allocation and copying of all the elements was successful, that is, no exceptions have been thrown, only then we delete the old mElements array and assign the new array to it. The last line has to use release() to release the ownership of the new array from the unique_ptr, otherwise the array will get destroyed when the destructor for the unique_ptr is called.

Here is a small example of how you could use this class:

```
Array<int> myArray;
for (size_t i = 0; i < 10; i++) {
    myArray.setElementAt(i, 100);
}
for (size_t i = 0; i < 10; i++) {
    cout << myArray.getElementAt(i) << " ";
}
```

As you can see, you never have to tell the array how much space you need. It allocates as much space as it requires to store the elements you give it. However, it's inconvenient to always have to use the setElementAt() and getElementAt() methods. It would be nice to be able to use conventional array index notation like this:

```
Array<int> myArray;
for (size_t i = 0; i < 10; i++) {
    myArray[i] = 100;
}
for (size_t i = 0; i < 10; i++) {
    cout << myArray[i] << " ";
}
```

This is where the overloaded subscribing operator comes in. You can add an operator[] to the class with the following implementation:

```
template <typename T> T& Array<T>::operator[] (size_t x)
{
    if (x >= mSize) {
    // Allocate kAllocSize past the element the client wants.
    resize(x + kAllocSize);
    }
```