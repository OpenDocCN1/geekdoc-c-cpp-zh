This use of explicit specification to provide a return type for a function template is very common.

It allows us to define families of object creation functions (e.g., create()) and conversion functions (e.g., §27.2.2). The syntax for static_cast, dynamic_cast, etc. (§11.5.2, §22.2.1), matches the

# Section 23.5.1

# Function Template Arguments

explicitly qualified function template syntax.

Default template arguments can be used to simplify explicit qualification in some cases (§25.2.5.1).

# 23.5.2 Function Template Argument Deduction

A compiler can deduce a type template argument, T or TT, and a non-type template argument, I, from a template function argument with a type composed of the following constructs (§iso.14.8.2.1):

+   - T
+   - const T
+   - volatile T
+   - T*
+   - T& T[constant_expression]
+   - type[I] class_template_name<T>
+   - class_template_name<I>
+   - TT<T> T<I>