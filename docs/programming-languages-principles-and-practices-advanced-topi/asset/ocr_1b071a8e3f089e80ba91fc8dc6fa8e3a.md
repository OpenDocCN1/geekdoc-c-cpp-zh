specifies an **incomplete type** in C or C++, so this declaration is also not a definition. (Such specialized declarations are used to resolve recursive definitions and in cases where the complete definition can only be found at link time—see subsequent remarks in this chapter.)

In dynamically typed languages such as Lisp, Smalltalk, and Python, variable names typically have only a value binding, with the type attributes belonging to the associated values.

Declarations commonly appear in particular language constructs. One such standard language construct, typically called a **block**, consists of a sequence of declarations followed by a sequence of statements. Within a block, the sequence of statements following a declaration are surrounded by syntactic markers such as braces or begin-ends. In C, blocks are called **compound statements** and appear as the body of functions, and also anywhere an ordinary program statement could appear. Thus,

```
void p() {
    double r, z; /* the block of p */
    ...
    { int x, y; /* another, nested, block */
        x = 2;
        y = 0;
        x += 1;
    }
    ...
}
```

establishes two blocks, one of which represents the body of p and the other nested inside the body of p.

In addition to declarations associated with blocks, C also has an “external” or “global” set of declarations outside any compound statement:

```
int x;
double y;
/* these are external to all functions
and so global */
main()
{ int i, j; /* these are associated with the block of main only */
    ...
}
```

Declarations that are associated with a specific block are also called **local**, while declarations in surrounding blocks (or global declarations) are called **nonlocal** declarations. For example, in the previous definition of procedure p, variables r and z are local to p but are nonlocal from within the second block nested inside p.