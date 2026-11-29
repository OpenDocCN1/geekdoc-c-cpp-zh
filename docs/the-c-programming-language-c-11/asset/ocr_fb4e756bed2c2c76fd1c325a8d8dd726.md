“Resource Acquisition Is Initialization” technique (§13.3) can be used to reduce the amount of code that must be written and to make the code more stylized. In this case, the key resource required by the vector is memory to hold its elements. By providing an auxiliary class to represent the notion of memory used by a vector, we can simplify the code and decrease the chances of accidentally forgetting to release it:

```
```cpp
template<class T, class A = allocator<T>> >
struct vector_base {        // memory structure for vector
    A alloc;            // allocator
    T* elem;            // start of allocation
    T* space;           // end of element sequence, start of space allocated for possible expansion
    T* last;            // end of allocated space

    vector_base(const A& a, typename A::size_type n)
        :alloc(a), elem(alloc.allocate(n)), space(elem+n), last(elem+n) { }
    ~vector_base() { alloc.deallocate(elem,last-elem); }

    vector_base(const vector_base&) = delete;        // no copy operations
    vector_base& operator=(const vector_base&) = delete;

    vector_base(vector_base&&);                    // move operations
    vector_base& operator=(vector_base&&);
};
```
```

As long as elem and last are correct, vector_base can be destroyed. Class vector_base deals with memory for a type T, not objects of type T. Consequently, a user of vector_base must construct all objects explicitly in the allocated space and later destroy all constructed objects in a vector_base before the vector_base itself is destroyed.

The vector_base is designed exclusively to be part of the implementation of vector. It is always hard to predict where and how a class will be used, so I made sure that a vector_base can’t be copied and also that a move of a vector_base properly transfers ownership of the memory allocated for elements:

```
```cpp
template<class T, class A>
vector_base<T,>::vector_base(vector_base&& a)
    :alloc(a.alloc),
    elem(a.elem),
    space(a.space),
    last(a.space)
{
    a.elem = a.space = a.last = nullptr;    // no longer owns any memory
}

template<class T, class A>
vector_base<T,A>& vector_base<T,A>::operator=(vector_base&& a)
{
    swap(*this,a);
    return *this;
}
```
```