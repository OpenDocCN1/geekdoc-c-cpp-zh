There is no constructor for `array` that copies an argument value (as there is for `vector`; §31.3.2). Instead, a `fill()` operation is provided:

```
```cpp
void f()
{
    array<int,8> aa;    // uninitialized, so far
    aa.fill(99);        // assign eight copies of 99
    // ...
}
```
```

Because an `array` doesn't follow the “handle to elements” model, `swap()` has to actually swap elements so that swapping two `array<T,N>`s applies `swap()` to `N` pairs of `T`s. The declaration of `array<T,N>::swap()` basically says that if a `swap()` of `T`s can throw, then so can a `swap()` of an `array<T,N>`. Obviously, throwing `swap()`s should be avoided like the plague.

When necessary, an `array` can be explicitly passed to a C-style function that expects a pointer. For example:

```
```cpp
void f(int* p, int sz); // C-style interface

void g()
{
    array<int,10> a;

    f(a,a.size());        // error: no conversion
    f(&a[0],a.size());    // C-style use
    f(a.data(),a.size()); // C-style use

    auto p = find(a.begin(),a.end(),777); // C++/STL-style use
    // ...
}
```
```

Why would we use an `array` when `vector` is so much more flexible? Because an `array` is less flexible, it is simpler. Occasionally, there is a significant performance advantage to be had by directly accessing elements allocated on the stack rather than allocating elements on the free store, accessing them indirectly through the `vector` (a handle), and then deallocating them. On the other hand, the stack is a limited resource (especially on some embedded systems), and stack overflow is nasty.

Why would we use an `array` when we could use a built-in array? An `array` knows its size, so it is easy to use with standard-library algorithms, and it can be copied (using `=` or initialization). However, my main reason to prefer `array` is that it saves me from surprising nasty conversions to pointers. Consider:

```
```cpp
void h()
{
    Circle a1[10];
    array<Circle,10> a2;
    // ...

    Shape* p1 = a1;   // OK: disaster waiting to happen
    Shape* p2 = a2;   // error: no conversion of array<Circle,10> to Shape*

    p1[3].draw();     // !disaster
}
```
```