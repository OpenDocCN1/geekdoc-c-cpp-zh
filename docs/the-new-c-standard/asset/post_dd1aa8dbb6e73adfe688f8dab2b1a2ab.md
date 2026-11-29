
## 1602 The special case of an unnamed parameter of type void as the only item in the list specifies that the function has no parameters.

### Commentary

The base document had no special syntax for specifying a function declaration that took no parameters. The convention used to specify this case was an empty parameter list. However, an empty parameter list was also used to indicate another convention (which is codified in the standard), a function declaration that provided no information about the arguments it might take (although it might take one or more). Use of the keyword void provides a means of explicitly calling out the case of a function taking no parameters (had C90 specified that an empty parameter list denoted a function taking no parameters, almost every existing C program would have become non standards conforming).

### C90

The C90 Standard was reworded to clarify the intent by the response to DR #157.

### Other Languages

Strongly typed languages treat a function declared with no parameters as a function that does not take any arguments, and they sometimes (e.g., Pascal) require the empty parentheses to be omitted from the function call. Other languages vary in their handling of this case.

### Example

```
typedef void Void;

extern int f(Void);

int f(Void)
{ /* ... */ }
```

## 1603 If, in a parameter declaration, a single typedef-name in parentheses is taken to be an abstract declarator that specifies a function with a single parameter, not as redundant parentheses around the identifier for a declarator: an identifier can be treated as a typedef name or as a parameter name, it shall be taken as a typedef name.

### Commentary

This is a requirement on the implementation. It is an edge case of the language definition. In:

```
typedef int T;
int f(int (*T));
```

f is declared as function returning int, taking a single parameter of type pointer to function returning int and taking a parameter of type T. Without the above rule it could also be interpreted as function returning int, taking a single parameter of type pointer to int, with redundant parentheses around the identifier T.

Wording changes to C90, made by the response to DR #009, were not made to the text of C99 (because the committee thought that forbidding implicit types would eliminate this problem, but an edge case still remained). The response to DR #249 agreed that these changes should have been made and have now been made.

In the following declaration of WG14_N852 the identifier what is treated as a typedef name and violates the constraint that a function not return a function type.

```
typedef int what;
WG14_N852(int (what)(int)); /* Constraint violation. */
```

The case of empty parentheses is discussed elsewhere.

### C90

The response to DR #009 proposed adding the requirement: “If, in a parameter declaration, an identifier can be treated as a typedef name or as a parameter name, it shall be taken as a typedef name.”

### Other Languages

Most languages do not allow the identifier being declared to be surrounded by parentheses. Neither do they have the C style declarators.

### Coding Guidelines

Developers are unlikely to be familiar with this edge case of the language. However, the types involved (actual and incorrectly deduced) will be sufficiently different that a diagnostic is very likely to be produced for uses of an argument or parameter based on the incorrect type.

If the function declarator is not part of a definition of that function, parameters may have incomplete type and may use the [*] notation in their sequences of declarator specifiers to specify variable length array types.

### Commentary

Functions declared with a parameter having an incomplete structure or union type will only be callable after the type is completed. For instance:

```
1 void f1(struct T); /* No prior declaration of T visible here, a new type that can never be completed. */
2
3 struct T;
4 void f2(struct T); /* Prior declaration of T visible here, refers to existing type. */
5
6 /*
7  * Cannot define an argument to have type struct T at
8  * this point so the function is not yet callable.
9 */
10 struct T {
11   int mem;
12 };
13
14 /* Can now define an object to pass as an argument to f_2.
15 */
```

The following declarations of f are all compatible with each other (the operand of sizeof does not need to be evaluated in this context):

```
1 int f(int n, int a[]);
2 int f(int n, int a[*[n]]);
3 int f(int n, int a[sizeof(int [n][n])]);
```

footnote 109 Use of incomplete types where the size is not needed is discussed elsewhere.

### C90

Support for the [*] notation is new in C99.

### C++

The wording:

> If the type of a parameter includes a type of the form “pointer to array of unknown bound of T” or “reference to array of unknown bound of T”, the program is ill-formed.

does not contain an exception for the case of a function declaration.

Support for the [*] notation is new in C99 and is not specified in the C++ Standard.

### Other Languages

Most languages require that structure types appearing in function declarations be complete. A number of languages provide some form of [*] notation to indicate parameters having a variable length array type.

### Coding Guidelines

Functions declared with a parameter having an incomplete structure or union type might be regarded as redundant declarations. This issue is discussed elsewhere.

### Example

```
1      void f_1(struct T_1 *p1);
2
3      struct T_2;
4      void f_2(struct T_2 *p1);
5
6      void f_3(void)
7      {
8          struct T_1 *loc_1 = 0;
9          struct T_2 *loc_2 = 0;
10
11     f_1(loc_1); /* Constraint violation, different structure type. */
12     f_2(loc_2); /* Argument has same structure type as parameter. */
13     }
```

## 1605 The storage-class specifier in the declaration specifiers for a parameter declaration, if present, is ignored unless the declared parameter is one of the members of the parameter type list for a function definition.

### Commentary

The only storage-class specifier that can occur on a parameter declaration is register. The interpretation of objects having this storage-class only applies to accesses to them, which can only occur in the body of the function definition.

### Coding Guidelines

Whether or not function declarations are token for token identical to their definitions is not considered worthwhile addressing in a guideline recommendation.

## 1606 An identifier list declares only the identifiers of the parameters of the function.

### Commentary

In a function declaration such a list provides no information to the translator, but it may provide useful commentary for readers of the source (prior to the availability of function prototypes). In a function definition this identifier list provides information to a translator on the number and names of the parameters.

### C++

This form of function declarator is not available in C++.

## 1607 An empty list in a function declarator that is part of a definition of that function specifies that the function has no parameters.

### Commentary

For a definition of a function, for instance f, there is no difference between the forms f() and f(void). There is a difference for declarations, which is covered in the following C sentence.

### Other Languages

An empty list is the notation commonly used in other languages to specify that a function has no parameters. Some languages also require that the parentheses be omitted.

### Coding Guidelines

Differences in the costs and benefits of using either an empty list or requiring the use of the keyword void are not sufficient to warrant a guideline recommendation dealing with this issue.

The empty list in a function declarator that is not part of a definition of that function specifies that no information about the number or types of the parameters is supplied. [124]

### Commentary

This specification differs from that of a function declarator whose parameter list contains the keyword void.

### C++

The following applies to both declarations and definitions of functions:

If the parameter-declaration-clause is empty, the function takes no arguments.

A call made within the scope of a function declaration that specifies an empty parameter list, that contains arguments will cause a C++ translator to issue a diagnostic.

### Common Implementations

Some translators remember the types of the arguments used in calls to functions declared using an empty list. Inconsistencies between the argument types in different calls being flagged as possibly coding defects.

### Coding Guidelines

The guideline recommendation specifying the use of function prototypes is discussed elsewhere.

123) The macros defined in the <stdarg.h> header (7.15) may be used to access arguments that correspond to the ellipsis.

### Commentary

These are the va_* macros specified in the library section.

124) See “future language directions” (6.11.6).

For two function types to be compatible, both shall specify compatible return types. [125]

### Commentary

This is a necessary conditions for two function declarations to be compatible. The second condition is specified in the following C sentence.

### C++

The C++ Standard does not define the concept of compatible type, it requires types to be the same.

After all adjustments of types (during which typedefs (7.1.3) are replaced by their definitions), the types specified by all declarations referring to a given object or function shall be identical. ...

All declarations for a function with a given parameter list shall agree exactly both in the type of the value returned and in the number and type of parameters; the presence or absence of the ellipsis is considered part of the function type.

If one return type is an enumerated type and the other return type is the compatible integer type. C would consider the functions compatible. C++ would not consider the types as agreeing exactly.

### Other Languages

Compatibility of function types only becomes an issue when a language's separate translation model allows more than one declaration of a function, or when pointers to functions are supported. In these cases the requirements specified are usually along the lines of those used by C.
