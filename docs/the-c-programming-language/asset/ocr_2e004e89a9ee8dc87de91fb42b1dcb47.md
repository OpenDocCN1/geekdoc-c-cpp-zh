```
```cpp
template<typename T>
Vector<T> operator+(const Matrix<T>& m, const Vector<T>& v)
{
    Vector<T> r;
    // ... use m.v[i] and v.v[i] for direct access to elements ...
    return r;
}
```
```

Friends do not affect the scope in which the template class is defined, nor do they affect the scope in which the template is used. Instead, friend functions and operators are found using a lookup based on their argument types (§14.2.4, §18.2.5, §iso.11.3). Like a member function, a friend function is instantiated only if it is used (§26.2.1).

Like other classes, a class template can designate other classes as friends. For example:

```
```cpp
class C;
using C2 = C;

template<typename T>
class My_class {
    friend C;               // OK: C is a class
    friend C2;              // OK: C2 is an alias for a class
    friend C3;              // error: no class C3 in scope
    friend class C4;        // OK: introduces a new class C4
};
```
```

Naturally, the interesting cases are those where the friend depends on a template argument. For example:

```
```cpp
template<typename T>
class my_other_class {
    friend T;               // my argument is my friend!
    friend My_class<T>;     // My_class with the corresponding argument is my friend
    friend class T;         // error: redundant "class"
};
```
```

As ever, friendship is neither inherited nor transitive (§19.4). For example, C has not become a friend of My_other_class<int> even though My_class<int> is a friend and C is a friend of My_class<int>.

We cannot directly make a template a friend of a class, but we can make a friend declaration a template. For example:

```
```cpp
template<typename T, typename A>
class List;

template<typename T>
class Link {
    template<typename U, typename A>
        friend class List;
    // ...
};
```
```