3 Except in a declaration of a constructor, destructor, or conversion function, at least one *defining-type-specifier* that is not a *cv-qualifier* shall appear in a complete *type-specifier-seq* or a complete *decl-specifier-type*.95)

4 [Note: *enum-specifier*s, *class-specifier*s, and *typedef-name-specifier*s are discussed in 7.2, Clause 9, and 14.6, respectively. The remaining *type-specifier*s are discussed in the rest of this section. — *end note*]

# ## 7.1.7.1 The cv-qualifiers [dcl.type.cv]

1 There are two *cv-qualifier*s, *const* and *volatile*. Each *cv-qualifier* shall appear at most once in a *cv-qualifier-seq*. If a *cv-qualifier* appears in a *decl-specifier-seq*, the *init-declarator-list* or *member-declarator-list* of the declaration shall not be empty. [Note: 3.9.3 and 8.3.5 describe how cv-qualifiers affect object and function types. — *end note*] Redundant cv-qualifications are ignored. [Note: For example, these could be introduced by typedefs. — *end note*]

2 [Note: Declaring a variable *const* can affect its linkage (7.1.1) and its usability in constant expressions (5.20). As described in 8.6, the definition of an object or subobject of const-qualified type must specify an initializer or be subject to default-initialization. — *end note*]

3 A pointer or reference to a cv-qualified type need not actually point or refer to a cv-qualified object, but it is treated as if it does; a const-qualified access path cannot be used to modify an object even if the object referenced is a non-const object and can be modified through some other access path. [Note: Cv-qualifiers are supported by the type system so that they cannot be subverted without casting (5.2.11). — *end note*]

4 Except that any class member declared *mutable* (7.1.1) can be modified, any attempt to modify a *const* object during its lifetime (3.8) results in undefined behavior. [Example:

```
```
const int ci1 = 3;        // cv-qualified (initialized as required)
ci1 = 4;                  // ill-formed: attempt to modify const

int i = 2;                // not cv-qualified
const int* cip;           // pointer to const int
cip = &i;                 // OK: cv-qualified access path to unqualified
*cip = 4;                 // ill-formed: attempt to modify through ptr to const

int* ip;
ip = const_cast<int*>(cip); // cast needed to convert const int* to int*
*ip = 4;                  // defined: *ip points to i, a non-const object

const int* ciq = new const int (3); // initialized as required
int* iq = const_cast<int*>(ciq);    // cast required
*iq = 4;                  // undefined: modifies a const object
```
```

For another example,

```
```
struct X {
  mutable int i;
  int j;
};
struct Y {
  X x;
  Y();
};

const Y y;
y.x.i++;        // well-formed: mutable member can be modified
y.x.j++;        // ill-formed: const-qualified member modified
```
```

95) There is no special provision for a *decl-specifier-seq* that lacks a *type-specifier* or that has a *type-specifier* that only specifies *cv-qualifier*s. The "implicit int" rule of C is no longer supported.