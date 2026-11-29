# Commentary

A function type describes a function with specified return type. It would be meaningless to say that a function returned a volatile-qualified type. It only gets to return a single value. A function type having a const-qualified return type could be interpreted to mean that the value returned was always the same. The C committee choose not to give this interpretation to such a construct.

# C++

> In fact, if at any time in the determination of a type a cv-qualified function type is formed, the program is ill-formed.

A C++ translator will issue a diagnostic for the appearance of a qualifier in a function type, while a C translator may silently ignore it.

The C++ Standard allows cv-qualifiers to appear in a function declarator. The syntax is:

```
D1 ( parameter-declaration-clause ) cv-qualifier-seq_opt exception-specification_opt
```

the cv-qualifier occurs after what C would consider to be the function type.

# Common Implementations

The most commonly seen behavior is to ignore the type qualifiers.

# Coding Guidelines

Function types whose return type includes a qualifier can occur through the use of typedef names. It would be consistent for a functions return type to use the same typedef name as the objects appearing in its return statement. While it might be unusual for a const-qualified object to appear in a return statement, the usage appears harmless and is not common.

# Example

A footnote in the standard also provides some examples.

```
1 typedef const int CI;
2
3 CI f(int p1)
4 {
5 return p1 + 1;
6 }
```

For two qualified types to be compatible, both shall have the identically qualified version of a compatible type: 1494

# Commentary

The requirements on the types of the operands of the assignment operators ignore any qualifiers on the type of the right operand.

# C++

The C++ Standard does not define the term compatible type. However, the C++ Standard does define the terms layout-compatible (3.9p11) and reference-compatible (8.5.3p4). However, cv-qualifiers are not included in the definition of these terms.

the order of type qualifiers within a list of specifiers or qualifiers does not affect the specified type. 1495

# Commentary

Measurements of qualifier ordering are discussed elsewhere.