
- (1.4) — member function of a class template
- (1.5) — static data member of a class template
- (1.6) — static member class of a class template
- (1.7) — member enumeration of a class template
- (1.8) — member class template of a class or class template
- (1.9) — member function template of a class or class template

can be declared by a declaration introduced by `template<>`; that is:

```
explicit-specialization:
template <> declaration
```

```
[Example:
template<class T> class stream;
template<> class stream<char> { /* ... */ };
template<class T> class Array { /* ... */ };
template<> void sort(Array<char>* v) { /* ... */ }
template<> void sort<char>(Array<char>*&);
]
```

Given these declarations, `stream<char>` will be used as the definition of streams of chars; other streams will be handled by class template specializations instantiated from the class template. Similarly, `sort<char>` will be used as the sort function for arguments of type `Array<char>*`; other `Array` types will be sorted by functions generated from the template. — end example]

- 2 An explicit specialization shall be declared in a namespace enclosing the specialized template. An explicit specialization whose `declarator-id` or `class-head-name` is not qualified shall be declared in the nearest enclosing namespace of the template, or, if the namespace is inline (7.3.1), any namespace from its enclosing namespace set. Such a declaration may also be a definition. If the declaration is not a definition, the specialization may be defined later (7.3.1.2).

- 3 A declaration of a function template, class template, or variable template being explicitly specialized shall precede the declaration of the explicit specialization. [Note: A declaration, but not a definition of the template is required. — end note] The definition of a class or class template shall precede the declaration of an explicit specialization for a member template of the class or class template. [Example:

```
template<> class X<int> { /* ... */ }; // error: X not a template
template<> class X {
template<> class X<char> { /* ... */ }; // OK: X is a template
```
— end example]

- 4 A member function, a member function template, a member class, a member enumeration, a member class template, a static data member, or a static data member template of a class template may be explicitly specialized for a specialization that is implicitly instantiated; in this case, the definition of the class template shall precede the explicit specialization for the member of the class template. If such an explicit specialization for the member of a class template names an implicitly-declared special member function (Clause 12), the program is ill-formed.

- 5 A member of an explicitly specialized class is not implicitly instantiated from the member declaration of the class template; instead, the member of the class template specialization shall itself be explicitly defined if its definition is required. In this case, the definition of the class template explicit specialization shall be in scope at the point at which the member is defined. The definition of an explicitly specialized class is unrelated to the definition of a generated specialization. That is, its members need not have the same names, types, etc. as the members of a generated specialization. Members of an explicitly specialized class template are defined in the same manner as members of normal classes, and not using the template<> syntax. The same is true when defining a member of an explicitly specialized member class template. However, template<> is used in defining a member of an explicitly specialized member class template that is specialized as a class template. [Example:

```
template<class T> struct A {
  struct B { };
  template<class U> struct C { };
};
```

```
template<> struct A<int> {
  void f(int);
};
```

```
void h() {
  A<int> a;
  a.f(16);            // A<int>::f must be defined somewhere
}
```

```
// template<> not used for a member of an explicitly specialized class template
void A<int>::f(int) { /* ... */ }
```

```
template<> struct A<char> : B {
  void f();
};
```

```
// template<> also not used when defining a member of an explicitly specialized member class
void A<char>::B::f() { /* ... */ }
```

```
template<> template<class U> struct A<char>::C {
  void f();
};
```

```
// template<> is used when defining a member of an explicitly specialized member class template
// specialized as a class template
template<>
template<class U> void A<char>::C<U>::f() { /* ... */ }
```

```
template<> struct A<short> : B {
  void f();
};
template<> void A<short>::B::f() { /* ... */ }        // error: template<> not permitted
```

```
template<> template<class U> struct A<short>::C {
  void f();
};
template<class U> void A<short>::C<U>::f() { /* ... */ }   // error: template<> required
```

— end example]

- 6 If a template, a member template or a member of a class template is explicitly specialized then that specialization shall be declared before the first use of that specialization that would cause an implicit instantiation to take place, in every translation unit in which such use occurs; no diagnostic is required. If the program does not provide a definition for an explicit specialization and either the specialization is used in a way that would cause an implicit instantiation to take place or the member is a virtual member function, the program is ill-formed, no diagnostic required. An implicit instantiation is never generated for an explicit specialization that is declared but not defined. [ Example:

```
class String { };
template<class T> class Array { /* ... */ };
template<class T> void sort(Array<T>& v) { /* ... */ }

void f(Array<String>& v) {
  sort(v); // use primary template sort(Array<T>&), T is String
}

template<> void sort<String>(Array<String>& v); // error: specialization after use of primary template
template<> void sort<>(Array<char>& v); // OK: sort<char> not yet used
template<class T> struct A {
  enum E : T;
};
template<> enum A<int>::E : int { eint }; // OK
template<> enum class A<int>::E : int { esint }; // OK
template<class T> enum A<T>::E : T { eT }; // OK
template<class T> enum class A<T>::E : T { eT }; // ill-formed, A<char>::E was instantiated
template<> enum A<char>::E : char { echar }; // when A<char> was instantiated
template<> enum class A<char>::S : char { schar }; // OK
```

— end example]

- 7 The placement of explicit specialization declarations for function templates, class templates, variable templates, member functions of class templates, static data members of class templates, member classes of class templates, member enumerations of class templates, member class templates of class templates, member function templates of class templates, static data member templates of class templates, member functions of member templates of class templates, member functions of member templates of non-template classes, static data member templates of non-template classes, member function templates of member classes of class templates, etc., and the placement of partial specialization declarations of class templates, variable templates, member class templates of non-template classes, static data member templates of non-template classes, member class templates of non-template classes, etc., can affect whether a program is well-formed according to the relative positioning of the explicit specialization declarations and their points of instantiation in the translation unit as specified above and below. When writing a specialization, be careful about its location; or to make it compile will be such a trial as to kindle its self-immolation.

- 8 A template explicit specialization is in the scope of the namespace in which the template was defined. [ Example:

```
namespace N {
  template<class T> class X { /* ... */ };
  template<class T> class Y { /* ... */ };

  template<> class X<int> { /* ... */ }; // OK: specialization in same namespace
  template<> class Y<double>; // forward-declare intent to specialize for double
}

template<> class N::Y<double> { /* ... */ }; // OK: specialization in enclosing namespace
template<> class N::Y<short> { /* ... */ }; // OK: specialization in enclosing namespace
```

— end example]

- 9 A simple-template-id that names a class template explicit specialization that has been declared but not defined can be used exactly like the names of other incompletely-defined classes (3.9). [ Example:
