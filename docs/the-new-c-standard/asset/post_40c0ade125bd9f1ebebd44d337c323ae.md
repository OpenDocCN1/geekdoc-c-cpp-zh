
![](img/6ea6e31db55f4232776e312caa41a33e_334_0.png)

Figure 283.1: Number of identifiers, with external linkage, having a given length. Based on the translated form of this book's benchmark programs. Information on the length of all identifiers in the visible source is given elsewhere (see Figure 792.7).

### Coding Guidelines

The developer has no control over the design of an implementation. Although implementations do not go out of their way to make inefficient use of host resources, there is not always the commercial incentive, on some hosts, to improve the quality of a translator.

## 285 — 4095 external identifiers in one translation unit

### Commentary

This limit may appear to be generous. But, it includes identifiers declared both by the developer and the implementation (when a system header is included). This limit may be reached in automatically generated code. The standard does not define a per program limit. This is mainly because some linkers are not provided by the translator vendor and are in many ways outside of these vendors' control.

### C90

> > 511 external identifiers in one translation unit

### C++

The following is a non-normative specification.

> > External identifiers in one translation unit [655:36]

Annex Bp2

### Common Implementations

Most vendors include a large number of identifiers in their system headers. This is particularly true on workstations where the total number of identifiers declared in system headers can exceed 15,000 (see Table 1897.1). Developers have no control over the contents of these headers.

## 5.2.4.1 Translation limits

### Usage

External declaration usage information is given elsewhere (see Figure 1810.1).

Table 285.1: Number of identifiers with external linkage (total 487), and total number of identifiers (total 810), implementations are required to declare in the standard headers.
| Header | External Identifiers | Total Identifiers | Header | External Identifiers | Total Identifiers |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <assert.h> | 1 | 2 | <signal.h> | 2 | 12 |
| <complex.h> | 66 | 71 | <stdarg.h> | 3 | 5 |
| <ctype.h> | 15 | 15 | <stdbool.h> | 0 | 4 |
| <errno.h> | 1 | 4 | <stddef.h> | 0 | 5 |
| <fenv.h> | 11 | 24 | <stdint.h> | 0 | 38 |
| <float.h> | 0 | 31 | <stdio.h> | 49 | 65 |
| <inttypes.h> | 6 | 62 | <stdlib.h> | 96 | 97 |
| <iso646.h> | 0 | 11 | <string.h> | 22 | 24 |
| <limits.h> | 0 | 19 | <tgmath.h> | 0 | 60 |
| <locale.h> | 2 | 10 | <time.h> | 9 | 15 |
| <math.h> | 184 | 203 | <wchar.h> | 59 | 68 |
| <setjmp.h> | 2 | 3 | <wctype.h> | 18 | 22 |

> — 511 identifiers with block scope declared in one block

### Commentary

This limit may be reached in automatically generated code. In human-written code more than 10 identifiers declared in block scope is uncommon.

### C90

> 127 identifiers with block scope declared in one block

### C++

The following is a non-normative specification.

> Identifiers with block scope declared in one block [1024]

### Common Implementations

Most implementations take advantage of the scoping nature of blocks to create symbol table information when the declaration is encountered and to remove it (freeing up the storage used) when the block scope terminates. For implementations that operate in a single pass, generating machine code on a basic block basis, this can result in considerable storage savings. High-powered optimizing translators may still generate machine code in a single pass, but they usually build a tree representing all of the statements and expressions within each function. This means that information on block scope declarations cannot be freed up at the end of the block in which they occur.

### Coding Guidelines

Having a large number of objects defined in the same block may be an indicator that a function definition has grown too large and needs to be split up, or an indicator that a structure type needs to be created. Although this is a design issue, there is a potential impact on comprehension effort. However, your author knows of no method of comparing the comprehension effort required for the various cases and so is silent on the subject.

### Usage

The 53,630 function definitions in the translated form of this book’s benchmark programs contained: definitions of 76 structure, union or enumeration types that included a tag; **6 typedef** definitions; and definitions of 70 enumeration constants.

![](img/6ea6e31db55f4232776e312caa41a33e_336_0.png)

Figure 286.1: Number of function definitions containing a given number of definitions of identifiers as objects. Based on the translated form of this book's benchmark programs.

## 287 — 4095 macro identifiers simultaneously defined in one preprocessing translation unit

### Commentary

This limit may appear to be generous. But, it includes macro identifiers declared both by the developer and the implementation (when a system header is included). The standard does not specify limits on the bodies of macro definitions. This is something that usually occupies much more storage than the identifier itself. This limit may be reached in automatically generated code.

### C90

```
1024 macro identifiers simultaneously defined in one translation unit
```

### C++

The following is a non-normative specification.

```
Macro identifiers simultaneously defined in one translation unit [65536]
```

### Common Implementations

Most vendors include a large number of identifiers in their system headers. This is particularly true on workstations where the total number of identifiers declared in system headers can exceed 15,000 (see footnote Table 1897.1). Developers have no control over the contents of these headers. It would not be uncommon for the total number of macros in a translation unit to exceed this limit (assuming an appropriate number of system headers are included).

There are several public domain preprocessors that might be of use if this translator limit on number of macro identifiers is encountered. However, if the problem is caused by lack of storage on the host where the translation is performed, such a tool may not be of practical use. Using a different preprocessor, from the one provided as part of the implementation also introduces the problem of ensuring that any predefined, by one preprocessor, macro names are also defined with the same bodies when another preprocessor is used.

## 288 — 127 parameters in one function definition

### Commentary

This limit is rarely reached except in automatically generated code, even then it is rare.

![](img/6ea6e31db55f4232776e312caa41a33e_337_0.png)

Figure 287.1: Number of source files containing a given number of identifiers defined as macro names in #define preprocessing directives. Unique macro name counts an identifier once, irrespective of the number of #define directives it appears in. Based on the visible form of the .c and .h files.

![](img/6ea6e31db55f4232776e312caa41a33e_337_1.png)

Figure 287.2: Number of translation units containing a given number of evaluations of #define preprocessing directives, excluding the contents of system headers, during translation of this book’s benchmark programs (there were a total of 1,432,735 macros defined, of which 313,620 were function-like macros).

### C90

31 parameters in one function definition

### C++

The following is a non-normative specification.

Parameters in one function definition [256]

### Common Implementations

Few hosted implementations place restrictions on the number of parameters in a function definition. Having one parameter on a stack is much the same as having 100. However, storage-limited execution environments (invariably freestanding) often limit the maximum number of parameters in a function definition. The C binding for the GKS Standard[653] did manage to exceed the C90 limit, but this is uncommon.

### Coding Guidelines

Some coding guideline documents recommend that use of file scope objects be minimized.[043] This has the consequence of increasing the number of parameters in function definitions. Other guideline documents
