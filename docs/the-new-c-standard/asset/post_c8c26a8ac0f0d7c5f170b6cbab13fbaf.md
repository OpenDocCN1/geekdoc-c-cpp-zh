
### Commentary

The forms of *struct-or-union identifier*, excluded by this wording, are the identifier being followed by a semicolon or a left brace. This is the one form that is not a declaration.

### Coding Guidelines

Technically the only reason for using tags is to define mutually recursive structure or union types. However, in practice this is the most common form used to declare objects having structure, union, or enumerated types. In general these coding guidelines recommend that developers continue to follow common existing practices. Given that most existing code contains declarations that use this form of type specifier, is there a worthwhile benefit in recommending use of an alternative form? The following are some of the issues involved in the obvious alternative form, the use of typedef names:

- While the use of a typedef name may appear to reduce future maintenance costs (e.g., if the underlying type changes from a structure to an array type, a single edit to the definition of a typedef name is sufficient to change to any associated object declarations). In practice the bulk of the costs associated with such a change are created by the need to modify the operators used to access the object (i.e., from a member selection operator to a subscript operator). Also experience suggests that this kind of change in type is not common.

- Changes in an object's structure type may occur as a program evolves. For instance, the object x may have structure type t_1 because it needs to represent information denoted by a few of the members of that type. At a later time the type t_1 may be subdivided into several structure types, with the members referenced by x being declared in the type t_1_3. Developers then have the choice of changing the declaration of x to be t_1_3, or leaving it alone. However, the prior use of a typedef name, rather than a tag, is unlikely to result in any cost savings, when changing the declaration of x (i.e., developers are likely to have declared x to have type t_1 rather than a synonym of that type, so the declaration of x will either have to be edited).

- What are the cognitive costs and benefits associated with the presence, or absence of a keyword in the source of a declaration? There is a cost to readers in having to process an extra token (i.e., the keyword) in the visible source, or any benefits, to readers of the visible source. However, the visual presence of this keyword may reduce the cognitive effort needed to deduce the kind of declaration being made. There does not appear to be a significant cost/benefit difference between any of these cognitive issues.

### EXAMPLE 1 This mechanism allows declaration of a self-referential structure.

```
struct tnode {
    int count;
    struct tnode *left, *right;
};
```

specifies a structure that contains an integer and two pointers to objects of the same type. Once this declaration has been given, the declaration

```
struct tnode s, *sp;
```

declares s to be an object of the given type and sp to be a pointer to an object of the given type. With these declarations, the expression sp->left refers to the left struct tnode pointer of the object to which sp points; the expression s.right->count designates the count member of the right struct tnode pointed to from s. The following alternative formulation uses the typedef mechanism:

![](img/6ea6e31db55f4232776e312caa41a33e_1238_0.png)

Figure 14.7.2.1: Number of files containing a given number of references to each tag previously defined in the visible source of that file (times, bullet, square); the definition itself is not included in the count); tags with no definition visible in the .c file (triangle; i.e., it is defined in a header) and anonymous/union/enumeration definitions) (star). Based on the visible form of the .c files.

```
typedef struct tnode TNODE;
struct tnode {
    int count;
    TNODE *left, *right;
};
TNODE s, *sp;
```

### Commentary

Both of these formulations are commonly seen in source code.

### Other Languages

Creating a self-referential type in Pascal requires the definition of two type names.

```
1 type
2 TNODE_PTR = ^TNODE; (* special rules covers this forward reference case *)
3 TNODE = record
4     count : integer;
5     left,
6     right : TNODE_PTR
7 end;
```

### 1474 EXAMPLE 2 To illustrate the use of prior declaration of a tag to specify a pair of mutually referential structures, the declarations

```
struct s1 { struct s2 *s2p; /* ... */ }; // D1
struct s2 { struct s1 *s1p; /* ... */ }; // D2
```

specify a pair of structures that contain pointers to each other. Note, however, that if s2 were already declared as a tag in an enclosing scope, the declaration D1 would refer to it, not to the tag s2 declared in D2. To eliminate this context sensitivity, the declaration

```
struct s2;
```

may be inserted ahead of D1. This declares a new tag s2 in the inner scope; the declaration D2 then completes the specification of the new type.

### Commentary

```
struct s2 { int mem1; };

void f(void)
{
    struct s2;
    struct s1 { struct s2 *s2p; /* ... */ };
    struct s2 { struct s1 *s1p; /* ... */ };
}
```

without the declaration of the tag s2 in the body of f, the declaration at file scope would be visible and the member s2p would refer to it, rather than the subsequent definition in the same scope,

### C++

This form of declaration would not have the desired effect in C++ because the braces form a scope. The declaration of s2 would need to be completed within that scope, unless there was a prior visible declaration it could refer to.

Forward references: declarators (6.7.5), array declarators (6.7.5.2), type definitions (6.7.7).

## 6.7.3 Type qualifiers

```
type-qualifier:
const
restrict
volatile
```

### Commentary

Type qualifiers were introduced in part to provide greater control over optimization. Several important optimization techniques are based on the principle of “caching”: under certain circumstances the compiler can remember the last value accessed (read or written) from a location, and use this retained value the next time that location is read. (The memory, or “cache”, is typically a hardware register.) If this memory is a machine register, for instance, the code can be smaller and faster using the register rather than accessing external memory.

### C90

Support for restrict is new in C99.

### C++

Support for restrict is new in C99 and is not specified in the C++ Standard.

### Other Languages

Some languages use the keyword read, or readonly as a type qualifier to indicate that an object can only be read from. BCPL uses MANIFEST.

### Common Implementations

The keyword noalias was included in some drafts of the C90 Standard. It provided functionality whose intended use was similar to that provided by the keyword restrict in C99.

### Coding Guidelines

A guideline on the relative order of type qualifiers within a declaration specifier is given elsewhere.

### Usage

Developers do not always make full use of the **const** qualifier. An automated analysis[446] of programs whose declarations contained a relatively high percentage (29%) of **const** qualifiers found that it would have been possible to declare 70% of the declarations using this qualifier. Engblom[997] reported that for real-time embedded C code 17% of object declarations contained the **const** type qualifier.

Table 1476.1: Common token sequences containing *type-qualifier*s (as a percentage of each *type-qualifier*). Based on the visible form of the .c files.

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
|---|---|---|---|---|---|
| ; volatile | 0.1 | 36.1 | { const | 0.2 | 5.6 |
| ; const | 0.2 | 32.8 | const unsigned | 6.2 | 1.4 |
| ( const | 0.2 | 28.1 | const struct | 11.1 | 1.3 |
| ( volatile | 0.0 | 26.2 | volatile unsigned | 25.6 | 1.1 |
| ; const | 0.1 | 14.1 | const void | 5.3 | 0.8 |
| identifier volatile | 0.0 | 11.4 | volatile struct | 15.5 | 0.4 |
| { volatile | 0.1 | 11.0 | volatile void | 7.4 | 0.1 |
| { const | 54.1 | 10.4 | volatile identifier | 36.2 | 0.0 |
| static char | 1.5 | 10.0 | volatile | 8.9 | 0.0 |
| static const | 0.3 | 8.6 | const identifier | 17.6 | 0.0 |

### Constraints

1477 Types other than pointer types derived from object or incomplete types shall not be restrict-qualified.

### Commentary

The specification of the **restrict** qualifier only defines the behavior for pointers that refer to objects (because it is only intended to deal with such quantities). In the case of function parameters having array type (e.g., void f(float a[restrict][100])); the implicit conversion to pointer type occurs before this constraint is applied (this intent is expressed in WG14/N521, an example in the standard, and the rationale).

### Semantics

1478 The properties associated with qualified types are meaningful only for expressions that are lvalues.[112]

### Commentary

Although type qualifiers are specified in terms of creating new type, they really act as modifiers of the declarator. Use of these keywords gives a type additional properties. However, they do not change its representation or alignment requirements. These properties are associated with the declared object, not its value (although they all specify something about the possible attributes of the values by the objects declared using them). A qualified type can be applied to a non-lvalue through the use of a cast operator (e.g., (const long)1).

### C++

The C++ Standard also associates properties of qualified types with rvalues (3.10p3). Such cases apply to constructs that are C++ specific and not available in C.

### Common Implementations

Some implementations support directives that allow the developer to specify which areas of storage objects or literals are to be held in.

### Coding Guidelines

The fact that type qualifiers are only meaningful for lvalue expressions does not prevent developers using them in other contexts. Such usage is redundant and does not affect how a translator should interpret the
