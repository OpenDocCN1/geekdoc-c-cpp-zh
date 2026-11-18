
extern "C" int at_quick_exit(void (*f)(void)) noexcept;
extern "C++" int at_quick_exit(void (*f)(void)) noexcept;

9 Effects: The `at_quick_exit()` functions register the function pointed to by `f` to be called without arguments when `quick_exit` is called. It is unspecified whether a call to `at_quick_exit()` that does not happen before (1.10) all calls to `at_quick_exit` will succeed. [Note: The `at_quick_exit()` functions do not introduce a data race (17.6.5.9). — end note] [Note: The order of registration may be indeterminate if `at_quick_exit` was called from more than one thread. — end note] [Note: The `at_quick_exit` registrations are distinct from the `atexit` registrations, and applications may need to call both registration functions with the same argument. — end note]

10 Implementation limits The implementation shall support the registration of at least 32 functions.

11 Returns: Zero if the registration succeeds, non-zero if it fails.

[noreturn] void quick_exit(int status) noexcept;

12 Effects: Functions registered by calls to `at_quick_exit` are called in the reverse order of their registration, except that a function shall be called after any previously registered functions that had already been called at the time it was registered. Objects shall not be destroyed as a result of calling `quick_exit`. If control leaves a registered function called by `quick_exit` because the function does not provide a handler for a thrown exception, `terminate()` shall be called. [Note: `at_quick_exit` may call a registered function from a different thread than the one that registered it, so registered functions should not rely on the identity of objects with thread storage duration. — end note] After calling registered functions, `quick_exit` shall call `_Exit(status)`. [Note: The standard file buffers are not flushed. See: ISO C 7.20.4.4. — end note]

SEE ALSO: 3.6, 3.6.3, ISO C 7.20.4.4.

## 18.6 Dynamic memory management

[support.dynamic]

1 The header `<new>` defines several functions that manage the allocation of dynamic storage in a program. It also defines components for reporting storage management errors.

### Header `<new>` synopsis

```
namespace std {
class bad_alloc;
class bad_array_new_length;
struct nothrow_t {};
extern const nothrow_t nothrow;
typedef void (*new_handler)();
new_handler get_new_handler() noexcept;
new_handler set_new_handler(new_handler new_p) noexcept;
}

void* operator new(std::size_t size);
void* operator new(std::size_t size, const std::nothrow_t&) noexcept;
void operator delete(void* ptr) noexcept;
void operator delete(void* ptr, const std::nothrow_t&) noexcept;
void* operator new[](std::size_t size);
void* operator new[](std::size_t size, const std::nothrow_t&) noexcept;
void operator delete[](void* ptr) noexcept;
void operator delete[](void* ptr, const std::nothrow_t&) noexcept;

void* operator new (std::size_t size, void* ptr) noexcept;
void* operator new[](std::size_t size, void* ptr) noexcept;
void operator delete (void* ptr, void*) noexcept;
void operator delete[](void* ptr, void*) noexcept;
```

SEE ALSO: 1.7, 3.7.4, 5.3.4, 5.3.5, 12.5, 20.6.

### 18.6.1 Storage allocation and deallocation

Except where otherwise specified, the provisions of (3.7.4) apply to the library versions of operator new and operator delete.

### 18.6.1.1 Single-object forms

```
void* operator new(std::size_t size);
```

- 1. Effects: The allocation function (3.7.4.1) called by a new-expression (5.3.4) to allocate size bytes of storage suitably aligned to represent any object of that size.

- 2. Replaceable: A C++ program may define a function with this function signature that displaces the default version defined by the C++ standard library.

- 3. Required behavior: Return a non-null pointer to suitably aligned storage (3.7.4), or else throw a bad_alloc exception. This requirement is binding on a replacement version of this function.

- 4. Default behavior:
  - Executes a loop: Within the loop, the function first attempts to allocate the requested storage. Whether the attempt involves a call to the Standard C library function malloc is unspecified.
  - Returns a pointer to the allocated storage if the attempt is successful. Otherwise, if the current new_handler (18.6.2.5) is a null pointer value, throws bad_alloc.
  - Otherwise, the function calls the current new_handler function (18.6.2.3). If the called function returns, the loop repeats.
  - The loop terminates when an attempt to allocate the requested storage is successful or when a called new_handler function does not return.

```
void* operator new(std::size_t size, const std::nothrow_t&) noexcept;
```

- 5. Effects: Same as above, except that it is called by a placement version of a new-expression when a C++ program prefers a null pointer result as an error indication, instead of a bad_alloc exception.

- 6. Replaceable: A C++ program may define a function with this function signature that displaces the default version defined by the C++ standard library.

- 7. Required behavior: Return a non-null pointer to suitably aligned storage (3.7.4), or else return a null pointer. This nothrow version of operator new returns a pointer obtained as if acquired from the (possibly replaced) ordinary version. This requirement is binding on a replacement version of this function.

- 8. Default behavior: Calls operator new(size). If the call returns normally, returns the result of that call. Otherwise, returns a null pointer.

- 9. [ Example:
  - T* p1 = new T; // throws bad_alloc if it fails
  - T* p2 = new(nothrow) T; // returns 0 if it fails
  - — end example]

```
void operator delete(void* ptr) noexcept;
```

- Effects: The deallocation function (3.7.4.2) called by a delete-expression to render the value of ptr invalid.
- Replaceable: a C++ program may define a function with this function signature that displaces the default version defined by the C++ standard library.
- Requires: ptr shall be a null pointer or its value shall be a value returned by an earlier call to the (possibly replaced) operator new(std::size_t) or operator new(std::size_t, const std::nothrow_t&) which has not been invalidated by an intervening call to operator delete(void*).
- Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
- Default behavior: If ptr is null, does nothing. Otherwise, reclaims the storage allocated by the earlier call to operator new.
- Remarks: It is unspecified under what conditions part or all of such reclaimed storage will be allocated by subsequent calls to operator new or any of calloc, malloc, or realloc, declared in <cstdlib>.

```
void operator delete(void* ptr, const std::nothrow_t&) noexcept;
```

- Effects: The deallocation function (3.7.4.2) called by the implementation to render the value of ptr invalid when the constructor invoked from a nothrow placement version of the new-expression throws an exception.
- Replaceable: a C++ program may define a function with this function signature that displaces the default version defined by the C++ standard library.
- Requires: If an implementation has strict pointer safety (3.7.4.3) then ptr shall be a safely-derived pointer.
- Default behavior: calls operator delete(ptr).

### 18.6.1.2 Array forms

```
void* operator new[](std::size_t size);
```

- Effects: The allocation function (3.7.4.1) called by the array form of a new-expression (5.3.4) to allocate size bytes of storage suitably aligned to represent any array object of that size or smaller.226)
- Replaceable: a C++ program can define a function with this function signature that displaces the default version defined by the C++ standard library.
- Required behavior: Same as for operator new(std::size_t). This requirement is binding on a replacement version of this function.
- Default behavior: Returns operator new(size).

```
void* operator new[](std::size_t size, const std::nothrow_t&) noexcept;
```

- Effects: Same as above, except that it is called by a placement version of a new-expression when a C++ program prefers a null pointer result as an error indication, instead of a bad_alloc exception.

226) It is not the direct responsibility of operator new[](std::size_t) or operator delete[](void*) to note the repetition count or element size of the array. Those operations are performed elsewhere in the array new and delete expressions. The array new expression, may, however, increase the size argument to operator new[](std::size_t) to obtain space to store supplemental information.
