A complicating factor is the use of type names in declarations. As noted previously, type expressions in declarations may or may not be given explicit names. For example, in C, variable declarations may be given using anonymous types (type constructors applied without giving them names), but names can also be given right in structs and unions, or by using a typedef. For example, consider the C code:

```
struct RecA{
    char x;
    int y;
} a;
typedef struct RecA RecA;
typedef struct{
    char x;
    int y;
} RecB;
RecB b;
struct{
    char x;
    int y;
} c;
```

Variable a has a data type with two names: struct RecA and RecA (as given by the typedef). Variable b's type has only the name RecB (the struct name was left blank). And variable c's type has no name at all! (Actually, c's type still has a name, but it is internal and cannot be referred to by the programmer). Of course, the types struct RecA, RecA, RecB, and c's anonymous type are all structurally equivalent.

Structural equivalence in the presence of type names remains relatively simple—simply replace each name by its associated type expression in its declaration—except for recursive types, where this rule would lead to an infinite loop (recall that a major reason for introducing type names is to allow for the declaration of recursive types). Consider the following example (a variation on an example used previously):

```
typedef struct CharListNode* CharList;
typedef struct CharListNode2* CharList2;
struct CharListNode{
    char data;
    CharList next;
};
struct CharListNode2{
    char data;
    CharList2 next;
};
```