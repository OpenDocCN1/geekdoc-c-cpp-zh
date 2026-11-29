```
template<class T, class A>
vector<T,A>& vector<T,A>::operator=(const vector& a) // offers the strong guarantee (§13.2)
{
    vector_base<T,A> b(alloc.a.size()); // get memory
    uninitialized_copy(a.begin(),a.end(),b.elem); // copy elements
    destroy_elements(); // destroy old elements
    swap(v,b); // transfer ownership
    return *this; // implicitly destroy the old value
}
```

This vector assignment provides the strong guarantee, but it repeats a lot of code from constructors and destructors. We can avoid repetition:

```
template<class T, class A>
vector<T,A>& vector<T,A>::operator=(const vector& a) // offers the strong guarantee (§13.2)
{
    vector temp (a); // copy allocator
    std::swap(*this,temp); // swap representations
    return *this;
}
```

The old elements are destroyed by temp's destructor, and the memory used to hold them is deallocated by temp's vector_base destructor.

The reason that the standard library swap() (§35.5.2) works for vector_bases is that we defined vector_base move operations for swap() to use.

The performance of the two versions ought to be equivalent. Essentially, they are just two different ways of specifying the same set of operations. However, the second implementation is shorter and doesn't replicate code from related vector functions, so writing the assignment that way ought to be less error-prone and lead to simpler maintenance.

Note that I did not test for self-assignment, such as v=v. This implementation of = works by first constructing a copy and then swapping representations. This obviously handles self-assignment correctly. I decided that the efficiency gained from the test in the rare case of self-assignment was more than offset by its cost in the common case where a different vector is assigned.

In either case, two potentially significant optimizations are missing:

+   [1] If the capacity of the vector assigned to is large enough to hold the assigned vector, we don't need to allocate new memory.

+   [2] An element assignment may be more efficient than an element destruction followed by an element construction.

Implementing these optimizations, we get:

```
template<class T, class A>
vector<T,A>& vector<T,A>::operator=(const vector& a) // optimized, basic guarantee (§13.2) only
{
    if (capacity() < a.size()) { // allocate new vector representation:
        vector temp (a); // copy allocator
        swap(*this,temp); // swap representations
        return *this; // implicitly destroy the old value
    }
}
```