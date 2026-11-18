```
```cpp
: :*X p4; // error: missing template argument list
// : :X does not refer to the injected-class-name
};
— end example]
```
```

6 A template-parameter shall not be redeclared within its scope (including nested scopes). A template-parameter shall not have the same name as the template name. [Example:

```
```cpp
template<class T, int I> class Y {
    int T; // error: template-parameter redeclared
    void f() {
        char T; // error: template-parameter redeclared
    }
};

template<class X> class X; // error: template-parameter redeclared
— end example]
```
```

7 In the definition of a member of a class template that appears outside of the class template definition, the name of a member of the class template hides the name of a template-parameter of any enclosing class templates (but not a template-parameter of the member if the member is a class or function template). [Example:

```
```cpp
template<class T> struct A {
    struct B { /* ... */ };
    typedef void C;
    void f();
};
template<class U> void g(U);

template<class B> void A<B>::f() {
    B b; // A::B, not the template parameter
}

template<class B> template<class C> void A<B>::g(C) {
    B b; // A::B, not the template parameter
    C c; // the template parameter C, not A::C
}
— end example]
```
```

8 In the definition of a member of a class template that appears outside of the namespace containing the class template definition, the name of a template-parameter hides the name of a member of this namespace. [Example:

```
```cpp
namespace N {
    class C { };
    template<class T> class B {
        void f(T);
    };
}

template<class C> void N::B<C>::f(C) {
    C b; // C is the template parameter, not N::C
}
— end example]
```
```

9 In the definition of a class template or in the definition of a member of such a template that appears outside