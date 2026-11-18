with implementation-defined semantics. [ Note: Therefore, a linkage-specification with a string-literal that is unknown to the implementation requires a diagnostic. — end note ] [ Note: It is recommended that the spelling of the string-literal be taken from the document defining that language. For example, Ada (not ADA) and Fortran or FORTRAN, depending on the vintage. — end note ]

3 Every implementation shall provide for linkage to functions written in the C programming language, "C", and linkage to C++ functions, "C++". [ Example:

```
```cpp
complex sqrt(complex);        // C++ linkage by default
extern "C" {
  double sqrt(double);        // C linkage
}
```
```

— end example]

4 Linkage specifications nest. When linkage specifications nest, the innermost one determines the language linkage. A linkage specification does not establish a scope. A linkage-specification shall occur only in namespace scope (6.3). In a linkage-specification, the specified language linkage applies to the function types of all function declarators, function names with external linkage, and variable names with external linkage declared within the linkage-specification. [ Example:

```
```cpp
extern "C" void f1(*pf)(int));        // the name f1 and its function type have C language linkage;
                                     // pf is a pointer to a C function
extern "C" typedef void FUNC();
FUNC f2;        // the name f2 has C++ language linkage and the
                  // function's type has C language linkage
extern "C" FUNC f3;        // the name of function f3 and the function's type have C language linkage
void (*pf2)(FUNC*);        // the name of the variable pf2 has C++ linkage and the type
                           // of pf2 is "pointer to C++ function that takes one parameter of type
                           // pointer to C function"
extern "C" {
  static void f4();        // the name of the function f4 has internal linkage (not C language linkage)
                           // and the function's type has C language language.
}
extern "C" void f5() {
  extern void f4();        // OK: Name linkage (internal) and function type linkage (C language linkage)
                           // obtained from previous declaration.
}
extern void f4();        // OK: Name linkage (internal) and function type linkage (C language linkage)
                         // obtained from previous declaration.
void f6() {
  extern void f4();        // OK: Name linkage (internal) and function type linkage (C language linkage)
                           // obtained from previous declaration.
}
```
```

— end example] A C language linkage is ignored in determining the language linkage of the names of class members and the function type of class member functions. [ Example:

```
```cpp
extern "C" typedef void FUNC_C();

class C {
  void mf1(FUNC_C*);        // the name of the function mf1 and the member function's type have
```
```