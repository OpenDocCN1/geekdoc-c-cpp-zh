# # The vector Class Template

+   - dynamically-sized one-dimensional array type, where type of array elements and storage allocator specified by template parameters

+   - vector declared as:

```
template <class T, class Allocator = allocator<T>>
class vector;
```

+   - T: type of elements in vector

+   - Allocator: type of object used to handle storage allocation (unless custom storage allocator needed, use default allocator<T>)

+   - what follows only intended to provide overview of vector

+   - for additional details on vector, see:

+     - http://www.cplusplus.com/reference/stl/vector

+     - http://en.cppreference.com/w/cpp/container/vector