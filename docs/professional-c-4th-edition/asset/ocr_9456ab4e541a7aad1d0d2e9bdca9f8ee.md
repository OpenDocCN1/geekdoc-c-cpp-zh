# EMULATING FUNCTION PARTIAL SPECIALIZATION WITH OVERLOADING

The C++ standard does not permit partial template specialization of functions. Instead, you can overload the function with another template. The difference is subtle. Suppose that you want to write a specialization of the Find() function, presented in Chapter 12, that dereferences the pointers to use operator== directly on the objects pointed to. Following the syntax for class template partial specialization, you might be tempted to write this:

```
template <typename T>
size_t Find<T*>(T* const* value, T* const* arr, size_t size)
{
    for (size_t i = 0; i < size; i++) {
        if (*arr[i] == *value) {
            return i; // Found it; return the index
        }
    }
    return NOT_FOUND; // failed to find it; return NOT_FOUND
}
```

However, that syntax declares a partial specialization of the function template, which the C++ standard does not allow. The correct way to implement the behavior you want is to write a new template for Find(). The difference might seem trivial and academic, but you won't compile otherwise.

```
template <typename T>
size_t Find(T* const* value, T* const* arr, size_t size)
{
    for (size_t i = 0; i < size; i++) {
        if (*arr[i] == *value) {
            return i; // Found it; return the index
        }
    }
    return NOT_FOUND; // failed to find it; return NOT_FOUND
}
```

Note that the first parameter to this version of Find() is T* const*. This is done to make it symmetric with the original Find() function template, which accepts a const T& as a first parameter. However, in this case, using T* instead of T* const* for the first parameter of the partial specialization of Find() works well.

You can define in one program the original Find() template, the overloaded Find() for partial specialization on pointer types, the complete specialization for const char*, and the overloaded Find() just for const char*. The compiler selects the appropriate version to call based on its deduction rules.

> NOTE Between all overloaded versions, function template specializations, and specific function template instantiations, the compiler always chooses the “most specific” one to call. If a non-template version is just as specific as a function template instantiation, then the compiler prefers the non-template version.