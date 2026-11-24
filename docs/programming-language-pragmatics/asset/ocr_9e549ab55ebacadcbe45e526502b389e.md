Here new_type is said to be an alias for old_type. Should we treat them as two names for the same type, or as names for two different types that happen to have the same internal structure? The “right” approach may vary from one program to another.

EXAMPLE 7.21
Semantically equivalent alias types

Users of any Unix-like system will be familiar with the notion of permission bits on files. These specify whether the file is readable, writable, and/or executable by its owner, group members, or others. Within the system libraries, the set of permissions for a file is represented as a value of type mode_t. In C, this type is commonly defined as an alias for the predefined 16-bit unsigned integer type:

```
typedef uint16_t mode_t;
```

While C uses structural equivalence for scalars,3 we can imagine the issue that would arise if it used name equivalence uniformly. By convention, permission sets are manipulated using bitwise integer operators:

```
mode_t my_permissions = S_IRUSR | S_IWUSR | S_IRGRP;
/* I can read and write; members of my group can read. */
if (my_permissions & S_IWUSR) ...
```

This convention depends on the equivalence of mode_t and uint16_t. One could ask programmers to convert mode_t objects explicitly to uint16_t before applying an integer operator—or even suggest that mode_t be an abstract type, with insert, remove, and lookup operations that hide the internal representation—but C programmers would probably regard either of these options as unnecessarily cumbersome: in “systems” code, it seems reasonable to treat mode_t and uint16_t the same.

EXAMPLE 7.22
Semantically distinct alias types

Unfortunately, there are other times when aliased types should probably not be the same:

```
type celsius_temp = real;
fahrenheit_temp = real;
var c : celsius_temp;
f : fahrenheit_temp;
...
f := c; (* this should probably be an error *)
```

A language in which aliased types are considered distinct is said to have strict name equivalence. A language in which aliased types are considered equivalent is said to have loose name equivalence. Most Pascal-family languages use loose name equivalence. Ada achieves the best of both worlds by allowing the programmer to indicate whether an alias represents a derived type or a subtype. A subtype is

EXAMPLE 7.23
Derived types and subtypes in Ada

3 Ironically, it uses name equivalence for structs.