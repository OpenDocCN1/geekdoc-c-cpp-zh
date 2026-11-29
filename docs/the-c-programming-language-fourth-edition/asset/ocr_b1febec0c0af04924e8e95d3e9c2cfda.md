have to go out of your way to do so. For example: `char* ident(char * p) {
return p; }
**char& r {*ident(nullptr)}; // invalid code**`

This code is not valid C++ code. Don't write such code even if your current implementation doesn't catch it.

# Section 7.8

# Advice

# 7.8 Advice

+   [1] Keep use of pointers simple and straightforward; §7.4.1.

+   [2] Avoid nontrivial pointer arithmetic; §7.4.

+   [3] Take care not to write beyond the bounds of an array; §7.4.1.

+   [4] Avoid multidimensional arrays; define suitable containers instead; §7.4.2.

+   [5] Use `nullptr` rather than `0` or `NULL`; §7.2.2.

+   [6] Use containers (e.g., `vector`, `array`, and `valarray`) rather than built-in (C-style) arrays; §7.4.1.