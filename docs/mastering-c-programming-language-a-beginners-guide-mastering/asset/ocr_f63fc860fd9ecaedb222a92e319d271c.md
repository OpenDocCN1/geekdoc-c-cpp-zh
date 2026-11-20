| Category | Operator | Associativity |
| :--- | :--- | :--- |
| Postfix | () [] -> .++ -- | Left to right |
| Unary | + - ! ~ ++ -- (type)* & sizeof | Right to left |
| Multiplicative | * / % | Left to right |
| Additive | + - | Left to right |
| Shift | << >> | Left to right |
| Relational | < <= > >= | Left to right |
| Equality | == != | Left to right |
| Bitwise AND | & | Left to right |
| Bitwise XOR | ^ | Left to right |
| Bitwise OR | | | Left to right |
| Logical AND | && | Left to right |
| Logical OR | || | Left to right |
| Conditional | ?: | Right to left |
| Assignment | = += -= /= %= >>= <<= &= ^= |= | Right to left |
| Comma | , | Left to right |

# LOOP IN C++

You could find yourself in a situation where you need to run a code block many times. Statements are usually executed in the following order: the first statement in a function is executed first, followed by the second, and so on. Programming languages offer a variety of control structures, allowing for more complicated execution paths.

| Sr. No | Loop Type & Description |
| :--- | :--- |
| 1 | while loop
While a given condition is true, it repeats a statement or a set of assertions. Before performing the loop body, it checks the condition. |
| 2 | for loop
The code that controls the loop variable is abbreviated by executing a sequence of instructions numerous times. |
| 3 | do...while loop
It's similar to a 'while' statement, except it checks the condition at the conclusion of the loop body. |
| 4 | nested loops
One or more loops can be used within another 'while', 'for', or do.. while loop. |