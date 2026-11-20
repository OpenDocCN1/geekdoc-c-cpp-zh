# OVERLOADING OF FUNCTION TEMPLATES

# What Is Legitimate Overloading of a Function Template?

The rules for non-template function overloading (same name, but distinct argument types) may be applied to a function template, and the overloading is valid if.

+   The return type is different.

+   Except for the naming of parameters and the existence of default arguments, the template parameter list is different.

Comparing two argument types for a regular function is simple for the compiler since it knows all the information. A type within a template, on the other hand, may not have been determined yet. As a result, the estimated rule for when two parameter types are equal is that non-dependent types and values must match, and dependent types and expressions must have the exact spelling, except for template parameters, which may be renamed. If, however, two values inside the types are regarded distinct under such varied spellings yet always instantiate to the same values, the overloading is incorrect, but no compiler diagnostic is necessary.

# Syntax:

```
template<typename T>
void f(T*) { }
```

```
template<typename T>
void f(T) { }
```