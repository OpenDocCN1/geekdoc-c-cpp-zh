
is not supported in C++ (although the form `direct-declarator [ constant-expressionopt ]` is supported).

The C++ Standard also supports (among other constructions) the form:

```
direct-declarator ( parameter-declaration-clause ) cv-qualifier-seqopt exception-specificationopt
```

The C++ Standard also permits the comma before an ellipsis to be omitted, e.g., int f(int a ...);

## Other Languages

The extent to which the identifier being declared is visually separate from its associated type information varies between languages. At one extreme languages in the Pascal family completely separate the two (both Pascal and Ada require that a colon, :, appear between an identifier and its type information). C (and C++) are at the other extreme, integrating the identifier being declared into the syntax of the type declaration. Fortran might be considered intermediate, with the identifier being syntactically integrated with the type in some cases (e.g., array declarations REAL A(10)).

## Common Implementations

The type qualifiers near, far, pascal, tiny, and huge (sometimes prefixed with one or more underscores) are ubiquitous extensions for implementations targeting the Intel x86 processor family (these qualifiers are also found in other implementations where the target processor supports a variety of pointer sizes). gcc supports a variety of kinds of declaration containing the keyword __attribute__ that specify a variety of different kinds of semantic information about the identifier being declared. The HP C/AX translator [1057] supports a short pointer (32-bit) and long pointer (64-bit). The declaration of a type denoting a long pointer uses the punctuation ^. For instance, int ^long_ptr.

## Coding Guidelines

A very common mistake made by beginners is to treat the following two declarations of arr as being compatible:

```
int arr[];
```

and

```
int *arr;
```

being unaware that the duality between arrays and pointers only holds in expressions. However, this is a developer education rather than a coding guideline issue.

A more subtle mistake that even experienced developers make is to treat the * and & tokens as belonging to the type information. For instance, in:

```
char * pc_1,
pc_2; /* has type char, not char * */
char (* pc_3,
pc_4); /* Same type as pc_2. */
```

it is only pc_1 and pc_3 that have pointer types. One possible reason for the categorization mistake is the proximity of the type specifier and the * token. Developers do not seem to make the same mistake with array bounds declarators, where an identifier appears between the type and the [ ] tokens. The following guideline recommendation is a simple method of avoiding this kind of mistake.

Cg 1547.1 The number of * and & tokens appearing on each declarator of the same declarator list of a declaration shall be the same.

Redundant parentheses do not commonly appear in declarators and this issue is not discussed further.

### Example

```
int (x); /* Redundant () */

int (((aa[1])[1])[1]); /* Harder to follow than without ()? */
int ab[1][1][1];

int (*ap1[10]); /* Pointer to 10 ints. */
int (*ap2[10])[]; /* Array of pointers to int. */
int *ap3[10]; /* Which is this? */

typedef def * p_i;

p_i * p_1;
p_1 p_2;
```

## Semantics

Each declarator declares one identifier, and asserts that when an operand of the same form as the declarator appears in an expression, it designates a function or object with the scope, storage duration, and type indicated by the declaration specifiers.

### Commentary

The form of an identifier in an expression is likely to be the same as that in the declarator. For instance, the declarator * x will have this form in an expression when the value pointed to by x is required and the declarator y[2] will have this form in an expression when an element of the array y is referred to. It is the declarator portion of a declaration that declares the identifier. There is a special kind of declarator, an abstract-declarator, which does not declare an identifier.

## full declarator

### Commentary

This defines the term full declarator (which mimics that for full expression). A declarator appearing as an operand of a cast operator, that is not part of an initializer, is a full declarator. The declarators for the parameters in a function declaration are part of another declarator.

### C90

Although this term was used in the C90 Standard, in translation limits, it was not explicitly defined.

### C++

This term, or an equivalent one, is not defined by the C++ Standard.

## full declarator sequence point

### Commentary

It is possible for a nonconstant expression to occur within a declarator (for instance, the expression denoting the number of array elements) and it may cause side effects. In:

```
extern int glob;

void f(char a_1[glob++], char a_2[glob++])
{ /* ... */ }
```

glob is modified twice between two adjacent sequence points and the behavior is undefined. While in:

```
int g(void)
{
    static int val;
    return ++val;
}

void f(char a_1[g()], char a_2[g()])
{
    /* ... */
}
```

the behavior is unspecified.

### C90

The ability to use an expression causing side effects in an array declarator is new in C99. Without this construct there is no need to specify a sequence point at the end of a full declarator.

### C++

The C++ Standard does not specify that the end of a declarator is a sequence point. This does not appear to result in any difference of behavior.

### Other Languages

Those languages supporting some form of execution time array bounds selection invariably have the same behavior (i.e., an evaluation order is not defined).

### Coding Guidelines

This ability for declarators to cause side effects is new in C99, although declarations could cause side effects in C90 through the use of an initializer. This issue of side effects is discussed elsewhere.

### Example

```
extern int glob;

void f(void)
{
    int arr_1[glob++],
        arr_2[glob++];
}
```

1551 If in the nested sequence of declarators in a full declarator there is a declarator specifying a variable length array type, the type specified by the full declarator is said to be variably modified.

### Commentary

This defines the term variably modified. The parameter types or return type of a function type are not usually considered to be nested within its full declarator.

The wording was changed by the response to DR #311.

### C90

Support for variably modified types is new in C99.

### C++

Support for variably modified types is new in C99 and is not specified in the C++ Standard.

1552 Furthermore, any type derived by declarator type derivation from a variably modified type is itself variably modified.

### Commentary

This wording ensures that in code such as the following example, the declaration of y is also variably modified.

```
1 int x;
2
3 typedef int vla[x];
4 vla [y];
```

This sentence was added by the response to DR #311.

In the following subclauses, consider a declaration

```
T D1
```

where T contains the declaration specifiers that specify a type T (such as int) and D1 is a declarator that contains an identifier ident.

### Commentary

This is the simplest, most basic, form of declaration (the various possible declarators, D1, supported in C, are described in the following C sentences).

The type specified for the identifier ident in the various forms of declarator is described inductively using this notation.

### Commentary

In the case of abstract declarators there is no identifier (although discussions involving these constructs sometimes refer to an omitted identifier).

If, in the declaration “T D1”, D1 has the form

```
identifier
```

then the type specified for ident is T.

### Commentary

This is the most common form of declaration, declaring an identifier to have type T.

If, in the declaration “T D1”, D1 has the form

```
( D )
```

then ident has the type specified by the declaration “T D”.

### Commentary

That is, the use of parentheses is purely a syntactic device that may affect the parsing of a sequence of tokens.

Thus, a declarator in parentheses is identical to the unparenthesized declarator, but the binding of complicated declarators may be altered by parentheses.

### Commentary

This specifies that this parentheses around declarators have no semantics associated with them (they have associated semantics when they appear to the right of an identifier, they cause it to denote a function type). It is also possible to use typedefs to achieve the same effect. For instance:

```
1 int (*vla)[10]; /* Pointer to array of int. */
2
3 typedef int A10_INT[10];
4 A10_INT *V; /* Pointer to array of int. */
```
