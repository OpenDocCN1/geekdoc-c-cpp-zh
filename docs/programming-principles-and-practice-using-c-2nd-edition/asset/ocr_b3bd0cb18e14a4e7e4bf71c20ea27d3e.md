The simplest implementation of that is:

+   - Allocate memory for a copy.
+   - Copy the elements.
+   - Delete the old allocation.
+   - Set the sz, elem, and space to the new values.

Like this:

```
vector& vector::operator=(const vector& a)
    // like copy constructor, but we must deal with old elements
{
    double* p = new double[a.sz];     // allocate new space
    for (int i = 0; i<a.sz; ++i) p[i] = a.elem[i];  // copy elements
    delete[] elem;                    // deallocate old space
    sz = a.sz;                        // set new size
    elem = p;                         // set new elements
    return *this;                     // return self-reference
}
```

By convention, an assignment operator returns a reference to the object assigned to. The notation for that is *this, which is explained in §17.10.

This implementation is correct, but when we look at it a bit we realize that we do a lot of redundant allocation and deallocation. What if the vector we assign to has more elements than the one we assign? What if the vector we assign to has the same number of elements as the vector we assign? In many applications, that last case is very common. In either case, we can just copy the elements into space already available in the target vector:

```
vector& vector::operator=(const vector& a)
{
    if (this==&a) return *this;       // self-assignment, no work needed

    if (a.sz<=space) {                // enough space, no need for new allocation
        for (int i = 0; i<a.sz; ++i) elem[i] = a.elem[i];  // copy elements
        sz = a.sz;
        return *this;
    }
```

```
double* p = new double[a.sz];         // allocate new space
for (int i = 0; i<a.sz; ++i) p[i] = a.elem[i];  // copy elements
```