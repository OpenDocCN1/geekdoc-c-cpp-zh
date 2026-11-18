+   1 { parameter-declaration-clause } cv-qualifier-seq_opt ref-qualifier_opt exception-specification_opt attribute-specifier-seq_opt

and the type of the contained declarator-id in the declaration T D1 is "derived-declarator-type-list T", the type of the declarator-id in D is "derived-declarator-type-list function of (parameter-declaration-clause) cv-qualifier-seq_opt ref-qualifier_opt returning T". The optional attribute-specifier-seq appertains to the function type.

+   2 In a declaration T D where D has the form D1 ( parameter-declaration-clause ) cv-qualifier-seq_opt ref-qualifier_opt exception-specification_opt attribute-specifier-seq_opt trailing-return-type

and the type of the contained declarator-id in the declaration T D1 is "derived-declarator-type-list T", T shall be the single type-specifier auto. The type of the declarator-id in D is "derived-declarator-type-list function of (parameter-declaration-clause) cv-qualifier-seq_opt ref-qualifier_opt returning trailing-return-type". The optional attribute-specifier-seq appertains to the function type.

+   3 A type of either form is a function type.98)
+   
+   parameter-declaration-clause:
+     parameter-declaration-list_opt ...
+     parameter-declaration-list , ...
+   parameter-declaration-list:
+     parameter-declaration
+     parameter-declaration-list , parameter-declaration
+   parameter-declaration:
+     attribute-specifier-seq_opt decl-specifier-seq declarator
+     attribute-specifier-seq_opt decl-specifier-seq declarator = initializer-clause
+     attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt
+     attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt = initializer-clause

The optional attribute-specifier-seq in a parameter-declaration appertains to the parameter.

+   4 The parameter-declaration-clause determines the arguments that can be specified, and their processing, when the function is called. [Note: the parameter-declaration-clause is used to convert the arguments specified on the function call, see 5.2.2. — end note] If the parameter-declaration-clause is empty, the function takes no arguments. The parameter list (void) is equivalent to the empty parameter list. Except for this special case, void shall not be a parameter type (though types derived from void, such as void*, can). If the parameter-declaration-clause terminates with an ellipsis or a function parameter pack (14.5.3), the number of arguments shall be equal to or greater than the number of parameters that do not have a default argument and are not function parameter packs. Where syntactically correct and where "..." is not part of an abstract-declarator, ", ..." is synonymous with "...". [Example: the declaration

```
int printf(const char *, ...);
```

declares a function that can be called with varying numbers and types of arguments.

```
printf("hello world");
printf("%d %d\n", a, b);
```

However, the first argument must be of a type that can be converted to a const char* — end example] [Note: The standard header <cstdarg> contains a mechanism for accessing arguments passed using the ellipsis (see 5.2.2 and 18.10). — end note]

+   5 A single name can be used for several different functions in a single scope; this is function overloading (Clause 13). All declarations for a function shall agree exactly in both the return type and the parameter-type-list. The type of a function is determined using the following rules. The type of each parameter

98) As indicated by syntax, cv-qualifiers are a significant component in function return types.

§ 8.3.5