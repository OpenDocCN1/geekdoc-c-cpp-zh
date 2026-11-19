> File scope is available in C++ for backward compatibility with C, but namespaces or static class members should be used instead whenever possible.

# 6. Global Scope.

An identifier whose declaration is not between curly braces and is not declared `static` is said to have **global scope**. The scope of such an identifier begins at the declaration and extends from there to the bottom of the source code file, but it can be extended to other source files with the use of the `extern` keyword. The `extern` declaration may be used to access a globally defined identifier in other source files.

Use of global scope for variables is unnecessary in C++. In general, only classes and namespaces should be defined in global scope. If you need a “global” variable, you can achieve something similar through the use of a `public static` class member or a `namespace` member. Because a compiler deals with one source file at a time, only the linker (or a template-compiler) makes a strong distinction between global and file scope, as Example 20.6 shows.

# EXAMPLE 20.6 Global Versus File Scope

```
In file 1:
int gi;        // global
int g2;        // global
static int g3; // keyword static limits g3 to file scope
(etc.)

In file 2:
int gi;        // linker error!
extern int g2; // OK, share variable space
static int g3; // okay, 2 different variable spaces
(etc.)
```

An identifier in a `namespace` can be made available globally through the use of the **scope resolution operator**, `NamespaceName::`. It can also be made available to other scopes without using scope resolution through the `using` keyword.