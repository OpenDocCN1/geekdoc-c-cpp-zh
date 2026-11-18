8 Overload resolution (13.3.3.2) and partial ordering (14.5.6.2) are used to select the best conversion function among multiple specializations of conversion function templates and/or non-template conversion functions.

# 14.5.3 Variadic templates [temp.variadic]

+   1 A template parameter pack is a template parameter that accepts zero or more template arguments. [ Example:
+   template<class ... Types> struct Tuple { };
+   Tuple<> t0; // Types contains no arguments
+   Tuple<int> t1; // Types contains one argument: int
+   Tuple<int, float> t2; // Types contains two arguments: int and float
+   Tuple<> error; // error: 0 is not a type
+   — end example ]

+   2 A function parameter pack is a function parameter that accepts zero or more function arguments. [ Example:
+   template<class ... Types> void f(Types ... args);
+   f(); // OK: args contains no arguments
+   f(1); // OK: args contains one argument: int
+   f(2, 1.0); // OK: args contains two arguments: int and double
+   — end example ]

+   3 A parameter pack is either a template parameter pack or a function parameter pack.

+   4 A pack expansion consists of a pattern and an ellipsis, the instantiation of which produces zero or more instantiations of the pattern in a list (described below). The form of the pattern depends on the context in which the expansion occurs. Pack expansions can occur in the following contexts:

+   — In a function parameter pack (8.3.5); the pattern is the parameter-declaration without the ellipsis.
+   — In a template parameter pack that is a pack expansion (14.1):
+   — if the template parameter pack is a parameter-declaration; the pattern is the parameter-declaration without the ellipsis;
+   — if the template parameter pack is a type-parameter with a template-parameter-list; the pattern is the corresponding type-parameter without the ellipsis.
+   — In an initializer-list (8.5); the pattern is an initializer-clause.
+   — In a base-specifier-list (Clause 10); the pattern is a base-specifier.
+   — In a mem-initializer-list (12.6.2); the pattern is a mem-initializer.
+   — In a template-argument-list (14.3); the pattern is a template-argument.
+   — In a dynamic-exception-specification (15.4); the pattern is a type-id.
+   — In an attribute-list (7.6.1); the pattern is an attribute.
+   — In an alignment-specifier (7.6.2); the pattern is the alignment-specifier without the ellipsis.
+   — In a capture-list (5.1.2); the pattern is a capture.
+   — In a sizeof... expression (5.3.3); the pattern is an identifier.

[ Example:

§ 14.5.3