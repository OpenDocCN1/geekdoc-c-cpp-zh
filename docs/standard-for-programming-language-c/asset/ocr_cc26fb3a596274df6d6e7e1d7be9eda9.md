```
ip = a.operator int*(); // explicit call to template operator A::operator int*()
}
```

— end example] [ Note: Because the explicit template argument list follows the function template name, and because conversion member function templates and constructor member function templates are called without using a function name, there is no way to provide an explicit template argument list for these function templates. — end note ]

6 A specialization of a conversion function template is not found by name lookup. Instead, any conversion function templates visible in the context of the use are considered. For each such operator, if argument deduction succeeds (14.8.2.3), the resulting specialization is used as if found by name lookup.

7 A using-declaration in a derived class cannot refer to a specialization of a conversion function template in a base class.

8 Overload resolution (13.3.3.2) and partial ordering (14.5.6.2) are used to select the best conversion function among multiple specializations of conversion function templates and/or non-template conversion functions.

# 14.5.3 Variadic templates [temp.variadic]

1 A template parameter pack is a template parameter that accepts zero or more template arguments. [ Example: template<class ... Types> struct Tuple { };
Tuple<> t0; // Types contains no arguments
Tuple<int> t1; // Types contains one argument: int
Tuple<int, float> t2; // Types contains two arguments: int and float
Tuple<> error; // error: 0 is not a type
— end example ]

2 A function parameter pack is a function parameter that accepts zero or more function arguments. [ Example: template<class ... Types> void f(Types ... args);
f(); // OK: args contains no arguments
f(1); // OK: args contains one argument: int
f(2, 1.0); // OK: args contains two arguments: int and double
— end example ]

3 A parameter pack is either a template parameter pack or a function parameter pack.

4 A pack expansion consists of a pattern and an ellipsis, the instantiation of which produces zero or more instantiations of the pattern in a list (described below). The form of the pattern depends on the context in which the expansion occurs. Pack expansions can occur in the following contexts:

+   (4.1) — In a function parameter pack (8.3.5); the pattern is the parameter-declaration without the ellipsis.
+   (4.2) — In a using-declaration (7.3.3); the pattern is a using-declarator.
+   (4.3) — In a template parameter pack that is a pack expansion (14.1):
+   (4.3.1) — if the template parameter pack is a parameter-declaration; the pattern is the parameter-declaration without the ellipsis;
+   (4.3.2) — if the template parameter pack is a type-parameter with a template-parameter-list, the pattern is the corresponding type-parameter without the ellipsis.
+   (4.4) — In an initializer-list (8.6); the pattern is an initializer-clause.
+   (4.5) — In a base-specifier-list (Clause 10); the pattern is a base-specifier.
+   (4.6) — In a mem-initializer-list (12.6.2) for a mem-initializer whose mem-initializer-id denotes a base class; the pattern is the mem-initializer.