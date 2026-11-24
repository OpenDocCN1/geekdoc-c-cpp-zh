# 19.5.4 auto_ptr

So, make_vec() is a useful kind of function that obeys the basic rules for good resource management in the presence of exceptions. It provides the basic guarantee — as all good functions should when we want to recover from exception throws. Unless something nasty is done with nonlocal data in the “fill the vector with data” part, it even provides the strong guarantee. However, that try ... catch code is still ugly. The solution is obvious: somehow we must use RAII; that is, we need to provide an object to hold that vector<int> so that it can delete the vector if an exception occurs. In <memory>, the standard library provides the auto_ptr for that:

```
```cpp
vector<int>* make_vec() // make a filled vector
{
    auto_ptr< vector<int> > p(new vector<int>); // allocate on free store
    // fill the vector with data; this may throw an exception
    return p.release(); // return the pointer held by p
}
```
```

An auto_ptr is simply an object that holds a pointer for you within a function. We immediately initialize it with the object we got from new. You can use -> and * on an auto_ptr exactly like a pointer (e.g., p-> at(2) or (*p).at(2)), so we think of auto_ptr as a kind of pointer. However, don’t copy an auto_ptr without first reading the auto_ptr documentation; the semantics of auto_ptr are different from those of every other type you have seen. The release() operation tells the auto_ptr to give us our ordinary pointer back, so that we can return that pointer and so that the auto_ptr doesn’t destroy the object pointed to when we return. If you feel tempted to use auto_ptr in more interesting ways (e.g., to copy one), resist that temptation. Holding a pointer to guarantee deletion at the end of a scope is what auto_ptr is for, and other uses require you to master rather more specialized skills. This auto_ptr is a very specialized facility to handle examples like this last version of make_vec() simply and efficiently. In particular, auto_ptr allows us to repeat our recommendation to look upon explicit try-blocks with suspicion; most can be replaced by some variant of the “Resource Acquisition Is Initialization” technique.

# 19.5.5 RAII for vector

Even using a smart pointer, such as auto_ptr, may seem to be a bit ad hoc. How can we be sure that we have spotted all pointers that require protection? How can we be sure that we have released all pointers to objects that should not be destroyed at the end of a scope? Consider reserve() from §19.3.5: