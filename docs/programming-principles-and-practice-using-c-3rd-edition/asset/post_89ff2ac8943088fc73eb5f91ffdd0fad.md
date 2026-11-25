
### 17.8.1 Representation

In §17.7, we show a simple, naive strategy for changing size; just allocate space for the new number of elements and copy the old elements into the new space. However, if you resize often, that’s inefficient. In practice, if we change the size once, we usually do so many times. In particular, we rarely see just one push_back(). So, we can optimize our programs by anticipating such changes in size. In fact, all vector implementations keep track of both the number of elements and an amount of “free space” reserved for “future expansion.” For example:

```cpp
class Vector {
  // ...
private:
  int sz;       // number of elements
  double* elem; // address of first element
  int space;    // number of elements plus “free space”/slots for new elements
};
```

We can represent this graphically like this:

![](img/6af7720f6819df1efc73b9c641320024_517_0.png)

We number elements starting from 0, so sz (the number of elements) refers to one beyond the last element and space refers to one beyond the last allocated slot. The pointers shown are really elem+sz and elem+space.

When a Vector is first constructed, space==sz; that is, there is no “free space”:

![](img/6af7720f6819df1efc73b9c641320024_517_1.png)

We don’t start allocating extra slots until we begin changing the number of elements. Typically, space==sz, so there is no memory overhead unless we use push_back().

The default constructor for Vector sets its integer members to 0 and its pointer member to nullptr:

```cpp
Vector(): sz{0}, elem{nullptr}, space{0} {}
```

That gives

![](img/6af7720f6819df1efc73b9c641320024_518_0.png)

That one-beyond-the-end element is completely imaginary. The default constructor does no free-store allocation and occupies minimal storage (but see exercise 16).

Please note that our Vector illustrates techniques that can be used to implement a standard vector (and other data structures), but a fair amount of freedom is given to standard-library implementations so that std::vector on your system may use different techniques.

### 17.8.2 reserve() and capacity()

The most fundamental operation when we change sizes (that is, when we change the number of elements) is Vector::reserve(). That's the operation we use to add space for new elements:

```cpp
void Vector::reserve(int newalloc)
{
    if (newalloc <= space)        // never decrease allocation
        return;
    double * p = new double[newalloc]; // allocate new space
    for (int i = 0; i < sz; ++i)    // copy old elements
        p[i] = elem[i];
    delete[] elem;              // deallocate old space
    elem = p;
    space = newalloc;
}
```

Note that we don't initialize the elements of the reserved space. After all, we are just reserving space: using that space for elements is the job of push_back() and resize().

Obviously, the amount of free space available in a Vector can be of interest to a user, so we (like the standard) provide a member function for obtaining that information:

```cpp
int Vector::capacity() const { return space; }
```

That is, for a Vector called v, v.capacity()-v.size() is the number of elements we could push_back() to v without causing reallocation.

The standard-library vector never implicitly decreases its allocation. It assumes that if we ever needed an amount of memory, we are likely to do so again. In case we don't, v.shrink_to_fit() will reduce capacity to size().

### 17.8.3 resize()

Given reserve(), implementing resize() for our Vector is fairly simple. We have to handle several cases:

- The new size is larger than the old allocation.
- The new size is larger than the old size, but smaller than or equal to the old allocation.
- The new size is equal to the old size.
- The new size is smaller than the old size.

Let's see what we get:

```cpp
void Vector::resize(int newsize)
// make the vector have newsize elements
// initialize each new element with the default value 0.0

{
    reserve(newsize);
    for (int i = sz; i < newsize; ++i)     // initialize new elements
        elem[i] = 0;
    sz = newsize;
}
```

We let reserve() do the hard work of dealing with memory. The loop initializes new elements (if there are any).

We didn't explicitly deal with any cases here, but you can verify that all are handled correctly nevertheless.

> TRY THIS
>
> What cases do we need to consider (and test) if we want to convince ourselves that this resize() is correct? How about newsize == 0? How about newsize == -77?

### 17.8.4 push_back()

When we first think of it, push_back() may appear complicated to implement, but given reserve() it is quite simple:

```cpp
void Vector::push_back(double d)
// increase vector size by one; initialize the new element with d

{
    if (space == 0)             // start with space for 8 elements
        reserve(8);
    else if (sz == space)
        reserve(2 * space);     // get more space
    elem[sz] = d;             // add d at end
    ++sz;                     // increase the size (sz is the number of elements)
}
```

In other words, if we have no spare space, we double the size of the allocation. In practice that turns out to be a very good choice for the vast majority of uses of vector, and that's the strategy used by most implementations of std::vector.

### 17.8.5 Assignment

We can define vector assignment in several different ways. For example, we could have decided that assignment was legal only if the two vectors involved had the same number of elements.

However, in §17.4 we decided that vector assignment should have the general and arguably the most obvious meaning: after assignment v1=v2, the vector v1 is a copy of v2. Consider:

![](img/6af7720f6819df1efc73b9c641320024_520_0.png)

Obviously, we need to copy the elements as we did in §17.4.2, but what about the space space? Do we “copy” the “free space” at the end? We don’t; the new Vector will get a copy of the elements, but since we have no idea how that new Vector is going to be used, we don’t bother with extra space at the end:

![](img/6af7720f6819df1efc73b9c641320024_520_1.png)

The simplest implementation of that is:

- Allocate memory for a copy.
- Copy the elements.
- Delete the old allocation.
- Set the sz, elem, and space to the new values.

Like this:

```cpp
Vector& Vector::operator=(const Vector& a)
// like copy constructor, but we must deal with old elements
{
    double* p = new double[a.sz];        // allocate new space
    for (int i = 0; i < a.sz; ++i)         // copy elements
        p[i] = a.elem[i];
    delete[] elem;                       // deallocate old space
    space = sz = a.sz;                   // set new size
    elem = p;                            // set new elements
    return *this;                        // return self-reference
}
```

By convention, an assignment operator returns a reference to the object assigned to. The notation for that is `this`, which is explained in §15.8.

This implementation is correct, but when we look at it a bit, we realize that we do a lot of redundant allocation and deallocation. What if the `Vector` we assign to has more elements than the one we assign? What if the `Vector` we assign to has the same number of elements as the `Vector` we assign? In many applications, that last case is very common. In either case, we can just copy the elements into space already available in the target `Vector`:

```cpp
Vector& Vector::operator=(const Vector& a)
{
    if (this == &a)
        return *this;        // self-assignment, no work needed

    if (a.sz <= space) {       // enough space, no need for new allocation
        for (int i = 0; i < a.sz; ++i) // copy elements
            elem[i] = a.elem[i];
        sz = a.sz;
        return *this;
    }

    double* p = new double[a.sz];  // allocate new space
    for (int i = 0; i < a.sz; ++i)   // copy elements
        p[i] = a.elem[i];
    delete[] elem;                 // deallocate old space

    space = sz = a.sz;             // set new size
    elem = p;                      // set new elements
    return *this;                  // return a self-reference
}
```

Here, we first test for self-assignment (e.g., `v=v`); in that case, we just do nothing. That test is logically redundant but sometimes a significant optimization. It does, however, show a common use of the `this` pointer: checking if the argument `a` is the same object as the object for which a member function (here, `operator=()`) was called.

Please convince yourself that this code actually works if we remove the `this==&a` case. The `a.sz<=space` is also just an optimization. Please convince yourself that this code actually works if we remove the `a.sz<=space` case.

## 17.9 Our Vector so far

Now we have an almost real `Vector` of `doubles`:
