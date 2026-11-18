
function is declared volatile, the type of this is volatile X*, and if the member function is declared const volatile, the type of this is const volatile X*.

In a const member function, the type of this is accessed through a const access path; therefore, a const member function shall not modify the object and its non-static data members. [Example:

```
struct s {
  int a;
  int f() const;
  int g() { return a++; } // error
  int h() const { return a++; }
};
int s::f() const { return a; }
```

The a++ in the body of s::h is ill-formed because it tries to modify (a part of) the object for which s::h() is called. This is not allowed in a const member function because this is a pointer to const; that is, *this has const type. — end example]

Similarly, volatile semantics (7.1.6.1) apply in volatile member functions when accessing the object and its non-static data members.

A cv-qualified member function can be called on an object-expression (5.2.5) only if the object-expression is as cv-qualified or less-cv-qualified than the member function. [Example:

```
void k(s& x, const s& y) {
  x.f();
  x.g();
  y.f();
  y.g(); // error
}
```

The call y.g() is ill-formed because y is const and s::g() is a non-const member function, that is, s::g() is less-qualified than the object-expression y. — end example]

Constructors (12.1) and destructors (12.4) shall not be declared const, volatile or const volatile. [Note: However, these functions can be invoked to create and destroy objects with cv-qualified types, see (12.1) and (12.4). — end note]

## 9.4 Static members [class.static]

A data or function member of a class may be declared static in a class definition, in which case it is a static member of the class.

A static member s of class X may be referred to using the qualified-id expression X::s; it is not necessary to use the class member access syntax (5.2.5) to refer to a static member. A static member may be referred to using the class member access syntax, in which case the object expression is evaluated. [Example:

```
struct process {
  static void reschedule();
};
process& g();
void f() {
  process::reschedule(); // OK: no object necessary
  g().reschedule(); // g() is called
}
```

— end example]

- 3 A static member may be referred to directly in the scope of its class or in the scope of a class derived (Clause 10) from its class; in this case, the static member is referred to as if a qualified-id expression was used, with the nested-name-specifier of the qualified-id naming the class scope from which the static member is referred. [ Example:
  ```
  int g();
  struct X {
  static int g();
  };
  struct Y : X {
  static int i;
  };
  int Y::i = g(); // equivalent to Y::g();
  ```
  — end example ]

- 4 If an unqualified-id (5.1) is used in the definition of a static member following the member's declarator-id, and name lookup (3.4.1) finds that the unqualified-id refers to a static member, enumerator, or nested type of the member's class (or of a base class of the member's class), the unqualified-id is transformed into a qualified-id expression in which the nested-name-specifier names the class scope from which the member is referenced. [ Note: See 5.1 for restrictions on the use of non-static data members and non-static member functions. — end note ]

- 5 Static members obey the usual class member access rules (Clause 11). When used in the declaration of a class member, the static specifier shall only be used in the member declarations that appear within the member-specification of the class definition. [ Note: It cannot be specified in member declarations that appear in namespace scope. — end note ]

### 9.4.1 Static member functions [class.static.mfct]

- 1 [ Note: The rules described in 9.3 apply to static member functions. — end note ]

- 2 [ Note: A static member function does not have a this pointer (9.3.2). — end note ] A static member function shall not be virtual. There shall not be a static and a non-static member function with the same name and the same parameter types (13.1). A static member function shall not be declared const, volatile, or const volatile.

### 9.4.2 Static data members [class.static.data]

- 1 A static data member is not part of the subobjects of a class. If a static data member is declared thread_local there is one copy of the member per thread. If a static data member is not declared thread_local there is one copy of the data member that is shared by all the objects of the class.

- 2 The declaration of a static data member in its class definition is not a definition and may be of an incomplete type other than cv-qualified void. The definition for a static data member shall appear in a namespace scope enclosing the member's class definition. In the definition at namespace scope, the name of the static data member shall be qualified by its class name using the :: operator. The initializer expression in the definition of a static data member is in the scope of its class (3.3.7). [ Example:
  ```
  class process {
  static process* run_chain;
  static process** running;
  };
  process* process::running = get_main();
  ```

  ```
  process* process::run_chain = running;
  ```

  The `static` data member `run_chain` of class `process` is defined in global scope; the notation `process::run_chain` specifies that the member `run_chain` is a member of class `process` and in the scope of class `process`. In the static data member definition, the *initializer-expression* refers to the `static` data member `running` of class `process`. — end example]

[Note:] Once the `static` data member has been defined, it exists even if no objects of its class have been created. [Example:] in the example above, `run_chain` and `running` exist even if no objects of class `process` are created by the program. — end example]

- 3 If a non-volatile `const static` data member is of integral or enumeration type, its declaration in the class definition can specify a *brace-or-equal-initializer* in which every *initializer-clause* that is an *assignment-expression* is a constant expression (5.19). A `static` data member of literal type can be declared in the class definition with the `constexpr` specifier; if so, its declaration shall specify a *brace-or-equal-initializer* in which every *initializer-clause* that is an *assignment-expression* is a constant expression. [Note:] In both these cases, the member may appear in constant expressions. — end note] The member shall still be defined in a namespace scope if it is odr-used (3.2) in the program and the namespace scope definition shall not contain an *initializer*.

- 4 [Note:] There shall be exactly one definition of a `static` data member that is odr-used (3.2) in a program; no diagnostic is required. — end note] Unnamed classes and classes contained directly or indirectly within unnamed classes shall not contain `static` data members.

- 5 `Static` data members of a class in namespace scope have external linkage (3.5). A local class shall not have `static` data members.

- 6 `Static` data members are initialized and destroyed exactly like non-local variables (3.6.2, 3.6.3).

- 7 A `static` data member shall not be `mutable` (7.1.1).

## 9.5 Unions

- 1 In a union, at most one of the non-static data members can be active at any time, that is, the value of at most one of the non-static data members can be stored in a union at any time. [Note:] One special guarantee is made in order to simplify the use of unions: If a standard-layout union contains several standard-layout structs that share a common initial sequence (9.2), and if an object of this standard-layout union type contains one of the standard-layout structs, it is permitted to inspect the common initial sequence of any of standard-layout structure members; see 9.2. — end note] The size of a union is sufficient to contain the largest of its non-static data members. Each non-static data member is allocated as if it were the sole member of a struct.

- 2 A union can have member functions (including constructors and destructors), but not virtual (10.3) functions. A union shall not have base classes. A union shall not be used as a base class. If a union contains a non-static data member of reference type the program is ill-formed. At most one non-static data member of a union may have a *brace-or-equal-initializer*. [Note:] If any non-static data member of a union has a non-trivial default constructor (12.1), copy constructor (12.8), move constructor (12.8), copy assignment operator (12.8), move assignment operator (12.8), or destructor (12.4), the corresponding member function of the union must be user-provided or it will be implicitly deleted (8.4.3) for the union. — end note]

- 3 [Example:] Consider the following union:
```
union U {
  int i;
  float f;
  std::string s;
};
```
