```
void fp(char* p)
{
    while (-p)
        cout << ++*p;
}
```

```
void fr(char& r)
{
    while (r)
        cout << ++r;    // oops: increments the char referred to, not the reference
                        // near-infinite loop!
}
```

```
void fr2(char& r)
{
    char* p = &r;    // get a pointer to the object referred to
    while (-p)
        cout << ++*p;
}
```

Conversely, if you want to be sure that a name always refers to the same object, use a reference. For example:

```
template<class T> class Proxy {    // Proxy refers to the object with which it is initialized
    T& m;
public:
    Proxy(T& mm):m(mm) {}
    // ...
};
```

```
template<class T> class Handle {    // Handle refers to its current object
    T* m;
public:
    Proxy(T* mm):m(mm) {}
    void rebind(T* mm) { m = mm; }
    // ...
};
```

If you want to use a user-defined (overloaded) operator (§18.1) on something that refers to an object, use a reference:

```
Matrix operator+(const Matrix&, const Matrix&);    // OK
Matrix operator+(const Matrix*, const Matrix*);    // error: no user-defined type argument
```

```
Matrix y, z;
// ...
Matrix x = y+z;    // OK
Matrix x2 = &y-&z;    // error and ugly
```

It is not possible to (re)define an operator for a pair of built-in types, such as pointers (§18.2.3).