# 8 Declarators [decl.decl]

1 A declarator declares a single variable, function, or type, within a declaration. The *init-declarator-list* appearing in a declaration is a comma-separated sequence of declarators, each of which can have an initializer.

init-declarator-list:
 init-declarator
 init-declarator-list , init-declarator

init-declarator:
 declarator initializer_opt

2 The three components of a simple-declaration are the attributes (7.6), the specifiers (*decl-specifier-seq*; 7.1) and the declarators (*init-declarator-list*). The specifiers indicate the type, storage class or other properties of the entities being declared. The declarators specify the names of these entities and (optionally) modify the type of the specifiers with operators such as * (pointer to) and () (function returning). Initial values can also be specified in a declaration; initializers are discussed in 8.6 and 12.6.

3 Each *init-declarator* in a declaration is analyzed separately as if it was in a declaration by itself. [Note: A declaration with several declarators is usually equivalent to the corresponding sequence of declarations each with a single declarator. That is

T D1, D2, ... Dn;
is usually equivalent to

T D1; T D2; ... T Dn;

where T is a *decl-specifier-seq* and each D1 is an *init-declarator*. One exception is when a name introduced by one of the declarators hides a type name used by the *decl-specifiers*, so that when the same *decl-specifiers* are used in a subsequent declaration, they do not have the same meaning, as in

struct S { ... };
S S, T; // declare two instances of struct S

which is not equivalent to

struct S { ... };
S S;
S T; // error

Another exception is when T is auto (7.1.7.4), for example:

auto i = 1, j = 2.0; // error: deduced types for i and j do not match

as opposed to

auto i = 1; // OK: i deduced to have type int
auto j = 2.0; // OK: j deduced to have type double

-- end note --]

4 Declarators have the syntax

declarator:
 ptr-declarator
 noptr-declarator parameters-and-qualifiers trailing-return-type

ptr-declarator:
 noptr-declarator
 ptr-operator ptr-declarator