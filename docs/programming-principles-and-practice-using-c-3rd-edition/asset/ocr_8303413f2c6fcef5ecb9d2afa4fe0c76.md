```
T* p = alloc.allocate(newalloc); // allocate new space
uninitialized_move(elem,&elem[sz],p); // move elements into uninitialized space
destroy(elem,space); // destroy old elements
alloc.deallocate(elem,capacity()); // deallocate old space
elem = p;
space = newalloc;
}
```

We move an element to the new space by constructing a copy in uninitialized space and then destroying the original. We can’t use assignment because for types such as string, assignment assumes that the target area has been initialized. We use the standard-library function uninitialized_move() to move the elements into the newly allocated space: uninitialized_move(b,e,p) moves from the range [b:e) into the range [p+p-(e-b)). We use the standard library function destroy() to call the destructors for the old copies; destroy(b,e) invokes the destructors for elements in the range [b:e). In Chapter 21, we show many more algorithms operating on half-open ranges, such as [b:e).

```
template<Element T, Allocator A> void Vector<T,A>::push_back(Const T& val)
{
    reserve((space==0) ? 8 : 2*space); // get more space
    construct_at(&elem[sz],val); // add val at end
    ++sz; // increase the size
}
```

This uses the standard-library function construct_at() to construct the new element in its correct position in the uninitialized space.

Similarly, Vector<T,A>::resize() is not too difficult:

```
template<Element T, Allocator A> void Vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    if (sz<newsize)
        uninitialized_fill(&elem[sz],&elem[newsize],val); // initialize added elements to val
    if (newsize<sz)
        destroy(&elem[newsize],&elem[sz]); // destroy surplus original elements
    sz = newsize;
}
```

Note that because some types do not have a default constructor, we again provide the option to supply a value to be used as an initial value for new elements. The uninitialized_fill() is a cousin of uninitialized_move() that repeatedly assigns a single value, rather than moving from a sequence of elements.

CC The other new thing here is the destruction of “surplus elements” in the case where we are resizing to a smaller Vector. Think of the destructor as turning a typed object back into “raw memory.” Conversely, a constructor turns “raw memory” into a typed object.

XX “Messing with allocators” is pretty advanced stuff, and tricky. Leave it alone until you are ready to become an expert.