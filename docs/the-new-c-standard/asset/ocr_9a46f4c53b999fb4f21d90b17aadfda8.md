```
```c
void g(int (*funcp)(void))
{
    /* ... ... */
    (*funcp)(); /* or funcp() ... */
}

or, equivalently,

void g(int func(void))
{
    /* ... ... */
    func(); /* or +func() ... */
}
```
```

# Other Languages

The second declaration of g is the form often used by other languages.

# Coding Guidelines

While the second form of declaration of g may appear more intuitive to many developers, this may be because they have relatively little experience using function pointers. The first declaration of g uses the form needed to declare an object as a pointer to a function type and developers that regularly use pointer to function types will practiced in reading it.

# 6.9.2 External object definitions

# Semantics

1848 If the declaration of an identifier for an object has file scope and an initializer, the declaration is an external definition for the identifier.

# Commentary

An external definition is an external declaration that is also a definition. The presence of an initializer turns a declaration into a definition, irrespective of its linkage. The definition of an object causes storage to be reserved for it.

# C++

The C++ Standard does not define the term external definition. The object described above is simply called a definition in C++.

# Other Languages

The conditions under which a declaration is also a definition of an object vary between languages, depending on the model of separate translation they use.

# Common Implementations

The base document did not support the use of initializers on declarations that included the extern storage-class specifier.

# Coding Guidelines

Common usage is for developers to use the term definition, rather than external definition, to refer to such declarations. There does not appear to be a worthwhile benefit in attempting to change this common usage.

1849 A declaration of an identifier for an object that has file scope without an initializer, and without a storage-class specifier or with the storage-class specifier static, constitutes a tentative definition.

# Commentary

This defines the term tentative definition (which is only used in this, 6.9.2, subclause). Tentative definitions are a halfway house. They indicate that a declaration might be a definition, but the door is left open for a later declaration, in the same translation unit to be the actual definition or simply another tentative definition.