
template <class T>
bool operator<(nullptr_t, const shared_ptr<T>& y) noexcept;
template <class T>
bool operator==(const shared_ptr<T>& x, nullptr_t) noexcept;
template <class T>
bool operator==(nullptr_t, const shared_ptr<T>& y) noexcept;

// 20.7.2.2.8, shared_ptr specialized algorithms:
template <class T> void swap(shared_ptr<T>& a, shared_ptr<T>& b) noexcept;

// 20.7.2.2.9, shared_ptr casts:
template<class T, class U>
shared_ptr<T> static_pointer_cast(shared_ptr<U> const& r) noexcept;
template<class T, class U>
shared_ptr<T> dynamic_pointer_cast(shared_ptr<U> const& r) noexcept;
template<class T, class U>
shared_ptr<T> const_pointer_cast(shared_ptr<U> const& r) noexcept;

// 20.7.2.2.10, shared_ptr get deleter:
template<class D, class T> D* get_deleter(shared_ptr<T> const& p) noexcept;

// 20.7.2.2.11, shared_ptr I/O:
template<class E, class T, class Y>
basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, shared_ptr<T> const& p);

// 20.7.2.3, class template weak_ptr:
template<class T> class weak_ptr;

// 20.7.2.3.6, weak_ptr specialized algorithms:
template <class T> void swap(weak_ptr<T>& a, weak_ptr<T>& b) noexcept;

// 20.7.2.3.7, class template owner_less:
template<class T> class owner_less;

// 20.7.2.4, class template enable_shared_from_this:
template<class T> class enable_shared_from_this;

// 20.7.2.5, shared_ptr atomic access:
template<class T>
bool atomic_is_lock_free(const shared_ptr<T>* p);

template<class T>
shared_ptr<T> atomic_load(const shared_ptr<T>* p);
template<class T>
shared_ptr<T> atomic_load_explicit(const shared_ptr<T>* p, memory_order mo);

template<class T>
void atomic_store(shared_ptr<T>* p, shared_ptr<T> r);
template<class T>
void atomic_store_explicit(shared_ptr<T>* p, shared_ptr<T> r, memory_order mo);

template<class T>
shared_ptr<T> atomic_exchange(shared_ptr<T>* p, shared_ptr<T> r);
template<class T>
shared_ptr<T> atomic_exchange_explicit(shared_ptr<T>* p, shared_ptr<T> r,
memory_order mo);

template<class T>
bool atomic_compare_exchange_weak(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w);
template<class T>
bool atomic_compare_exchange_strong(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w);
template<class T>
bool atomic_compare_exchange_explicit(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w,
    memory_order success, memory_order failure);
template<class T>
bool atomic_compare_exchange_strong_explicit(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w,
    memory_order success, memory_order failure);

// 20.7.2.6 hash support
template <class T> struct hash;
template <class T, class D> struct hash<unique_ptr<T, D> >;
template <class T> struct hash<shared_ptr<T> >;

// D.10, auto_ptr (deprecated)
template <class X> class auto_ptr;

## 20.6.3 Pointer traits [pointer.traits]

1 The class template pointer_traits supplies a uniform interface to certain attributes of pointer-like types.

```
namespace std {
template <class Ptr> struct pointer_traits {
    typedef Ptr pointer;
    typedef see below element_type;
    typedef see below difference_type;

    template <class U> using rebind = see below;

    static pointer pointer_to(see below r);
};
}
```

```
template <class T> struct pointer_traits<T*> {
    typedef T* pointer;
    typedef T element_type;
    typedef ptrdiff_t difference_type;

    template <class U> using rebind = U*;

    static pointer pointer_to(see below r) noexcept;
};
}
```

### 20.6.3.1 Pointer traits member types [pointer.traits.types]

```
typedef see below element_type;
```

Type: `Ptr::element_type` if such a type exists; otherwise, `T` if `Ptr` is a class template instantiation of the form `SomePointer<T, Args>`, where `Args` is zero or more type arguments; otherwise, the specialization is ill-formed.
`typedef see below difference_type;`
Type: `Ptr::difference_type` if such a type exists; otherwise, `std::ptrdiff_t`.
`template <class U> using rebind = see below;`
Alias template: `Ptr::rebind<U>` if such a type exists; otherwise, `SomePointer<U, Args>` if `Ptr` is a class template instantiation of the form `SomePointer<T, Args>`, where `Args` is zero or more type arguments; otherwise, the instantiation of `rebind` is ill-formed.

### 20.6.3.2 Pointer traits member functions

`static pointer pointer_traits::pointer_to(see below r);`
`static pointer pointer_traits<T*>::pointer_to(see below r) noexcept;`
Remark: if `element_type` is (possibly cv-qualified) `void`, the type of `r` is unspecified; otherwise, it is `T&`.
Returns: The first template function returns a dereferenceable pointer to `r` obtained by calling `Ptr::pointer_to(r)`; an instantiation of this function is ill-formed if `Ptr` does not have a matching `pointer_to` static member function. The second template function returns `std::addressof(r)`.

## 20.6.4 Pointer safety

A complete object is declared reachable while the number of calls to `declare_reachable` with an argument referencing the object exceeds the number of calls to `undeclare_reachable` with an argument referencing the object.
`void declare_reachable(void *p);`
Requires: `p` shall be a safely-derived pointer (3.7.4.3) or a null pointer value.
Effects: If `p` is not null, the complete object referenced by `p` is subsequently declared reachable (3.7.4.3).
Throws: May throw `std::bad_alloc` if the system cannot allocate additional memory that may be required to track objects declared reachable.
`template <class T> T *undeclare_reachable(T *p);`
Requires: If `p` is not null, the complete object referenced by `p` shall have been previously declared reachable, and shall live (3.8) from the time of the call until the last `undeclare_reachable(p)` call on the object.
Returns: A safely derived copy of `p` which shall compare equal to `p`.
Throws: Nothing.
[Note: It is expected that calls to `declare_reachable(p)` will consume a small amount of memory in addition to that occupied by the referenced object until the matching call to `undeclare_reachable(p)` is encountered. Long running programs should arrange that calls are matched. — end note]
`void declare_no_pointers(char *p, size_t n);`
Requires: No bytes in the specified range are currently registered with `declare_no_pointers()`. If the specified range is in an allocated object, then it must be entirely within a single allocated object. The object must be live until the corresponding `undeclare_no_pointers()` call. [Note: In a garbage-collecting implementation, the fact that a region in an object is registered with `declare_no_pointers()` should not prevent the object from being collected. — end note]

Effects: The n bytes starting at p no longer contain traceable pointer locations, independent of their type. Hence pointers located there may not be dereferenced if the object they point to was created by global operator `new` and not previously declared reachable. [Note: This may be used to inform a garbage collector or leak detector that this region of memory need not be traced. — end note]

Throws: Nothing.

[Note: Under some conditions implementations may need to allocate memory. However, the request can be ignored if memory allocation fails. — end note]

```
void undeclare_no_pointers(char * p, size_t n);
```

Requires: The same as most previously have been passed to `declare_no_pointers()`.

Effects: Unregisters a range registered with `declare_no_pointers()` for destruction. It must be called before the lifetime of the object ends.

```
pointer_safety get_pointer_safety() noexcept;
```

Returns: `pointer_safety::strict` if the implementation has strict pointer safety (3.7.4.3). It is implementation defined whether `get_pointer_safety` returns `pointer_safety::relaxed` or `pointer_safety::preferred` if the implementation has relaxed pointer safety.229

## 20.6.5 Align [ptr.align]

```
void *align(std::size_t alignment, std::size_t size,
         void *&ptr, std::size_t& space);
```

- 1. Effects: If it is possible to fit size bytes of storage aligned by alignment into the buffer pointed to by ptr with length space, the function updates ptr to point to the first possible address of such storage and decreases space by the number of bytes used for alignment. Otherwise, the function does nothing.

- 2. Requires:
  - alignment shall be a fundamental alignment value or an extended alignment value supported by the implementation in this context
  - ptr shall point to contiguous storage of at least space bytes

- 3. Returns: A null pointer if the requested aligned buffer would not fit into the available space, otherwise the adjusted value of ptr.

- 4. [Note: The function updates its ptr and space arguments so that it can be called repeatedly with possibly different alignment and size arguments for the same buffer.

229) `pointer_safety::preferred` might be returned to indicate that a leak detector is running so that the program can avoid spurious leak reports.
