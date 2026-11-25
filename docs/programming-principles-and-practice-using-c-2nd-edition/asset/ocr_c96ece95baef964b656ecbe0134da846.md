the problem: since string has to do more things, it is harder to optimize. In fact, vector tends to be optimized for “memory operations” such as push_back(), whereas string tends not to be. Instead, string tends to be optimized for handling of copying, for dealing with short strings, and for interaction with C-style strings. In the text editor example, we chose vector because we were using insert() and erase(). That is a performance reason, though. The major logical difference is that you can have a vector of just about any element type. We have a choice only when we are thinking about characters. In conclusion, prefer vector to string unless you need string operations, such as concatenation or reading whitespace-separated words.

# 20.8 Adapting our vector to the STL

After adding begin(), end(), and the type aliases in §20.5, vector now just lacks insert() and erase() to be as close an approximation of std::vector as we need it to be:

```
```cpp
template<typename T, typename A = allocator<T>>
    // requires Element<T>() && Allocator<A>() (§19.3.3)
class vector {
    int sz;         // the size
    T* elem;        // a pointer to the elements
    int space;      // number of elements plus number of free space “slots”
    A alloc;        // use allocator to handle memory for elements
public:
    // ... all the other stuff from Chapter 19 and §20.5 ...
    using iterator = T*;        // T* is the simplest possible iterator
    iterator insert(iterator p, const T& val);
    iterator erase(iterator p);
};
```
```

We again used a pointer to the element type, T*, as the iterator type. That’s the simplest possible solution. We left providing a range-checked iterator as an exercise (exercise 18).

Typically, people don’t provide list operations, such as insert() and erase(), for data types that keep their elements in contiguous storage, such as vector. However, list operations, such as insert() and erase(), are immensely useful and surprisingly efficient for short vectors or small numbers of elements. We have repeatedly seen the usefulness of push_back(), which is another operation traditionally associated with lists.