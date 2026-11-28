| Address label(s) | Label(s) | Address | Value |
| :--- | :--- | :--- | :--- |
| | paperback.title[2]-[19] | 402-419 | |
| | paperback.cost | 420-423 | 4.5 |
| | n | 424-427 | 3 |
| local | local.x | 428-431 | |
| | local.y | 432-435 | |
| x | x.x | 700-703 | 2 |
| | x.y | 704-707 | |

Writing out the memory map enforces an understanding of which things are variables: fraction is a structure definition, not a variable name. It does not belong in the memory map. This memory map also shows how a label can be used for both a structure variable (x) and a field within that structure (x.x). Although they label bytes starting at the same address (700), x refers to a struct fraction (8 bytes), while x.x refers to an int (4 bytes).

# 4.4.3 Nested Structures

Structures can be nested, so that a field within a structure is itself another structure. For example:

```
struct name {
   char   first[32];
   char   last[32];
};
```

```
struct person {
   int     age;
   float   ppq;
   struct name title;   /* nested structure */
};   /* "name" must be defined above */
```

```
struct person boss;
boss.age=80;
boss.ppq=0.1;
strcpy(boss.title.first,"Dean");
strcpy(boss.title.last,"Smith");
```

The memory map for this code may be written as: