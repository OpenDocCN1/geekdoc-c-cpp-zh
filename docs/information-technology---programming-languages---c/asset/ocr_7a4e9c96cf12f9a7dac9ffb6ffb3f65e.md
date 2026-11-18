# 3.4.6 Using-directives and namespace aliases

In a *using-directive* or *namespace-alias-definition*, during the lookup for a *namespace-name* or for a name in a *nested-name-specifier* only namespace names are considered.

# 3.5 Program and linkage

A program consists of one or more *translation units* (Clause 2) linked together. A translation unit consists of a sequence of declarations.

*translation-unit:*
*declaration-seq*opt

A name is said to have *linkage* when it might denote the same object, reference, function, type, template, namespace or value as a name introduced by a declaration in another scope:
— When a name has *external linkage* , the entity it denotes can be referred to by names from scopes of other translation units or from other scopes of the same translation unit.
— When a name has *internal linkage* , the entity it denotes can be referred to by names from other scopes in the same translation unit.
— When a name has *no linkage* , the entity it denotes cannot be referred to by names from other scopes.

A name having namespace scope (3.3.6) has internal linkage if it is the name of
— a variable, function or function template that is explicitly declared *static*; or,
— a variable that is explicitly declared *const* or *constexpr* and neither explicitly declared *extern* nor previously declared to have external linkage; or
— a data member of an anonymous union.

An unnamed namespace or a namespace declared directly or indirectly within an unnamed namespace has internal linkage. All other namespaces have external linkage. A name having namespace scope that has not been given internal linkage above has the same linkage as the enclosing namespace if it is the name of
— a variable; or
— a function; or
— a named class (Clause 9), or an unnamed class defined in a typedef declaration in which the class has the typedef name for linkage purposes (7.1.3); or
— a named enumeration (7.2), or an unnamed enumeration defined in a typedef declaration in which the enumeration has the typedef name for linkage purposes (7.1.3); or
— an enumerator belonging to an enumeration with linkage; or
— a template.

In addition, a member function, static data member, a named class or enumeration of class scope, or an unnamed class or enumeration defined in a class-scope typedef declaration such that the class or enumeration has the typedef name for linkage purposes (7.1.3), has external linkage if the name of the class has external linkage.

The name of a function declared in block scope and the name of a variable declared by a block scope *extern* declaration have linkage. If there is a visible declaration of an entity with linkage having the same name and type, ignoring entities declared outside the innermost enclosing namespace scope, the block scope declaration declares that same entity and receives the linkage of the previous declaration. If there is more than one such

§ 3.5