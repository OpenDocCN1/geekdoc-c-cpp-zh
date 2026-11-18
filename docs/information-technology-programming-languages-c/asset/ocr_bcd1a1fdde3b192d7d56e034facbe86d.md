```
A* p1;
// A is the current instantiation
A<T*> p2;
// A<T*> is the current instantiation
A<> p3;
// A<> is not the current instantiation
::A<T*> p4;
// ::A<T*> is the current instantiation
class B {
    B* p1;
// B is the current instantiation
    A<T*>::B* p2;
// A<T*>::B is the current instantiation
    typename A<T*>::B* p3;
// A<T*>::B is not the current instantiation
};

```

```
template <class T> class A<T*> {
    A<T*> p1;
// A<T*> is the current instantiation
    A<T> p2;
// A<T> is not the current instantiation
};

```

```
template <class T1, class T2, int I> struct B {
    B<T1, T2, I>* b1;
// refers to the current instantiation
    B<T2, T1, I>* b2;
// not the current instantiation
    typedef T1 my_T1;
    static const int my_I = I;
    static const int my_I2 = I+0;
    static const int my_I3 = my_I;
    B<my_T1, T2, my_I>* b3;
// refers to the current instantiation
    B<my_T1, T2, my_I2>* b4;
// not the current instantiation
    B<my_T1, T2, my_I3>* b5;
// refers to the current instantiation
};
— end example]

```

4 A dependent base class is a base class that is a dependent type and is not the current instantiation. [Note: A base class can be the current instantiation in the case of a nested class naming an enclosing class as a base. [Example:
template<class T> struct A {
    typedef int M;
    struct B { };
    typedef void M;
    struct C;
};
};
template<class T> struct A<T>::B::C : A<T> {
    M m;
// OK, A<T>::M
};
— end example] — end note]

5 A name is a member of the current instantiation if it is

+   (5.1) — An unqualified name that, when looked up, refers to at least one member of a class that is the current instantiation or a non-dependent base class thereof. [Note: This can only occur when looking up a name in a scope enclosed by the definition of a class template. — end note]

+   (5.2) — A qualified-id in which the nested-name-specifier refers to the current instantiation and that, when looked up, refers to at least one member of a class that is the current instantiation or a non-dependent base class thereof. [Note: If no such member is found, and the current instantiation has any dependent base classes, then the qualified-id is a member of an unknown specialization; see below. — end note]