![](bbox=[0.26, 0.11, 0.64, 0.22])

That one-beyond-the-end element is completely imaginary. The default constructor does no free-store allocation and occupies minimal storage (but see exercise 16).

Please note that our Vector illustrates techniques that can be used to implement a standard vector (and other data structures), but a fair amount of freedom is given to standard-library implementations so that std::vector on your system may use different techniques.

# ## 17.8.2 reserve() and capacity()

The most fundamental operation when we change sizes (that is, when we change the number of elements) is Vector::reserve(). That's the operation we use to add space for new elements:

```
```cpp
void Vector::reserve(int newalloc)
{
    if (newalloc<=space)        // never decrease allocation
        return;
    double * p = new double[newalloc]; // allocate new space
    for (int i=0; i<sz; ++i)    // copy old elements
        p[i] = elem[i];
    delete[] elem;              // deallocate old space
    elem = p;
    space = newalloc;
}
```
```

Note that we don't initialize the elements of the reserved space. After all, we are just reserving space: using that space for elements is the job of push_back() and resize().

Obviously, the amount of free space available in a Vector can be of interest to a user, so we (like the standard) provide a member function for obtaining that information:

int Vector::capacity() const { return space; }

That is, for a Vector called v, v.capacity()-v.size() is the number of elements we could push_back() to v without causing reallocation.

The standard-library vector never implicitly decreases its allocation. It assumes that if we ever needed an amount of memory, we are likely to do so again. In case we don't, v.shrink_to_fit() will reduce capacity to size().

# ## 17.8.3 resize()

Given reserve(), implementing resize() for our Vector is fairly simple. We have to handle several cases: