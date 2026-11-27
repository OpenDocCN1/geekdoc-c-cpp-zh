
2 A local class of non-closure type shall not have member templates. Access control rules (Clause 11) apply to member template names. A destructor shall not be a member template. A non-template member function (8.3.5) with a given name and type and a member function template of the same name, which could be used to generate a specialization of the same type, can both be declared in a class. When both exist, a use of that name and type refers to the non-template member unless an explicit template argument list is supplied. [Example:

```
template <class T> struct A {
void f(int);
template <class T2> void f(T2);
};
template <> void A<int>::f(int) { } // non-template member function
template <> template <> void A<int>::f<int>(int) { } // member function template specialization
int main() {
A<char> ac;
ac.f(1); // non-template
ac.f('c'); // template
ac.f<>(1); // template
}
— end example]
```

3 A member function template shall not be virtual. [Example:

```
template <class T> struct AA {
template <class C> virtual void g(C); // error
virtual void f(); // OK
};
— end example]
```

4 A specialization of a member function template does not override a virtual function from a base class. [Example:

```
class B {
virtual void f(int);
};
class D : public B {
template <class T> void f(T); // does not override B::f(int)
void f(int i) { f<i>(i); } // overriding function that calls the template instantiation
};
— end example]
```

5 A specialization of a conversion function template is referenced in the same way as a non-template conversion function that converts to the same type. [Example:

```
struct A {
template <class T> operator T*();
};
template <class T> A::operator T*(){ return 0; }
template <> A::operator char*(){ return 0; } // specialization
template A::operator void*(); // explicit instantiation
int main() {
A a;
int* ip;
ip = a.operator int*(); // explicit call to template operator A::operator int*()
}
— end example] [Note: Because the explicit template argument list follows the function template name, and because conversion member function templates and constructor member function templates are called without using a function name, there is no way to provide an explicit template argument list for these function templates. — end note]

6 A specialization of a conversion function template is not found by name lookup. Instead, any conversion function templates visible in the context of the use are considered. For each such operator, if argument deduction succeeds (14.8.2.3), the resulting specialization is used as if found by name lookup.

7 A using-declaration in a derived class cannot refer to a specialization of a conversion function template in a base class.

8 Overload resolution (13.3.3.2) and partial ordering (14.5.6.2) are used to select the best conversion function among multiple specializations of conversion function templates and/or non-template conversion functions.

## 14.5.3 Variadic templates [temp.variadic]

1 A template parameter pack is a template parameter that accepts zero or more template arguments. [Example: template<class... Types> struct Tuple { };
Tuple<> t0; // Types contains no arguments
Tuple<int> t1; // Types contains one argument: int
Tuple<int, float> t2; // Types contains two arguments: int and float
Tuple<> error; // error: 0 is not a type
— end example]

2 A function parameter pack is a function parameter that accepts zero or more function arguments. [Example: template<class... Types> void f(Types... args);
f(); // OK: args contains no arguments
f(1); // OK: args contains one argument: int
f(2, 1.0); // OK: args contains two arguments: int and double
— end example]

3 A parameter pack is either a template parameter pack or a function parameter pack.

4 A pack expansion consists of a pattern and an ellipsis, the instantiation of which produces zero or more instantiations of the pattern in a list (described below). The form of the pattern depends on the context in which the expansion occurs. Pack expansions can occur in the following contexts:

- (4.1) — In a function parameter pack (8.3.5); the pattern is the parameter-declaration without the ellipsis.
- (4.2) — In a using-declaration (7.3.3); the pattern is a using-declarator.
- (4.3) — In a template parameter pack that is a pack expansion (14.1):
  - (4.3.1) — if the template parameter pack is a parameter-declaration; the pattern is the parameter-declaration without the ellipsis;
  - (4.3.2) — if the template parameter pack is a type-parameter with a template-parameter-list, the pattern is the corresponding type-parameter without the ellipsis.
- (4.4) — In an initializer-list (8.6); the pattern is an initializer-clause.
- (4.5) — In a base-specifier-list (Clause 10); the pattern is a base-specifier.
- (4.6) — In a mem-initializer-list (12.6.2) for a mem-initializer whose mem-initializer-id denotes a base class; the pattern is the mem-initializer.
- (4.7) — In a template-argument-list (14.3); the pattern is a template-argument.
- (4.8) — An attribute-list (7.6.1); the pattern is an attribute.
- (4.9) — In an alignment-specifier (7.6.2); the pattern is the alignment-specifier without the ellipsis.
- (4.10) — In a capture-list (5.1.5); the pattern is a capture.
- (4.11) — In a sizeof... expression (5.3.3); the pattern is an identifier.
- (4.12) — In a fold-expression (5.1.6); the pattern is the cast-expression that contains an unexpanded parameter pack.

[Example:
template<class... Types> void f(Types... rest);
template<class... Types> void g(Types... rest) {
  f(rest...); // "rest..." is a pack expansion; "rest" is its pattern
}
— end example]

5 For the purpose of determining whether a parameter pack satisfies a rule regarding entities other than parameter packs, the parameter pack is considered to be the entity that would result from an instantiation of the pattern in which it appears.

6 A parameter pack whose name appears within the pattern of a pack expansion is expanded by that pack expansion. An appearance of the name of a parameter pack is only expanded by the innermost enclosing pack expansion. The pattern of a pack expansion shall name one or more parameter packs that are not expanded by a nested pack expansion; such parameter packs are called unexpanded parameter packs in the pattern. All of the parameter packs expanded by a pack expansion shall have the same number of arguments specified. An appearance of a name of a parameter pack that is not expanded is ill-formed. [Example:

```
template<typename...> struct Tuple {};
template<typename T1, typename T2> struct Pair {};

template<class... Args1> struct zip {
  template<class... Args2> struct with {
    typedef Tuple<Pair<Args1, Args2>...> type;
  };
};

typedef zip<short, int>::with<unsigned short, unsigned>::type T1;
// T1 is Tuple<Pair<short, unsigned short>, Pair<int, unsigned>>

typedef zip<short>::with<unsigned short, unsigned>::type T2;
// error: different number of arguments specified for Args1 and Args2

template<class... Args>
  void g(Args... args) { // OK: Args is expanded by the function parameter pack args
  f(const_cast<const Args*>(&args)...); // OK: "Args" and "args" are expanded
  f(5...); // error: pattern does not contain any parameter packs
  f(args); // error: parameter pack "args" is not expanded
  f(h(args...) + args...); // OK: first "args" expanded within h,
  // second "args" expanded within f
}
— end example]
```

7 The instantiation of a pack expansion that is neither a sizeof... expression nor a fold-expression produces a list E1, E2, ... , EN, where N is the number of elements in the pack expansion parameters. Each Ei is generated by instantiating the pattern and replacing each pack expansion parameter with its ith element. Such an element, in the context of the instantiation, is interpreted as follows:

- (7.1) — if the pack is a template parameter pack, the element is a template parameter (14.1) of the corresponding kind (type or non-type) designating the type or value from the template argument; otherwise,
- (7.2) — if the pack is a function parameter pack, the element is an _id-expression_ designating the function parameter that resulted from the instantiation of the pattern where the pack is declared.

All of the Ei become elements in the enclosing list. [Note: The variety of list varies with the context: _expression-list_, _base-specifier-list_, _template-argument-list_, etc. — end note] When N is zero, the instantiation of the expansion produces an empty list. Such an instantiation does not alter the syntactic interpretation of the enclosing construct, even in cases where omitting the list entirely would otherwise be ill-formed or would result in an ambiguity in the grammar. [Example:

```
template<class... T> struct X : T... { };
template<class... T> void f(T... values) {
  K<T...> X(values...);
}
```

```
template void f<>(); // OK: X<> has no base classes
                     // x is a variable of type X<> that is value-initialized
```
— end example]

8 The instantiation of a sizeof... expression (5.3.3) produces an integral constant containing the number of elements in the parameter pack it expands.

9 The instantiation of a fold-expression produces:

- (9.1) — ((_E_<sub>1</sub> _op_ _E_<sub>2</sub>) _op_ ...) _op_ _E_<sub>N</sub> for a unary left fold,
- (9.2) — _E_<sub>1</sub> _op_ (... _op_ (_E_<sub>N-1</sub> _op_ _E_<sub>N</sub>)) for a unary right fold,
- (9.3) — (((_E_ _op_ _E_<sub>1</sub>) _op_ _E_<sub>2</sub>) _... op_ _E_<sub>N</sub>) for a binary left fold, and
- (9.4) — _E_<sub>1</sub> _op_ (... _op_ (_E_<sub>N-1</sub> _op_ (_E_<sub>N</sub> _op_ _E_))) for a binary right fold.

In each case, op is the fold-operator, N is the number of elements in the pack expansion parameters, and each Ei is generated by instantiating the pattern and replacing each pack expansion parameter with its ith element. For a binary fold-expression, E is generated by instantiating the cast-expression that did not contain an unexpanded parameter pack. [Example:

```
template<typename... Args>
bool all(Args... args) { return (... && args); }
```

```
bool b = all(true, true, true, false);
```
]

Within the instantiation of all, the returned expression expands to ((true && true) && true) && false, which evaluates to false. — end example] If N is zero for a unary fold-expression, the value of the expression is shown in Table 14; if the operator is not listed in Table 14, the instantiation is ill-formed.

## Table 14 — Value of folding empty sequences

| Operator | Value when parameter pack is empty |
| :--- | :--- |
| `&&` | `true` |
| `||` | `false` |
| `,` | `void()` |
