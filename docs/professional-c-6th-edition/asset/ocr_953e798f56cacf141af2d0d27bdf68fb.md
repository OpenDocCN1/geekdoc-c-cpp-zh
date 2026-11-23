memory of the new size, copying all of the old data to the new location, and deleting the original block. This approach is extremely dangerous in C++ because user-defined objects will not respond well to bitwise copying.

> WARNING Never use realloc() in C++! It is not your friend.

# Arrays of Objects

Arrays of objects are no different than arrays of primitive/fundamental types, except for how their elements are initialized. When you use new[N] to allocate an array of N objects, enough space is allocated for N contiguous blocks where each block is large enough for a single object. For an array of objects, new[] automatically calls the zero-argument (= default) constructor for each of the objects, while an array of primitive types by default has uninitialized elements. In this way, allocating an array of objects using new[] returns a pointer to an array of fully constructed and initialized objects.

For example, consider the following class:

```
class Simple
{
    public:
        Simple() { println("Simple constructor called!"); }
        ~Simple() { println("Simple destructor called!"); }
};
```

If you allocate an array of four Simple objects, the Simple constructor is called four times.

```
Simple* mySimpleArray { new Simple[4] };
```

Figure 7.7 shows the memory diagram for this array. As you can see, it is no different than an array of basic types.

![](bbox=[0.105, 0.625, 0.555, 0.745])

# Deleting Arrays

When you allocate memory with new[] (i.e., the array version of new), you must release it with delete[] (i.e., the array version of delete). This version automatically destructs the objects in the array in addition to releasing the memory associated with them.

```
Simple* mySimpleArray { new Simple[4] };
```

```
// Use mySimpleArray...
```