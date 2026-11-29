*Almost* containers are sequences of elements that provide most, but not all, of the facilities of a container.

The STL containers (the sequence and associative containers) are all resource handles with copy and move operations (§3.3.1). All operations on containers provide the basic guarantee (§13.2) to ensure that they interact properly with exception-based error handling.

# Sequence Containers

```
vector<T,A>
```

A contiguously allocated sequence of Ts;

the default choice of container

```
list<T,A>
```

A doubly-linked list of T; use when you need to insert and delete elements without moving existing elements

```
forward_list<T,A>
```

A singly-linked list of T; ideal for empty and very short sequences

```
deque<T,A>
```

A double-ended queue of T; a cross between a vector and a list;

slower than one or the other for most uses

The A template argument is the allocator that the container uses to acquire and release memory (§13.6.1, §34.4). For example:

```
template<typename T, typename A = allocator<T>>
```

```
class vector {
```

```
// ...
```