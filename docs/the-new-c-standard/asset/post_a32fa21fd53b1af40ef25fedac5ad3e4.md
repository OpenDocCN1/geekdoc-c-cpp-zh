
> > If the name in the elaborated-type-specifier is a simple identifier, and unless the elaborated-type-specifier has the following form:
> >
> > class-key identifier ;
> >
> > the identifier is looked up according to 3.4.1 but ignoring any non-type names that have been declared. If this name lookup finds a typedef-name, the elaborated-type-specifier is ill-formed.

The following illustrates how a conforming C and C++ program can generate different results:

```
extern int T;

int size(void)
{
    struct T {
        double mem;
    };

    return sizeof(T);    /* sizeof(int) */
                         // sizeof(struct T)
}
```

The following example illustrates a case where conforming C source is ill-formed C++.

```
struct TAG {int i;};
typedef float TAG;

struct TAG x; /* does not affect the conformance status of the program */
              // ill-formed
```

## Other Languages

Tags are unique to C (and C++).

## Coding Guidelines

A tag name always appears to the right of a keyword. Its status as a tag is clearly visible to the reader. The issue of tag naming conventions is discussed elsewhere.

tag naming conventions

## Example

```
typedef struct X_REC {
    int mem1;
} X_REC;
```

- 442 — the members of structures or unions;

## Commentary

In the base document, all members of structure and union types occupied the same name space (an idea that came from BCPL). Such member names were essentially treated as symbolic forms for offsets into objects.

base document

```
struct {
    char mem_1;
    long mem_2;
} x;
struct {
    char mem_3;
    char mem_4;
} y;

void f(void)
{
/*
* Under the original definition of C the following would zero a char
* sized object in x that had the same offset as mem_4 had in y.
*/
x.mem_4 = 0;
}
```

This language specification prevented structures and unions from containing a particular member name once it had been used in a previous definition as a member name. The idea of member names representing offsets was a poor one and quickly changed. A consequence of this history is that structure and union definitions are thought of as creating a name space, not in terms of members existing in a scope (a usage common to many other languages, including C++).

## C++

> *The following rules describe the scope of names declared in classes.*

In C++ members exist in a scope, not a name space.

```
struct {
    enum E_TAG { E1, E2 } /* C identifiers have file scope */
                          /* C++ identifiers have class scope */
    m1;
} x;

enum E_TAG y; /* C conforming */
/* C++ no identifier names E_TAG is visible here */
```

## Other Languages

Many languages treat the contents of what C calls a structure or union as a scope. The member-selection operator opening this scope to make the members visible (in C this operator makes the unique name space visible).

- each structure or union has a separate name space for its members (disambiguated by the type of the expression used to access the member via the . or -> operator);

## Commentary

Although each structure or union type definition creates its own unique name space, no new scope is created. The declarations contained within these definitions have the scope that exists at the point where the structure or union is defined.

## C++

> *The name of a class member shall only be used as follows:*
> 
> * . . .
> * after the . operator applied to an expression of the type of its class (5.2.5) or a class derived from its class,
> * after the -> operator applied to a pointer to an object of its class (5.2.5) or a class derived from its class,

```c
struct {
  enum {E1, E2} m;
};

x.m = E1; /* does not affect the conformance status of the program */
          // ill-formed. X::E1 is conforming C++ but a syntax violation in C
```

## Coding Guidelines

Given that one of two tokens immediately precedes a member name its status as a member is immediately obvious to readers of the source (the only time when this context may not be available is when a member name occurs as an argument in a macro invocation). Because of the immediate availability of this information there is no benefit in a naming convention intended to flag the status of an identifier as a member.

Members in different structure types may hold the same kind of information; for instance, a member named next might always point to the next element in a linked list, its type being a pointer to the structure type containing its definition. Members named x_coord and y_coord might occur in several structure types dealing with coordinate systems.

The underlying rationale for the guideline recommendation dealing with reusing the same identifier name, confusion caused by different semantic associations, is only applicable if the semantic associations are different. If they are the same, then there is a benefit in reusing the same name when dealing with different members that are used for the same purpose.

Dev 792.3

A newly declared member may have the same spelling as a member in a different structure/union type provided they both share the same semantic associations; and if they both have an arithmetic type, their types are the same.

The term same semantic associations is somewhat ill-defined and subject to interpretation (based on the cultural background and education of the person performing the evaluation, an issue that is discussed in more detail elsewhere). While guideline recommendation wording should normally aim to be precise, it should also try to be concise. It is not clear that this guideline would be improved by containing more words.

Members having arithmetic types could be interchanged in many situations without any diagnostic being issued. A member having type int in one structure and type float in another, for instance, may represent the same semantic concept; but the way they need to be handled is different. Inappropriately interchanging nonarithmetic types is much more likely to result in a diagnostic being generated.

## Usage

A study by Neamtiu, Foster, and Hicks[1015] of the release history of a number of large C programs, over 3–4 years (and a total of 43 updated releases), found that in 79% of releases one or more existing structure or union types had one or more fields added to them, while structure or union types had one or more fields deleted in 51% of releases and had one or more of their field names changed in 37% of releases. One or more existing fields had their types changed in 35% of releases.[1014]

A study by Anquetil and Lethbridge[435] analyzed 2 million lines of Pascal (see Table 443.1 and Table 443.2). Members that shared the same name were found to be much more likely to share the same type than members having different names.

Table 443.1: Number of matches found when comparing between pairs of members contained in different Pascal records that were defined with the same type name. Adapted from Anquetil and Lethbridge.[435]

| | Member Types the Same | Member Types Different | Total |
|---|---|---|---|
| Member names the same | 73 (94.8%) | 4 (5.2%) | 77 |
| Member names different | 52 (11%) | 421 (89%) | 473 |

## 6.2.3 Name spaces of identifiers

Table 443.2: Number of matches found when comparing between pairs of members contained in different Pascal records (that were defined with any type name). Adapted from Anquetil and Lethbridge.[45]

| | Member Types the Same | Member Types Different | Total |
|---|---|---|---|
| Member names the same | 7,709 (33.7%) | 15,174 (66.3%) | 22,883 |
| Member names different | 158,828 (0.2%) | 66,652,062 (99.8%) | 66,710,890 |

## Example

```
struct { 
int m; 
} x; 
struct { 
int m; 
struct { 
int n; 
} n; 
} y;
```

the two members, named m, are each in a different name space. In the definition of y the two members, named n, are also in different name spaces.

> — all other identifiers, called *ordinary identifiers* (declared in ordinary declarators or as enumeration constants). 444

## Commentary

This defines the term *ordinary identifiers*. These ordinary identifiers include objects, functions, typedef names and enumeration constants. Macro names and macro parameters are not included in this list. Keywords are part of the language syntax. Identifiers with the spelling of a keyword only stop being identifier preprocessing tokens and become keyword tokens in phase 7. Literals are not in any name space.

## C++

The C++ Standard does not define the term *ordinary identifiers*, or another term similar to it.

## Coding Guidelines

Naming conventions that might be adopted to distinguish between these ordinary identifiers, used for different purposes, are discussed in more detail in their respective sentences.

> **Forward references:** enumeration specifiers (6.7.2.2), labeled statements (6.8.1), structure and union specifiers (6.7.2.1), structure and union members (6.5.2.3), tags (6.7.2.3), the goto statement (6.8.6.1). 445

- 23) As specified in 6.2.1, the later declaration might hide the prior declaration. 446

## Example

```
extern int glob; 
void f(void) 
{ 
int glob; /* Hide prior declaration. */ 
{ 
extern int glob; 
} 
}
```
