```
direct-abstract-declarator_opt [ assignment-expression_opt ]
```

C90 only permitted constant-expression_opt to appear between [ and ].

# C++

The C++ Standard supports the C90 forms. It also includes the additional form (8.1p1):

```
direct-abstract-declarator_opt ( parameter-declaration-clause ) cv-qualifier-seq_opt exception-specification_opt
```

# Other Languages

A few languages (e.g., Algol 68) have a concept similar to that of abstract declarator (i.e., an unnamed type that can appear in certain contexts, such as casts).

# Coding Guidelines

The term type is applied generically to all type declarators, whether they declare identifiers or not. Developers do not appear to make a distinction between declarators and abstract declarators.

More cognitive effort is needed to comprehend an abstract declarator than a declarator because of the additional task of locating the position in the token sequence where the identifier would have been, had it not been omitted. Whether there is sufficient benefit in providing an identifier (taking into account the costs of providing it in the first place) to make a guideline recommendation worthwhile is a complex question that your author does not yet feel capable of answering.

# Semantics

In several contexts, it is necessary to specify a type.

# Commentary

These contexts are: a compound literal, the type in a cast operation, the operand of sizeof, and parameter types in a function prototype declaration that omits the identifiers.

This is accomplished using a type name, which is syntactically a declaration for a function or an object of that type that omits the identifier.

# Commentary

This defines the term type name (and saying in words what is specified in the syntax).

# C++

Restrictions on the use of type names in C++ are discussed elsewhere.

# Coding Guidelines

A type-name is syntactically a declaration and it is possible to declare identifiers using it. For instance:

```
void f_1(int p)
1 {
2     p=enum( apple, orange, pair)sizeof(enum (brazil, cashu, almond));
3 }
4
5
6 struct T (int mem; f_2(void)
7
8 {
9     struct T loc;
10    /* ... */
11    return loc;
12 }
```

Such uses are not common and might come as a surprise to some developers. The cost incurred by this usage is that readers of the source may have to spend additional time searching for the identifiers declared, because they do not appear in an expected location. There is no obvious worthwhile benefit (although there is a C++ compatibility benefit) in a guideline recommendation against this usage.