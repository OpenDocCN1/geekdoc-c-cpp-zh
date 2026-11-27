
by an earlier call to a (possibly replaced) operator new(std::size_t) or operator new(std::size_t, std::align_val_t) which has not been invalidated by an intervening call to operator delete.

- 22 Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
- 23 Requires: If the alignment parameter is not present, ptr shall have been returned by an allocation function without an alignment parameter. If present, the alignment argument shall equal the alignment argument passed to the allocation function that returned ptr.
- 24 Default behavior: Calls operator delete(ptr), or operator delete(ptr, alignment), respectively.

## 18.6.2.2 Array forms [new.delete.array]

```
void* operator new[](std::size_t size);
void* operator new[](std::size_t size, std::align_val_t alignment);
```

- 1 Effects: The allocation functions (3.7.4.1) called by the array form of a new-expression (5.3.4) to allocate size bytes of storage. The second form is called for a type with new-extended alignment, and allocates storage with the specified alignment. The first form is called otherwise, and allows storage suitably aligned to represent any array object of that size or smaller, provided the object's type does not have new-extended alignment.218)
- 2 Replaceable: A C++ program may define functions with either of these function signatures, and thereby displace the default versions defined by the C++ standard library.
- 3 Required behavior: Same as for the corresponding single-object forms. This requirement is binding on any replacement versions of these functions.
- 4 Default behavior: Returns operator new(size), or operator new(size, alignment), respectively.

```
void* operator new[](std::size_t size, const std::nothrow_t&) noexcept;
void* operator new[](std::size_t size, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

- 5 Effects: Same as above, except that these are called by a placement version of a new-expression when a C++ program prefers a null pointer result as an error indication, instead of a bad_alloc exception.
- 6 Replaceable: A C++ program may define functions with either of these function signatures, and thereby displace the default versions defined by the C++ standard library.
- 7 Required behavior: Return a non-null pointer to suitably aligned storage (3.7.4), or else return a null pointer. Each of these nothrow versions of operator new[] returns a pointer obtained as if acquired from the (possibly replaced) corresponding non-placement function. This requirement is binding on any replacement versions of these functions.
- 8 Default behavior: Calls operator new[](size), or operator new[](size, alignment), respectively. If the call returns normally, returns the result of that call. Otherwise, returns a null pointer.

```
void operator delete[](void* ptr) noexcept;
void operator delete[](void* ptr, std::size_t size) noexcept;
void operator delete[](void* ptr, std::size_t size, std::align_val_t alignment) noexcept;
void operator delete[](void* ptr, std::size_t size, std::align_val_t alignment) noexcept;
```

- 9 Effects: The deallocation functions (3.7.4.2) called by the array form of a delete-expression to render the value of ptr invalid.
- 10 Replaceable: A C++ program may define functions with any of these function signatures, and thereby displace the default versions defined by the C++ standard library. If a function without a size parameter is defined, the program should also define the corresponding function with a size parameter. If a function with a size parameter is defined, the program shall also define the corresponding version without the size parameter. [Note: The default behavior below may change in the future, which will require replacing both deallocation functions when replacing the allocation function. — end note ]
- 11 Requires: ptr shall be a null pointer or its value shall represent the address of a block of memory allocated by an earlier call to a (possibly replaced) operator new[](std::size_t) or operator new[](std::size_t, std::align_val_t) which has not been invalidated by an intervening call to operator delete[].
- 12 Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
- 13 Requires: If the alignment parameter is not present, ptr shall have been returned by an allocation function without an alignment parameter. If present, the alignment argument shall equal the alignment argument passed to the allocation function that returned ptr. If present, the size argument shall equal the size argument passed to the allocation function that returned ptr.
- 14 Required behavior: A call to an operator delete[] with a size parameter may be changed to a call to the corresponding operator delete[] without a size parameter, without affecting memory allocation. [Note: A conforming implementation is for operator delete[](void* ptr, std::size_t size) to simply call operator delete[](ptr). — end note]
- 15 Default behavior: The functions that have a size parameter forward their other parameters to the corresponding function without a size parameter. The functions that do not have a size parameter forward their parameters to the corresponding operator delete (single-object) function.

```
void operator delete[](void* ptr, const std::nothrow_t&) noexcept;
void operator delete[](void* ptr, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

- 16 Effects: The deallocation functions (3.7.4.2) called by the implementation to render the value of ptr invalid when the constructor invoked from a nothrow placement version of the array new-expression throws an exception.
- 17 Replaceable: A C++ program may define functions with either of these function signatures, and thereby displace the default versions defined by the C++ standard library.
- 18 Requires: ptr shall be a null pointer or its value shall represent the address of a block of memory allocated by an earlier call to a (possibly replaced) operator new[](std::size_t) or operator new[](std::size_t, std::align_val_t) which has not been invalidated by an intervening call to operator delete[].
- 19 Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
- 20 Requires: If the alignment parameter is not present, ptr shall have been returned by an allocation function without an alignment parameter. If present, the alignment argument shall equal the alignment argument passed to the allocation function that returned ptr.
- 21 Default behavior: Calls operator delete[](ptr), or operator delete[](ptr, alignment), respectively.

## 18.6.2.3 Non-allocating forms [new.delete.placement]

- 1 These functions are reserved; a C++ program may not define functions that displace the versions in the C++ standard library (17.5.4). The provisions of 3.7.4 do not apply to these reserved placement forms of operator new and operator delete.

```
void* operator new(std::size_t size, void* ptr) noexcept;
```

Returns: ptr.

Remarks: Intentionally performs no action.

[ Example: This can be useful for constructing an object at a known address:
 void* place = operator new(sizeof(Something));
 Something* p = new (place) Something();
 — end example ]

```
void* operator new[](std::size_t size, void* ptr) noexcept;
```

Returns: ptr.

Remarks: Intentionally performs no action.

```
void operator delete(void* ptr, void*) noexcept;
```

Effects: Intentionally performs no action.

Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.

Remarks: Default function called when any part of the initialization in a placement new-expression that invokes the library's non-array placement operator new terminates by throwing an exception (5.3.4).

```
void operator delete[](void* ptr, void*) noexcept;
```

Effects: Intentionally performs no action.

Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.

Remarks: Default function called when any part of the initialization in a placement new-expression that invokes the library's array placement operator new terminates by throwing an exception (5.3.4).

## 18.6.2.4 Data races [new.delete.dataraces]

```
[new.delete.dataraces]
```

- 1 For purposes of determining the existence of data races, the library versions of operator new, user replacement versions of global operator new, the C standard library functions aligned_alloc, calloc, and malloc, the library versions of operator delete, user replacement versions of operator delete, the C standard library function free, and the C standard library function realloc shall not introduce a data race (17.5.5.9). Calls to these functions that allocate or deallocate a particular unit of storage shall occur in a single total order, and each such deallocation call shall happen before (1.10) the next allocation (if any) in this order.

## 18.6.3 Storage allocation errors [alloc.errors]

```
[alloc.errors]
```

### 18.6.3.1 Class bad_alloc [bad.alloc]

```
[bad.alloc]
```

```
namespace std {
class bad_alloc : public exception {
public:
 bad_alloc() noexcept;
 bad_alloc(const bad_alloc&) noexcept;
 bad_alloc& operator=(const bad_alloc&) noexcept;
 const char* what() const noexcept override;
};
}
```

- 1 The class bad_alloc defines the type of objects thrown as exceptions by the implementation to report a failure to allocate storage.

```
bad_alloc() noexcept;
```
