(continued)

| PRECEDENCE | OPERATORS | ASSOCIATIVITY |
| :--- | :--- | :--- |
| 3 | logical not ! one's complement - unary + unary - prefix ++ prefix -- address-of & indirection * type cast (type) sizeof decltype new new[] delete delete[] | Right |
| 4 | .* ->* | Left |
| 5 | * / % | Left |
| 6 | + - | Left |
| 7 | << >> | Left |
| 8 | == != | Left |
| 9 | & | Left |
| 10 | ^ | Left |
| 11 | \| | Left |
| 12 | && | Left |
| 13 | \|\| | Left |
| 14 | ? : (conditional operator) | Right |
| 15 | = *= /= %= += -= &= ^= \|= <<= >>= | Right |
| 16 | throw | Right |
| 17 | , | Left |

There are also const_cast, static_cast, dynamic_cast, reinterpret_cast, and typeid that are not included in the table because they are never ambiguous. There are a lot of operators here that you haven't seen yet, but you will know them all by the end of the book. I have introduced all the operators here so that you can refer to the table if you are uncertain about the precedence of one operator relative to another.

Operators with the highest precedence appear at the top of the table. All the operators in the same row have equal precedence. If there are no parentheses in an expression, operators with equal precedence are executed in a sequence determined by their associativity. If the associativity is "left," the left-most operator in an expression executes first, progressing through the expression to the right-most. This means that an expression such as a+b+c+d is executed as though it was written (( (a+b)+c)+d) because binary + is left-associative.