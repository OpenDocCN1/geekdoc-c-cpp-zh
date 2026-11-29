# Common Implementations

Implementations assign locations within storage units to bit-fields based on their width (and type if non-`int` bit-fields are supported as an extension). These factors are dealt with by these type compatibility requirements.

# Coding Guidelines

The guideline recommendation specifying a single point of declaration is applicable here.

For two enumerations, corresponding members shall have the same values.

639

# Commentary

The only requirement is on the value, not on how that value was specified in the source. For instance, it could have been obtained through a direct assignment of any number of constant expressions (all returning the same value), or implicitly calculated to be one greater than the previous enumeration constant value.

**C90**

```
```text
... for two enumerations, the members shall have the same values.
```
```

The C90 Standard is lax in not explicitly specifying that the members with the same names have the same values.

**C++**

```
```text
3.2p5 — each definition of D shall consist of the same sequence of tokens; and
```
```

The C++ requirement is stricter than C. In the following two translation units, the object **e_glob** are not considered compatible in C++:

```
```text
│ file_1.c
│ extern enum {A = 1, B = 2} e_glob;
│
│ file_2.c
│ extern enum {B= 2, A = 1} e_glob;
```
```

# Common Implementations

The debugging information written out to the object file in some implementations uses an implied enumeration constant ordering (i.e., that given in the definition). This can cause some inconsistencies in the display of enumeration constants, but debuggers are outside the scope of the standard.

# Coding Guidelines

The guideline recommendation specifying a single point of declaration is applicable here.

# Example

In the following two files members having the same name appear in the same order, but their values are different.

```
```text
│ file_1.c
│ extern enum {E1, E2} z;
│
│ file_2.c
│ extern enum {E1 = 99, E2} z;
```
```