with the case of source code containing so called _old style_ and function prototype declarations for the same function.

Calls where the visible function declaration uses an old style declaration, have their arguments promoted using the default argument promotions. The types of the promoted arguments are required to be compatible with the parameter types in the function definition (which uses a prototype). This requirement on the parameter types in the function definition ensures that argument/parameter storage layout calculations (made by an implementation) are consistent.

The ellipsis terminator is a special case. Some translators are known to handle arguments passed to this parameter differently than when there is a declared type (the unknown nature of the arguments sometimes means that this special processing is a necessity). Given the possibility of this implementation technique the Committee decided not to require the behavior to be defined if the two kinds of declarations were used.

There can be no check on the number of parameters in the two declarations, since one of them does not have any. This issue is covered elsewhere.

# C++

The C++ Standard does not support the C identifier list form of parameters. An empty parameter list is interpreted differently:

> If the parameter-declaration-clause is empty, the function takes no arguments.

The two function declarations do not then agree:

> After all adjustments of types (during which typedefs (7.1.3) are replaced by their definitions), the types specified by all declarations referring to a given object or function shall be identical. ...

A C++ translator is likely to issue a diagnostic if two declarations of the same function do not agree (the object code file is likely to contain function signatures, which are based on the number and type of the parameters in the declarations).

# Other Languages

Very few languages (Perl does) have to deal with the issue of developers being able to declare functions using two different sets of syntax rules.

# Common Implementations

Implementations are not required to, and very few do, issue diagnostics if these requirements are not met. Whether programs fail to work as expected, if these requirements are not met, often depends on the characteristics of the processor. For those processors that have strict alignment requirements translators usually assign parameters at least the same alignment as those of the type int (ensuring that integer types with less rank are aligned on the storage boundaries of their promoted type). For processors that have more relaxed alignment requirements, or where optimisations are possible for the smaller integer types, parameters having a type whose rank less than that of the type int are sometime assigned a different storage location than if they had a type of greater rank. In this case, the arguments, which will have been treated as having at least type int, will be at different storage locations in the function definitions stack frame.

# Coding Guidelines

This case shows that gradually introducing function prototypes into existing source code can cause behavioral differences that did not previously exist. Most of the benefits of function prototype usage come from the checks that translators perform at the point of call. Defining a function using prototype notation and having an old style function declaration visible in a header offers little benefit (unless the function has internal linkage and is visible at all the places it is called). If an existing old style function definition is modified to use a function prototype in its definition, then it is effectively new code and any applicable guideline recommendations apply.