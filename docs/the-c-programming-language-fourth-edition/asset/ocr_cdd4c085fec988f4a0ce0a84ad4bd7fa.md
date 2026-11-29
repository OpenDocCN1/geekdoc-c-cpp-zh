See §6.3.5 and §17.3.3 for explanations of how and when a variable is assigned a default value.

Any declaration that specifies a value is a definition.

# 6.3.1 The Structure of Declarations

ptg10564057

The structure of a declaration is defined by the C++ grammar (§iso.A). This grammar evolved over four decades, starting with the early C grammars, and is quite complicated. However, without too many radical simplifications, we can consider a declaration as having five parts (in order):

+   • Optional prefix specifiers (e.g., static or virtual)

+   • A base type (e.g., vector<double> or const int)

+   • A declarator optionally including a name (e.g., p[7], n, or *(*)[])

+   • Optional suffix function specifiers (e.g., const or noexcept)

+   • An optional initializer or function body (e.g., ={7,5,3} or {return x;}) Except for function and namespace definitions, a declaration is terminated by a semicolon. Consider a definition of an array of C-style strings:

**const char* kings[] = { "Antigonus", "Seleucus", "Ptolemy" }; Here,** the base type is const char, the declarator is *kings[], and the initializer is