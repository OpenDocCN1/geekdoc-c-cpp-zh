```
};
template<class T> struct A { X::Y ab; }; // OK
template<class T> struct A<T*> { X::Y ab; }; // OK
— end example ]
```

4 When a function is defined in a friend declaration in a class template, the function is instantiated when the function is odr-used (3.2). The same restrictions on multiple declarations and definitions that apply to non-template function declarations and definitions also apply to these implicit definitions.

5 A member of a class template may be declared to be a friend of a non-template class. In this case, the corresponding member of every specialization of the primary class template and class template partial specializations thereof is a friend of the class granting friendship. For explicit specializations and specializations of partial specializations, the corresponding member is the member (if any) that has the same name, kind (type, function, class template, or function template), template parameters, and signature as the member of the class template instantiation that would otherwise have been generated. [ Example:

```
template<class T> struct A {
  struct B { };
  void f();
  struct D {
    void g();
  };
};
template<> struct A<int> {
  struct B { };
  int f();
  struct D {
    void g();
  };
};
class C {
  template<class T> friend struct A<T>::B; // grants friendship to A<int>::B even though
  // it is not a specialization of A<T>::B
  template<class T> friend void A<T>::f(); // does not grant friendship to A<int>::f()
  // because its return type does not match
  template<class T> friend void A<T>::D::g(); // does not grant friendship to A<int>::D::g()
  // because A<int>::D is not a specialization of A<T>::D
};
— end example ]
```

6 [Note: A friend declaration may first declare a member of an enclosing namespace scope (14.6.5). — end note]

7 A friend template shall not be declared in a local class.

8 Friend declarations shall not declare partial specializations. [ Example:

```
template<class T> class A { };
class X {
  template<class T> friend class A<T*>; // error
};
— end example ]
```

9 When a friend declaration refers to a specialization of a function template, the function parameter declarations shall not include default arguments, nor shall the inline specifier be used in such a declaration.