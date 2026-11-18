
- (3.1) — a variable, function or function template that is explicitly declared `static`; or

- (3.2) — a non-inline variable of non-volatile const-qualified type that is neither explicitly declared `extern` nor previously declared to have external linkage; or

- (3.3) — a data member of an anonymous union.

4 An unnamed namespace or a namespace declared directly or indirectly within an unnamed namespace has internal linkage. All other namespaces have external linkage. A name having namespace scope that has not been given internal linkage above has the same linkage as the enclosing namespace if it is the name of

- (4.1) — a variable; or

- (4.2) — a function; or

- (4.3) — a named class (Clause 12), or an unnamed class defined in a typedef declaration in which the class has the typedef name for linkage purposes (10.1.3); or

- (4.4) — a named enumeration (10.2), or an unnamed enumeration defined in a typedef declaration in which the enumeration has the typedef name for linkage purposes (10.1.3); or

- (4.5) — a template.

5 In addition, a member function, static data member, a named class or enumeration of class scope, or an unnamed class or enumeration defined in a class-scope typedef declaration such that the class or enumeration has the typedef name for linkage purposes (10.1.3), has the same linkage, if any, as the name of the class of which it is a member.

6 The name of a function declared in block scope and the name of a variable declared by a block scope `extern` declaration have linkage. If there is a visible declaration of an entity with linkage having the same name and type, ignoring entities declared outside the innermost enclosing namespace scope, the block scope declaration declares that entity and receives the linkage of the previous declaration. If there is more than one such matching entity, the program is ill-formed. Otherwise, if no matching entity is found, the block scope entity receives external linkage. If, within a translation unit, the same entity is declared with both internal and external linkage, the program is ill-formed. [Example:

```
static void f();
static int i = 0;          // #1
void g() {
  extern void f();         // internal linkage
  int i;                   // #2: i has no linkage
  {
    extern void f();       // internal linkage
    extern int i;          // #3: external linkage, ill-formed
  }
}
```

Without the declaration at line #2, the declaration at line #3 would link with the declaration at line #1. Because the declaration with internal linkage is hidden, however, #3 is given external linkage, making the program ill-formed. — end example]

7 When a block scope declaration of an entity with linkage is not found to refer to some other declaration, then that entity is a member of the innermost enclosing namespace. However such a declaration does not introduce the member name in its namespace scope. [Example:

```
namespace X {
  void p() {
    q();                   // error: q not yet declared
  }
  extern void q();         // q is a member of namespace X
}

void middle() {
    q();        // error: q not yet declared
}

void q() { /* ... */ }    // definition of X::q

void q() { /* ... */ }    // some other, unrelated q
```
— end example]

8 Names not covered by these rules have no linkage. Moreover, except as noted, a name declared at block scope (6.3.3) has no linkage. A type is said to have linkage if and only if:

- (8.1) — it is a class or enumeration type that is named (or has a name for linkage purposes (10.1.3)) and the name has linkage; or
- (8.2) — it is an unnamed class or unnamed enumeration that is a member of a class with linkage; or
- (8.3) — it is a specialization of a class template (Clause 17) 35; or
- (8.4) — it is a fundamental type (6.9.1); or
- (8.5) — it is a compound type (6.9.2) other than a class or enumeration, compounded exclusively from types that have linkage; or
- (8.6) — it is a cv-qualified (6.9.3) version of a type that has linkage.
- (8.7) — A type without linkage shall not be used as the type of a variable or function with external linkage unless
- (8.8) — the entity has C language linkage (10.5), or
- (8.9) — the entity is declared within an unnamed namespace (10.3.1), or
- (8.10) — the entity is not odr-used (6.2) or is defined in the same translation unit.

35) A class template has the linkage of the innermost enclosing class or namespace in which it is declared.

> [Note: In other words, a type without linkage contains a class or enumeration that cannot be named outside its translation unit. An entity with external linkage declared using such a type could not correspond to any other entity in another translation unit of the program and thus must be defined in the translation unit if it is odr-used. Also note that classes with linkage may contain members whose types do not have linkage, and that typedefed names are ignored in the determination of whether a type has linkage. — end note]

[Example:
```
template <class T> struct B {
    void g(T) { }
    void h(T);
    friend void i(B, T) { }
};

void f() {
    struct A { int x; };        // no linkage
    A a = { 1 };
    B<A> ba;                    // declares B<A>::g(A) and B<A>::h(A)
    ba.g(a);                    // OK
    ba.h(a);                    // error: B<A>::h(A) not defined in the translation unit
    i(ba, a);                   // OK
}
```
— end example]

9 Two names that are the same (Clause 6) and that are declared in different scopes shall denote the same variable, function, type, template or namespace if

- (9.1) — both names have external linkage or else both names have internal linkage and are declared in the same translation unit; and
- (9.2) — both names refer to members of the same namespace or to members, not by inheritance, of the same class; and
- (9.3) — when both names denote functions, the parameter-type-lists of the functions (11.3.5) are identical; and
- (9.4) — when both names denote function templates, the signatures (17.5.6.1) are the same.

10 After all adjustments of types (during which typedefs (10.1.3) are replaced by their definitions), the types specified by all declarations referring to a given variable or function shall be identical, except that declarations for an array object can specify array types that differ by the presence or absence of a major array bound (11.3.4). A violation of this rule on type identity does not require a diagnostic.

11 [Note: Linkage to non-C++ declarations can be achieved using a linkage-specification (10.5). — end note]

## 6.6 Start and termination

### 6.6.1 main function

1 A program shall contain a global function called main. Executing a program starts a main thread of execution (4.7, 33.3) in which the main function is invoked, and in which variables of static storage duration might be initialized (6.6.2) and destroyed (6.6.4). It is implementation-defined whether a program in a freestanding environment is required to define a main function. [Note: In a freestanding environment, start-up and termination is implementation-defined; start-up contains the execution of constructors for objects of namespace scope with static storage duration, termination contains the execution of destructors for objects with static storage duration. — end note]

2 An implementation shall not predefine the main function. This function shall not be overloaded. Its type shall have C++ language linkage and it shall have a declared return type of type int, but otherwise its type is implementation-defined. An implementation shall allow both
- (2.1) — a function of () returning int and
- (2.2) — a function of (int, pointer to pointer to char) returning int
as the type of main (11.3.5). In the latter form, for purposes of exposition, the first function parameter is called argc and the second function parameter is called argv, where argc shall be the number of arguments passed to the program from the environment in which the program is run. If argc is nonzero these arguments shall be supplied in argv[0] through argv[argc-1] as pointers to the initial characters of null-terminated multibyte strings (NTMBSs) (20.4.2.15.2) and argv[0] shall be the pointer to the initial character of a NTMBS that represents the name used to invoke the program or "". The value of argc shall be non-negative. The value of argv[argc] shall be 0. [Note: It is recommended that any further (optional) parameters be added after argv. — end note]

3 The function main shall not be used within a program. The linkage (6.5) of main is implementation-defined. A program that defines main as deleted or that declares main to be inline, static, or constexpr is ill-formed. The main function shall not be declared with a linkage-specification (10.5). A program that declares a variable main at global scope or that declares the name main with C language linkage (in any namespace) is ill-formed. The name main is not otherwise reserved. [Example: Member functions, classes, and enumerations can be called main, as are entities in other namespaces. — end example]

4 Terminating the program without leaving the current block (e.g., by calling the function std::exit(int) (21.5)) does not destroy any objects with automatic storage duration (15.4). If std::exit is called to end a program during the destruction of an object with static or thread storage duration, the program has undefined behavior.
