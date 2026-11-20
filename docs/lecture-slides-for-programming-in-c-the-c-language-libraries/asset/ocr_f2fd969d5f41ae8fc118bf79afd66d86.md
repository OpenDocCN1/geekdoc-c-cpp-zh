# Improved Swap

+   As of C++11, a swap function would typically look like this:

```
template <class T>
void swap(T& x, T& y) {
    T tmp(std::::move(x)); // move x to tmp
    x = std::::move(y); // move y to x
    y = std::::move(tmp); // move tmp to y
}
```

+   The function std::move casts its argument to an rvalue reference.

+   Assuming that T provides a move constructor and move assignment operator, a swap requires three move operations (i.e., one move constructor call and two move assignment operator calls) and no copying.

+   The use of std::move above is essential in order for copying to be avoided.