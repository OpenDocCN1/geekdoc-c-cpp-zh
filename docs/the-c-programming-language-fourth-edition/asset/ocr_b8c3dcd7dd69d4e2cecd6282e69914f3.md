```
static int m3;
static void f1() { /* ... */ }
static void f2();
};
```

```
template<typename T> int X<T>::m1 = 88;
// error : two initializers
template<typename T> int X<T>::m3 = 99;
template<typename T> void X<T>::f2() { /* ... */ }
```

As for non-template classes, a const or constexpr static data member of literal type can be initialized in-class and need not be defined outside the class (§17.4.5, §iso.9.2).

A static member need only be defined if it is used (§iso.3.2, §iso.9.4.2, §16.2.12). For example: template<typename T>

```
struct X {
static int a;
static int b;
};
```

```
int* p = &X<int>::a;
```

If this is all the mention of X<int> in a program, we will get a “not defined” error for X<int>::a, but not for X<int>::b.

# 23.4.5 Member Types