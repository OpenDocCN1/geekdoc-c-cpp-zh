# Other Languages

Not all languages that support enumeration constants allow the value, used to represent them during program execution, to be specified in their definition.

# Coding Guidelines

Some guideline documents recommend against assigning an explicit value to an enumeration constant. Such recommendations limit enumeration types to having a symbolic role only. It has the effect of giving developers no choice but to use object-like macros to create sets of identifiers having bit-set roles. Using macros instead of enumerations makes it much more difficult for static analysis tools to deduce an association between identifiers (it may still be made apparent to human readers by grouping of macro definitions and appropriate commenting), which in turn will reduce their ability to flag suspicious use of such identifiers.

1443 If the first enumerator has no =, the value of its enumeration constant is 0.

# Commentary

This choice is motivated by common usage and the fact that arrays are zero based. Most enumeration types contain relatively few enumeration constants and many do not explicitly assign a value to any of them.

# Other Languages

This is the common convention specified by other languages, or by implementations of other languages that do not specify the initial value.

1444 Each subsequent enumerator with no = defines its enumeration constant as the value of the constant expression obtained by adding 1 to the value of the previous enumeration constant.

# Commentary

If the previous enumeration constant had the value MAX_INT, adding one will produce a value that cannot be represented in an int, violating a constraint.

# Other Languages

This is the common convention specified by other languages, or by implementations of other languages that do not specify the initial value.

1445 (The use of enumerators with = may produce enumeration constants with values that duplicate other values in the same enumeration.)

# Commentary

When such enumeration constants are tested for equality with each other the result will be 1 (true), because it is their values not their spellings that are compared.

# C++

The C++ Standard does not explicitly mention this possibility, although it does give an example, 7.2p2, of an enumeration type containing more than one enumeration constant having the same value.

# Other Languages

No languages known to your author, that support the explicit definition of enumeration constant values, prohibits the appearance of duplicate values in the same enumeration.

# Coding Guidelines

There are two ways in which more than one enumeration constant, in the same enumerated type, can have the same value. Either the values were explicitly assigned, or the at least one of the values was implicitly assigned its value. This usage may be an oversight, or it may be intentional (i.e., fixing the names of the first and last enumeration constant when it is known that new members may be added at a later date). These guideline recommendations are not intended to recommend against the creation of faults in code. What of the intended usage?