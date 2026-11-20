# Partially-Specialized Class Template: std::vector

+   - std::vector class employs specialization

+   - consider vector of elements of type T

+   - most natural way to store elements is as array of T

+   - if T is bool, such an approach makes very inefficient use of memory, since each bool object requires one byte of storage

+   - if T is bool, would be much more memory-efficient to use array of, say, unsigned char and pack multiple bool objects in each byte

+   - std::vector accomplishes this by providing (partial) specialization for case that T is bool

+   - declaration of base template for std::vector and its partial specialization for case when T is bool are as follows:

```
```cpp
template <class T, class Alloc = allocator<T>>
class vector; // unspecialized version
```
```

```
```cpp
template <class Alloc>
class vector<bool, Alloc>; // partial specialization
```
```