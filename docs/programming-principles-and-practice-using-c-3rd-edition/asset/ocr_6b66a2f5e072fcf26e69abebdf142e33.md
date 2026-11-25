It is easier to understand such code if you look at a graphical representation:

![](bbox=[0.2, 0.14, 0.8, 0.25])

The code for erase() is quite simple, but it may be a good idea to try out a couple of examples by drawing them on paper. Is the empty Vector correctly handled? Why do we need the p!=end() test? What if we erased the last element of a Vector? Would this code have been easier to read if we had used the subscript notation?

Implementing Vector<T,A>::insert() is a bit more complicated:

```
template<Element T, Allocator A>
Vector<T,A>::iterator Vector<T,A>::insert(iterator p, const T& val)
{
    int index = p-begin();    // save index in case of relocation
    if (size()==capacity()) reserve(size()==0?8:2*size()); // make sure we have space
    p = begin()+i;
    move_backward(p,p.sz-1,p+1); // move each element one position to the right
    *(begin()+index) = val; // "insert" val
    ++sz;
    return pp;
}
```

Please note:

+   - An iterator may not point outside its sequence, so we use pointers, such as elem+sz, for that. That's one reason that allocators are defined in terms of pointers and not iterators.
+   - When we use reserve(), the elements may be moved to a new area of memory. Therefore, we must remember the index at which the element is to be inserted, rather than the iterator to it. When Vector reallocates its elements, iterators into that Vector become invalid – you can think of them as pointing to the old memory.
+   - We use the standard-library function move_backward() instead of std::move() to make sure that the last element is the first to be moved. Plain move() would move the first element first, thus overwriting the second before that was moved.
+   - It subtleties like these that make us avoid dealing with low-level memory issues whenever we can. Naturally, std::vector – and all other standard-library containers – get that kind of important semantic detail right. That's one reason to prefer the standard library over “home brew.”

For performance reasons, you wouldn't usually use insert() and erase() in the middle of a 100,000-element vector; lists and maps are designed for that (§19.4.2). However, the insert() and erase() operations are available for all vectors, and their performance is unbeatable when you are just moving a few words of data – or even a few dozen words – because modern computers are