# Example

In the following example the identifiers X and Y have the same scope; the identifier Z is in a different scope.

```
1  void f(void)
2  {
3  int X;
4  int Y;
5
6  {
7  int X; /* A different object named X. */
8  int Z;
9
10 } /* Scope of X and Z ended at the } */
11 } /* Scope of X and Y ended at the } */
12
13 void g(void)
14 {
15 for (int index = 0; index < 10; index++)
16 {
17 int index;
18 /* Scope of second index ends here. */
19 /* Scope of first one ends here. */
```

416

Structure, union, and enumeration tags have scope that begins just after the appearance of the tag in a type specifier that declares the tag.

tag scope begins

# Commentary

The scope of some identifiers does not start until their declarator is complete. Applying such a rule to tags would prevent self-referencing structure and union types (i.e., from having members that pointed at the type currently being defined).

441 identifier scope begins

```
1  struct S1_TAG {
2      struct S1_TAG *next;
3  };
```

However, just because a tag is in scope and visible does not mean it can be referenced in all of the contexts that a tag can appear in. A tag name may be visible, but denoting what is known as an incomplete type.

558 incomplete type completed by

```
1  struct S2_TAG {
2      char mem1[sizeof(struct S2_TAG)]; /* Constraint violation. */
3  };
4
5  /*
6   * Here E_TAG becomes visible once the opening { is reached,
7   * However, the decision on the size of the integer type chosen may
8   * require information on all of the enumeration constant values and
9   * its type is incomplete until the closing }.
10  */
11 enum E_TAG { E1 = sizeof(enum E_TAG) };
```

# C++

The C++ Standard defines the term point of declaration (3.3.1p1). The C++ point of declaration of the identifier that C refers to as a tag is the same (3.3.1p5). The scope of this identifier starts at the same place in C and C++ (3.3.2p1, 3.3.5p3).

# Coding Guidelines

The scope of a tag is important because of how it relates to completing a previous incomplete structure or union type declaration. This issue is discussed in more detail elsewhere.

558 incomplete type completed by