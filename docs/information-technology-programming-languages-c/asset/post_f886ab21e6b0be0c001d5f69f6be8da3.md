
unwound before this call to `std::terminate()` is implementation-defined (18.5.1).

- 10 Referring to any non-static member or base class of an object in the handler for a *function-try-block* of a constructor or destructor for that object results in undefined behavior.

- 11 The scope and lifetime of the parameters of a function or constructor extend into the handlers of a *function-try-block*.

- 12 Exceptions thrown in destructors of objects with static storage duration or in constructors of namespace-scope objects with static storage duration are not caught by a *function-try-block* on the *main* function (6.6.1). Exceptions thrown in destructors of objects with thread storage duration or in constructors of namespace-scope objects with thread storage duration are not caught by a *function-try-block* on the initial thread of the thread.

- 13 If a return statement appears in a handler of the *function-try-block* of a constructor, the program is ill-formed.

- 14 The currently handled exception is rethrown if control reaches the end of a handler of the *function-try-block* of a constructor or destructor. Otherwise, flowing off the end of the *compound-statement* of a handler of a *function-try-block* is equivalent to flowing off the end of the compound-statement of that function (see 9.6.3).

- 15 The variable declared by the *exception-declaration*, of type *cv* T or *cv* T&, is initialized from the exception object, of type E, as follows:
  - (15.1) — if T is a base class of E, the variable is copy-initialized (11.6) from the corresponding base class subobject of the exception object;
  - (15.2) — otherwise, the variable is copy-initialized (11.6) from the exception object.

The lifetime of the variable ends when the handler exits, after the destruction of any automatic objects initialized within the handler.

- 16 When the handler declares an object, any changes to that object will not affect the exception object. When the handler declares a reference to an object, any changes to the referenced object are changes to the exception object and will have effect should that object be rethrown.

## 18.4 Exception specifications

- 1 The predicate indicating whether a function cannot exit via an exception is called the *exception specification* of the function. If the predicate is false, the function has a *potentially-throwing exception specification*, otherwise it has a *non-throwing exception specification*. The exception specification is either defined implicitly, or defined explicitly by using a *noexcept-specifier* as a suffix of a function declarator (11.3.5).

```
noexcept-specifier:
    noexcept ( constant-expression )
    noexcept
    throw()
```

- 2 In a *noexcept-specifier*, the *constant-expression*, if supplied, shall be a contextually converted constant expression of type *bool* (8.20); that constant expression is the exception specification of the function type in which the *noexcept-specifier* appears. (A token that follows *noexcept* is part of the *noexcept-specifier* and does not commence an initializer (11.6). The *noexcept-specifier* `noexcept` without a *constant-expression* is equivalent to the *noexcept-specifier* `noexcept(true)`. The *noexcept-specifier* `throw()` is deprecated (D.3), and equivalent to the *noexcept-specifier* `noexcept(true)`.)

- 3 If a declaration of a function does not have a *noexcept-specifier*, the declaration has a potentially throwing exception specification unless it is a destructor or a deallocation function or is defaulted on its first declaration, in which cases the exception specification is as specified below and no other declaration for that function shall have a *noexcept-specifier*. In an explicit instantiation (17.7.2) a *noexcept-specifier* may be specified, but is not required. If a *noexcept-specifier* is specified in an explicit instantiation directive, the exception specification shall be the same as the exception specification of all other declarations of that function. A diagnostic is required only if the exception specifications are not the same within a single translation unit.

- 4 If a virtual function has a non-throwing exception specification, all declarations, including the definition, of any function that overrides that virtual function in any derived class shall have a non-throwing exception specification, unless the overriding function is defined as deleted. [Example:

```
struct B {
  virtual void f() noexcept;
  virtual void g();
  virtual void h() noexcept = delete;
};
```

```
struct D: B {
  void f();          // ill-formed
  void g() noexcept; // OK
  void h() = delete; // OK
};
```

The declaration of D::f is ill-formed because it has a potentially-throwing exception specification, whereas B::f has a non-throwing exception specification. — end example]

- 5 Whenever an exception is thrown and the search for a handler (18.3) encounters the outermost block of a function with a non-throwing exception specification, the function std::terminate() is called (18.5.1). [Note: An implementation shall not reject an expression merely because, when executed, it throws or might throw an exception from a function with a non-throwing exception specification. — end note] [Example:

```
extern void f();          // potentially-throwing
void g() noexcept {
  f();                    // valid, even if f throws
  throw 42;               // valid, effectively a call to std::terminate
}
```

The call to f is well-formed even when called, f might throw an exception. — end example]

- 6 An expression e is potentially-throwing if,
  - (6.1) — e is a function call (8.2.2) whose postfix-expression has a function type, or a pointer-to-function type, with a potentially-throwing exception specification, or
  - (6.2) — e implicitly invokes a function (such as an overloaded operator, an allocation function in a new-expression, a constructor for a function argument, or a destructor if e is a full-expression (4.6) that is potentially-throwing, or,
  - (6.3) — e is a throw-expression (8.17), or
  - (6.4) — e is a dynamic_cast expression that casts to a reference type and requires a runtime check (8.2.7), or
  - (6.5) — e is a typeid expression applied to a (possibly parenthesized) built-in unary * operator applied to a pointer to a polymorphic class type (8.2.8), or
  - (6.6) — any of the immediate subexpressions (4.6) of e is or is potentially-throwing.

- 7 An implicitly-declared constructor for a class X, or a constructor without a noexcept-specifier that is defaulted on its first declaration, has a potentially-throwing exception specification if and only if any of the following constructs is potentially-throwing:
  - (7.1) — a constructor selected by overload resolution in the implicit definition of the constructor for class X to initialize a potentially constructed subobject, or
  - (7.2) — a subexpression of such an initialization, such as a default argument expression, or,
  - (7.3) — for a default constructor, a default member initializer.

[Note: Even though destructors for fully-constructed subobjects are invoked when an exception is thrown during the execution of a constructor (18.2), their exception specifications do not contribute to the exception specification of the constructor, because an exception thrown from such a destructor would call std::terminate rather than escape the constructor (18.1, 18.5.1). — end note]

- 8 The exception specification for an implicitly-declared destructor, or a destructor without a noexcept-specifier, is potentially-throwing if and only if any of the destructors for any of its potentially-constructed subobjects is potentially throwing.

- 9 The exception specification for an implicitly-declared assignment operator, or an assignment-operator without a noexcept-specifier that is defaulted on its first declaration, is potentially-throwing if and only if the invocation of any assignment operator in the implicit definition is potentially-throwing.

- 10 A deallocation function (6.7.4.2) with no explicit noexcept-specifier has a non-throwing exception specification.

- 11 [Example:

```
struct A {
    A(int = (A(), 0)) noexcept;
    A(const A&) noexcept;
    A(A&&) noexcept;
    ~A();
};
struct B {
    B() throw();
    B(const B&) = default;        // implicit exception specification is noexcept(true)
    B(B&&, int = (throw Y(), 0)) noexcept;
    ~B() noexcept(false);
};
int n = 7;
struct D : public A, public B {
    int * p = new int[n];
    // D::D() potentially-throwing, as the new operator may throw bad_alloc or bad_array_new_length
    // B::B(const B&) non-throwing
    // D::D(D&&) potentially-throwing, as the default argument for B's constructor may throw
    // B::~B() potentially-throwing
};
```

Furthermore, if A::~A() were virtual, the program would be ill-formed since a function that overrides a virtual function from a base class shall not have a potentially-throwing exception specification if the base class function has a non-throwing exception specification. — end example]

- 12 An exception specification is considered to be needed when:
  - (12.1) — in an expression, the function is the unique lookup result or the selected member of a set of overloaded functions (6.4, 16.3, 16.4);
  - (12.2) — the function is odr-used (6.2), or if it appears in an unevaluated operand, would be odr-used if the expression were potentially-evaluated;
  - (12.3) — the exception specification is compared to that of another declaration (e.g., an explicit specialization or an overriding virtual function);
  - (12.4) — the function is defined; or
  - (12.5) — the exception specification is needed for a defaulted special member function that calls the function.
  [Note: A defaulted declaration does not require the exception specification of a base member function to be evaluated until the implicit exception specification of the derived function is needed, but an explicit noexcept-specifier needs the implicit exception specification to compare against. — end note]

The exception specification of a defaulted special member function is evaluated as described above only when
