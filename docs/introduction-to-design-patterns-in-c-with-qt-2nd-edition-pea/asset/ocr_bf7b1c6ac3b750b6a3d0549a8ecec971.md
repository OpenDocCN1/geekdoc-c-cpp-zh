the included header <iostream> contains the Standard Library definitions for input/output.

# using namespace

Symbols from the Standard Library (Appendix B, “Standard Headers”) are enclosed in the namespace std.

A namespace (Section 20.4) is a collection of classes, functions, and objects that can be addressed with a named prefix. The using declaration tells the compiler to add all symbols from the specified namespace (std) into the global namespace.

# 1.3.2 Declaring and Initializing Variables

Variable declarations come in three styles in C++ :

```
type-expr variableName;
type-expr variableName = init-expr;
type-expr variableName (init-expr);
```

In the first form, the variable might not be initialized. The third form is an alternative syntax for the second.

# 1.3.3 Selection

C++ provides the usual assortment of syntax variations for selection and control structures, which Section 19.2.2 discusses.

# 1.3.4 Iteration

Example 1.1 uses two of the three iteration structures provided by C++. Section 19.2.3 discusses all three.

# 1.4 Standard Input and Output

In Example 1.1, the directive

```
#include <iostream>
```

enabled you to use predefined global input (istream) and output (ostream) objects.