```
void* operator new[](size_t); // allocate space for array
void operator delete[][void* p]; // if (p) deallocate space allocated using operator new[](p)
```

When operator `new` needs to allocate space for an object, it calls `operator new()` to allocate a suitable number of bytes. Similarly, when operator `new` needs to allocate space for an array, it calls `operator new[]()`.

The standard implementations of `operator new()` and `operator new[]()` do not initialize the memory returned.

The allocation and deallocation functions deal in untyped and uninitialized memory (often called “raw memory”), as opposed to typed objects. Consequently, they take arguments or return values of type `void*`. The operators `new` and `delete` handle the mapping between this untyped-memory layer and the typed-object layer.

What happens when `new` can find no store to allocate? By default, the allocator throws a standard-library `bad_alloc` exception (for an alternative, see §11.2.4.1). For example:

```
void f()
{
    vector<char*> v;
    try {
        for (;;) {
            char* p = new char[10000]; // acquire some memory
            v.push_back(p); // make sure the new memory is referenced
            p[0] = 'x'; // use the new memory
        }
    }
    catch(bad_alloc) {
        cerr << "Memory exhausted!\n";
    }
}
```

However much memory we have available, this will eventually invoke the `bad_alloc` handler. Please be careful: the `new` operator is not guaranteed to throw when you run out of physical main memory. So, on a system with virtual memory, this program can consume a lot of disk space and take a long time doing so before the exception is thrown.

We can specify what `new` should do upon memory exhaustion; see §30.4.1.3.

In addition to the functions defined in `<new>`, a user can define `operator new()`, etc., for a specific class (§19.2.5). Class members `operator new()`, etc., are found and used in preference to the ones from `<new>` according to the usual scope rules.

# 11.2.4 Overloading new

By default, operator `new` creates its object on the free store. What if we wanted the object allocated elsewhere? Consider a simple class:

```
class X {
public:
    X(int);
    // ...
};
```