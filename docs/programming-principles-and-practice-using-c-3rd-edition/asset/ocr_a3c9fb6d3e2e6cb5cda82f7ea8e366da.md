```
explicit Vector(int s) :r{A(s)},s
{
    for (int i = 0; i < r.sz; ++i)
        r.elem[i] = 0;    // elements are initialized
    ...
}
```

We must revise all member functions to use the Vector_rep. In particular, we can rewrite reserve() from §18.2.1 to something simpler and more correct:

```
template<typename T, typename A>
void Vector<T, A>::reserve(int newalloc)
{
    if (newalloc <= r.space)    // never decrease allocation
        return;
    Vector_rep<T, A> b{ r.alloc, r.newnalloc };    // allocate new space
    uninitialized_move(elem, elem, r.elem+sz, b.elem);    // move
    destroy(r.elem, r.elem + r.sz);    // destroy the old elements
    swap(r, b);    // swap representations
}
```

We use the standard-library functions uninitialized_move() and destroy() to do most of the work.

When we exit reserve(), the old allocation is automatically freed by Vector_rep’s destructor if the copy operation succeeded. If instead exit is caused by a move operation throwing an exception, the new allocation is freed. The swap() function is a standard-library algorithm that exchanges the value of two objects.

Wait! “A move operation throwing an exception!” Is that possible? Is that allowed? Move operations are simple and have no reason to throw. They don’t acquire new resources. Make sure that no move you write ever throws. That’s not hard. However, it turns out that there are quite a few types from before the introduction of move operations for which the move is synthesized by copying into the target followed by destructing the source.

So how does uninitialized_move() cope with throwing move operations? To offer the basic guarantee, it mustn’t leak any resource. In my experience, throwing operations are very rare, but uninitialized_move() must still handle the cases like the one where three objects are successfully moved and then the fourth throws. It does so by keeping track of which objects have been constructed and then destroying those (and only those) before re-throwing the exception to signal that the uninitialized_move() failed. Yes, writing serious foundational software is challenging, but also important and at times exciting!

With reserve(), coping with exceptions, push_back() and resize() work as written in §18.2.1, so we can look at assignments again:

```
template<typename T, typename A>
Vector<T>& Vector::operator=(const Vector<T>& arg)
{
    auto tmp = arg;    // copy all elements
    swap(*this,arg);    // then swap (Vector handles): strong guarantee
    return *this;
}
```