# unique_ptr and C-Style Arrays

A unique_ptr is suitable to store a dynamically allocated old C-style array. The following example creates a unique_ptr that holds a dynamically allocated C-style array of ten integers:

```
auto myVariableSizedArray = make_unique<int[]>(10);
```

Even though it is possible to use a unique_ptr to store a dynamically allocated C-style array, it’s recommended to use a Standard Library container instead, such as std::array or std::vector.

# Custom Deleters

By default, unique_ptr uses the standard new and delete operators to allocate and deallocate memory. You can change this behavior as follows:

```
int* malloc_int(int value)
{
    int* p = (int*)malloc(sizeof(int));
    *p = value;
    return p;
}

int main()
{
    unique_ptr<int, decltype(free)*> myIntSmartPtr(malloc_int(42), free);
    return 0;
}
```

This code allocates memory for an integer with malloc_int(). The unique_ptr deallocates the memory by calling the standard free() function. As said before, in C++ you should never use malloc(), but new instead. However, this feature of unique_ptr is available because it is useful to manage other resources instead of just memory. For example, it can be used to automatically close a file or network socket or anything when the unique_ptr goes out of scope.

Unfortunately, the syntax for a custom deleter with unique_ptr is a bit clumsy. You need to specify the type of your custom deleter as a template type parameter. In this example, decltype(free) is used which returns the type of free(). The template type parameter should be the type of a pointer to a function, so an additional * is appended, as in decltype(free)*. Using a custom deleter with shared_ptr is much easier. The following section on shared_ptr demonstrates how to use a shared_ptr to automatically close a file when it goes out of scope.

# shared_ptr

You use shared_ptr in a similar way to unique_ptr. To create one, you use make_shared(), which is more efficient than creating a shared_ptr directly. Here’s an example:

```
auto mySimpleSmartPtr = make_shared<Simple>();
```

WARNING Always use make_shared() to create a shared_ptr.