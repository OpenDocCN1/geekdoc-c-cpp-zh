
```
};
template<class T> struct A { X::Y ab; }; // OK
template<class T> struct A<T*> { X::Y ab; }; // OK
— end example]
```

4 A member of a class template may be declared to be a friend of a non-template class. In this case, the corresponding member of every specialization of the primary class template and class template partial specializations thereof is a friend of the class granting friendship. For explicit specializations and specializations of partial specializations, the corresponding member is the member (if any) that has the same name, kind (type, function, class template, or function template), template parameters, and signature as the member of the class template instantiation that would otherwise have been generated. [Example:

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
template<class T> friend void A<T>::f(); // it is not a specialization of A<T>::B
template<class T> friend void A<T>::D::g(); // does not grant friendship to A<int>::f()
template<class T> friend void A<T>::D::g(); // because its return type does not match
}; // does not grant friendship to A<int>::D::g()
// because A<int>::D is not a specialization of A<T>::D
— end example]
```

5 [Note: A friend declaration may first declare a member of an enclosing namespace scope (17.6.5). — end note]

6 A friend template shall not be declared in a local class.

7 Friend declarations shall not declare partial specializations. [Example:

```
template<class T> class A { };
class X {
template<class T> friend class A<T>; // error
};
— end example]
```

8 When a friend declaration refers to a specialization of a function template, the function parameter declarations shall not include default arguments, nor shall the inline specifier be used in such a declaration.

## 17.5.5 Class template partial specializations [temp.class.spec]

1 A primary class template declaration is one in which the class template name is an identifier. A template declaration in which the class template name is a simple-template-id is a partial specialization of the class template named in the simple-template-id. A partial specialization of a class provides an alternative definition of the template that is used instead of the primary definition when the arguments in a specialization match those given in the partial specialization (17.5.5.1). The primary template shall be declared before any specializations of that template. A partial specialization shall be declared before the first use of a class template specialization that would make use of the partial specialization as the result of an implicit or explicit instantiation in every translation unit in which such a use occurs; no diagnostic is required.

2 Each class template partial specialization is a distinct template and definitions shall be provided for the members of a template partial specialization (17.5.5.3).

3 [Example:
```
template<class T1, class T2, int I> class A { };
template<class T, int I> class A<T*, I> { };
template<class T1, class T2, int I> class A<T1*, T2, I> { };
template<class T> class A<T*, 5> { };
template<class T1, class T2, int I> class A<T1, T2*, I> { };
```
The first declaration declares the primary (unspecialized) class template. The second and subsequent declarations declare partial specializations of the primary template. — end example]

4 The template parameters are specified in the angle bracket enclosed list that immediately follows the keyword template. For partial specializations, the template argument list is explicitly written immediately following the class template name. For primary templates, this list is implicitly described by the template parameter list. Specifically, the order of the template arguments is the sequence in which they appear in the template parameter list. [Example: The template argument list for the primary template as it appears in the above is <T1, T2, I>. — end example] [Note: The template argument list shall not be specified in the primary template declaration. For example,
```
template<class T1, class T2, int I>
class A<T1, T2, I> { }; // error
```
— end note]

5 A class template partial specialization may be declared in any scope in which the corresponding primary template may be defined (10.3.1.2, 12.2, 17.5.2). [Example:
```
template<class T> struct A {
struct C {
template<class T2> struct B {};
template<class T2> struct B<T2**> {}; // partial specialization #1
};
};
// partial specialization of A<T>::C::B<T2>
template<class T> template<class C> template<class T2>
struct A<T>::C::B<T2> {} // #2
A<short>::C::B<int*> abeip; // uses partial specialization #2
```
— end example]

6 Partial specialization declarations themselves are not found by name lookup. Rather, when the primary template name is used, any previously-declared partial specializations of the primary template are also considered. One consequence is that a using-declaration which refers to a class template does not restrict the set of partial specializations which may be found through the using-declaration. [Example:

```
namespace N {
template<class T1, class T2> class A {}; // primary template
}
using N::A; // refers to the primary template
namespace N {
template<class T> class A<T, T*> {}; // partial specialization
}
A<int,int> a; // uses the partial specialization, which is found through the using-declaration
// which refers to the primary template
— end example]
```

7 A non-type argument is non-specialized if it is the name of a non-type parameter. All other non-type arguments are specialized.

8 Within the argument list of a class template partial specialization, the following restrictions apply:

- (8.1) — The type of a template parameter corresponding to a specialized non-type argument shall not be dependent on a parameter of the specialization. [Example:
```
template <class T, T *> struct C {};
template <class T> struct C<T, 1>; // error
template <int X, int (*array_ptr)[X] > class A {};
int array[5];
template <int X > class A<&array> { }; // error
```
— end example]

- (8.2) — The specialization shall be more specialized than the primary template (17.5.5.2).

- (8.3) — The template parameter list of a specialization shall not contain default template argument values.138)

- (8.4) — An argument shall not contain an unexpanded parameter pack. If an argument is a pack expansion (17.5.3), it shall be the last argument in the template argument list.

### 17.5.5.1 Matching of class template partial specializations [temp.class.spec.match]

1 When a class template is used in a context that requires an instantiation of the class, it is necessary to determine whether the instantiation is to be generated using the primary template or one of the partial specializations. This is done by matching the template arguments of the class template specialization with the template argument lists of the partial specializations.

- (1.1) — If exactly one matching specialization is found, the instantiation is generated from that specialization.

- (1.2) — If more than one matching specialization is found, the partial order rules (17.5.5.2) are used to determine whether one of the specializations is more specialized than the others. If none of the specializations is more specialized than all of the other matching specializations, then the use of the class template is ambiguous and the program is ill-formed.

- (1.3) — If no matches are found, the instantiation is generated from the primary template.

2 A partial specialization matches a given actual template argument list if the template arguments of the partial specialization can be deduced from the actual template argument list (17.8.2). [Example:

```
template<class T1, class T2, int I> class A { }; // #1
template<class T, int I> class A<T, T*, I> { }; // #2
template<class T1, class T2, int I> class A<T1*, T2, I> { }; // #3
```

138) There is no way in which they could be used.
