
## Operations

### allocator::allocator()

- The default constructor.
- Creates an allocator object.
- No longer required since C++11 (however, at least one non-copy/non-converting constructor must exist).

### allocator::allocator(const allocator& a)

- The copy constructor.
- Copies an allocator object so that storage allocated from the original and from the copy can be deallocated via the other.

### allocator::allocator(allocator&& a)

- The move constructor.
- If it is not provided, the copy constructor is used.
- Moves an allocator object so that storage allocated from a can be deallocated via *this.
- Provided since C++11.

### allocator::~allocator()

- The destructor.
- Destroys an allocator object.

### pointer allocator::address(reference value)
### const_pointer allocator::address(const_reference value)

- The first form returns a nonconstant pointer to the nonconstant value.
- The second form returns a constant pointer to the constant value.
- No longer required since C++11.

### size_type allocator::max_size()

- Returns the largest value that can be passed meaningfully to allocate() to allocate storage.
- Default: `std::numeric_limits<allocator::size_type>::max()`.

### pointer allocator::allocate(size_type num)
### pointer allocator::allocate(size_type num, allocator<void>::const_pointer hint)

- Both forms return storage for num elements of type T.
- The elements are not constructed/initialized (no constructors are called).
- The optional second argument has an implementation-specific meaning. For example, it may be used by an implementation to help improve performance.
- If num equals 0, the return value is unspecified.

### void allocator::deallocate(pointer p, size_type num)

- Frees the storage to which p refers.
- The storage of p has to be allocated by allocate() of the same or an equal allocator.
- The elements must have been destroyed already.

### void allocator::construct(U* p, Args&&... args)

- Initializes the storage of one element to which p refers with args.
- Default: `::new((void*)p) U(std::forward<Args>(args)...)`.
- Before C++11, the second argument was a const T&.

### void allocator::destroy(U* p)

- Destroys the object to which p refers without deallocating the storage.
- Calls the destructor for the object.
- Default: `p->~U()`.

### bool operator==(const allocator& a1, const allocator& a2)

- Returns true if allocators a1 and a2 are interchangeable.
- Two allocators are interchangeable if storage allocated from each can be deallocated via the other.
- Before C++11, to be usable by the standard containers, allocators of the same type were required to be interchangeable, so that this function always had to return true.

### bool operator!=(const allocator& a1, const allocator& a2)

- Returns true if two allocators are not interchangeable.
- It is equivalent to !(a1 == a2).
- Before C++11, to be usable by the standard containers, allocators of the same type were required to be interchangeable, so that this function always had to return false.

### allocator select_on_container_copy_construction()

- Returns the allocator to be used to copy the allocator on container copy construction.
- Default: returns `*this`.
- Provided since C++11.

## S.3.5 Utilities for Uninitialized Memory in Detail

This section describes the auxiliary functions for uninitialized memory in detail. The exemplary exception-safe implementation of these functions is based with permission on code by Greg Colvin.

```
void uninitialized_fill(ForwardIterator beg, ForwardIterator end, const T& value)
```

- Initializes the elements in the range [beg, end) with value.
- This function either succeeds or has no effect.
- This function is usually implemented as follows:

```
namespace std {
template <typename ForwIter, typename T>
void uninitialized_fill(ForwIter beg, ForwIter end,
                        const T& value)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(beg);
    try {
        for (; beg != end; ++beg) {
            ::new (static_cast<void*>(&*beg)) VT(value);
        }
    }
    catch (...) {
        for (; save != beg; ++save) {
            save->~VT();
        }
        throw;
    }
}
}
```

```
ForwardIterator uninitialized_fill_n(ForwardIterator beg, Size num, const T& value)
```

- Initializes num elements starting from beg with value.
- Returns the position after the last initialized element.
- This function either succeeds or has no effect.
- This function is usually implemented as follows:

```
namespace std {
template <typename ForwIter, typename Size, typename T>
ForwIter uninitialized_fill_n(ForwIter beg, Size num,
                              const T& value)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(beg);
    try {
        for (; num--; ++beg) {
            ::new (static_cast<void*>(&*beg)) VT(value);
        }
        return beg;
    }
    catch (...) {
        for (; save != beg; ++save) {
            save->~VT();
        }
        throw;
    }
}
}
```

- See Section 19.3, page 1028, for an example of the use of `uninitialized_fill_n()`.
- Before C++11, the return type was void.

```
ForwardIterator uninitialized_copy(InputIterator sourceBeg,
                                   InputIterator sourceEnd,
                                   ForwardIterator destBeg)
```

- Initializes the memory starting at `destBeg` with the elements in the range `[sourceBeg, sourceEnd)`.
- Returns the position after the last initialized element.
- The function either succeeds or has no effect.
- The function is usually implemented as follows:

```
namespace std {
template <typename InputIter, typename ForwIter>
ForwIter uninitialized_copy(InputIter pos, InputIter end,
                            ForwIter dest)
{
    typedef typename iterator_traits<ForwIter>::value_type VT;
    ForwIter save(dest);
    try {
        for (; pos != end; ++pos, ++dest) {
            ::new (static_cast<void*>(&*dest)) VT(*pos);
        }
        return dest;
    }
    catch (...) {
        for (; save != dest; ++save) {
            save->~VT();
        }
        throw;
    }
}
}
```

- See Section 19.3, page 1028, for an example of the use of `uninitialized_copy()`.

```
ForwardIterator uninitialized_copy_n(InputIterator sourceBeg,
                                     Size num,
                                     ForwardIterator destBeg)
```

- Initializes num elements of the memory starting at destBeg with the elements starting with sourceBeg.
- Returns the position after the last initialized element.
- The function either succeeds or has no effect.
- The function is usually implemented as follows:

```
namespace std {
    template <typename ForwIter, typename Size, typename ForwIter>
    ForwIter uninitialized_copy_n(InputIter pos, Size num,
                                  ForwIter dest)
    {
        typedef typename iterator_traits<ForwIter>::value_type VT;
        ForwIter save(dest);
        try {
            for (; num > 0; ++pos, ++dest, --num) {
                ::new (static_cast<void*>(&*dest)) VT(*pos);
            }
            return dest;
        }
        catch (...) {
            for (; save != dest; ++save) {
                save->~VT();
            }
            throw;
        }
    }
}
```

- Provided since C++11.
