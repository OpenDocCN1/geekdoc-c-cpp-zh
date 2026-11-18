Replaceable: A C++ program can define a function with this function signature that displaces the default version defined by the C++ standard library.
Required behavior: Return a non-null pointer to suitably aligned storage (3.7.4), or return a null pointer. This requirement is binding on a replacement version of this function.
Default behavior: Calls operator new[](size). If the call returns normally, returns the result of that call. Otherwise, returns a null pointer.

```
void operator delete[](void* ptr) noexcept;
```

Effects: The deallocation function (3.7.4.2) called by the array form of a delete-expression to render the value of ptr invalid.
Replaceable: A C++ program can define a function with this function signature that displaces the default version defined by the C++ standard library.
Requires: ptr shall be a null pointer or its value shall be the value returned by an earlier call to operator new[](std::size_t) or operator new[](std::size_t,const std::nothrow_t&) which has not been invalidated by an intervening call to operator delete[](void*).
Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
Default behavior: Calls operator delete(ptr).

```
void operator delete[](void* ptr, const std::nothrow_t&) noexcept;
```

Effects: The deallocation function (3.7.4.2) called by the implementation to render the value of ptr invalid when the constructor invoked from a nothrow placement version of the array new-expression throws an exception.
Replaceable: A C++ program may define a function with this function signature that displaces the default version defined by the C++ standard library.
Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
Default behavior: calls operator delete[](ptr).

# 18.6.1.3 Placement forms

These functions are reserved, a C++ program may not define functions that displace the versions in the Standard C++ library (17.6.4). The provisions of (3.7.4) do not apply to these reserved placement forms of operator new and operator delete.

```
void* operator new(std::size_t size, void* ptr) noexcept;
```

Returns: ptr.
Remarks: Intentionally performs no other action.

[Example: This can be useful for constructing an object at a known address:
void* place = operator new(sizeof(Something));
Something* p = new (place) Something();
—end example]

```
void* operator new[](std::size_t size, void* ptr) noexcept;
```

§ 18.6.1.3