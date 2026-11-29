```
```cpp
template<typename C>
    auto begin(C& c) -> decltype(c.begin());
template<typename C>
    auto begin(const C& c) -> decltype(c.begin());
template<typename C>
    auto end(C& c) -> decltype(c.end());
template<typename C>
    auto end(const C& c) -> decltype(c.end());

template<typename T, size_t N>        // for built-in arrays
    auto begin(T (&array)[N]) -> T;
template<typename T, size_t N>
    auto end(T (&array)[N]) -> T;
```
```

These functions are used by the range-for-statement (§9.5.1) but can of course also be used directly by users. For example:

```
```cpp
template<typename Cont>
void print(Cont& c)
{
    for(auto p=begin(c); p!=end(c); ++p)
        cout << *p << '\n';
}

void f()
{
    vector<int> v {1,2,3,4,5};
    print(v);

    int a[] {1,2,3,4,5};
    print(a);
}
```
```

Had I said c.begin() and c.end(), the call print(a) would have failed.

A user-defined container with member begin() and end() automatically gets nonmember versions when <iterator> is #included. To provide nonmember begin() and end() for a container, My_container, that doesn't have them, I have to write something like:

```
```cpp
template<typename T>
iterator<My_container<T>> begin(My_container<T>& c)
{
    return iterator<My_container<T>>(&c[0]);        // iterator to first element
}

template<typename T>
iterator<My_container<T>> end(My_container<T>& c)
{
    return iterator<My_container<T>>(&c[0]+c.size());    // iterator to last element
}
```
```