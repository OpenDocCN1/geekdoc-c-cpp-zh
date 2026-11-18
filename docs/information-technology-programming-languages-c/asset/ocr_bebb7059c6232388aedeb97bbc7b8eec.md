# 11.3.5 Functions

1 In a declaration T D where D has the form

D1 ( parameter-declaration-clause ) cv-qualifier-seq_opt
ref-qualifier_opt noexcept-specifier_opt attribute-specifier-seq_opt

and the type of the contained declarator-id in the declaration T D1 is “derived-declarator-type-list T”, the type
of the declarator-id in D is “derived-declarator-type-list noexcept_opt function of (parameter-declaration-clause)
cv-qualifier-seq_opt ref-qualifier_opt returning T”, where the optional noexcept is present if and only if the
exception specification (18.4) is non-throwing. The optional attribute-specifier-seq appertains to the function
type.

2 In a declaration T D where D has the form

D1 ( parameter-declaration-clause ) cv-qualifier-seq_opt
ref-qualifier_opt noexcept-specifier_opt attribute-specifier-seq_opt trailing-return-type

and the type of the contained declarator-id in the declaration T D1 is “derived-declarator-type-list T”, T shall be
the single type-specifier auto. The type of the declarator-id in D is “derived-declarator-type-list noexcept_opt
function of (parameter-declaration-clause) cv-qualifier-seq_opt ref-qualifier_opt returning U”, where U is the type
specified by the trailing-return-type, and where the optional noexcept is present if and only if the exception
specification is non-throwing. The optional attribute-specifier-seq appertains to the function type.

3 A type of either form is a function type. 100)

parameter-declaration-clause:
parameter-declaration-list_opt ...opt
parameter-declaration-list , ...

parameter-declaration-list:
parameter-declaration
parameter-declaration-list , parameter-declaration

parameter-declaration:
attribute-specifier-seq_opt decl-specifier-seq declarator
attribute-specifier-seq_opt decl-specifier-seq declarator = initializer-clause
attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt
attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt = initializer-clause

The optional attribute-specifier-seq in a parameter-declaration appertains to the parameter.

4 The parameter-declaration-clause determines the arguments that can be specified, and their processing, when
the function is called. [Note: The parameter-declaration-clause is used to convert the arguments specified on
the function call; see 8.2.2. — end note] If the parameter-declaration-clause is empty, the function takes
no arguments. A parameter list consisting of a single unnamed parameter of non-dependent type void is
equivalent to an empty parameter list. Except for this special case, a parameter shall not have type cv void.
If the parameter-declaration-clause terminates with an ellipsis or a function parameter pack (17.5.3),
the number of arguments shall be equal to or greater than the number of parameters that do not have a default
argument and are not function parameter packs. Where syntactically correct and where “...” is not part of
an abstract-declarator, “, ...” is synonymous with “...”. [Example: The declaration

int print(const char *, ...);

declares a function that can be called with varying numbers and types of arguments.

print("hello world");
print("a"d "b"d"d", a, b);

However, the first argument must be of a type that can be converted to a const char* — end example]

[Note: The standard header <cstdarg> contains a mechanism for accessing arguments passed using the

100) As indicated by syntax, cv-qualifiers are a significant component in function return types.