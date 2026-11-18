for X's direct base classes and, if X is the type of the most derived class (12.6.2), its destructor calls the destructors for X's virtual base classes. All destructors are called as if they were referenced with a qualified name, that is, ignoring any possible virtual overriding destructors in more derived classes. Bases and members are destroyed in the reverse order of the completion of their constructor (see 12.6.2). A return statement (6.6.3) in a destructor might not directly return to the caller; before transferring control to the caller, the destructors for the members and bases are called. Destructors for elements of an array are called in reverse order of their construction (see 12.6).

9 A destructor can be declared virtual (10.3) or pure virtual (10.4); if any objects of that class or any derived class are created in the program, the destructor shall be defined. If a class has a base class with a virtual destructor, its destructor (whether user- or implicitly-declared) is virtual.

10 [Note: some language constructs have special semantics when used during destruction; see 12.7. — end note]

11 Destructors are invoked implicitly

+   - for constructed objects with static storage duration (3.7.1) at program termination (3.6.3),
+   - for constructed objects with thread storage duration (3.7.2) at thread exit,
+   - for constructed objects with automatic storage duration (3.7.3) when the block in which an object is created exits (6.7),
+   - for constructed temporary objects when the lifetime of a temporary object ends (12.2),
+   - for constructed objects allocated by a new-expression (5.3.4), through use of a delete-expression (5.3.5),
+   - for several situations due to the handling of exceptions (15.3).

A program is ill-formed if an object of class type or array thereof is declared and the destructor for the class is not accessible at the point of the declaration. Destructors can also be invoked explicitly.

12 At the point of definition of a virtual destructor (including an implicit definition (12.8)), the non-array deallocation function is looked up in the scope of the destructor's class (10.2), and, if no declaration is found, the function is looked up in the global scope. If the result of this lookup is ambiguous or inaccessible, or if the lookup selects a placement deallocation function or a function with a deleted definition (8.4), the program is ill-formed. [Note: This assures that a deallocation function corresponding to the dynamic type of an object is available for the delete-expression (12.5). — end note]

13 In an explicit destructor call, the destructor name appears as a ~ followed by a type-name or decltype-specifier that denotes the destructor's class type. The invocation of a destructor is subject to the usual rules for member functions (9.3), that is, if the object is not of the destructor's class type and not of a class derived from the destructor's class type, the program has undefined behavior (except that invoking delete on a null pointer has no effect). [Example:

```
struct B {
  virtual ~B() { }
};
struct D : B {
  ~D() { }
};
D D_object;
typedefef B B_alias;
B* B_ptr = &D_object;
void f() { }
```

§ 12.4