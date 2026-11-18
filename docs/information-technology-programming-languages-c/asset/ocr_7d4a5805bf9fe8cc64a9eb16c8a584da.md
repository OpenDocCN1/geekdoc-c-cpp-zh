5 The point of declaration for an enumerator is immediately after its *enumerator-definition*. [ *Example:*
    ```
    const int x = 12;
    enum { x = x }; }
    ```
    Here, the enumerator `x` is initialized with the value of the constant `x`, namely 12. — *end example*]

6 After the point of declaration of a class member, the member name can be looked up in the scope of its class. [Note: This is true even if the class is an incomplete class. For example,
    ```
    struct X {
      enum E { z = 16 };
      int b[X::z];   // OK
    };
    ```
    — *end note*]

7 The point of declaration of a class first declared in an *elaborated-type-specifier* is as follows:
(7.1) — for a declaration of the form
    ```
    class-key attribute-specifier-seq_opt identifier ;
    ```
    the *identifier* is declared to be a *class-name* in the scope that contains the declaration, otherwise
(7.2) — for an elaborated-*type-specifier* of the form
    ```
    class-key identifier
    ```
    if the *elaborated-type-specifier* is used in the *decl-specifier-seq* or *parameter-declaration-clause* of a function defined in namespace scope, the *identifier* is declared as a *class-name* in the namespace that contains the declaration; otherwise, except as a friend declaration, the *identifier* is declared in the smallest namespace or block scope that contains the declaration. [ *Note:* These rules also apply within templates. — *end note*] [Note: Other forms of elaborated-*type-specifier* do not declare a new name, and therefore must refer to an existing *type-name*. See 6.4.4 and 10.1.7.3. — *end note*]

8 The point of declaration for an injected-class-name (Clause 12) is immediately following the opening brace of the class definition.

9 The point of declaration for a function-local predefined variable (11.4) is immediately before the *function-body* of a function definition.

10 [The point of declaration for a template parameter is immediately after its complete *template-parameter*. [ *Example:*
    ```
    typedefdef unsigned char T;
    template<class T
      = T   // lookup finds the typedef name unsigned char
      , T   // lookup finds the template parameter
      N = 0> struct A { };
    ```
    — *end example*]

11 [ *Note:* Friend declarations refer to functions or classes that are members of the nearest enclosing namespace, but they do not introduce new names into that namespace (10.3.1.2). Function declarations at block scope and variable declarations with the *extern* specifier at block scope refer to declarations that are members of an enclosing namespace, but they do not introduce new names into that scope. — *end note*]

12 [Note: For point of instantiation of a template, see 17.6.4.1. — *end note*]

# 6.3.3 Block scope

1 A name declared in a block (9.3) is local to that block; it has *block scope*. Its potential scope begins at its point of declaration (6.3.2) and ends at the end of its block. A variable declared at block scope is a *local variable*.