
-- end example]

- Member function declarations with the same name and the same parameter-type-list as well as member function template declarations with the same name, the same parameter-type-list, and the same template parameter lists cannot be overloaded if any of them, but not all, have a ref-qualifier (8.3.5). [Example:

```
class Y {
    void h() &;
    void h() const &;        // OK
    void h() &&;             // OK, all declarations have a ref-qualifier
    void I() &;
    void I() const;          // ill-formed, prior declaration of I
                             // has a ref-qualifier
};
```

-- end example]

3 [Note: As specified in 8.3.5, function declarations that have equivalent parameter declarations declare the same function and therefore cannot be overloaded:

- Parameter declarations that differ only in the use of equivalent typedef “types” are equivalent. A typedef is not a separate type, but only a synonym for another type (7.1.3). [Example:

```
typedef int Int;

void f(int i);
void f(Int i);               // OK: redeclaration of f(int)
void f(int i) { /* ... */ }
void f(Int i) { /* ... */ }  // error: redefinition of f(int)
```

-- end example]

Enumerations, on the other hand, are distinct types and can be used to distinguish overloaded function declarations. [Example:

```
enum E { a };

void f(int i) { /* ... */ }
void f(E i) { /* ... */ }
```

-- end example]

- Parameter declarations that differ only in a pointer * versus an array [] are equivalent. That is, the array declaration is adjusted to become a pointer declaration (8.3.5). Only the second and subsequent array dimensions are significant in parameter types (8.3.4). [Example:

```
int f(char*);
int f(char[]);               // same as f(char*);
int f(char[7]);              // same as f(char*);
int f(char[9]);              // same as f(char*);

int g(char(*)[10]);
int g(char[5][10]);          // same as g(char(*)[10]);
int g(char[7][10]);          // same as g(char(*)[10]);
int g(char(*)[20]);          // different from g(char(*)[10]);
```

-- end example]

## § 13.1

- Parameter declarations that differ only in that one is a function type and the other is a pointer to the same function type are equivalent. That is, the function type is adjusted to become a pointer to function type (8.3.5). [Example:

```
void h(int());
void h(int (*)());        // redeclaration of h(int())
void h(int x()) { }       // definition of h(int())
void h(int (*x)()) { }    // ill-formed: redefinition of h(int())
```

-- end example]

- Parameter declarations that differ only in the presence or absence of const and/or volatile are equivalent. That is, the const and volatile type-specifiers for each parameter type are ignored when determining which function is being declared, defined, or called. [Example:

```
typedef const int cInt;

int f(int);
int f(const int);         // redeclaration of f(int)
int f(int) { /* ... */ }   // definition of f(int)
int f(cInt) { /* ... */ } // error: redefinition of f(int)
```

-- end example]

Only the const and volatile type-specifiers at the outermost level of the parameter type specification are ignored in this fashion; const and volatile type-specifiers buried within a parameter type specification are significant and can be used to distinguish overloaded function declarations. 124 In particular, for any type T, "pointer to T," "pointer to const T," and "pointer to volatile T" are considered distinct parameter types, as are "reference to T," "reference to const T," and "reference to volatile T."

- Two parameter declarations that differ only in their default arguments are equivalent. [Example:

```
void f (int i, int j);
void f (int i, int j = 99);   // OK: redeclaration of f(int, int)
void f (int i = 88, int j);   // OK: redeclaration of f(int, int)
void f ();                    // OK: overloaded declaration of f

void prog () {
  f (1, 2);                   // OK: call f(int, int)
  f (1);                      // OK: call f(int, int)
  f ();                       // Error: f(int, int) or f() ?
}
```

-- end example] -- end note]

## 13.2 Declaration matching [over.dcl]

1 Two function declarations of the same name refer to the same function if they are in the same scope and have equivalent parameter declarations (13.1). A function member of a derived class is not in the same scope as a function member of the same name in a base class. [Example:

124 When a parameter type includes a function type, such as in the case of a parameter type that is a pointer to function, the const and volatile type-specifiers at the outermost level of the parameter type specifications for the inner function type are also ignored.

## § 13.2

```
struct B {
    int f(int);
};
struct D : B {
    int f(const char*);
};
```

Here D::f(const char*) hides B::f(int) rather than overloading it.

```
void h(D* pd) {
    pd->f(1);        // error:
                //   D::f(const char*) hides B::f(int)
    pd->B::f(1);     // OK
    pd->f("Ben");    // OK, calls D::f
}
```

-- end example --

2 A locally declared function is not in the same scope as a function in a containing scope. [Example:

```
void f(const char*);
void g() {
    extern void f(int);
    f("asdf");     // error: f(int) hides f(const char*)
                //   so there is no f(const char*) in this scope
}
```

-- end example --

3 Different versions of an overloaded member function can be given different access rules. [Example:

```
class buffer {
    private:
        char* p;
        int size;
    protected:
        buffer(int s, char* store) { size = s; p = store; }
    public:
        buffer(int s) { p = new char[size = s]; }
};
```

-- end example --

## 13.3 Overload resolution [over.match]

1 Overload resolution is a mechanism for selecting the best function to call given a list of expressions that are to be the arguments of the call and a set of candidate functions that can be called based on the context of the call. The selection criteria for the best function are the number of arguments, how well the arguments match the parameter-type-list of the candidate function, how well (for non-static member functions) the object matches the implicit object parameter, and certain other properties of the candidate function. [Note: The function selected by overload resolution is not guaranteed to be appropriate for the context. Other restrictions, such as the accessibility of the function, can make its use in the calling context ill-formed. --end note]

2 Overload resolution selects the function to call in seven distinct contexts within the language:

- invocation of a function named in the function call syntax (13.3.1.1.1);
- invocation of a function call operator, a pointer-to-function conversion function, a reference-to-pointer-to-function conversion function, or a reference-to-function conversion function on a class object named in the function call syntax (13.3.1.1.2);
- invocation of the operator referenced in an expression (13.3.1.2);
- invocation of a constructor for direct-initialization (8.5) of a class object (13.3.1.3);
- invocation of a user-defined conversion for copy-initialization (8.5) of a class object (13.3.1.4);
- invocation of a conversion function for initialization of an object of a nonclass type from an expression of class type (13.3.1.5); and
- invocation of a conversion function for conversion to a glvalue or class prvalue to which a reference (8.5.3) will be directly bound (13.3.1.6).

Each of these contexts defines the set of candidate functions and the list of arguments in its own unique way. But, once the candidate functions and argument lists have been identified, the selection of the best function is the same in all cases:

- First, a subset of the candidate functions (those that have the proper number of arguments and meet certain other conditions) is selected to form a set of viable functions (13.3.2),
- Then the best viable function is selected based on the implicit conversion sequences (13.3.3.1) needed to match each argument to the corresponding parameter of each viable function.

3 If a best viable function exists and is unique, overload resolution succeeds and produces it as the result. Otherwise overload resolution fails and the invocation is ill-formed. When overload resolution succeeds, and the best viable function is not accessible (Clause 11) in the context in which it is used, the program is ill-formed.

## 13.3.1 Candidate functions and argument lists [over.match.funcs]

1 The subclauses of 13.3.1 describe the set of candidate functions and the argument list submitted to overload resolution in each of the seven contexts in which overload resolution is used. The source transformations and constructions defined in these subclauses are only for the purpose of describing the overload resolution process. An implementation is not required to use such transformations and constructions.

2 The set of candidate functions can contain both member and non-member functions to be resolved against the same argument list. So that argument and parameter lists are comparable within this heterogeneous set, a member function is considered to have an extra parameter, called the *implicit object parameter*, which represents the object for which the member function has been called. For the purposes of overload resolution, both static and non-static member functions have an implicit object parameter, but constructors do not.

3 Similarly, when appropriate, the context can construct an argument list that contains an *implicit object argument* to denote the object to be operated on. Since arguments and parameters are associated by
