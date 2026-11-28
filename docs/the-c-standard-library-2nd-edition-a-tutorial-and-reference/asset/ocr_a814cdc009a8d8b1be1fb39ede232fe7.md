# # 7.4 Deques

A deque (pronounced ‘deck’) is very similar to a vector. It manages its elements with a dynamic array, provides random access, and has almost the same interface as a vector. The difference is that with a deque, the dynamic array is open at both ends. Thus, a deque is fast for insertions and deletions at both the end and the beginning (Figure 7.3).

![](bbox=[0.13, 0.24, 0.87, 0.37])

To provide this ability, the deque is typically implemented as a bunch of individual blocks, with the first block growing in one direction and the last block growing in the opposite direction (Figure 7.4).

![](bbox=[0.13, 0.45, 0.87, 0.68])

To use a deque, you must include the header file `<deque>`:

```
```cpp
#include <deque>
```
```

There, the type is defined as a class template inside namespace `std`:

```
```cpp
namespace std {
  template <typename T,
            typename Allocator = allocator<T> >
  class deque;
}
```
```