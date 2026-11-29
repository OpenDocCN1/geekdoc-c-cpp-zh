```
```cpp
public:
    using size_type = unsigned int;        // type used for vector sizes

    explicit vector(size_type n, const T& val = T(), const A& = A());

    vector(const vector& a);               // copy constructor
    vector& operator=(const vector& a);    // copy assignment

    vector(vector&& a);                    // move constructor
    vector& operator=(vector&& a);         // move assignment

    ~vector();

    size_type size() const { return space-elem; }
    size_type capacity() const { return last-elem; }
    void reserve(size_type n);             // increase capacity to n

    void resize(size_type n, const T& = {}); // increase size to n
    void push_back(const T&);              // add an element at the end

    // ...
};
```
```

Consider first a naive implementation of the constructor that initializes a **vector** to **n** elements initialized to **val**:

```
```cpp
template<class T, class A>
vector<T,A>::vector(size_type n, const T& val, const A& a) // warning: naive implementation
    :alloc(a)                         // copy the allocator
{
    elem = alloc.allocate(n);         // get memory for elements (§34.4)
    space = last = elem+n;
    for (T* p = elem; p!=last; ++p)
        a.construct(p,val);           // construct copy of val in *p (§34.4)
}
```
```

There are two potential sources of exceptions here:

+   1. **allocate()** may throw an exception if no memory is available.
+   2. **T**'s copy constructor may throw an exception if it can't copy **val**.

What about the copy of the allocator? We can imagine that it throws, but the standard specifically requires that it does not do that (§iso.17.6.3.5). Anyway, I have written the code so that it wouldn't matter if it did.

In both cases of a **throw**, no **vector** object is created, so **vector**'s destructor is not called (§13.3). When **allocate()** fails, the **throw** will exit before any resources are acquired, so all is well.

When **T**'s copy constructor fails, we have acquired some memory that must be freed to avoid memory leaks. Worse still, the copy constructor for **T** might throw an exception after correctly constructing a few elements but before constructing them all. These **T** objects may own resources that then would be leaked.