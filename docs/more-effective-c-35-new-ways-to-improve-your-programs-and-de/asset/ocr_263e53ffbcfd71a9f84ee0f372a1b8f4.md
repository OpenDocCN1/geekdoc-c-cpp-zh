```
```cpp
void *operator new(size_t size)
{
    void *p = getMemory(size);    // call some function to
                                  // allocate memory and
                                  // handle out-of-memory
                                  // conditions

    add p to the collection of allocated addresses;
    return p;
}
```
```

```
```cpp
void operator delete(void *ptr)
{
    releaseMemory(ptr);           // return memory to
                                  // free store

    remove ptr from the collection of allocated addresses;
}
```
```

```
```cpp
bool isSafeToDelete(const void *address)
{
    return whether address is in collection of
           allocated addresses;
}
```
```

This is about as simple as it gets. `operator new` adds entries to a collection of allocated addresses, `operator delete` removes entries, and `isSafeToDelete` does a lookup in the collection to see if a particular address is there. If the `operator new` and `operator delete` functions are in global scope, this should work for all types, even the built-ins.

In practice, three things are likely to dampen our enthusiasm for this design. The first is our extreme reluctance to define anything at global scope, especially functions with predefined meanings like `operator new` and `operator delete`. Knowing as we do that there is but one global scope and but a single version of `operator new` and `operator delete` with the “normal” signatures (i.e., sets of parameter types) within that scope, the last thing we want to do is seize those function signatures for ourselves. Doing so would render our software incompatible with any other software that also implements global versions of `operator new` and `operator delete` (such as many object-oriented database systems).

Our second consideration is one of efficiency: why burden all heap allocations with the bookkeeping overhead necessary to keep track of returned addresses if we don’t need to?

Our final concern is pedestrian, but important. It turns out to be essentially impossible to implement `isSafeToDelete` so that it always works. The difficulty has to do with the fact that objects with multiple