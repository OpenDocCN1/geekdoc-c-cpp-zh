More importantly, some programs simply can't be allowed to use free store. Such programs are typically embedded systems programs and/or safety-critical programs (see Chapter 25). In such programs, array gives us many of the advantages of vector without violating a crucial restriction (no free-store use).

Let's ask the opposite question: not “Why can't we just use vector?” but “Why not just use built-in arrays?” As we saw in §18.5, arrays can be rather ill behaved: they don't know their own size, they convert to pointers at the slightest provocation, they don't copy properly; array doesn't have those problems. For example:

```
```cpp
double* p = ad;        // error: no implicit conversion to pointer
double* q = ad.data(); // OK: explicit conversion
```
```

```
```cpp
template<class C> void printout(const C& c)
{
    for (int i = 0; i<c.size(); ++i) cout << c[i] << '\n';
}
```
```

This printout() can be called by an array as well as a vector:

```
```cpp
printout(ad);        // call with array
vector<int> vi;
// . . .
printout(vi);        // call with vector
```
```

This is a simple example of generic programming applied to data access. It works because the interface used for array and vector (size() and subscripting) is the same. Chapters 20 and 21 will explore this style of programming in some detail.

# ## 19.3.5 Template argument deduction

For a class template, you specify the template arguments when you create an object of some specific class. For example:

```
```cpp
array<char,1024> buf;        // for buf, T is char and N is 1024
array<double,10> b2;         // for b2, T is double and N is 10
```
```

For a function template, the compiler usually deduces the template arguments from the function arguments. For example:

![](bbox=[0.086, 0.782, 0.122, 0.812])

```
```cpp
template<class T, int N> void fill(array<T,N>& b, const T& val)
{
    for (int i = 0; i<N; ++i) b[i] = val;
}
```
```