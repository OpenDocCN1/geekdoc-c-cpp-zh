![](bbox=[0.28, 0.06, 0.72, 0.24])

Figure 286.1: Number of function definitions containing a given number of definitions of identifiers as objects. Based on the translated form of this book's benchmark programs.

# 287 — 4095 macro identifiers simultaneously defined in one preprocessing translation unit

# Commentary

This limit may appear to be generous. But, it includes macro identifiers declared both by the developer and the implementation (when a system header is included). The standard does not specify limits on the bodies of macro definitions. This is something that usually occupies much more storage than the identifier itself. This limit may be reached in automatically generated code.

# C90

```
1024 macro identifiers simultaneously defined in one translation unit
```

# C++

The following is a non-normative specification.

```
Macro identifiers simultaneously defined in one translation unit [65536]
```

# Common Implementations

Most vendors include a large number of identifiers in their system headers. This is particularly true on workstations where the total number of identifiers declared in system headers can exceed 15,000 (see *footnote Table 1897.1*). Developers have no control over the contents of these headers. It would not be uncommon for the total number of macros in a translation unit to exceed this limit (assuming an appropriate number of system headers are included).

There are several public domain preprocessors that might be of use if this translator limit on number of macro identifiers is encountered. However, if the problem is caused by lack of storage on the host where the translation is performed, such a tool may not be of practical use. Using a different preprocessor, from the one provided as part of the implementation also introduces the problem of ensuring that any predefined, by one preprocessor, macro names are also defined with the same bodies when another preprocessor is used.

# 288 — 127 parameters in one function definition

# Commentary

This limit is rarely reached except in automatically generated code, even then it is rare.