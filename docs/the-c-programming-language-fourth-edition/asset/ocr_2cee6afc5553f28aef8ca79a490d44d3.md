```
```cpp
typename Obj_holder<array<double ,200>>::type v2; // the array goes
on the free store

// ...

*v1 = 7.7;

// Scoped provides pointer-like access (* and [])

v2[77] = 9.9;

// On_heap provides pointer-like access (* and [])

// ...
}
```
```

The Obj_holder example is not hypothetical. For example, the C++ standard contains the following comment in its definition of the function type (§33.5.3) for holding function-like entities: “Implementations are encouraged to avoid the use of dynamically allocated memory for small callable objects, for example, where f’s target is an object holding only a pointer or reference to an object and a member function pointer” (§iso.20.8.11.2.1). It would be hard to follow that advice without something like Obj_holder.

How are Scoped and On_heap implemented? Their implementations are trivial and do not involve any metaprogramming, but here they are:

```
```cpp
template<typename T>

struct On_heap {

On_heap() :p(new T) {} // allocate

~On_heap() { delete p; } // deallocate

T& operator*() { return *p; }
```
```