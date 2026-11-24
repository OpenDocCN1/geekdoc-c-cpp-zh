# Appendix B Operator Precedence

The following table summarizes C++ operator precedence. Several operators are not discussed in this book (typedef, the comma operator, ->*, and .*, for instance). For information on these operators, see Stroustrup's The C++ Programming Language, Third Edition (Addison-Wesley, 1997).

In the table, the operators are grouped by precedence level (highest to lowest), and a horizontal line separates each precedence level from the next lower level.

In general, the binary operators from left to right; the unary operators, from right to left; and the ?: operator, from right to left. Exception: The assignment operators group from right to left.

| Operator | Associativity | Remarks |
| :--- | :--- | :--- |
| :: | Left to right | Scope resolution (binary) |
| .* | Right to left | Global access (unary) |
| () | Left to right | Function call and function-style cast |
| [] -> . | Left to right | |
| ++ -- | Right to left | ++ and -- as postfix operators |
| typedef dynamic_cast static_cast const_cast reinterpret_cast | Right to left | |
| ++ -- ! Unary + Unary - ~ Unary* Unary & (cast) sizeof new delete | Right to left | ++ and -- as prefix operators |
| ->* .* | Right to left | |
| * / % | Left to right | |
| + - | Left to right | |
| << >> | Left to right | |
| < <= > >= | Left to right | |
| == != | Left to right | |
| & | Left to right | |
| ^ | Left to right | |
| | | Left to right | |
| && | Left to right | |
| || | Left to right | |
| ?: | Right to left | |
| = += -= *= /= %= <<= >>= &= ^= |= | Right to left | |
| throw | Right to left | |
| , | Left to right | The sequencing operator, not the separator |