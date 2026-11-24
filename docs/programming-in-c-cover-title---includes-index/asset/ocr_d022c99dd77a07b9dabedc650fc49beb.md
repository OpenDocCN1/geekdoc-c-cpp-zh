# Table 9.6 | Declaration of structure constants at the time of structure definition

| const struct | struct |
| :--- | :--- |
| { | { |
| char title [25]; | char title [25]; |
| char author[20]; | char author[20]; |
| int pages; | int pages; |
| float price; | float price; |
| } book={"Programming C", "Anirudh", 450, 225.50}; | } const book={"Programming C", "Anirudh", 450, 225.50}; |
| //<Creation of qualified constant book | //<Creation of qualified constant book |
| (a) | (b) |

It is always better to provide a structure tag-name while creating a structure type. The tag-name is convenient for declaring the variables and constants of the defined structure type later in the program.

16. A structure-type definition can optionally have a storage class specifier and type qualifiers. However, the type qualifiers and storage class specifier (except typedef) should only be used in a structure definition if the structure objects are also declared at the same time. The piece of code in Program 9-2 illustrates this fact.

| Line | Prog 9-2.c | Output window |
| :--- | :--- | :--- |
| 1 | //Use of storage class specifier while defining a structure type | Compilation error "Storage class 'static' not allowed here". |
| 2 | #include<stdio.h> | Remark: |
| 3 | static struct point | • The storage class specifiers except typedef should not be used in a structure-type definition if the objects are not declared at the time of structure definition |
| 4 | { | |
| 5 | int x; | |
| 6 | int y; | |
| 7 | }; | |
| 8 | main( ) | |
| 9 | { | |
| 10 | struct point pt1; | |
| 11 | //<Other statements | |
| 12 | } | |

# Program 9-2 | A program illustrating that a storage class specifier except typedef should not be used while defining a structure type if its objects are not declared at the same time

17. Since a structure definition is a statement, it must always be terminated with a semicolon.

# 9.2.2 Declaring Structure Objects

Variables and constants (i.e. objects) of the created structure type can be declared (actually defined) either at the time of structure definition or after the structure definition. The declaration of variables and constants at the time of structure definition has been discussed in Section 9.2.1. Variables and constants of the created structure type can be created after the structure