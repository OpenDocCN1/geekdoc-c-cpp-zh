
## Table 10 — simple-type-specifiers and the types they specify

| Specifier(s) | Type |
| --- | --- |
| type-name | the type named |
| simple-template-id | the type as defined in 14.2 |
| char | "char" |
| unsigned char | "unsigned char" |
| signed char | "signed char" |
| char16_t | "char16_t" |
| char32_t | "char32_t" |
| bool | "bool" |
| unsigned | "unsigned int" |
| unsigned int | "unsigned int" |
| signed | "int" |
| signed int | "int" |
| int | "int" |
| unsigned short int | "unsigned short int" |
| unsigned short | "unsigned short int" |
| unsigned long int | "unsigned long int" |
| unsigned long | "unsigned long int" |
| unsigned long long int | "unsigned long long int" |
| unsigned long long | "unsigned long long int" |
| signed long long | "long long int" |
| signed long | "long int" |
| signed long long int | "long long int" |
| signed long int | "long int" |
| long long | "long long int" |
| long long int | "long long int" |
| long int | "long int" |
| long | "long int" |
| long | "long int" |
| signed short int | "short int" |
| signed short | "short int" |
| short int | "short int" |
| short | "short int" |
| short | "short int" |
| wchar_t | "wchar_t" |
| float | "float" |
| double | "double" |
| long double | "long double" |
| void | "void" |
| auto | placeholder for a type to be deduced |
| decltype(expression) | the type as defined below |

4 The type denoted by `decltype(e)` is defined as follows:
— if `e` is an unparenthesized id-expression or an unparenthesized class member access (5.2.5), `decltype(e)` is the type of the entity named by `e`. If there is no such entity, or if `e` names a set of overloaded functions, the program is ill-formed;
— otherwise, if `e` is an xvalue, `decltype(e)` is `T&&`, where `T` is the type of `e`;
— otherwise, if `e` is an lvalue, `decltype(e)` is `T&`, where `T` is the type of `e`;
— otherwise, `decltype(e)` is the type of `e`.

The operand of the `decltype` specifier is an unevaluated operand (Clause 5).

```
[Example:
const int&& foo();
int i;
struct A { double x; };
const A* a = new A();
decltype(foo()) x1 = 1; // type is const int&&
decltype(i) x2; // type is int
decltype(a->x) x3; // type is double
decltype((a->x)) x4 = x3; // type is const double&
— end example]
```

5 [Note: in the case where the operand of a `decltype-specifier` is a function call and the return type of the function is a class type, a special rule (5.2.2) ensures that the return type is not required to be complete (as it would be if the call appeared in a sub-expression or outside of a `decltype-specifier`). In this context, the common purpose of writing the expression is merely to refer to its type. In that sense, a `decltype-specifier` is analogous to a use of a `typedef-name`, so the usual reasons for requiring a complete type do not apply. In particular, it is not necessary to allocate storage for a temporary object or to enforce the semantic constraints associated with invoking the type’s destructor. [Example:

```
template<class T> struct A { A() = delete; };
template<class T> auto h()
-> A<T>;
template<class T> auto i(T) // identity
-> T;
template<class T> auto f(T) // #1
-> decltype(i(h<T>())); // forces completion of A<T> and implicitly uses
// A<T>::~A() for the temporary introduced by the
// use of h(). (A temporary is not introduced
// as a result of the use of i().)
template<class T> auto f(T) // #2
-> void;
auto g() -> void {
f(42); // OK: calls #2. (#1 is not a viable candidate: type
// deduction fails (14.8.2) because A<int>::~A()
// is implicitly used in its decltype-specifier)
}
template<class T> auto q(T)
-> decltype((h<T>())); // does not force completion of A<T>; A<T>::~A() is
// not implicitly used within the context of this decltype-specifier
void r() {
q(42); // Error: deduction against q succeeds, so overload resolution
// selects the specialization “q(T) -> decltype((h<T>())) [with T=int]”.
}
```

## § 7.1.6.2

// The return type is K<int>, so a temporary is introduced and its
// destructor is used, so the program is ill-formed.
}
— end example ] — end note ]

## 7.1.6.3 Elaborated type specifiers

```
elaborated-type-specifier:
    class-key attribute-specifier-seq_opt nested-name-specifier_opt identifier
    class-key nested-name-specifier_opt template_opt simple-template-id
    enum nested-name-specifier_opt identifier
```

- 1 An attribute-specifier-seq shall not appear in an elaborated-type-specifier unless the latter is the sole constituent of a declaration. If an elaborated-type-specifier is the sole constituent of a declaration, the declaration is ill-formed unless it is an explicit specialization (14.7.3), an explicit instantiation (14.7.2) or it has one of the following forms:
    - class-key attribute-specifier-seq_opt identifier ;
    - friend class-key ::opt identifier ;
    - friend class-key ::opt simple-template-id ;
    - friend class-key nested-name-specifier identifier ;
    - friend class-key nested-name-specifier template_opt simple-template-id ;

In the first case, the attribute-specifier-seq, if any, appertains to the class being declared; the attributes in the attribute-specifier-seq are thereafter considered attributes of the class whenever it is named.

- 2 3.4.4 describes how name lookup proceeds for the identifier in an elaborated-type-specifier. If the identifier resolves to a class-name or enum-name, the elaborated-type-specifier introduces it into the declaration the same way a simple-type-specifier introduces its type-name. If the identifier resolves to a typedef-name or the simple-template-id resolves to an alias template specialization, the elaborated-type-specifier is ill-formed.
- [Note: This implies that, within a class template with a template type-parameter T, the declaration
    - friend class T;
  is ill-formed. However, the similar declaration friend T; is allowed (11.3). — end note ]

- 3 The class-key or enum keyword present in the elaborated-type-specifier shall agree in kind with the declaration to which the name in the elaborated-type-specifier refers. This rule also applies to the form of elaborated-type-specifier that declares a class-name or friend class since it can be constructed as referring to the definition of the class. Thus, in any elaborated-type-specifier, the enum keyword shall be used to refer to an enumeration (7.2), the union class-key shall be used to refer to a union (Clause 9), and either the class or struct class-key shall be used to refer to a class (Clause 9) declared using the class or struct class-key.
- [Example:
    - enum class E { a, b };
    - enum E x = E::a;        // OK
  ]

## 7.1.6.4 auto specifier

- 1 The auto type-specifier signifies that the type of a variable being declared shall be deduced from its initializer or that a function declarator shall include a trailing-return-type.

- 2 The auto type-specifier may appear with a function declarator with a trailing-return-type (8.3.5) in any context where such a declarator is valid.

§ 7.1.6.4

Otherwise, the type of the variable is deduced from its initializer. The name of the variable being declared shall not appear in the initializer expression. This use of auto is allowed when declaring variables in a block (6.3), in namespace scope (3.3.6), and in a for-init-statement (6.5.3). auto shall appear as one of the decl-specifiers in the decl-specifier-seq and the decl-specifier-seq shall be followed by one or more init-declarators, each of which shall have a non-empty initializer.

```
[Example:
auto x = 5;        // OK: x has type int
const auto *v = &x, u = 6; // OK: v has type const int*, u has type const int
static auto y = 0.0; // OK: y has type double
auto int r;        // error: auto is not a storage-class-specifier
— end example]
```

The auto type-specifier can also be used in declaring a variable in the condition of a selection statement (6.4) or an iteration statement (6.5), in the type-specifier-seq in the new-type-id or type-id of a new-expression (5.3.4), in a for-range-declaration, and in declaring a static data member with a brace-or-equal-initializer that appears within the member-specification of a class definition (9.4.2).

A program that uses auto in a context not explicitly allowed in this section is ill-formed.

Once the type of a declarator-id has been determined according to 8.3, the type of the declared variable using the declarator-id is determined from the type of its initializer using the rules for template argument deduction. Let T be the type that has been determined for a variable identifier d. Obtain P from T by replacing the occurrences of auto with either a new invented type template parameter U or, if the initializer is a braced-init-list (8.5.4), with std::initializer_list<U>. The type deduced for the variable d is then the deduced A determined using the rules of template argument deduction from a function call (14.8.2.1), where P is a function template parameter type and the initializer for d is the corresponding argument. If the deduction fails, the declaration is ill-formed. [Example:

```
auto x1 = { 1, 2 }; // decltype(x1) is std::initializer_list<int>
auto x2 = { 1, 2.0 }; // error: cannot deduce element type
— end example]
```

If the list of declarators contains more than one declarator, the type of each declared variable is determined as described above. If the type deduced for the template parameter U is not the same in each deduction, the program is ill-formed. [Example:

```
const auto &i = expr;
— end example]
```

The type of i is the deduced type of the parameter u in the call f(expr) of the following invented function template:

```
template <class U> void f(const U& u);
```

## 7.2 Enumeration declarations [decl.enum]

An enumeration is a distinct type (3.9.2) with named constants. Its name becomes an enum-name, within its scope.
enum-name:
identifier

§ 7.2
