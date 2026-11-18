```
Tuple<> * t; // OK: Elements is empty
Tuple* u; // syntax error
```

— end example]

5 An explicit destructor call (12.4) for an object that has a type that is a class template specialization may explicitly specify the template-arguments. [Example:

```
template<class T> struct A {
  A();
  );
  void f(A<int>* p, A<int>* q) {
    p->A::~A(); // OK: destructor call
    q->A::~A(); // OK: destructor call
  }
}
```

— end example]

6 If the use of a template-argument gives rise to an ill-formed construct in the instantiation of a template specialization, the program is ill-formed.

7 When the template in a template-id is an overloaded function template, both non-template functions in the overload set and function templates in the overload set for which the template-arguments do not match the template-parameters are ignored. If none of the function templates have matching template-parameters, the program is ill-formed.

8 A template-argument followed by an ellipsis is a pack expansion (14.5.3).

# 14.3.1 Template type arguments [temp.arg.type]

1 A template-argument for a template-parameter which is a type shall be a type-id.

2 [Example:

```
template <class T> class X {};
template <class T> void f(T t) {}
struct () unnamed_obj;

void f() {
  struct A {};
  enum { e1 };
  typedef struct {} B;
  B b;
  X<> x1; // OK
  X<> x2; // OK
  X<> x3; // OK
  f(e1); // OK
  f(unnamed_obj); // OK
  f(b); // OK
}
```

— end example] | Note: A template type argument may be an incomplete type (3.9). — end note]

3 If a declaration acquires a function type through a type dependent on a template-parameter and this causes a declaration that does not use the syntactic form of a function declarator to have function type, the program is ill-formed. [Example:

§ 14.3.1